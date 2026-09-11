# HEALER Relation Learning Guided Kernel Fuzzing (SOSP’21)

[HEALER Relation Learning Guided Kernel Fuzzing.pdf](HEALER_Relation_Learning_Guided_Kernel_Fuzzing.pdf)

단순히 syscall의 “순서”나 “resource dependency”만 보는 것이 아니라, **한 syscall이 다른 syscall의 실행 경로를 실제로 바꾸는 관계(influence relation)를 학습해서 seed 생성과 mutation에 계속 활용하자**는 논문

# Introduction

기존 syzkaller는 커널 내부 깊게 들어가라면 여러 syscall이 일정한 상태를 만들어야하 하는데, 기존 퍼저는 이 관계를 충분히 이해하지 못한다. 그래서 생성하거나 mutation한 syscall sequence가validation 단계에서 거절되거나, 기존과 사실상 동일한 얕은 경로만 반복하게 된다.

```go
socket()
   ↓
bind()
   ↓
listen()
```

bind를 수행하면 socket 상태가 변경되고, 그 결과 이후 listen의 kernel execution path도 달라진다.

bind없이 listen을 호출하게 되면 오류로 일찍 빠져나가게된다.

Healer는 이런 A다음 B 관계가 아닌 A의 실행 결과가 B의 내부 실행 경로에 영향을 준다. 이렇게 Influence Relation으로 정의한다.

기존 연구인 Moonshine도 이런 문제를 완전히 해결하지 못한다. Moonshine은 static analysis를 통해 syscall간 read/write dependency를 찾아 초기 seed를 잘 만드는데 초점을 맞추지만, 퍼징 중에 관계를 계속학습하거나 mutation 자체를 그 관계로 보호하지 않는다.

```go
Fuzzing
   ↓
새로운 coverage를 발생시키는 testcase 발견
   ↓
Testcase minimization
   ↓
새 coverage에 기여하는 syscall만 남김
   ↓
syscall 사이의 Influence Relation 분석
   ↓
Relation Table에 저장
   ↓
Relation Table을 이용해서
다음 generation / mutation 수행
   ↓
새로운 coverage
   ↓
Relation Table 갱신
   ↓
반복
```

즉, HEALER는 relation을 **사전에 static analysis로 전부 알아내는 방식이 아니다.**

실제 fuzzing 과정에서 새로운 coverage를 만든 testcase가 나오면 그것을 최소화하고, 최소화된 syscall들을 분석해서 syscall 관계를 학습합니다. 그 관계를 Relation Table에 저장하고 이후 seed generation과 mutation을 다시 안내합니다. 따라서 fuzzing이 진행될수록 Relation Table이 계속 개선됩니다.

**새 coverage를 발생시킨 testcase를 먼저 최소화한 다음, 실제로 그 coverage에 기여한 syscall들만 이용해서 관계를 학습한다.**

### HEALER구조

```go
                    ┌───────────────┐
                    │ Relation Table│
                    └───────┬───────┘
                            ↓
                    Generation/Mutation
                            ↓
                         Kernel
                            ↓
                         Coverage
                            ↓
                        Minimize
                            ↓
                    Relation Learning
                            │
                            └────────────→ Relation Table
```

기존mutation에서 학습된 relation table을 활용한 relation-aware mutation실행한다.

> 기존 kernel fuzzing은 syscall의 형식과 resource dependency는 알고 있지만, **어떤 syscall이 다음 syscall을 더 깊은 kernel state로 진입시키는지를 충분히 모르기 때문에**, HEALER는 실제 실행에서 그 관계를 학습하여 generation과 mutation을 안내한다.
> 

# 3. Motivation

linux 커널은 300개가 넘는 시스템 콜을 정의하고 있지만 syzlang은 여러 특수화된 호출을 포함하여 4천여개의 인터페이스를 기술한다. 일반적으로 커널 퍼저가 생성하는 시스템 콜 시퀀스의 길이는 8~32개 정도다. 

따라서 호출 순서를 고려하지 않고 가능한 시스템 콜 조합은 대략 10^80규모다.

