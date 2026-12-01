---
title: "LLM은 어떻게 여러 토큰을 한 번에 검증할까? n-gram speculative decoding 이해하기"
date: 2026-11-18 00:00:00 +0900
description: "같은 토큰 예제로 n-gram 후보의 병렬 검증을 따라가고, 샘플링에서 채택과 재추첨이 원래 확률을 보존하는 과정을 계산한다."
categories: [AI]
tags: [llm, inference, speculative-decoding, n-gram, vllm]
---

사용자가 영어 문장 하나를 고쳐 달라고 한다.

> The cat sat on the mat.
>
> 고양이가 매트 **아래에** 앉았다는 뜻으로 바꿔 줘.

답은 `The cat sat under the mat.`이다. 사람이라면 원문에서 `on`을 찾아 `under`로 바꿀 것이다. 언어 모델은 답변을 처음부터 생성한다. `The cat`까지 쓰고 나면 다음 단어를 고르고, 그 단어를 붙인 뒤 그다음 단어를 고른다. 원문과 똑같이 쓸 부분도 이렇게 한 단어씩 기다려야 할까?

**n-gram speculative decoding**은 원문에서 이어질 만한 구절을 찾아 후보로 가져온다. 모델이 한 번에 여러 자리를 검토할 수 있게 하려는 것이다. 위 문장에서 어디까지 가져올 수 있고, 어디서 멈춰야 하는지 따라가 보자. 실제 모델은 텍스트를 **토큰**이라는 조각으로 나눠 처리하지만, 이 예제에서는 영어 단어 하나를 토큰 하나로 친다.

## `The cat` 뒤에 무엇이 있었나

모델이 방금 답변에 쓴 `The cat`은 사용자가 보낸 문장에도 있다. 두 곳을 나란히 놓으면 후보를 어디서 가져오는지 보인다.

```text
사용자가 보낸 문장    The cat  sat on the  mat.
모델이 쓴 답변       The cat  ▏
가져올 후보                  sat on the
```

