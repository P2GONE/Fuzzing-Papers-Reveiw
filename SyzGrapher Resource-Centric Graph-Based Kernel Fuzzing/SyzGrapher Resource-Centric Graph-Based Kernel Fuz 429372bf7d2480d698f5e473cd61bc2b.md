# SyzGrapher: Resource-Centric Graph-Based Kernel Fuzzing

SyzGrapher는 시스템 콜의 의미적 동작(Semantics)을 파악하여 더 깊고 흥미로운 코드에 도달하는 테스트 케이스를 구성하는 것을 목표로 한다. 특히 파일 디스크립터(File Descriptor)와 소켓(Socket) 같은 커널 자원의 처리 방식을 개선하는 데 집중한다. 이를 위해 시스템 콜 사이의 세분화된 자원 기반 의존성(Fine-grained Resource-based Dependency)을 학습하는 분석 기법을 설계하고 구현한다. 이후 학습한 의존성을 자원 중심의 그래프 기반 변이(Resource-centric, Graph-based Mutation)와 함께 SYZKALLER의 수정 버전에 통합한다.

평가 결과, SYZGRAPHER는 최신 커널 퍼징 도구보다 더 높은 코드 커버리지를 달성했으며 더 많은 버그를 발견했다.

또한 7일간의 퍼징 캠페인에서 다음과 같은 결과를 얻었다.

신규 취약점 : 7일간 리눅스 4개 커널 버전에서 38개 발견, 첫 24시간 내 발견 16개

## 1. 서론

### 기존 연구 한계

- 기존 커널 퍼저는 시스템 콜 간의 의존성을 학습하여 유효한 실행 시퀀스를 생성하고자 함.
- 그러나 기존 의존성 분석은 **주로 시스템 콜 간의 전역적 영향 관계**(Global Dependency)에 집중함.
- 실제 커널에서는 전역 상태뿐만 아니라 파일 디스크립터, 소켓 등 개별 커널 객체에 국한된 상태 변화가 발생함.
- 따라서 시스템 콜의 실행 순서가 올바르더라도 서로 다른 객체를 참조하면 필요한 상태 의존성이 충족되지 않을 수 있음.
- 결과적으로 의미적으로 잘못된 테스트 케이스가 생성되며, 깊은 커널 코드에 도달하지 못하고 초기 오류 처리 경로에서 실행이 종료됨.

### 해결방법

SYZGRAPHER는 커널 코드를 정적으로 분석하여 **어떤 시스템 콜이 객체의 상태를 변경하고, 어떤 시스템 콜이 해당 상태를 검사하는지** 발견한다. 이때 Setter와 Checker 정적 분석 기법을 도입한다.

**① 자원 기반 의존성 분석(Resource-based Dependency Analysis)**

- 기존 시스템 콜 단위의 의존성 분석을 개별 커널 자원 단위로 세분화함.
- 시스템 콜의 실행 순서뿐만 아니라 어떤 자원을 전달하고 참조해야 하는지 분석함.
- 이를 통해 동일한 커널 객체에서 발생하는 상태 변화와 시스템 콜 사이의 의존성을 표현함.

**② Setter–Checker 정적 분석(Static Analysis)**

- 퍼징 이전에 커널 코드를 정적으로 분석하여 객체의 상태를 변경하는 Setter와 해당 상태를 검사하는 Checker를 자동으로 식별함.
- 동일한 자원에 대한 상태 설정 및 검사 관계를 분석하여 시스템 콜 간의 자원 기반 의존성을 구축함.
- 일회성 정적 분석을 수행하고, 분석 결과를 실제 퍼징 과정에서 활용함.

**③ 자원 중심 그래프 기반 변이(Resource-centric Graph-based Mutation)**

- 시스템 콜 사이의 자원 전달 관계를 명시적인 그래프로 모델링함.
- 기존 GRAPHFUZZ의 그래프 변이 알고리즘을 커널 퍼징에 적합하도록 확장함.
- Mutation 과정에서 테스트 케이스의 자원 전달 구조를 고려하고, 정적 분석으로 발견한 의존성이 반영될 확률을 높임.
- 이를 통해 의미적으로 유효한 시스템 콜 시퀀스를 생성하고, 얕은 오류 경로보다 깊은 커널 코드에 대한 탐색을 증가시킴.