Syzkaller는초당 약 10^2~10^3개의 시스템   콜 시퀀스를 실행할 수 있으므로 가능한 모든 호출 조합을 실행하려면 거의 10^69년이 필요하다. 

대부분의 시스템 콜 조합은 실제로 유효하지 않거나, 다른 유사한 시퀀스와 사실상 동일한 효과를  갖는다. 따라서 탐색 공간을줄이고 유효한 테스트 케이스를 생성할 확률을 높이는 방법이 없다면 커널 퍼저의 효율은 크게 제한된다.  

서로 다른 시스템 콜은 공통된 내부 데이터를 접근하거나 수정함으로써 서로에게 영향을 줄 수 있다. 반면 어떤 시스템 콜들은 서로 완전히 다른 내부 상태만을 접근하기 때문에 현재 커널 상태와 관계없이 서로에게 아무런 영향을 미치지 않을 수도 있다. 어떤 시스템 콜을 다른 시스템 콜보다 먼저 호출해야 하는지를 결정하는 가장 근본적인 기준은 시스템 콜 사이의 **영향 관계(influence relation)**이다.

만약 (C_i)의 실행이 (C_j)의 실행 경로에 영향을 준다면, (C_i)는 (C_j)보다 먼저 실행될 확률이 더 높아야 한다. 반대로 (C_i)가 (C_j)의 실행에 아무런 영향을 주지 않는다면, 예를 들어 두 호출이 완전히 서로 다른 내부 상태만을 접근한다면, (C_i)를 (C_j)보다 먼저 실행하는 것은 의미가 없다.

더 나아가 하나의 시스템 콜 안에서도 특정 실행 경로는 특정한 커널 상태에서만 실행될 수 있다. 그리고 이러한 경로에는 종종 깊은 곳에 존재하여 발견하기 어려운 커널 취약점이 숨어 있다.

### Syzkaller Choice Table의 한계

Syzkaller는 시스템 콜 description, 입력 corpus, 그리고 **choice table**을 기반으로 테스트 케이스를 생성한다.

Choice table은 어떤 시스템 콜을 다른 시스템 콜보다 먼저 호출할 확률을 기록하며, 테스트 케이스 generation과 mutation 과정에서 호출 선택을 유도한다. 따라서 테스트 케이스의 품질을 높이는 데 중요한 역할을 한다.

시스템 콜 (C_i), (C_j)에 대한 choice table의 각 항목 (P_{ij})는 다음과 같이 계산된다.

```go
[
P_{ij} = (P0_{ij} \times P1_{ij}) / 1000
]
```

(P_{ij})의 값은 각각 static analysis와 dynamic analysis 알고리즘으로 계산되는 (P0_{ij})와 (P1_{ij})에 의해 결정된다.

두 값을 동일한 크기 범위로 맞추기 위해 (P0_{ij})와 (P1_{ij})는 1000이라는 factor를 사용하여 (10^{1000}) 범위로 정규화된다.

Static algorithm은 두 시스템 콜 사이에 존재하는 특정 공통 type을 기반으로 한다.

각 공통 type에는 미리 정의된 weight가 존재한다. 예를 들어 resource type에는 10, vma type에는 5의 weight가 주어진다.

(P0_{ij})는 두 호출 사이에서 발견된 모든 공통 type의 weight 합으로 계산된다.

Dynamic algorithm은 입력 corpus를 기반으로 모든 시스템 콜 시퀀스에서 서로 인접한 호출의 출현 횟수를 계산한다.

즉 ((C_i, C_j))가 corpus에서 인접한 형태로 많이 나타날수록 (P1_{ij}) 값도 증가한다.

앞에서 설명했듯이 어떤 시스템 콜을 다른 시스템 콜보다 먼저 호출해야 하는지를 결정하는 근본적인 기준은 시스템 콜 사이의 **영향 관계**이다.

하지만 Syzkaller의 choice table 생성 알고리즘은 이 원칙을 따르지 않는다.

Syzkaller의 static analysis는 두 시스템 콜이 더 많은 공통 argument/type을 가지고 있을수록 높은 probability 값을 주는 경향이 있다.

