---
title: "LLM은 어떻게 여러 토큰을 한 번에 검증할까? n-gram speculative decoding 이해하기"
date: 2026-11-18 00:00:00 +0900
description: "같은 토큰 예제로 n-gram 후보의 병렬 검증을 따라가고, 샘플링에서 채택과 재추첨이 원래 확률을 보존하는 과정을 계산한다."
categories: [AI]
tags: [llm, inference, speculative-decoding, n-gram, vllm]
---

고양이 이야기에서 `The cat`까지 썼다고 해보자. 보통의 언어 모델은 다음 단어로 `sat`을 고른 뒤에야 `The cat sat` 다음에 무엇을 쓸지 계산한다. 그런데 앞 문단에 이미 `The cat sat on the mat`이라는 문장이 있다면 어떨까? 그 문장에서 `sat on the`를 가져오면, 모델은 **그 세 단어가 차례로 이어진다는 가정** 아래 각 위치의 다음 단어 확률을 한 번에 계산할 수 있다.

이 아이디어를 토큰 단위로 구현한 방법이 **n-gram speculative decoding**이다. 앞에서 본 패턴으로 초안을 만들고, 원래 언어 모델이 그중 어디까지 출력에 쓸 수 있는지 결정한다. 이 글의 예제에서는 영어 단어 하나를 토큰 하나로 가정한다. 실제 토큰 경계는 토크나이저에 따라 달라지며, 아래 확률은 계산을 설명하기 위해 정한 값이다.

## 1. 일반 생성에서는 앞의 선택이 다음 입력을 결정한다