여기서 **찾은 것은 `The cat` 두 토큰**, **가져온 것은 `sat on the` 세 토큰**이다. 연속된 토큰 n개를 *n-gram*이라고 부르므로, 이 예제는 2-gram으로 검색한 셈이다. 검색할 때는 사용자의 질문과 함께 주어진 자료, 그리고 모델이 이번 답변에서 이미 쓴 부분까지 살펴볼 수 있다. 같은 토큰열이 앞에 없으면 모델이 평소처럼 다음 토큰을 고른다. [Prompt Lookup Decoding의 원 구현](https://github.com/apoorvumang/prompt-lookup-decoding)

## 어떻게 세 자리를 한꺼번에 볼까

평소라면 `The cat` 다음에 무엇을 고르느냐에 따라 다음 계산이 달라진다. `sat`을 고르면 `The cat sat` 뒤를, `ran`을 고르면 `The cat ran` 뒤를 계산해야 한다. 이런 식으로 앞의 선택을 다음 입력에 반영하는 방식을 **자기회귀 생성**이라고 한다.

이제 후보 `sat on the`가 있다. 그러면 모델에 다음 세 질문을 한꺼번에 줄 수 있다. 표에는 사용자의 요청을 생략하고, 모델이 쓰고 있는 영어 문장만 표시했다.

| 이번에 확인할 후보 | 모델이 답할 질문 |
|---|---|
| `sat` | `The cat` 뒤에 `sat`이 올 확률은? |
| `on` | 앞에 `sat`이 왔다고 하면, `The cat sat` 뒤에 `on`이 올 확률은? |
| `the` | 앞에 `sat on`이 왔다고 하면, `The cat sat on` 뒤에 `the`가 올 확률은? |

두 번째 질문에 필요한 `sat`은 원문에서 이미 가져왔다. 첫 번째 질문의 답을 기다릴 필요가 없는 이유다. Transformer는 후보들을 임시로 붙인 입력을 한 번 처리하면서 세 위치의 확률분포를 함께 계산한다. 각 위치에서는 오른쪽 단어를 볼 수 없도록 가린다(*causal mask*). 그래서 `on`의 확률을 매길 때 모델이 참고하는 답변은 `The cat sat`까지다. [Speculative decoding 원 논문, 알고리즘 1](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

### 한꺼번에 계산한 뒤 어디까지 쓸까

매번 확률이 가장 높은 단어를 고르는 방식(*greedy decoding*)으로 답한다고 하자. 모델이 첫 자리에서 고른 단어는 `sat`이다. 후보와 같으니 답변에 붙인다. 두 번째 자리에서 모델은 사용자의 요청에 맞게 `under`를 골랐다. 여기서는 후보 `on`을 버리고 `under`를 붙인다.

이제 답변은 **`The cat sat under`**다. 세 번째 자리에서는 이미 `the`의 확률을 계산했다. 그런데 그것은 **`on` 다음에** 올 확률이다. 지금 필요한 것은 **`under` 다음에** 올 확률이므로, 세 번째 계산은 버린다. 다음 단어가 우연히 똑같이 `the`이더라도 이 판단은 같다.

이번에는 모델을 한 번 실행해 `sat under` 두 토큰을 확정했다. 후보가 셋 다 맞았다면 세 개를 모두 채택하고, 생성이 계속되는 경우 마지막 후보 뒤의 분포로 토큰 하나를 더 고를 수 있다. [원 논문의 검증 절차](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

## 샘플링할 때는 어떤 계산을 재사용할 수 있을까?

답변에 `The cat sat`까지 썼고, 원문에서 가져온 다음 후보는 `on the`다. 이번에는 모델이 다음 단어를 확률에 따라 뽑는다. 이런 방식을 **샘플링**이라고 한다. 같은 문맥에서도 무엇이 뽑히느냐에 따라 다음 단계가 달라진다.

- **`on`이 뽑히면** 답변은 `The cat sat on`이 된다. 모델은 이미 이 문맥에서 다음 단어의 확률을 계산해 뒀다. 모델을 다시 실행할 필요 없이 그 확률대로 한 단어를 뽑아, 두 번째 후보인 `the`와 비교할 수 있다.
- **`under`가 뽑히면** 답변은 `The cat sat under`가 된다. 미리 계산한 값은 ‘`on` 뒤에 무엇이 올까?’에 대한 답이다. 이제는 ‘`under` 뒤에 무엇이 올까?’를 계산해야 하므로, `under`를 붙인 문맥에서 다음 모델 실행을 시작한다.

## vLLM에서 몇 토큰을 제안할지 정하기

위 예제를 vLLM 설정으로 옮기면 다음과 같다. 두 단어 `The cat`으로 검색하고, 일치한 지점 뒤에서 최대 세 단어 `sat on the`를 제안한다. [vLLM n-gram 설정](https://docs.vllm.ai/en/latest/features/speculative_decoding/n_gram/)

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

`num_speculative_tokens`는 **후보로 가져올 토큰 수의 상한**이다. 예제처럼 두 번째 자리에서 `on`과 `under`가 갈린다면, 두 개를 제안해도 열 개를 제안해도 이번에 확정되는 출력은 `sat under`까지다. 뒤로 더 가져온 토큰에는 검증 비용이 든다. 반면 긴 코드에서 한 줄만 고쳐 전체 코드를 다시 출력하는 작업이라면, 수정할 줄에 이르기까지 여러 토큰이 연달아 맞을 수 있다.

실제 속도는 **검색과 검증에 걸린 시간을 그동안 확정한 토큰 수로 나눠서** 비교할 수 있다. 예를 들어 일반 생성에 토큰당 10ms, 후보를 찾고 검증하는 데 한 번에 15ms가 걸린다고 하자. 한 번에 평균 3개를 확정하면 토큰당 5ms로 빨라지지만, 평균 1개만 확정하면 15ms로 더 느려진다. [원 논문의 성능 분석](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

---

## 더 읽기 · 후보를 거절한 뒤에는 어떻게 뽑을까?

`The cat sat` 뒤에 올 확률을 모델이 `on` 35%, `under` 55%, `near` 10%로 계산했다고 하자. n-gram 검색은 이 자리에서 항상 `on`을 제안한다. 이때 추첨을 두 단계로 나눠도 모델이 준 확률을 그대로 유지할 수 있다.

1. 먼저 **후보 `on`을 쓸지** 정한다. 35% 확률로 채택하면 이번 단어는 `on`으로 확정된다.
2. 나머지 65%의 경우에는 **`under`와 `near` 중에서** 뽑는다. 원래 비율인 55 대 10을 유지하려면 `under`는 55/65(약 84.6%), `near`는 10/65(약 15.4%)의 확률로 뽑으면 된다.

84.6%는 **두 번째 추첨까지 왔을 때** `under`가 뽑힐 확률이다. 처음부터 보면 65%의 확률로 이 단계에 들어와 그중 55/65에서 `under`를 뽑는다. 따라서 최종 확률은 `0.65 × (55/65) = 0.55`, 즉 원래 모델의 55%다. [Speculative decoding 원 논문, 알고리즘 1](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)

### 관련 개념

- **KV cache가 있는데도 순서대로 생성하는 이유.** KV cache는 이전 토큰에 대해 계산한 Key와 Value를 저장한다. 덕분에 매번 같은 계산을 반복하는 비용은 줄지만, 다음 입력이 `The cat sat`이 될지 `The cat ran`이 될지는 여전히 앞 토큰을 골라야 알 수 있다. [Hugging Face의 KV cache 설명](https://huggingface.co/docs/transformers/main/en/cache_explanation)
- **제안자가 작은 언어 모델인 경우.** 원래 모델의 분포가 `p`, 제안자의 분포가 `q`라면, 후보 `y`를 채택할 확률은 `min(1, p(y) / q(y))`다. 거절하면 각 토큰 `x`에 대해 `max(0, p(x) − q(x))`를 구하고 그 합으로 나눠 다시 추첨한다. 위 예제에서는 검색이 항상 `on`을 제안하므로 `q(on) = 1`이고, 채택 확률이 바로 `p(on) = 0.35`가 된다. [원 논문 알고리즘 1과 부록 A.1](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf)