그러나 공통 type의 개수는 시스템 콜 사이의 실제 영향 관계를 의미하지 않는다.

또한 dynamic analysis는 corpus에서 서로 인접한 호출의 probability를 높이는 방향으로 동작한다.

하지만 corpus에서 두 시스템 콜이 연속해서 존재한다고 해서 반드시 두 호출 사이에 영향 관계가 존재하는 것은 아니다.

### Moonshine의 한계

Syzkaller에 고품질 initial seed를 제공하기 위해 seed distillation algorithm을 설계했다. 

1. strace를 사용하여 기존 테스트 케이스가 실행되는 동안 시스템 콜 시퀀스를 추적한다. 
2. distillation algorithm은 static analysis를 사용하여 시스템 콜 사이의 read-write dependency를 분석하고, 이 dependency를 이용하여 수집된 호출 시퀀스를 필터링한다.
3. 시퀀스 내에서 다른 시스템 콜과 read-write dependency를 가지지 않는 호출은 제거된다.
4. 이를 통해 Moonshine은 효과적으로 고품질 initial seed를 제공한다. 

하지만 이 distillation algorithm은 fuzzing이 시작되기 전에 한 번만 적용되므로 실제 fuzzing 과정에서 새로운 테스트 케이스를 생성하거나 mutation할 때 시스템 콜 사이의 influence를 고려하지 않는다. 

### Healer의 제안

탐색 공간을 줄이고 fuzzing 효율을 높이기 위해, 우리는 테스트 케이스 generation과 mutation 과정에서 시스템 콜 사이의 **influence relation을 고려해야 한다고 제안한다.**

**⇒ dynamic relation learning algorithm**을 설계하였다.

fuzzing 과정에서 얻은 minimized system call sequence를 분석하여 influence relation을 지속적으로 refinement한다.

그리고 학습된 relation 정보를 기반으로 **relation-guided generation 및 mutation algorithm**을 설계한다.

# 4. Healer Design

![image.png](image.png)

HEALER가 기존 state-of-the-art kernel fuzzer와 비교하여 가지는 가장 큰 개선점은 **relation table을 이용해 generation과 mutation을 유도한다는 것**이다.

Relation table은 시스템 콜 사이의 **influence relation**을 기록한다. HEALER는 relation learning algorithm을 통해 이 relation table을 지속적으로 update하고 refine한다. 그리고 이 relation table을 기반으로 테스트되는 시스템 콜이 커널의 deeper logic에 진입할 확률을 높인다. 결과적으로 fuzzing의 효과를 향상시킨다.

HEALER의 executor는 생성된 테스트 케이스를 실행하며, 테스트 대상 커널이 crash하는지를 감시한다.

커널 crash가 발생하면 HEALER는 crash log를 수집하고 분석한다.

예를 들어 다음 작업을 수행한다.

- kernel address를 symbolization
- 관련 없는 정보 제거
- crash에 관련된 execution trace 추출

HEALER의 crash reproduction component는 execution trace를 기반으로 해당 crash를 발생시킬 수 있는 **가장 작은 테스트 케이스를 추출**하려고 시도한다.

그리고 이에 대응하는 minimized system call sequence를 제공한다.

반대로 커널이 crash 없이 테스트 케이스 실행을 완료하면 HEALER는 **branch coverage feedback**을 수집하고 분석한다.

특정 테스트 케이스가 새로운 branch coverage를 달성했다면 HEALER는 해당 테스트 케이스를 minimize한다.

그 후 minimized test case에 포함된 시스템 콜 사이의 influence relation을 학습하고, relation learning algorithm을 통해 그 정보를 relation table에 저장한다.

학습된 relation은 이후의 test case generation과 mutation을 개선하는 데 사용된다.

### 4.1 Relation Learning

시스템 콜 (C_i)가 커널의 내부 상태를 변경함으로써 다른 시스템 콜 (C_j)의 실행 경로에 영향을 줄 수 있다면,

C_i는 C_j에 대해 **influence relation**을 가진다.