언어 모델은 지금까지 주어진 토큰을 보고 다음 토큰의 확률분포를 계산한다. 가장 확률이 높은 토큰을 고르는 방식이 **greedy decoding**이고, 각 토큰의 확률에 따라 하나를 추첨하는 방식이 **sampling**이다. 어느 방식을 쓰든 선택한 토큰이 다음 계산의 입력에 들어간다. 이를 **자기회귀 생성**이라고 한다. [Hugging Face의 디코딩 전략 설명](https://huggingface.co/docs/transformers/main/en/generation_strategies)

```text
모델 실행 1    The cat              → sat 선택
모델 실행 2    The cat sat          → on 선택
모델 실행 3    The cat sat on       → the 선택
```

첫 실행에서 `ran`을 골랐다면 두 번째 입력은 `The cat ran`이 된다. 두 번째 실행이 첫 번째 선택을 기다려야 하는 이유다. **KV cache**는 앞의 토큰에 대해 계산한 attention의 Key와 Value를 저장해 각 실행의 비용을 줄인다. 다음 입력을 구성하려면 여전히 직전 토큰을 선택해야 한다. [Hugging Face의 KV cache 설명](https://huggingface.co/docs/transformers/main/en/cache_explanation)

## 2. n-gram으로 초안을 만든다

**n-gram**은 연속된 토큰 n개다. `The cat`은 2-gram이고, `The cat sat`은 3-gram이다. n-gram 검색에서는 현재 문맥의 끝과 일치하는 토큰열을 같은 요청의 앞부분에서 찾는다. 일치하는 곳이 있으면 **그 뒤에 이어진 토큰**을 후보로 가져온다. [Prompt Lookup Decoding의 원 구현](https://github.com/apoorvumang/prompt-lookup-decoding)

```text
앞서 등장한 문장     [The cat] [sat on the] mat
현재 문맥의 끝       [The cat]
가져온 후보                    [sat on the]
```

여기서 검색에 사용한 길이는 **n = 2**, 가져온 후보 길이는 **k = 3**이다. `The cat`은 이미 확정된 문맥이고, 새로 검증할 부분은 `sat`, `on`, `the`다. 검색은 입력 프롬프트나 지금까지 생성한 출력에서 반복을 찾을 수 있다. 일치하는 구간이 없으면 원래 모델이 다음 토큰을 직접 생성한다.

## 3. 후보가 있으면 여러 위치의 확률을 함께 계산할 수 있다

후보를 임시로 이어 붙인 입력은 `The cat sat on the`다. Transformer 언어 모델에서 각 입력 위치의 출력은 **바로 다음 위치**의 토큰을 예측한다. 이 한 칸 차이를 따라가면 무엇을 병렬로 계산하는지 보인다.

| 입력 위치 | 그 위치가 볼 수 있는 문맥 | 그 출력으로 하는 일 |
|---|---|---|
| `cat` | `The cat` | 다음 토큰 후보 `sat` 평가 |
| `sat` | `The cat sat` | 다음 토큰 후보 `on` 평가 |
| `on` | `The cat sat on` | 다음 토큰 후보 `the` 평가 |
| `the` | `The cat sat on the` | 후보가 모두 채택됐을 때 쓸 다음 토큰의 분포 계산 |

두 번째 행에 주목해 보자. 모델이 계산하는 것은 “**앞에 `sat`이 왔다면** 다음 토큰의 확률은 얼마인가?”다. 검색이 `sat`을 임시 입력으로 제공했으므로, 첫 번째 행의 채택 판정이 끝나기 전에도 이 계산을 할 수 있다. 한편 **causal mask**는 각 위치에서 오른쪽을 가린다. 따라서 `sat` 위치가 `on`의 확률을 계산할 때 참고하는 범위는 `The cat sat`까지다.

이렇게 각 층에서 여러 위치를 함께 처리하면 원래 모델을 한 번 실행해 표의 분포들을 얻을 수 있다. 그중 실제 출력에 사용할 분포는 **왼쪽부터 후보를 검증한 결과**로 결정된다. [Leviathan 외, *Fast Inference from Transformers via Speculative Decoding*, 알고리즘 1](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

## 4. Greedy decoding에서는 처음 어긋난 자리까지 진행한다

후보는 `sat on the`이고, 모델의 위치별 1순위가 아래와 같다고 하자.

| 문맥 | 후보 | 모델의 1순위 | 이번 라운드에서의 처리 |
|---|---|---|---|
| `The cat` | `sat` | `sat` | 채택 |
| `The cat sat` | `on` | `under` | `under` 확정 |
| `The cat sat on` | `the` | `the` | 계산 결과 폐기 |

한 번의 검증으로 `sat under` 두 토큰이 확정됐다. 마지막 행에서는 후보와 모델의 선택이 둘 다 `the`인데도 결과를 버린다. 그 행은 **`on` 뒤에서** 계산한 분포이고, 실제로 필요한 것은 **`under` 뒤의** 분포이기 때문이다. 다음 라운드는 `The cat sat under`에서 시작한다.

후보 세 개가 전부 일치했다면 마지막 후보 `the` 뒤의 분포도 유효하다. 생성이 계속되는 경우, 표준 알고리즘은 그 분포에서 추가 토큰 하나까지 선택한다. [원 논문의 검증 알고리즘](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

## 5. Sampling에서는 어느 확률로 채택하고, 거절하면 어디서 다시 뽑을까?

같은 `sat on the`를 이번에는 sampling으로 검증해 보자. 같은 문맥에서 n-gram 검색이 항상 같은 후보를 제안한다고 가정한다. 이 경우 표준 speculative sampling은 **원래 모델이 해당 토큰에 부여한 확률로 후보를 채택**한다. 아래 표의 확률은 실제 추첨에 쓰는 분포이며, 각 행의 합은 100%다.

| 문맥 | 원래 모델의 다음 토큰 분포 | 검색이 제안한 토큰 |
|---|---|---|
| `The cat` | `sat` 60%, `ran` 25%, `is` 15% | `sat` |
| `The cat sat` | `on` 35%, `under` 55%, `near` 10% | `on` |

**① 첫 후보를 검증한다.** `sat`의 채택 확률은 60%다. 0 이상 1 미만에서 균등하게 뽑은 난수가 0.40이면, 0.60보다 작으므로 `sat`을 채택한다.

**② 다음 후보를 검증한다.** 이제 문맥은 `The cat sat`이고, `on`의 채택 확률은 35%다. 새 난수가 0.80이면 `on`을 거절한다. 반대로 난수가 0.20이었다면, `under`의 확률이 더 높더라도 `on`을 채택하고 세 번째 후보 검증으로 넘어갔을 것이다.

**③ 거절한 자리에서 다시 뽑는다.** `on`을 제외하면 남은 확률의 합은 65%다. `under`와 `near`의 비율 55 대 10을 유지하면서 두 확률의 합이 100%가 되도록 나눈다.

| 다시 뽑을 토큰 | 거절 후 추첨 확률 |
|---|---:|
| `under` | 55/65 ≈ 84.6% |
| `near` | 10/65 ≈ 15.4% |

여기서 `under`가 뽑히면 `sat under`를 확정하고 라운드를 끝낸다. `near`가 뽑히면 확정되는 토큰은 `sat near`다. 두 경우 모두 뒤의 후보 `the`는 `on`을 전제로 했으므로 버린다.

### 왜 원래 확률이 보존될까?

`under`의 확률이 55%에서 84.6%로 커진 것처럼 보이는 이유는, 84.6%가 **이미 `on`을 거절했다는 조건 아래의 확률**이기 때문이다. `The cat sat`에서 시작하는 전체 추첨을 그리면 다음과 같다.

```text
후보 on
├─ 채택 (35%) → on                         전체 35%
└─ 거절 (65%)
   ├─ under 추첨 (55/65) → 65% × 55/65 =  전체 55%
   └─ near  추첨 (10/65) → 65% × 10/65 =  전체 10%
```

이 세 경로가 만드는 최종 확률은 원래 모델의 `on` 35%, `under` 55%, `near` 10%와 같다. 같은 원리가 확정된 각 문맥에서 성립하므로, 표준 알고리즘은 이론적으로 전체 출력의 분포를 보존한다. [Speculative Sampling 논문](https://arxiv.org/abs/2302.01318)

### 후보를 작은 모델이 추첨한다면

원래 모델의 분포를 `p`, 제안자의 분포를 `q`라고 하자. 표준 알고리즘은 제안자가 뽑은 토큰 `y`를 **`min(1, p(y) / q(y))`**의 확률로 채택한다. 거절되면 각 토큰 `x`에 대해 **`max(0, p(x) − q(x))`**를 계산하고, 그 값들의 합으로 나눠 다시 추첨한다. 두 분포는 모두 같은 위치, 같은 앞 문맥을 기준으로 한다. [Leviathan 외, 알고리즘 1 및 부록 A.1](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

위 n-gram 예제에서 제안자는 두 번째 위치에 항상 `on`을 내므로 `q(on) = 1`이다. 따라서 채택 확률은 `0.35 / 1 = 0.35`다. 거절 후 남는 값은 `on`이 0, `under`가 0.55, `near`가 0.10이다. 이를 합계 0.65로 나누면 앞의 재추첨 표가 나온다.

## 6. vLLM에서 두 길이를 설정하고 성능을 해석하는 법

vLLM에서는 모델을 생성할 때 다음과 같이 n-gram 검색을 설정할 수 있다. 아래 값은 글의 예제를 그대로 옮긴 것이다. [vLLM의 n-gram 사용 예제](https://docs.vllm.ai/en/latest/features/speculative_decoding/n_gram/) · [설정 항목 설명](https://docs.vllm.ai/en/latest/features/speculative_decoding/#n-gram)

```python
from vllm import LLM

llm = LLM(
    model="Qwen/Qwen3-8B",
    speculative_config={
        "method": "ngram",
        "prompt_lookup_min": 2,
        "prompt_lookup_max": 2,
        "num_speculative_tokens": 3,
    },
)
```

두 `prompt_lookup` 값을 2로 설정하면 `The cat`처럼 2개 토큰이 일치하는 지점을 찾는다. `num_speculative_tokens=3`은 그 뒤에서 최대 3개 토큰을 제안한다는 뜻이다. 검색 길이를 늘리면 더 구체적인 패턴을 찾게 되고, 후보 길이를 늘리면 한 번에 더 멀리 검증하는 대신 초반에 거절됐을 때 버리는 계산이 늘어난다.

코드의 한 줄만 고쳐 전체 코드를 다시 출력하거나 문서에서 원문 구절을 추출할 때는, 입력에 있는 토큰들이 출력에도 길게 이어질 수 있다. 이럴 때 저렴한 검색 한 번이 원래 모델의 순차 실행 여러 번을 줄여 준다. 반대로 새 표현이 많으면 후보가 짧게 끊기고 검증 비용이 더 클 수 있다. [Prompt Lookup Decoding의 작업별 실험](https://github.com/apoorvumang/prompt-lookup-decoding)

속도 이득은 **검색과 검증에 걸린 시간을 실제로 확정한 토큰 수로 나눈 값**에서 드러난다. 가령 일반 생성에 토큰당 10ms가 걸리고 한 검증 라운드에 15ms가 걸린다고 하자. 라운드당 평균 3개를 확정하면 토큰당 5ms지만, 평균 1개만 확정하면 15ms다. 실제 비교에서는 같은 모델·요청·서버 부하에서 n-gram 설정을 켜고 껐을 때의 생성 시간을 재면 된다. [vLLM의 speculative decoding 성능 설명](https://docs.vllm.ai/en/latest/features/speculative_decoding/)