| 구분 | 기존 연구 | SYZGRAPHER |
| --- | --- | --- |
| 의존성 분석 | 시스템 콜 중심 | 커널 자원 중심 |
| 상태 의존성 | 전역적 의존성 중심 | 객체별 지역적 의존성 |
| 분석 방법 | 시스템 콜 간 영향 관계 | Setter–Checker 정적 분석 |
| Mutation | 시퀀스 중심 | 자원 그래프 중심 |
| 자원 전달 | 무작위 또는 수동 정의 | 학습된 의존성 활용 |

## 2. Motivation

### P1. **Syntax Modeling**

SYZKALLER 퍼징에서 입력은 최대 40개의 시스템 콜(syscall)로 구성된 시퀀스이다.

가장 낮은 수준에서 시스템 콜을 호출하는 것은 단일 CPU 명령어를 실행하는 것에 불과하다. 예를 들어 x86에서는 `syscall` 명령어 또는 `int 80h` 인터럽트를 사용하며, 인자는 레지스터나 스택을 통해 전달된다.

시스템 콜이 요구하는 인자에 대한 이해 없이 무작위 레지스터 값과 메모리 값을 사용하여 시스템 콜을 호출하는 퍼저는 유효한 시스템 콜 실행에 성공할 가능성이 매우 낮다. 따라서 새로운 코드 커버리지에 도달할 가능성도 낮다.

연구진은 SYZKALLER가 생성한 프로그램이 때때로 이러한 명세를 위반하는 것을 발견하였다.

예를 들어 다음과 같은 사례가 존재하였다.

- `fd_msr`과 같은 구체적인 리소스 타입을 요구하는 시스템 콜에 `fd`와 같은 더 일반적인 리소스를 전달하는 경우
- `fd_msr` 대신 `sock`을 전달하는 것처럼 완전히 잘못된 리소스를 시스템 콜에 전달하는 경우

이러한 오류를 포함한 테스트 케이스는 정상적인 테스트 케이스보다 새로운 커버리지를 발견할 가능성이 절반 미만이었다. 이는 코드의 얕은 오류 처리 경로(Shallow Error Path)에 도달하기 때문으로 추정된다.

따라서 명세를 더욱 정확하게 준수하는 변이 엔진(Mutation Engine)은 새로운 코드 영역과 더 깊은 코드 영역의 탐색을 가능하게 할 수 있다.

### P2. **Modeling Resource-Dependencies**

시스템 콜에 올바른 타입의 인자를 전달하더라도, 시스템 콜을 호출하는 순서나 방식이 유효하지 않은 경우가 여전히 존재한다.

이러한 경우 시스템 콜은 조기에 종료(Early Exit)되며, 결과적으로 새로운 코드 커버리지를 얻지 못한다.

**시스템 콜 사이의 의존성을 의도적으로, 그리고 더 빈번하게 만족하도록 프로그램을 생성하면 퍼징에 상당한 도움이 될 것이다.**

![image.png](image.png)

`accept()`를 호출하기 전에 `listen()`을 호출하여 의존성을 충족해야만 이러한 얕은 오류 경로를 피할 수 있다.

이렇게 의존성 채우자고~

### **P3. Resource-Based Dependency**

다음 네 가지 조건을 만족할 때 시스템 콜 B는 시스템 콜 A에 의존한다고 정의한다.

1. A와 B는 각각 동일한 타입의 리소스 인자를 가진다. A의 리소스를 \(R_A\), B의 리소스를 \(R_B\)라고 한다.
2. A는 리소스 \(R_A\)의 구조체에 존재하는 필드 \(f\)를 값 \(v\)로 설정한다.
3. B는 리소스 \(R_B\)의 필드 \(f\)가 값 \(v\)를 가지고 있는지에 따라 제어 흐름(Control Flow)을 결정한다.
4. A는 정상 실행 경로(오류가 발생하지 않는 경로)에서 값 \(v\)를 설정하며, B의 제어 흐름 분기 이후 경로 중 하나는 오류로 이어진다.

연구진은 A가 필드 \(f\)를 값 \(v\)로 설정하므로 A를 **Setter**라고 부른다.

B는 이후 필드 \(f\)의 값을 검증하거나 검사하므로 **Checker**라고 부른다.