시스템 콜 사이의 relation이란 단순히 두 호출이 함께 등장하는 것이 아닌 하나의 시스템 콜이 다른 시스템 콜의 execution path에 미치는 영향을 의미한다. 

이러한 influence가 발생하는 이유는 현재 실행되는 시스템 콜이 다른 시스템 콜의 실행 동작이 의존하는 **global kernel state를 변경하기 때문**이다.
따라서 static relation learning 및 dynamic relation learning의 목적은 임의의 두 시스템 콜 사이에 이러한 influence relation이 존재하는지 판단하는 것이다.

#### Relation Table

HEALER는 시스템 콜 사이의 influence relation을 저장하기 위해 **2차원 relation table**을 사용한다.

시스템 콜이 총 (n)개 존재한다면 relation table은

```go
[R_{n \times n}]
```

형태이다. 

Relation table의 각 원소

```go
[R_{ij}]
```

는 시스템 콜 (C_i)가 (C_j)의 execution trace에 영향을 미치는지를 나타낸다.

```
Rij = 1
```

이면

```
Ci ─────influence────→ Cj
```

를 의미한다.

반대로

```
Rij = 0
```

이면 현재까지 (C_i)가 (C_j)의 실행 경로에 영향을 준다는 relation이 확인되지 않았음을 의미한다.

중요한 점은 fuzzing 초기에는 initial test case의 수가 제한적이기 때문에 퍼저가 대부분의 influence relation을 알지 못할 수 있다는 것이다.

HEALER는 **아직 알려지지 않은 relation의 table entry를 0으로 초기화**한다.

#### Relation Learning 예제

```
0: memfd_create(
       name ptr[in, string],
       flags flags[memfd_flags]
   ) fd_memfd

1: write(
       fd fd,
       buf buffer[in],
       count len[buf]
   )

2: fcntl$ADD_SEALS(
       fd fd,
       cmd const[F_ADD_SEALS],
       seals flags[seal_types]
   )

3: mmap(
       addr vma,
       len len[addr],
       ...,
       fd fd,
       offset intptr
   )
```

초기 상태에서는 예를 들어

```go
fcntl$ADD_SEALS 
				↓ 
				mmap
```

사이에 존재하는 influence relation을 HEALER가 아직 알지 못할 수 있다.

따라서 해당 relation을 나타내는 table entry는 초기에는 0으로 설정된다.

![image.png](image%201.png)

논문의 Figure 2에서는 relation learning을 통해 다음과 같은 관계가 발견되는 예를 보여준다.

```go
Static Learning
memfd_create ─────→ write 
memfd_create ─────→ fcntl$ADD_SEALS

Dynamic Learning
fcntl$ADD_SEALS ─────→ mmap
```

즉 정적인 SyzLang 정보만으로도 일부 관계는 알아낼 수 있다.

하지만

```go
fcntl$ADD_SEALS → mmap
```

처럼 시스템 콜 description만으로는 명확히 표현되지 않는 semantic influence relation도 존재한다.

이러한 관계는 **실제 fuzzing 과정의 dynamic analysis**를 통해 발견한다.

#### Static Learning

HEALER의 relation learning algorithm은 크게 두 부분으로 나뉜다.  

```go
Relation Learning
       │
       ├── Static Learning
       │
       └── Dynamic Learning
```

Static learning routine은 시스템 콜의

- input parameter type
- return type

정보를 이용해 influence relation을 찾아낸다.

예를 들어 한 시스템 콜이 특정 resource를 생성하고 다른 시스템 콜이 같은 resource를 입력으로 요구한다면, 시스템 콜 description만으로도 관계를 추론할 수 있다.

개념적으로는 다음과 같다.

```go
Ci
 │
 │ returns resource X
 ▼
resource X
 │
 │ consumed by
 ▼
Cj

따라서

Ci → Cj
```

라는 relation을 정적으로 얻을 수 있다.

#### Dynamic Learning

그러나 모든 semantic relation을 SyzLang description만으로 표현할 수 있는 것은 아니다.

Dynamic learning은 이러한 **system call description으로 표현할 수 없는 influence relation**을 찾는다.

