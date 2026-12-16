---
title: "Shirudo는 실행 중인 서버를 어떻게 보호할까?"
date: 2026-12-15 00:00:00 +0900
description: "Java Agent와 eBPF 샌드박스의 적용 시점을 비교하고, 공식 성능 자료를 바탕으로 메일 검색 서버에서 검증할 항목을 정리합니다."
categories: [Security, Linux]
tags: [shirudo, ebpf, jvm, elasticsearch, sandbox]
---

Shirudo로 서버를 재시작하지 않고도 취약점을 막을 수 있을까요? **어디에 검사를 추가하느냐에 따라 답이 달라집니다.** Cisco는 실행 중인 Elasticsearch의 Java 메서드에 검사를 추가했습니다. 반면 PHP-FPM에 적용하는 `app-sandbox` 예제는 정책을 처음 불러온 뒤 대상 프로그램을 다시 실행해야 합니다.

## 1. 정식 보안 패치를 기다리는 동안 무엇을 할 수 있을까?

메일 검색 서버가 사용하는 Java 라이브러리에서 결함이 발견됐다고 가정해 보겠습니다. 운영팀은 오늘부터 공격을 막아야 하지만, 새 버전을 배포하려면 검색 결과와 서비스 호환성을 먼저 확인해야 합니다. **OpenAI와 Cisco가 공개한 Linux용 오픈소스 런타임 Shirudo는 이 기간에 특정 입력을 거부하거나 프로그램이 할 수 있는 일을 제한하는 방어 코드를 배포하고 관리합니다.**

발표에서는 이런 보호 장치를 **Shield**라고 부릅니다. 저장소에서는 개별 보호 프로그램을 **upatch**라고 부릅니다. 같은 플랫폼을 통해 동작을 관찰하는 프로그램도 배포할 수 있습니다. 패키지에 따라 보호하는 대상과 효과가 다릅니다.

### 같은 서버에서도 방어 지점이 다릅니다

| 사례 | 어디에서 무엇을 검사할까? | 어떤 효과가 있을까? |
|---|---|---|
| Java Base64 디코더 | Java 메서드가 데이터를 변환하기 전에 입력을 검사합니다. | 위험한 입력이 취약한 처리 단계에 도달하는 것을 막습니다. |
| PHP-FPM 샌드박스 | Linux가 파일 쓰기, 프로그램 실행, 네트워크 연결 등을 검사합니다. | 애플리케이션에서 문제가 발생해도 피해가 다른 곳으로 번지는 범위를 줄입니다. |
| 커널 관찰 패키지 | Linux에서 프로세스 실행과 통신 등을 기록합니다. | 운영팀이 어떤 동작이 발생했는지 조사할 수 있습니다. 이 패키지는 동작을 차단하지 않습니다. |

### ‘무중단’이라는 말은 어디까지 적용될까?

OpenAI와 Cisco는 통제된 실험에서 실행 중인 Elasticsearch에 방어 코드를 적용해 특정 공격 시도를 막았습니다. 해당 실험에서는 Elasticsearch를 재시작하지 않았습니다. 다른 패키지의 적용 조건과 서비스 처리량은 별도로 확인해야 합니다.

> **운영자가 먼저 물어볼 질문은 세 가지입니다.** 어느 동작을 막는가? 이미 실행 중인 프로세스에도 적용되는가? 정상 요청이 그 검사를 얼마나 자주 거치는가?