또한 값 \(v\)를 **Dependency Value(의존성 값)**라고 정의한다.

앞서 설명한 `listen()`과 `accept()`의 예시에 적용하면 다음과 같다.

| 구성 요소 | 해당 값 |
| --- | --- |
| Setter (A) | `listen()` |
| Checker (B) | `accept()` |
| Resource Type | Socket |
| Resource \(R_A\) | `listen()`이 참조하는 소켓 |
| Resource \(R_B\) | `accept()`가 참조하는 소켓 |
| Field \(f\) | `sk_state` |
| Dependency Value \(v\) | `TCP_LISTEN` |
| Setter의 동작 | `sk_state = TCP_LISTEN` |
| Checker의 동작 | `sk_state == TCP_LISTEN` 검사 |

### 기존 연구와 차이점

| 기존 연구 | 의존성 정의 방식 |
| --- | --- |
| StateFuzz [9] | 정적 분석을 통해 식별된 동일한 상태 변수에 접근 |
| InvsCov [12] | 성립할 가능성이 높은 불변식(Likely Invariants)을 통해 식별된 동일한 메모리 위치에 접근 |
| StateAFL [13] | 지역성 민감 해싱(Locality-Sensitive Hashing)을 통해 상태를 식별 |

본 연구는 기존 연구와 달리 변수나 메모리 위치 자체가 아닌, **리소스의 내부 상태를 결정하는 구체적인 값(Concrete Value)의 의존성**에 집중한다.

Setter는 정상 실행 경로에서 상태 값을 설정하고, Checker는 해당 값을 검사하여 조건을 만족하지 않을 경우 오류 경로로 진입한다. 이를 통해 모든 상태 변화가 아닌, **충족되지 않으면 얕은 오류 경로(Shallow Error Path)로 이어지는 의존성**만을 분석 대상으로 삼는다.

또한 동일한 타입의 리소스를 조작하는 시스템 콜 간의 값 할당과 조건문만을 고려함으로써 분석 대상과 탐색 공간을 축소한다. 결과적으로 심볼릭 실행과 같은 고비용 분석 없이 전체 커널 수준의 분석 확장성(Scalability)을 확보할 수 있다.

> 
> 
> 
> SYZKALLER는 Syzlang을 통해 구문적 유효성을 상당 부분 해결했지만, 커널 객체의 내부 상태까지 충분히 고려하지는 못한다.
> 
> 따라서 이 논문에서는 시스템 콜 간의 **Setter–Checker 관계를 발견하고, 이를 퍼징 입력 생성에 활용하는 것**을 핵심 연구 방향으로 설정한다.
> 

## 3. **APPROACH**

SYZGRAPHER의 주요 설계 목표는 리소스와 시스템 콜의 잘못된 사용으로 인해 퍼저가 연산 자원을 낭비하는 것을 방지하여 더욱 효과적인 퍼징을 수행하는 것이다.

이러한 잘못된 사용은 일반적으로 시스템 콜이 즉시 오류를 반환하게 하며, 퍼저가 커널 코드 내부를 의미 있게 탐색하는 것을 방해한다.

그러나 현재 최신 커널 퍼저들은 대부분 리소스 기반 의존성(Resource-Based Dependency)을 인식하지 못한다. 또한 이러한 의존성 정보가 존재하더라도, 기존의 시퀀스 기반 입력 생성 알고리즘은 해당 정보를 자연스럽게 통합하기 어렵다.

### Solution

- **확장 가능한 정적 분석(Scalable Static Analysis):** 시스템 콜 사이의 리소스 기반 의존성을 자동으로 추출한다.
- **그래프 기반 퍼징(Graph-Based Fuzzing):** GRAPHFUZZ [7]의 접근 방식을 커널 퍼징에 맞게 적용하여 의존성 정보를 입력 생성 과정에 통합한다.

**그래프 기반 입력 생성 방식**은 시스템 콜 사이의 리소스 기반 의존성을 준수하는 고도로 구조화된 입력을 효율적으로 생성한다.

### Fuzzing Architecture

![image.png](image%201.png)

#### **Syzlang 명세 분석**