Dynamic algorithm의 전체 흐름은 다음과 같다.

```
Interesting Test Case
        │
        ▼
     Minimize
        │
        ▼
Minimized Call Sequence
        │
        ▼
각 system call의
coverage feedback 획득
        │
        ▼
Coverage 변화 비교
        │
        ▼
Influence Relation 분석
        │
        ▼
   Relation Table 갱신
```

1. 시스템 콜 시퀀스를 minimize
2. minimized sequence를 실행하여 **각 individual system call에 대한 coverage feedback**을 수집
3. 해당 coverage feedback을 분석하여 시스템 콜 사이에 influence relation이 존재하는지 판단

⇒ 실제 실행을 통해 사이에 변화가 있는지를 이용하여 관계를 학습

## 4.2 Guided Generation and Mutation

학습된 relation은 fuzzer의 설계에 따라 fuzzing 과정의 여러 부분에서 서로 다른 목적으로 활용될 수 있다.

HEALER에서는 relation을 주로 **system call sequence의 mutation과 generation을 유도하는 데 사용한다.**

일반적으로 mutation과 generation은 모두 다음 두 단계로 나뉜다.

1. **Call Selection**기존 system call sequence에 추가할 새로운 system call을 선택한다.
2. **Parameter Synthesis**선택된 system call의 parameter type에 따라 구체적인 값을 생성한다.

Parameter synthesis 과정에서 HEALER는 기존 연구들과 유사한 방법을 사용한다.

각각의 parameter type에 대해 서로 다른 generation strategy와 mutation operator를 설계한다.

예를 들어 numerical type의 경우 다음과 같은 방법을 사용할 수 있다.

- magic-number 기반 값 생성
- bit-flip mutation

기존 연구와 비교했을 때 HEALER의 가장 중요한 개선점은 **relation table에 저장된 influence relation을 기반으로 call selection을 수행한다는 것**이다.

#### Guided Mutation

HEALER는 corpus에 존재하는 기존 system call sequence를 대상으로 mutation을 수행한다.

Corpus에 이러한 sequence들이 보존되어 있는 이유는 이들이 새로운 coverage를 발생시킨 적이 있으며, 따라서 흥미로운 system call combination을 표현하고 있기 때문이다.

Mutation 대상이 선택되면 HEALER는 target sequence 내부에서 새로운 system call을 삽입할 위치를 무작위로 선택한다.

예를 들어 기존 sequence가 다음과 같다고 하자.

```
C0 → C1 → C2 → C3
```

삽입 지점이 `C2`와 `C3` 사이로 선택되었다면,

```
C0 → C1 → C2 | INSERT | C3
```

삽입 지점보다 앞에 있는 sub-sequence

```
S = [C0, C1, C2]
```

가 call selection의 입력으로 사용된다.

Mutation module은 이 sub-sequence를 기반으로 Algorithm 3을 이용하여 삽입할 새로운 system call을 선택한다.

#### Guided Generation

Mutation을 통한 coverage gain이 감소하면 HEALER는 새로운 system call sequence를 생성하려고 시도한다.

Generation의 주요 연산은 **sequence synthesis**이다.

Sequence synthesis에서는 지금까지 학습된 relation과 각각의 SyzLang description을 기반으로 system call 목록을 선택한다.

Generation 초기 단계에서는 먼저 SyzLang description에 포함된 resource type 정보를 이용한다.

특히 HEALER는 다음 관계를 고려한다.

```
Resource Producer
       ↓
    Resource
       ↓
Resource Consumer
```

즉 특정 resource를 생성하는 producer call과 그 resource 또는 compatible resource를 사용하는 consumer call을 무작위로 조합한다.

그 결과 일단 기본적인 sequence를 생성한 뒤, generation module은 **Algorithm 3을 여러 번 적용하여 새롭게 생성된 call sequence를 refinement한다.**

### Algorithm 3 — Guided Call Selection

![image.png](image%202.png)

Guided call selection algorithm은 두 가지를 결정한다.

첫째, 현재 call selection에서 relation table을 사용할 것인가.