이 글은 2026년 12월 15일 기준으로 [OpenAI 발표](https://openai.com/index/introducing-shirudo/), [Cisco의 실험 설명](https://isovalent.com/blog/post/cisco-openai-shirudo/), [Shirudo 저장소의 ef358ff 버전](https://github.com/shirudo-dev/shirudo/tree/ef358ff10296750c3e670bb6bf150639876622a7)을 기준으로 작성했습니다. 공식 측정값과 설명용 계산을 구분했으며, 별도 서버 실험은 수행하지 않았습니다.

## 2. 저장소는 방어 코드를 어떻게 배포하고 검증할까?

방어 조건은 몇 줄로 표현할 수 있어도 여러 서버에 적용하려면 더 많은 작업이 필요합니다. 운영팀은 누가 승인한 코드인지, 어느 서버에 적용됐는지, 필요할 때 제거할 수 있는지 확인해야 합니다. 저장소의 C 코드 상당 부분이 이 일을 담당합니다.

### 개발자와 서버가 나누어 맡는 일

1. **개발자가 검사 지점을 정합니다.** 개발자는 필요에 따라 Codex의 도움을 받아 방어 코드를 작성하고 정상 입력과 문제가 되는 입력으로 검증합니다. 보안 담당자가 적용 범위를 결정합니다.
2. **배포 담당자가 서명합니다.** 개별 보호 프로그램을 빌드하고 서명합니다. 패키지 구성 파일인 `Beefile`에는 포함할 코드와 설정을 적습니다. 배포 담당자는 패키지를 OCI 레지스트리라는 저장소에 게시합니다.
3. **대상 서버가 패키지를 가져옵니다.** BPF 방식에서는 커널이 서명된 로더를 검증합니다. Java 방식에서는 Shirudo가 사용자 공간에서 서명을 확인합니다. 이후 각 실행 환경이 방어 코드를 적용합니다.
4. **운영팀이 적용 상태를 확인합니다.** 하드웨어 보안 모듈인 TPM은 적용과 제거를 측정한 기록에 대한 증거를 제공합니다. 운영팀은 정식 패치의 효과를 확인한 후 임시 보호를 해제하고 상태를 다시 확인합니다.

### 소스 코드는 어디부터 읽으면 될까?

| 확인할 내용 | 저장소에서 볼 위치 |
|---|---|
| 명령과 담당 기능 | [shirudo.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/shirudo.c)에서 명령을 분기하고 [builtin-init.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/builtin-init.c)에서 초기화합니다. |
| 빌드와 배포 | [builtin-build.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/builtin-build.c)와 [builtin-bpm.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/builtin-bpm.c)가 빌드와 패키지 관리를 담당합니다. |
| 실제 적용 | [builtin-upatch.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/builtin-upatch.c)의 `signed_load_run()`에서 BPF 로더 검증과 연결 순서를 볼 수 있습니다. |
| 상태 확인 | [builtin-status.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/builtin-status.c)와 [builtin-attest.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/builtin-attest.c)가 상태 조회와 증거 생성을 담당합니다. |

### AI는 언제 관여할까?

저장소에는 [AI 에이전트용 개발 지침](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/.agents/skills/upatch/SKILL.md)이 있습니다. AI는 방어 코드 작성과 테스트를 도울 수 있습니다. 배포 후에는 서버가 준비된 코드를 실행하므로 매 요청마다 LLM을 호출할 필요가 없습니다. 서명은 코드의 출처와 무결성을 확인하는 수단이며, 정상 요청을 잘못 차단하는지는 별도 테스트로 확인해야 합니다.

## 3. Java는 실행 중인 메서드에 어떻게 검사를 넣을까?

메일에 첨부한 PDF를 문자열로 표현할 때 Base64 인코딩을 사용할 수 있습니다. 디코더는 이 문자열을 다시 원래 바이트로 복원합니다. 발표에 등장한 Java4Shell 사례에서는 특정 입력을 처리할 때 Java 디코더가 결과를 저장할 공간의 경계를 넘어 쓸 수 있었습니다.

### Elasticsearch 실험에서 바뀐 부분

Cisco는 Elasticsearch 9.5.5를 실행한 상태에서 Java 표준 라이브러리의 `Base64.Decoder` 내부 메서드인 `decode0()`에 검사를 추가했습니다. Java 가상 머신(JVM)은 클래스의 실행 명령인 바이트코드를 메모리에 올립니다. Java Agent는 JVM이 제공하는 기능을 통해 이 명령을 변환할 수 있습니다.

1. [Base64GuardAgent.java](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/java-base64/src/com/shirudo/base64guard/Base64GuardAgent.java)가 대상 클래스와 메서드를 확인합니다.
2. Agent가 JVM에 클래스 재변환을 요청합니다. 변환된 메서드는 기존 처리에 앞서 `GuardCheck.check()`를 호출합니다.
3. [GuardCheck.java](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/java-base64/src/com/shirudo/base64guard/GuardCheck.java)는 간단한 조건부터 검사합니다. 문제가 될 가능성이 없는 입력은 빠르게 통과시키고, 필요한 경우 형식을 더 살펴봅니다. 위험한 입력에는 예외를 발생시킵니다.

이후 해당 메서드를 호출할 때마다 검사 비용이 생깁니다. 같은 JVM에서 동작하는 다른 모든 Java 메서드가 이 검사를 거치지는 않습니다.

### 재시작 여부는 적용 경로에 따라 달라집니다

| 적용 경로 | 언제 효력이 생길까? |
|---|---|
| 기본 Java 패키지 배포 | systemd 사용자 관리자가 설정을 전달한 JVM이 시작할 때 `premain()`을 실행합니다. 실행 중인 JVM에는 소급되지 않습니다. |
| Base64 패키지의 동적 연결 | 대상 JVM이 동적 연결과 클래스 재변환을 허용하면 Agent의 `agentmain()`을 통해 실행 중인 JVM에도 검사를 추가할 수 있습니다. |

> **시연에서 확인한 결과**는 해당 환경에서 공격 시도를 차단하고 서비스를 계속 실행했다는 것입니다. 이 결과만으로 검색 처리량이나 느린 요청의 응답 시간이 유지됐는지는 알 수 없습니다.

두 경로는 [Base64 패키지 설명](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/java-base64/README.md)과 [Java Agent 배포 문서](https://docs.shirudo.dev/upatches/write/java-agents.html)에서 확인할 수 있습니다. 취약한 Java 런타임을 정식 수정 버전으로 교체해야 근본 원인이 해결됩니다.

## 4. PHP-FPM은 어떤 동작을 커널에서 제한할까?

PHP-FPM은 웹 요청을 처리하는 작업 프로세스를 관리합니다. 같은 프로세스가 여러 요청을 순서대로 처리할 수 있습니다. 이때 **같은 프로세스가 다음 요청에서 새 코드를 읽는 것**과 **현재 실행 중인 함수가 바뀌는 것**은 서로 다른 현상입니다.

예를 들어 PHP의 [auto_prepend_file](https://www.php.net/manual/en/ini.core.php#ini.auto-prepend-file) 설정은 메인 스크립트보다 먼저 지정한 파일을 실행합니다. 설정이 반영된 이후 시작하는 요청에 사용할 수 있고, 이미 그 단계를 지난 요청에 소급되지는 않습니다. [OPcache 설정](https://www.php.net/manual/en/opcache.configuration.php#ini.opcache.validate-timestamps)에 따라 파일 변경 인식도 늦어질 수 있습니다.

### 저장소의 app-sandbox는 운영체제에서 판단합니다

Linux 커널에는 파일 접근이나 네트워크 연결을 허용할지 판단하는 지점이 있습니다. 이를 LSM(Linux Security Modules) 훅이라고 합니다. eBPF는 이러한 지점에 작은 프로그램을 연결해 동작을 관찰하거나, 제어를 지원하는 지점에서 요청을 거부할 수 있게 해 줍니다.

| PHP 프로그램이 시도한 작업 | 기본 예시 정책이 하는 일 |
|---|---|
| 문자열을 정리하고 JSON을 만듭니다. | 이 샌드박스가 PHP 문자열 함수마다 별도의 검사를 추가하지는 않습니다. |
| 기존 PHP 파일을 읽기 전용으로 엽니다. | 해당 쓰기 검사에서 파일 이름 규칙 조회를 생략합니다. 기존 파일 권한은 그대로 적용됩니다. |
| PHP 소스 파일을 쓰기용으로 엽니다. | 커널이 프로세스의 정책과 파일 이름을 확인하고 금지된 경우 권한 오류를 반환합니다. |
| 외부 서비스에 연결합니다. | 허용된 네트워크 범위를 확인합니다. 정상적인 외부 API 호출도 정책에 따라 거부될 수 있습니다. |

### 설치 직후 확인해야 할 두 가지

**적용 시점**은 실행 파일을 기준으로 결정됩니다. [패키지 설명](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/app-sandbox/README.md)에 따르면 정책이 지정된 프로그램은 다음 실행부터 샌드박스에 들어갑니다. 따라서 최초 로딩 후에는 대상 애플리케이션을 재시작해야 합니다.

애플리케이션 내부에서 취약점이 여전히 발생할 수 있습니다. 이 패키지는 후속 파일 변경과 외부 통신 등을 제한합니다. PHP 업데이트와 정상 기능 검증이 모두 필요합니다.

[Beefile](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/app-sandbox/Beefile)은 적용 대상을, [sandbox.toml](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/app-sandbox/sandbox.toml)은 정책을, [app-sandbox.bpf.c](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/app-sandbox/app-sandbox.bpf.c)는 실제 커널 검사 로직을 보여 줍니다.

## 5. Python에서는 같은 프로세스가 어떻게 새 검사를 쓸까?

아래는 **Python의 동작을 설명하는 독립 예제**입니다. Shirudo의 Java Agent나 PHP 샌드박스와 원리를 비교하기 위해 만든 코드입니다. 메일 첨부파일의 크기를 바이트 단위로 받아, 처리 전에 검사하는 상황을 가정합니다.

### 함수 참조를 바꾸면 다음 호출이 달라집니다

```python
def accept(size):
    return size >= 0

def limited(size):
    return 0 <= size <= 1024

validate = accept
previous = validate
print(validate(2048))

validate = limited
print(validate(2048))
print(validate(512))
print(previous(2048))
```

실행 결과는 순서대로 `True`, `False`, `True`, `True`입니다. 같은 2,048바이트 입력도 `validate`가 가리키는 함수를 바꾸면 거부됩니다. 반면 이전에 저장한 `previous`는 원래 함수를 계속 호출합니다. 이미 실행에 들어간 함수도 도중에 새 함수로 바뀌지 않습니다.

### 외부에서 파일을 변경하면 누가 반영할까?

프로그램이 `import shield`로 모듈을 가져왔다고 가정합니다. 관리자가 디스크의 파일을 수정한 후, **실행 중인 프로그램이** 작업 사이에 `importlib.reload(shield)`를 호출하면 모듈 정의를 다시 읽습니다. 이후 `shield.validate()`는 새 정의를 사용합니다. 다른 곳에서 기존 함수를 따로 저장했다면 그 참조는 유지됩니다.

Python 3.14의 [외부 디버거 인터페이스](https://peps.python.org/pep-0768/)는 권한과 런타임 지원을 전제로 디버거가 실행 중인 인터프리터와 통신하는 별도 기능입니다. 파일 변경이 자동 반영된다는 뜻은 아닙니다.

> 크기 한도처럼 값만 바뀐다면 프로그램이 검증한 설정을 작업 경계에서 교체하는 편이 단순합니다. 여러 스레드가 모듈을 동시에 다시 읽는 방식은 안전하지 않습니다. 여러 프로세스를 쓰면 각각의 정책 버전도 확인해야 합니다.

함수 참조와 동시 실행에 관한 주의 사항은 [Python 공식 모듈 재로딩 문서](https://docs.python.org/3.14/library/importlib.html#importlib.reload)에 나옵니다.

## 6. 검사가 늘면 고성능 서비스가 느려질까?

**검사가 실행될 때마다 비용이 듭니다.** Java 예제에서는 대상 디코더의 호출 횟수가 중요합니다. 커널에서는 여러 프로세스가 같은 훅을 통과하므로 보호 대상인지 확인하는 비용이 다른 프로세스에도 생길 수 있습니다. 코드 서명 검증처럼 설치할 때 드는 비용과 매번 발생하는 비용을 구분해야 합니다.

### 공식 시험에서 측정한 기본 보호 프로그램의 실행 시간

| 작업 한 번의 범위 | BPF 실행 시간 | 시간을 해석할 때 고려할 점 |
|---|---:|---|
| 메모리 매핑 | 37 ns | 프로그램이 메모리를 매핑할 때 발생합니다. |
| 기존 파일 열기, 읽기, 닫기 | 150 ns | 기본 보호 기능의 파일 열기 훅에서 측정했습니다. |
| 파일 생성, 쓰기, 이름 변경, 삭제 | 650 ns | 여러 훅에서 실행한 프로그램의 합입니다. |
| 프로세스 생성과 프로그램 실행 | 3.2 µs | 셸에서 작은 프로그램을 실행한 결과입니다. |

공식 시험은 [성능 자료 원본](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/Documentation/operate/plan/overhead.rst)에 명시된 버전 `ba550c6`을 사용했습니다. 호스트는 Ryzen 9 3950X와 Ubuntu 24.04, 게스트는 KVM 기반 Ubuntu 26.04 가상 머신으로 4 vCPU와 메모리 4 GiB를 사용했습니다. 기본 보호 프로그램 48개가 39개 훅에 연결됐습니다. 커널 통계는 호출을 중계하는 코드의 시간을 제외하며, 통계 수집 자체에도 비용이 듭니다.

### 파일 열기가 7.84% 느려졌다는 뜻일까?

파일 열기 2만 회에 걸린 37 ms 중 기본 BPF 프로그램이 2.9 ms를 사용했습니다. 공개된 두 수치로 직접 계산하면 약 7.84%입니다. **이 수치는 보호 기능이 켜진 상태에서 측정한 시간 비중입니다.** 성능 저하율을 구하려면 보호 기능을 끈 상태에서 동일한 작업을 실행한 시간도 필요합니다.

### 호출 빈도로 CPU 비용을 추산할 수 있습니다

한 번에 150 ns가 일정하게 든다고 가정하면 초당 100만 회는 초당 CPU 시간 0.15초, 즉 한 코어의 약 15%에 해당합니다. 초당 1,000만 회라면 약 1.5코어 분량입니다. 이 계산은 호출 빈도의 영향을 보여 주며, 실제 응답 시간이나 서버 전체 사용률을 예측하지는 않습니다.

[공식 시험](https://docs.shirudo.dev/operate/plan/overhead.html)에서는 [kernel-obs](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/upatches/kernel-obs/README.md)를 추가했을 때 파일 열기당 140 ns가 더 들었습니다. 관찰만 하는 프로그램도 비용이 누적되므로 함께 로딩된 패키지까지 측정해야 합니다.

## 7. 메일 검색 서버에 도입한다면 무엇부터 검증할까?

Elasticsearch를 컨테이너로 운영하는 메일 검색 서비스를 가정해 보겠습니다. 아래는 실제 측정 결과가 아닌 검증 계획입니다. 호스트의 `environment.d` 설정은 컨테이너에 자동으로 전달되지 않으므로, 내부 JVM이 Agent를 실제로 로딩했는지 확인해야 합니다.

| 작업 | 보호하려는 동작 | 함께 확인할 정상 기능 |
|---|---|---|
| 메일과 첨부파일 처리 | 분석 프로그램의 불필요한 파일 변경과 통신을 제한합니다. | 첨부파일 저장, 임시 파일 정리, 문서 변환기 실행이 정상인지 봅니다. |
| 대량 색인 | 반복되는 파일 열기와 프로세스 실행을 관찰합니다. | 같은 메일 묶음의 초당 처리 건수, CPU 시간, 오류 수를 비교합니다. |
| 검색 서비스 | 실제 Java 버전에 맞는 보호 코드가 필요한지 확인합니다. | 검색 결과의 일치 여부, 초당 요청 수, 응답 지연을 비교합니다. |

### 성능과 방어 효과를 함께 확인하는 순서

1. **비교 조건을 고정합니다.** 같은 서버 자원, 커널, 원본 메일, 인덱스, 검색 질문, 동시 요청 수와 캐시 준비 조건을 사용합니다. 커널까지 달라진다면 그 차이를 결과에 명시합니다.
2. **비용을 분리합니다.** 기준 환경, Shirudo 기본 보호만 켠 환경, 개별 방어 패키지를 추가한 환경, 관찰까지 켠 환경을 나누어 반복 측정합니다.
3. **정상 동작과 차단 결과를 확인합니다.** 정상 메일 누락과 오차단을 확인하고, 차단해야 할 동작은 격리된 시험 환경에서 검증합니다. 패키지가 로딩됐다는 사실만으로 보호 효과를 판정할 수 없습니다.
4. **부하가 몰릴 때도 비교합니다.** 처리량과 CPU·메모리 사용량을 기록합니다. 요청의 99%가 그 시간 안에 끝나는 경곗값인 P99도 봅니다. 처리 한계에 가까우면 작은 비용 증가가 대기열을 늘릴 수 있습니다.
5. **임시 보호를 제거할 조건을 정합니다.** 정식 패치가 적용된 버전과 프로세스 상태를 확인하고 임시 보호를 해제합니다. 이후 정상 기능과 보호 상태를 다시 검증합니다.

### 설치 전에 확인할 조건

검토한 [README](https://github.com/shirudo-dev/shirudo/blob/ef358ff10296750c3e670bb6bf150639876622a7/README.md)는 프로젝트를 정식 출시 전 단계로 명시합니다. 운영 대상에는 서명된 로더를 지원하고 Shirudo 패치를 포함한 Linux 커널과 TPM 2.0이 필요합니다. [공식 시스템 요구사항](https://docs.shirudo.dev/operate/plan/system-requirements.html)을 확인한 뒤 [가상 머신 실습 환경](https://docs.shirudo.dev/start/quickstart.html)에서 적용과 제거를 먼저 검증할 수 있습니다.

> **메일 검색 서버라면 첨부파일 처리부터 시험하겠습니다.** 임시 디렉터리에는 변환 결과를 쓸 수 있고, 보호 대상 디렉터리에는 쓸 수 없는지 한 쌍으로 확인합니다. 그다음 같은 메일 묶음을 다시 색인해 누락 건수와 처리량을 비교하면, 정책이 막아야 할 동작과 유지해야 할 기능을 함께 평가할 수 있습니다.