SYZGRAPHER는 시스템 콜 간 리소스 기반 의존성을 추출하고, 이를 그래프 기반 입력 생성 및 변이 과정에 반영하여 깊은 커널 코드 영역을 탐색하는 퍼저이다.

#### **1. Resource-Handling Code Identification**

- Syzlang 명세에서 시스템 콜, 리소스 타입, Constructor 추출
- `fd`, `sock` 및 하위 리소스 타입을 분석 대상으로 설정
- Constructor를 동적으로 실행하여 커널 객체 초기화
- 메모리에 설정된 함수 포인터와 Debug Information을 통해 간접 호출(Indirect Call) 대상 식별
- 리소스별 실제 커널 처리 코드 확보

#### **2. Dependency Analysis**

- 동일한 리소스 타입을 사용하는 시스템 콜 쌍 추출
- CodeQL과 AST 기반 정적 분석 수행
- **Setter:** 구조체 필드 \(f\)에 구체적인 값 \(v\)를 할당하는 시스템 콜 식별
- **Checker:** 동일한 필드 \(f\)와 값 \(v\)를 비교하는 시스템 콜 식별
- Control Flow 분석을 통해 정상 경로에서의 상태 설정과 오류 경로를 회피하기 위한 상태 검사 식별
- Setter–Checker 의존성 후보 생성

#### **3. Resource Analysis**

- 동일한 타입의 리소스가 여러 인자에 존재할 경우 의존성의 모호성 제거
- Inter-procedural, Field-sensitive Taint Analysis 수행
- 시스템 콜 인자부터 Setter의 할당문 또는 Checker의 조건문까지 데이터 흐름 추적
- 실제 의존성에 관여하는 리소스 인자 식별
- 최종 Dependency Tuple 생성

![image.png](image%202.png)

#### **4. Graph Choice Table (GCT)**

- 추출된 의존성을 시스템 콜 및 리소스 인자 중심의 선택 테이블로 변환
- 의존성 값의 등장 빈도에 반비례하는 가중치 부여
- 빈번하게 등장하는 의존성은 임계값을 기준으로 제거
- 희귀한 의존성을 우선적으로 만족하도록 시스템 콜 선택 확률 조정

#### **5. Graph-Based Kernel Fuzzing**

- 기존 선형 시스템 콜 시퀀스를 방향 그래프로 표현
    - Node: 시스템 콜
    - Edge: 시스템 콜 간 공유 리소스
- GCT 기반 그래프 변이 및 입력 생성
- Graph Completion을 통해 누락된 Constructor 및 리소스 보완
- Resource Lifetime을 고려하여 생성·소멸 관계 유지
- Resource Hierarchy를 고려하여 시스템 콜 간 리소스 타입 호환성 보장

## Syzgrapher의 가치관, 의도 정리

결국 syzgrapher는 의미없이 호출되는 syscall sequence를 안타까워했다. 

위의 예시에서 볼 수 있듯이 구문적으로 문제 없지만 의미론적으로 의미없는 syscall들이 syzkaller에 의해 난사 되는 것을 싫어했다.

### 1. 사용 함수 분석 (동적 실행 and 디버깅정보)

1. **시스템 콜과 실제 커널 함수는 일대일 관계가 아니다**

![image.png](image%203.png)

fd가 어떤 리소스를 가리키느냐에 따라 커널 내부에서 실행되는 코드가 달라진다. 

이는 리눅스 커널이 함수 포인터를 사용하기 때문인데, 이런 함수 포인터 때문에 정적 분석이 어렵다. 

이것이 바로 간접 호출 대상 식별 문제다. (Indirect Call Target Identification)

이렇게 때문에 실제 실행될 함수를 알아야 그 함수 내부에 존재하는 Setter Checker를 분석할 수 있다. 

1. **그래서 Constructor를 실제로 실행한다**

SYZGRAPHER는 Syzlang 명세를 통해 특정 리소스를 생성하는 시스템 콜을 알고 있다.

예를 들어 다음과 같다.

| Resource | Constructor |
| --- | --- |
| fd_kvm | `open("/dev/kvm")` |
| sock_tcp | `socket(AF_INET, SOCK_STREAM, ...)` |
| fd_msr | `open("/dev/cpu/.../msr")` |

SYZGRAPHER는 이러한 Constructor를 실제로 실행한다. 이렇게 직접 실행하면 어떤 함수가 호출될 지가 결정된다.