둘째, relation table을 사용한다면 어떤 system call을 선택할 것인가.

#### 1. Relation Table 사용 여부 결정

초반에는 relation table에 충분한 정보가 없을 수 있다. 이 상태에서 relation table을 많이 사용하면 test case diversity가 감소할 수 있으므로 동적으로 변경되는 파라미터 를 사용한다. 

```
Exploration
    ↓
Random Call Selection

        vs.

Exploitation
    ↓
Relation-guided Call Selection
```

그리고 1,024개의 test case가 실행될 때마다 (\alpha)를 갱신한다.

#### 2. Candidate Call 생성

Relation table을 사용하는 경우 알고리즘은 input sub-sequence와 relation table을 이용하여 candidate system call 목록을 만든다.

예를 들어 현재 insertion point 앞의 sequence가

```
S = [C0, C1, C2]
```

라고 하자.

알고리즘은 각각의 call에 대해 relation table을 확인한다.

```
C0 → ?
C1 → ?
C2 → ?
```

만약 relation table이 다음과 같다면,

```
C0 → C4
C0 → C7

C1 → C4

C2 → C4
C2 → C8
```

candidate map은 다음과 같이 만들어진다.

```
M[C4] = 3
M[C7] = 1
M[C8] = 1
```

왜냐하면 `C4`의 실행 경로에는 현재 sub-sequence에 있는 세 개의 call

```
C0
C1
C2
```

가 모두 영향을 미칠 수 있기 때문이다.

반면 `C7`에는 `C0`만 영향을 주고, `C8`에는 `C2`만 영향을 준다.

#### 3. Candidate Weight

따라서 candidate call의 weight는 다음을 의미한다.

> 현재 sub-sequence 안에 있는 call들 가운데 해당 candidate call의 execution path에 영향을 줄 수 있는 call의 개수
> 

즉,

```
weight(Cj) = 현재 S에서 Cj에 influence를 주는 call의 개수
```

이다.

앞의 예에서는

```
C4 : weight = 3
C7 : weight = 1
C8 : weight = 1
```

이 된다.

그 결과 weighted random selection을 수행하면 `C4`가 선택될 가능성이 가장 높다.

```
S = C0 → C1 → C2

       influence
C0 ────────────────┐
                   │
C1 ────────────────┼──→ C4
                   │
C2 ────────────────┘

        ↓

C0 → C1 → C2 → C4
```

이것이 HEALER의 guided call selection이 목표로 하는 형태이다

#### Relation이 하나도 없는 경우

Input sub-sequence의 call과 influence relation을 가진 candidate가 relation table에서 하나도 발견되지 않는다면 candidate map (M)은 비어 있게 된다.

이 경우 HEALER는 relation을 강제로 적용하지 않고 다시 random call을 선택한다.

즉,

```
Relation 있음
      ↓
relation-guided weighted selection

Relation 없음
      ↓
random selection
```

으로 동작한다.

따라서 HEALER가 relation table을 사용한다고 해서 완전히 deterministic하게 동작하거나 random mutation을 제거하는 것은 아니다.

#### Guided Generation과 Mutation의 최종 효과

Guided generation과 guided mutation을 이용하면 HEALER는 system call 사이에 존재하는 **명시적이지 않은 implicit relation까지 이용하여 test case를 생성할 수 있다.**

Test case에 포함되는 각각의 system call은 커널의 deeper logic에 접근할 가능성이 높아진다.

그 이유는 해당 system call이 의존하는 다른 call이 이전에 실행될 확률이 증가하기 때문이다.

즉,

```
Influencing Call 실행
        ↓
Required Kernel State 형성
        ↓
Dependent Call 실행
        ↓
Deeper Execution Path
```

이라는 흐름이 만들어진다.

따라서 특정 call이 필요로 하는 kernel state가 준비될 가능성이 높아지고, 해당 call이 커널 내부의 더 깊은 실행 경로로 진입할 확률도 증가한다.

결과적으로 HEALER는 kernel fuzzing의 효율을 향상시킨다.

# 5. Implementation