![image.png](image%204.png)

즉, 이렇게 Constructor를 실행하면 커널 객체에 실제 함수 포인터가 정해지므로 간접호출 대상을 알수 있다.  실제 메모리에는 `kvm_dev_ioctl`이라는 함수 이름이 저장되는 것이 아니라 함수의 주소가 저장된다.

SYZGRAPHER는 해당 주소를 읽은 뒤 Debug Information을 이용하여 함수 주소를 실제 코드와 매핑한다.

![image.png](image%205.png)

이제 CodeQL은 해당 함수의 내부 코드를 분석할 수 있다.

### 2.  정적분석

![image.png](image%206.png)

SYZGRAPHER에서 CodeQL은 다음 분석을 수행한다.

1. **Setter 탐색**

- AST에서 구조체 필드에 구체적인 값을 할당하는 연산 탐색
- 직접 할당(**`res->field = v`**) 및 함수를 통한 할당(**`set_field(res, v)`**) 식별
- 필드명 **`f`**와 할당 값 **`v`** 추출

2. **Checker 탐색**

- AST에서 구조체 필드와 구체적인 값을 비교하는 조건문 탐색
- Setter에서 추출한 **`f`**, **`v`**와 일치하는 비교 연산 식별

3. **Control Flow 분석**

- Setter의 할당문이 정상 실행 경로에 존재하는지 확인
- Checker의 조건문이 오류 경로로 이어지는지 확인
- **`goto`**, **`return -EXXX`**, **`err = -EXXX`**, **`break`** 패턴 활용

4. **Taint Analysis**

- 시스템 콜 인자에서 Setter의 할당문 및 Checker의 조건문까지 데이터 흐름 추적
- Inter-procedural, Field-sensitive 분석 수행
- 어떤 리소스 인자가 실제 의존성에 관여하는지 식별

5. **Dependency 추출**

- 동일한 리소스 타입, 필드, 상태 값을 기준으로 Setter–Checker 관계 구성
- 최종 의존성 튜플 생성

**즉, CodeQL은 AST 분석, 제어 흐름 분석, 데이터 흐름 분석을 통해 시스템 콜 간 상태 의존성을 추출하는 역할을 한다.**

CodeQL로 Setter–Checker 의존성을 추출한 이후에는 해당 정보를 실제 퍼징 과정에 반영한다.

### **Graph Choice Table(GCT) 구축**

이렇게 CodeQL로 Setter–Checker 의존성을 추출했다면, 추출된 의존성 튜플 기반으로 시스템 콜 간 선택 가중치를 계산한다. 

- Dependency Value의 등장 빈도 계산
- 희귀한 Dependency Value에 높은 가중치 부여
- 빈번한 의존성은 임계값을 기준으로 제거
- Checker별 Setter 선택 가중치 정규화

을 대상으로 가중치를 계산한다.

그 후, Syzkaller의 선형 시스템 콜 시퀀스 방향 그래프로 변환한다.

- Node: 시스템 콜
- Edge: 시스템 콜 간 공유 리소스

그 후 GCT 가중치를 활용하여 그래프를 변이한다.

- **SpliceIn:** 의존성을 만족할 가능성이 높은 시스템 콜을 중간에 삽입
- **Crosslink:** 동일 프로그램 내 시스템 콜의 리소스 연결
- **Crossover:** 서로 다른 Corpus 프로그램을 병합하고 리소스 연결

예를 들어 사전 분석에서 `listen → accept` 의존성을 발견했다면 다음과 같은 변이를 유도한다.

```cpp
// Before
r0 = socket(...);
accept(r0);

// After
r0 = socket(...);
listen(r0);
accept(r0);
```

그 후 변이 과정에서 불완전해진 그래프를 보완한다.

- 누락된 리소스의 Constructor 추가
- GCT 기반 선행 시스템 콜 선택
- Resource Hierarchy 기반 타입 호환성 유지
- Resource Lifetime 기반 생성·소멸 관계 유지

이후 생성된 콜퍼스를 실행한다.

- 생성된 프로그램을 커널에서 실행
- 새로운 커버리지를 발견하면 Corpus에 추가
- Corpus를 대상으로 그래프 변이 반복

![image.png](image%207.png)