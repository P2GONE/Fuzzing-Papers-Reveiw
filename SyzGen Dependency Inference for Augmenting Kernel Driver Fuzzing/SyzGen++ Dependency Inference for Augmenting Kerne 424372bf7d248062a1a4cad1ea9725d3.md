# SyzGen++: Dependency Inference for Augmenting Kernel Driver Fuzzing

## 기존 연구 한계

### **Problem 1. 시스템 콜 사이의 의존성**

커널은 내부 상태(Internal State)를 유지하기 때문에 단순히 올바른 인자를 전달하는 것만으로 시스템 콜을 성공적으로 실행할 수 없다.

시스템 콜 사이에는 크게 두 가지 의존성이 존재한다.

| 구분 | 암묵적 의존성 | 명시적 의존성 |
| --- | --- | --- |
| 영문 | Implicit Dependency | Explicit Dependency |
| 다른 명칭 | Ordering Dependency | Value Dependency |
| 의존 대상 | 커널 내부 상태 및 실행 순서 | 반환값, 핸들, 객체 ID |
| 예시 | `sendmsg → recvmsg` | `open → read` |
| Syzkaller 처리 방식 | 확률적 학습 | Resource 명세 |

**[암묵적 의존성]**

특정 시스템 콜이 성공하려면 다른 시스템 콜이 먼저 실행되어 커널 내부 상태를 변경해야 하는 관계이다.

![image.png](image.png)

`recvmsg()`가 데이터를 성공적으로 수신하려면 소켓에 수신 가능한 데이터가 존재해야 한다.

이를 위해 `sendmsg()`가 먼저 호출될 수 있다. 그러나 `recvmsg()`는 `sendmsg()`의 반환값을 직접 사용하지 않는다.

Syzkaller는 이러한 의존성을 명세에 직접 표현하지 못하지만, 코퍼스에서 시스템 콜 조합의 등장 빈도와 커버리지 증가를 기반으로 올바른 호출 순서를 점진적으로 학습할 수 있다.

**[명시적 의존성]**

![image.png](image%201.png)

`read()`를 성공적으로 실행하려면 이전 `open()`에서 생성한 유효한 파일 디스크립터가 필요하다.

만약 퍼저가 이러한 명시적 의존성을 알지 못한다면 파일 디스크립터에 무작위 정수를 입력하게 된다.

유효한 핸들을 무작위로 생성하기는 매우 어렵기 때문에 대부분의 실행이 초기 검증 단계에서 실패하고, 결과적으로 **얕은 실행 경로(Shallow Path)만 탐색하게 된다.**

논문에서는 암묵적 의존성보다 명시적 의존성의 누락이 퍼징에 더 치명적이라고 판단한다.

### **Problem 2. 수작업 명세 작성의 한계**

시스템 콜 명세를 작성하는 과정은 많은 시간이 소요되며 오류가 발생하기 쉽다.

특히 커널 드라이버는 넓은 공격 표면을 제공하지만 대부분 적절한 명세가 존재하지 않는다.

논문 작성 시점을 기준으로 Syzkaller가 보유한 드라이버 명세는 다음과 같다.

| 운영체제 | 드라이버 명세 수 |
| --- | --- |
| Linux | 60개 |
| Darwin | 0개 |
| FreeBSD | 5개 |
| Android | 5개 |

결국 명세를 작성하지 못한 드라이버는 효율적인 퍼징이 어렵다.

**따라서 시스템 콜 명세 생성과 명시적 의존성 추론을 자동화할 필요가 있다.**

---

기존 연구들은 이러한 문제를 해결하기 위해 크게 두 가지 접근 방식을 사용하였다.

### **Approach 1. 소스 코드 기반 분석**

| 연구 | 접근 방식 |
| --- | --- |
| DIFUZE | Linux 및 Android 커널 소스 코드에서 시스템 콜 명세 추출 |
| KSG | Clang Static Analyzer를 이용한 시스템 콜 인자의 제약 조건 수집 |

**한계**

소스 코드가 존재해야 분석할 수 있다.

Windows나 macOS와 같은 폐쇄형 소스 드라이버에는 적용하기 어렵다. 또한 Android OEM 제조업체의 경우 소스 코드를 선택적으로 공개하거나 상당한 시간이 지난 후 공개하기 때문에 분석 대상이 제한된다.

### **Approach 2. 실행 트레이스 기반 분석**

| 연구 | 접근 방식 |
| --- | --- |
| IMF | 기존 테스트 스위트에서 수집한 실행 트레이스를 통해 의존성 추론 |
| Moonshine | 실행 트레이스를 분석하여 시스템 콜 의존성 추론 |
| SyzGen | 실행 트레이스를 활용한 드라이버 인터페이스 분석 |

**한계**

커널 드라이버는 일반적인 시스템 콜과 달리 기존 애플리케이션이나 테스트 스위트가 충분하지 않다.

실제로 논문의 평가 결과, Moonshine의 실행 트레이스는 단 5개의 드라이버만 포함하고 있었으며, SyzGen은 전체 드라이버 인터페이스 중 약 10%에 대해서만 실행 트레이스를 확보할 수 있었다.

**Research Question (연구 질문)**

이러한 기존 연구의 한계로부터 다음과 같은 연구 질문을 도출할 수 있다.

**커널 드라이버의 소스 코드나 기존 실행 트레이스가 존재하지 않는 상황에서도 시스템 콜 간의 명시적 의존성을 자동으로 추론할 수 있는가?**

이것이 SyzGen++가 해결하고자 하는 핵심 문제이다.

### **핵심 관찰 (Key Insight)**

1. 사용자 공간

사용자 공간에서 사용되는 정수 또는 핸들은 실제로 커널 내부에서 관리되는 복잡한 객체를 가리킨다.

예를 들어 다음과 같은 대응 관계가 존재한다.

| User Space | Kernel Space |
| --- | --- |
| File Descriptor | `struct file` |
| Object ID | Kernel Object |

사용자 공간에서는 단순한 정수를 전달하지만, 커널 내부에서는 해당 정수를 이용하여 특정 객체를 식별하고 접근한다.

1. 커널 공간

**Insertion Operation (삽입 연산)**

Producer는 새로운 객체를 생성하고, 해당 객체를 배열이나 연결 리스트와 같은 데이터 컨테이너에 삽입한다.

**Lookup Operation (조회 연산)**

Consumer는 사용자로부터 전달받은 핸들을 기반으로 동일한 데이터 컨테이너에서 객체를 조회한다.

![image.png](image%202.png)

따라서 사용자 공간에서 반환값과 입력값의 관계를 직접 추적하지 못하더라도, 커널 내부에서 동일한 데이터 컨테이너에 대한 Insertion과 Lookup 연산을 식별하면 명시적 의존성을 복원할 수 있다.

**이것이 SyzGen++의 핵심 아이디어이다.**

단, 본 연구는 모든 형태의 의존성을 대상으로 하지 않는다. 널리 사용되며 Syzkaller의 리소스 명세로 표현할 수 있는 정수 및 핸들 형태의 명시적 의존성에 집중한다.

## 해결방안

**Solution 1. Symbolic Execution**

각각의 시스템 콜 인터페이스에 대해 독립적으로 심볼릭 실행을 수행한다.

이 과정에서 시스템 콜이 접근하는 메모리의 읽기 및 쓰기 연산을 분석하여 Symbolic Access Path(심볼릭 접근 경로)를 기록한다.

**Solution 2. Symbolic Access Path Matching**

각 시스템 콜에서 수집한 심볼릭 접근 경로를 비교한다.

서로 다른 시스템 콜이 동일한 데이터 컨테이너를 대상으로 Insertion과 Lookup 연산을 수행한다면, 두 시스템 콜 사이에 명시적 의존성이 존재할 가능성이 있다고 판단한다.

**Solution 3. Trial-and-Error**

동일한 데이터 컨테이너에 접근한다고 해서 반드시 올바른 명시적 의존성이 존재하는 것은 아니다.

따라서 오탐을 줄이기 위해 경량 시행착오 기반 검증 방법을 제안한다.

이는 파일 디스크립터와 같은 핸들이 일반적으로 순차적으로 할당된다는 관찰을 활용한다.

**Solution 4. Selective Symbolic Execution**

모든 메모리를 심볼릭하게 처리하면 탐색 비용이 증가하여 확장성이 떨어질 수 있다.

이를 해결하기 위해 메모리를 선택적으로 구체화(Concretization)하거나 심볼릭화(Symbolization)하는 정책을 개발하였다.

이를 통해 탐색 범위와 확장성 사이의 균형을 유지한다.

![image.png](image%203.png)

### 예시

논문에서는 RDMA 드라이버의 Syzkaller 명세를 예시로 제시한다.

```cpp
resource fd_rdma_cm[fd]
resource rdma_cm_id[int32]
```

여기에는 두 가지 명시적 의존성이 존재한다.

첫 번째는 드라이버에 접근하기 위한 파일 디스크립터이며, 두 번째는 RDMA 객체에 접근하기 위한 객체 ID이다.

![image.png](image%204.png)

`write$CREATE_ID`는 객체를 생성하고 ID를 반환한다. `write$DESTROY_ID`는 해당 ID를 입력받아 기존 객체를 제거한다.

기존에는 전문가가 이러한 관계를 직접 분석하여 `resource`, `in`, `out`으로 명세해야 했다.

SyzGen++는 이러한 관계를 자동으로 추론하는 것을 목표로 한다.

연구진은 Linux 및 macOS 드라이버를 대상으로 SyzGen++를 평가하였다.

추가 발견한 의존성은 345개였고, 신규 버그 10개, CVE 6개를 획득하였다. 

## 퍼징 아키텍처 P/S

이 장에서는 실제 커널 드라이버에서 나타나는 명시적 의존성(Explicit Dependency)의 구현 방식을 분석하고, 이를 바탕으로 SyzGen++가 시스템 콜 사이의 의존성을 자동으로 추론하는 방법을 설명한다.

### 실제 사례 1. **배열 기반 객체 관리**

```cpp
def create_request(gService):
    int idx = gService->nextID++;
    void* request = alloc_request();
    gService->requests[idx] = request; // insertion
    return idx;

def get_request(idx, gService):
    return gService->requests[idx]; // lookup
```

`create_request()`는 새로운 커널 객체를 할당하고, 이를 전역 배열에 삽입한다. 이후 커널 내부 데이터를 직접 노출하지 않기 위해 배열의 인덱스를 핸들로 사용자 공간에 반환한다.

이후 동일한 객체에 접근하려는 시스템 콜은 이전에 반환받은 핸들을 이용하여 전역 배열에서 객체를 조회할 수 있다.

```
Producer: create_request()
    → 객체 생성
    → requests[idx]에 객체 저장
    → idx 반환

Consumer: get_request(idx)
    → requests[idx] 조회
    → 해당 객체 획득
```

### 실제 사례 2. **연결 리스트 기반 객체 관리**

```cpp
def create_link(gService):
    int idx = gService->nextID++;
    Node* node = alloc_node();
    node->id = idx;

    last = gService->head;

    for (Node* e = last->next; e; e = e->next)
        last = e;

    last->next = node; // insertion
    return idx;

def get_link(idx, gService):
    for (Node* e = gService->head->next; e; e = e->next)
        if (e->id == idx) // lookup
            return e;

    return NULL;
```

`create_link()`는 전역 연결 리스트를 관리하며, 새롭게 생성된 객체를 리스트의 마지막에 삽입한다.

또한 각 객체에 고유한 ID를 할당한다. 따라서 `get_link()`는 리스트의 각 객체를 검사하면서 사용자로부터 전달받은 ID와 일치하는 객체를 조회할 수 있다.

![image.png](image%205.png)

### **핵심 관찰**

서로 다른 구현 방식에도 불구하고 연구진은 공통적인 패턴으로부터 세 가지 핵심 관찰을 도출하였다.

**Observation 1. 사용자 공간에서는 정수만 전달된다.**

사용자 공간에서 명시적 의존성은 커널 공간에서 관리되는 복잡한 객체에 대응하는 정수 또는 핸들로 구성된다.

**Observation 2. 커널 공간에서는 Producer와 Consumer가 존재한다.**

명시적 의존성에는 복잡한 객체를 생성하여 전역 데이터 컨테이너에 저장하는 Producer와, 사용자 입력을 기반으로 동일한 데이터 컨테이너에서 해당 객체를 조회하는 Consumer가 반드시 관여한다.

**Observation 3. Producer는 객체에 고유한 핸들을 할당한다.**

Producer는 각 객체에 고유한 핸들을 연결하고 이를 사용자 공간에 반환해야 한다. 이를 통해 이후 시스템 콜은 어떤 객체를 사용할 것인지 지정할 수 있다.

### **해결 아이디어 (Solution)**

서로 다른 종류의 리소스는 일반적으로 서로 다른 데이터 컨테이너에서 관리된다.

연구진은 이러한 관찰을 바탕으로 명시적 의존성을 구성하는 두 가지 필수 연산을 추상화하였다.

| 연산 | 의미 |
| --- | --- |
| Insertion | 객체를 생성하여 데이터 컨테이너에 삽입 |
| Lookup | 사용자 입력을 기반으로 데이터 컨테이너에서 객체 조회 |

**동일한 데이터 컨테이너에 대한 Insertion과 Lookup을 식별하면 명시적 의존성을 추론할 수 있다.**

소스 코드가 존재한다면 변수의 심볼 이름과 커널이 해당 변수에 접근하는 방식을 분석하여 동일한 데이터 컨테이너인지 판단할 수 있다.

예를 들어 첫 번째 사례에서는 Producer와 Consumer 모두 동일한 전역 변수인 `gService`로부터 파생된 `requests` 배열에 접근한다.

연구진은 이러한 분석 절차를 소스 코드뿐 아니라 바이너리에도 적용할 수 있다고 설명한다.

### P1. **분석할 드라이버와 진입점을 어떻게 찾을 것인가?**

자동으로 시스템 콜 명세를 생성하려면 먼저 실제 물리 머신이나 가상 머신에서 퍼징할 수 있는 드라이버가 무엇인지 식별하고, 각 드라이버의 진입 함수(Entry Function)를 확보해야 한다.

### S1. **운영체제별 드라이버 탐색**

macOS의 경우 `IOServiceMatching` API를 이용하여 운영체제에 등록된 드라이버를 검색한다. 이후 공식 IOKit 설계 지침을 바탕으로 바이너리에서 `ExternalMethod`와 같은 특정 함수를 찾아 진입점을 식별한다.

Linux의 경우 `/dev`와 같은 디바이스 디렉터리를 재귀적으로 탐색하고, 성공적으로 열 수 있는 디바이스 파일에서 파일 디스크립터를 획득한다.

이 파일 디스크립터를 이용하여 해당 드라이버의 진입 함수들이 포함된 `struct file_operations`를 확보한다.

### P2. **시스템 콜의 올바른 입력을 어떻게 생성할 것인가?**

드라이버의 진입점을 확보하더라도 해당 인터페이스가 어떤 입력 구조와 값을 요구하는지 알지 못한다면 정상적으로 호출하기 어렵다.

특히 드라이버는 하나의 시스템 콜을 통해 여러 종류의 명령을 처리할 수 있다.

예를 들어 `ioctl()`은 두 번째 인자인 `cmd`를 이용하여 수행할 명령을 결정한다.

```cpp
ioctl(fd, cmd, arg);
```

그러나 유효한 `cmd` 값이 무엇인지 알 수 없으며, 명령 식별자가 입력 구조체 내부에 존재할 수도 있다.

### S2. **Command Identifier 식별**

심볼릭 실행(Symbolic Execution)을 통해 각 인터페이스에 대응하는 유효한 Command Identifier를 추출한다.

명령 식별자가 시스템 콜의 특정 인자에 직접 존재하지 않고 다른 입력 구조체 내부에 포함된 경우도 처리한다.

이때 사용자 공간에서 전달되며 서로 다른 함수의 호출 여부에 영향을 미치는 핵심 변수를 식별한다.

### **P3. 각 명령에서 요구하는 입력 구조와 제약 조건을 어떻게 알아낼 것인가?**

유효한 Command Identifier를 식별하더라도 해당 명령이 요구하는 입력 구조와 각 필드의 자료형 및 값의 범위를 알 수 없다.

예를 들어 다음과 같은 구조체가 존재한다고 가정하자.

```
struct request {
    int cmd;
    int flags;
    int size;
    void *data;
};
```

퍼저는 각 필드의 위치뿐만 아니라 어떤 값이 유효한지 알아야 한다.

### **S3. 인터페이스별 독립적인 Symbolic Execution**

각 명령 식별자에 제약 조건을 부여하여 인터페이스별로 독립적인 심볼릭 실행을 수행한다.

```
Interface A: cmd == CMD_A
Interface B: cmd == CMD_B
Interface C: cmd == CMD_C
```

사용자 입력을 사전에 심볼릭화하고, 실행 과정에서 해당 입력이 사용되는 모든 위치를 관찰한다.

이를 통해 바이트 단위로 서로 다른 입력 필드를 식별하고, 각 입력에 적용되는 제약 조건을 수집한다

### **P4. 여러 단계의 포인터로 구성된 입력 구조를 어떻게 복원할 것인가?**

시스템 콜의 입력 구조체에는 단순한 정수뿐만 아니라 다른 구조체를 가리키는 포인터가 포함될 수 있다.

```
struct inner {
    int value;
};

struct outer {
    struct inner *ptr;
};
```

이 경우 최초 입력 버퍼만 분석해서는 전체 입력 구조를 복원하기 어렵다.

### **S4. 사용자 공간과 커널 공간 사이의 데이터 전달 관찰**

`copy_from_user()`와 유사한 API를 가로채는(Intercept) 방식을 사용한다.

사용자 공간의 데이터가 커널 공간으로 전달되는 과정을 관찰하여 여러 단계의 포인터 구조를 복원한다.

복원된 자료형과 제약 조건을 실제 명세로 변환하는 세부 방법은 본 논문에서 생략하며, 기존 SyzGen 연구를 참고하도록 안내한다

### **P5. 서로 독립적으로 분석한 시스템 콜 사이의 의존성을 어떻게 식별할 것인가?**

각 인터페이스에 대한 심볼릭 실행은 독립적으로 수행된다.

따라서 Producer의 반환값이 Consumer의 입력값으로 전달되는 과정을 직접 관찰하기 어렵다.

또한 커널은 배열, 연결 리스트 등 서로 다른 자료구조를 이용하여 객체를 관리하므로 특정 자료구조만 분석하는 방식은 일반화하기 어렵다.

### **S5. Insertion–Lookup 기반 의존성 모델 정의**

명시적 의존성이 성립하기 위한 세 가지 조건을 정의한다.

1. Insertion 연산은 새로운 힙 객체를 생성하고 저장해야 한다.
2. Lookup 연산은 사용자 입력에 따라 서로 다른 객체를 조회해야 한다.
3. Insertion과 Lookup은 전역 변수로부터 접근할 수 있는 동일한 데이터 컨테이너에서 동작해야 한다.

![image.png](image%206.png)

즉, 시스템 콜 사이의 직접적인 값 전달을 관찰하는 대신 동일한 데이터 컨테이너에 대한 Insertion과 Lookup을 식별하여 Producer와 Consumer를 연결한다

### **P6. 수많은 Memory Write 중 객체 삽입 연산을 어떻게 식별할 것인가?**

커널에서는 수많은 메모리 쓰기 연산이 발생한다.

```
object->state = 1;
object->count++;
requests[idx] = request;
```

그러나 모든 메모리 쓰기가 새로운 객체를 데이터 컨테이너에 삽입하는 연산은 아니다.

따라서 일반적인 필드 변경과 객체 삽입을 구분해야 한다.

### **S6. 새롭게 할당된 Heap Object Pointer 추적**

SyzGen++는 실행된 메모리 쓰기 연산 중 동일한 인터페이스 내에서 새롭게 할당된 힙 객체의 포인터를 저장하는 연산을 기록한다.

```
void *request = alloc_request();

gService->requests[idx] = request;
```

위 코드에서 `request`는 현재 인터페이스에서 새롭게 할당된 객체의 포인터이다.

해당 포인터를 다른 메모리 위치에 저장하는 연산을 Insertion Candidate로 분류한다.

단, 이 단계에서는 삽입 후보만 식별한다. 실제 Insertion 연산으로 판단하려면 이후 대응하는 Lookup 연산과 매칭되어야 한다.

### **P7. 배열과 같이 사용자 입력이 메모리 주소를 결정하는 Lookup을 어떻게 식별할 것인가?**

배열 기반 객체 관리에서는 사용자가 전달한 핸들에 따라 접근하는 객체가 달라진다.

```
return gService->requests[idx];
```

그러나 바이너리에서는 `requests`가 배열이라는 정보를 직접 알지 못할 수 있다.

### **S7. Single-memory-read Lookup 분석**

모든 사용자 입력을 심볼릭화한 상태에서 심볼릭 실행을 수행한다.

이후 사용자 입력에 의해 계산되는 메모리 읽기 주소의 심볼릭 표현식을 추출한다.

`idx`의 값에 따라 접근하는 메모리 주소와 객체가 달라지므로 해당 메모리 읽기를 Lookup 후보로 분류한다.

![image.png](image%207.png)

즉, 배열이라는 자료구조를 직접 식별하는 것이 아니라 사용자 입력에 의존하는 메모리 읽기 연산을 식별한다.

### **P8. 연결 리스트와 같이 사용자 입력이 메모리 주소를 직접 결정하지 않는 Lookup은 어떻게 식별할 것인가?**

연결 리스트에서는 사용자 입력이 메모리 주소 계산에 직접 사용되지 않는다.

```
for (Node *e = head->next; e; e = e->next) {
    if (e->id == idx)
        return e;
}
```

메모리 접근 주소는 `next` 포인터에 의해 결정되고, 사용자 입력인 `idx`는 객체 내부의 `id` 필드와 비교하는 데 사용된다.

따라서 Single-memory-read Lookup 분석만으로는 이러한 의존성을 발견할 수 없다.

### **S8. Multiple-memory-read Lookup 분석**

심볼릭 실행 중 발생하는 비교 명령어(Comparison Instruction)의 심볼릭 제약 조건을 수집한다.

이후 다음 조건을 만족하는 비교 연산들을 식별한다.

- 동일한 사용자 입력과 비교한다.
- 객체 내부의 동일한 필드를 사용한다.
- 서로 다른 객체에 대해 반복적으로 비교한다.

```
object_A->id == idx
object_B->id == idx
object_C->id == idx
```

![image.png](image%208.png)

이러한 반복적인 비교 패턴을 통해 Lookup 후보를 식별한다.

이 방법은 데이터 컨테이너의 구체적인 구현에 종속되지 않지만, 각 객체가 자신의 핸들을 특정 필드에 저장한다는 가정이 필요하다

### **P9. 서로 다른 인터페이스에서 접근하는 객체가 동일한 객체인지 어떻게 판단할 것인가?**

Insertion과 Lookup을 각각 발견하더라도 두 연산이 동일한 데이터 컨테이너에 접근하는지 알 수 없다.

```
// Producer
gService->requests[idx] = request;

// Consumer
return gService->connections[idx];
```

위의 경우 두 연산 모두 Insertion과 Lookup에 해당할 수 있지만, 서로 다른 데이터 컨테이너에 접근하므로 의존성으로 연결해서는 안 된다.

또한 각 인터페이스는 독립적으로 분석되므로 객체를 공통된 방식으로 식별할 수 있어야 한다.

### **S9. Access Path를 이용한 객체 식별**

프로그래밍 언어 분야에서 사용되는 Access Path 기법을 활용한다.

Access Path는 기본 변수(Base Variable)에서 시작하여 유한한 필드 접근의 연속으로 구성된다.

```
gService->head->next
gService->head->next->next
```

두 접근 경로는 서로 다른 객체를 가리킨다.

각각의 메모리 접근을 전역 변수인 Root까지 역추적하면 객체가 어떤 경로를 통해 접근되었는지 식별할 수 있다.

소스 코드가 없는 바이너리에서는 전역 변수의 고유한 주소와 필드의 Offset을 사용하여 Access Path를 표현한다.

### **P10. 사용자 입력에 따라 달라지는 객체 접근 경로를 어떻게 표현할 것인가?**

기존 Access Path는 변수와 필드 접근으로 구성된다.

```
gService->head->next
```

그러나 배열과 같이 사용자 입력에 따라 접근하는 객체가 달라지는 경우에는 단순한 필드 접근만으로 표현하기 어렵다.

```
gService->requests[idx]
```

`idx`가 달라지면 동일한 표현식이 서로 다른 객체를 가리킬 수 있기 때문이다.

### **S10. Symbolic Access Path 도입**

![image.png](image%209.png)

### **P11. 동일한 객체에 여러 접근 경로가 존재하면 어떤 경로를 역추적해야 하는가?**

커널에서는 서로 다른 포인터를 통해 동일한 객체에 접근할 수 있다.

```
object = service->requests[0];
object = service->current_request;
```

두 포인터가 동일한 객체를 가리킨다면, 해당 객체에서 전역 Root까지 역추적할 때 어떤 접근 경로를 사용해야 하는지 결정해야 한다.

### **S11. Partial Order 및 Partial Inverse 정의**

![image.png](image%2010.png)

### **P12. 문법적으로 서로 다른 Symbolic Access Path가 동일한 객체에 접근하는지 어떻게 판단할 것인가?**

서로 다른 심볼릭 표현식이 동일한 메모리 주소를 계산할 수 있다.

```
ptr + idx * 8
```

```
ptr + (idx << 3)
```

두 표현식은 문법적으로 다르지만 의미적으로 동일하다.

따라서 단순히 표현식을 문자열로 비교하는 방식으로는 동일한 접근 경로인지 판단할 수 없다.

### **S12. SMT Solver를 이용한 Symbolic Access Path 비교**

![image.png](image%2011.png)

### **P13. Single-memory-read Lookup과 Insertion을 어떻게 매칭할 것인가?**

Producer가 접근하는 메모리 위치는 이미 할당된 구체적인 인덱스를 기반으로 결정될 수 있다.

```
// Insertion
gService->requests[0] = request;
```

반면 Consumer의 접근 위치는 사용자 입력에 따라 결정된다.

```
// Lookup
return gService->requests[idx];
```

따라서 두 접근 경로는 동일한 컨테이너를 사용하더라도 표현식이 서로 다르다.

### **S13. Memory Read/Write의 Symbolic Access Path 매칭**

![image.png](image%2012.png)

### **P14. Multiple-memory-read Lookup과 Insertion을 어떻게 매칭할 것인가?**

연결 리스트에서 Insertion은 객체 자체에 대한 포인터를 저장한다.

```
last->next = node;
```

반면 Lookup은 객체 내부의 특정 필드를 읽고 사용자 입력과 비교한다.

```
if (e->id == idx)
    return e;
```

따라서 Insertion과 Lookup의 Access Path는 마지막 필드 접근에서 차이가 발생한다.

```
// Insertion
gService->head->next

// Lookup
gService->head->next->id
```

### **S14. 비교 연산 그룹화 및 마지막 필드 제거**

먼저 비교 명령어에서 사용자 입력과 객체 필드를 비교하는 연산을 다음과 같은 Tuple로 저장한다.

수집된 비교 연산을 동일한 사용자 입력과 동일한 마지막 필드 접근을 기준으로 그룹화한다.

```cpp
gService->head->next->id
gService->head->next->next->id
gService->head->next->next->next->id
...
```

그룹의 크기가 일정한 임계값보다 크면 Lookup 연산으로 분류한다. 논문에서는 임계값을 3으로 설정하였다.

이후 Lookup의 마지막 필드 접근을 제거하고 Insertion의 Access Path와 비교한다.

![image.png](image%2013.png)

### **P15. Consumer의 입력 버퍼에서 핸들의 위치를 어떻게 식별할 것인가?**

Producer와 Consumer 사이의 의존성을 발견하더라도 이를 Syzkaller 명세로 생성하려면 실제 핸들이 입력 버퍼의 어느 위치에 존재하는지 알아야 한다.

```
struct input {
    int cmd;
    int flags;
    int id;
    int size;
};
```

### **S15. Symbolic Variable의 입력 Offset 활용**

Lookup을 분석하면서 수집한 Symbolic Access Path에는 사용자 입력에서 유래한 심볼릭 변수가 포함되어 있다.

각 심볼릭 변수는 입력 버퍼의 특정 Offset과 대응한다.

```
input[0]  → cmd
input[4]  → flags
input[8]  → id
input[12] → size
```

따라서 Lookup에서 사용한 심볼릭 변수가 `input[8]`이라면 핸들이 입력 버퍼의 Offset 8에 존재한다는 사실을 확인할 수 있다.

### **P16. Producer의 출력 버퍼에서 핸들의 위치를 어떻게 식별할 것인가?**

Consumer의 핸들은 사용자 입력으로부터 유래하지만, Producer의 핸들은 커널 내부에서 생성된다.

```
int idx = gService->nextID++;
```

따라서 Insertion의 Symbolic Access Path에서는 핸들이 사용자 공간의 어느 출력 버퍼 위치로 반환되는지 직접 알 수 없다.

또한 커널 내부에서 생성되는 모든 정수를 추적하여 반환 위치를 찾는 것은 후보가 너무 많아 비현실적이다.

### **S16. Sequential Allocation 기반 Lightweight Trial-and-Error**

커널에서 핸들을 생성할 때 순차적 할당(Sequential Allocation)을 자주 사용한다는 관찰을 활용한다.

먼저 퍼징을 통해 Producer를 오류 없이 실행할 수 있는 테스트 케이스를 생성한다.

이후 출력 버퍼의 가능한 Offset들을 핸들 위치에 대한 가설로 설정하고, 동일한 테스트 케이스를 반복적으로 실행한다.

다음은 이해를 위한 가상의 실행 결과이다.

| 실행 | Offset 0 | Offset 4 | Offset 8 | Offset 12 |
| --- | --- | --- | --- | --- |
| Run 1 | 0 | 392 | **10** | 128 |
| Run 2 | 0 | 712 | **11** | 128 |
| Run 3 | 0 | 213 | **12** | 128 |
| Run 4 | 0 | 629 | **13** | 128 |

Offset 8에서 순차적으로 증가하는 값이 관찰되므로 해당 위치에 핸들이 존재한다는 가설을 지지하는 증거를 얻을 수 있다.

특정 Offset에서 가설 검증에 실패하면 다른 Offset을 대상으로 반복한다.

모든 가설이 실패하면 이전 단계에서 발견한 의존성 후보를 오탐으로 간주하여 폐기한다.

또한 논문에서는 Producer의 성공적인 실행을 찾는 퍼징 시간의 상한을 30분으로 설정하였다.

### **P17. 복원된 의존성을 실제 퍼징에서 어떻게 활용할 것인가?**

Producer와 Consumer의 관계 및 핸들의 위치를 식별했더라도 퍼저가 이를 활용할 수 있는 명세로 표현해야 한다.

### **S17. Resource Specification Generation**

Producer의 출력 필드와 Consumer의 입력 필드가 동일한 리소스 타입을 사용하도록 명세를 생성한다.

```
resource object_id[int32]

producer_data {
    id object_id (out)
}

consumer_data {
    id object_id (in)
}
```

이를 통해 Syzkaller는 Producer에서 생성된 값을 Consumer의 입력으로 전달하는 실행 시퀀스를 생성할 수 있다.

### **P18. 동적으로 생성되는 파일 디스크립터의 의존성도 Insertion–Lookup 매칭이 필요한가?**

일부 인터페이스는 실행 과정에서 새로운 파일 디스크립터를 생성한다.

이러한 파일 디스크립터에 대한 의존성까지 일반적인 Insertion–Lookup 분석으로 처리하는 것은 불필요한 분석 비용을 발생시킬 수 있다.

### **S18. 파일 디스크립터 생성 API 모니터링**

`alloc_fd`와 같은 특정 API를 모니터링하여 파일 디스크립터의 생성 여부를 식별한다.

새롭게 생성된 파일 디스크립터와 연결된 `struct file_operations`를 확인하여 해당 파일 디스크립터에서 사용할 수 있는 진입 함수를 식별한다.

예를 들어 `ioctl` 진입 함수가 유효하다면, 별도의 Lookup 매칭 없이 파일 디스크립터를 생성한 인터페이스와 `ioctl` 사이의 의존성을 직접 생성한다.

## **SyzGen++ Architecture & Implementation**

![image.png](image%2014.png)

### **1. Device & Entry Identification (§3.2.1)**

SyzGen++는 실제 물리 머신 또는 가상 머신에서 퍼징할 수 있는 드라이버를 탐색하고, 사용자 공간에서 접근할 수 있는 진입 함수를 식별한다.

macOS에서는 `IOServiceMatching` API를 이용하여 사용 가능한 IOKit 드라이버를 검색한다. 이후 드라이버 바이너리에서 `ExternalMethod`와 같은 함수를 찾아 진입점을 확보한다.

Linux에서는 `/dev` 디렉터리를 재귀적으로 탐색하면서 디바이스 파일을 열고, 파일 디스크립터를 획득한다. 이후 파일 디스크립터와 연결된 `struct file_operations`를 통해 `open`, `read`, `write`, `ioctl` 등의 진입 함수를 식별한다.

진입점이 식별되면 해당 함수에 도달하는 테스트 케이스를 생성하여 실제 커널에서 실행한다. 커널 디버거를 이용해 진입점에서 스냅샷(Snapshot)을 확보하고, 이를 Angr의 심볼릭 실행을 위한 초기 상태로 사용한다.

즉, 커널 전체를 처음부터 심볼릭 실행하는 것이 아니라 **실제 커널을 실행하여 초기화된 상태를 확보한 뒤, 관심 있는 드라이버 함수부터 심볼릭 실행을 시작한다.**

### **2. Type & Constraint Recovery (§3.2.2)**

SyzGen++는 앞선 단계에서 확보한 드라이버 진입 함수에 대해 함수 간 분석(Inter-procedural Analysis)과 경로 민감 분석(Path-sensitive Analysis)을 수행한다.

먼저 심볼릭 실행을 통해 유효한 Command Identifier를 추출한다. 예를 들어 `ioctl()`에서는 두 번째 인자인 `cmd`를 분석하여 해당 드라이버가 지원하는 명령을 식별한다.

이후 각각의 Command Identifier를 고정하고, 나머지 사용자 입력을 심볼릭화하여 인터페이스별로 독립적인 심볼릭 실행을 수행한다. 실행 과정에서 사용자 입력이 사용되는 위치와 제약 조건을 수집하고, 이를 바탕으로 바이트 단위의 입력 필드와 자료형을 복원한다.

여러 단계의 포인터로 구성된 입력 구조는 `copy_from_user()` 계열 API를 가로채 사용자 데이터가 커널 공간으로 전달되는 과정을 관찰하여 복원한다.

### **Exploration Strategy (§4.1)**

심볼릭 실행은 두 차례에 걸쳐 수행된다.

첫 번째 실행에서는 BFS(Breadth First Search)를 사용한다. 사용자 데이터 복사와 입력 검증이 주로 시스템 콜의 앞부분에서 이루어지므로, 여러 실행 경로를 폭넓게 탐색하면서 입력 구조와 제약 조건을 확보한다.

두 번째 실행에서는 COS(Coverage-Optimized Search)를 사용한다. 첫 번째 실행에서 확보한 입력 제약 조건을 유지하면서 진입점부터 다시 분석하고, 아직 커버하지 못한 코드가 포함된 경로를 우선적으로 탐색한다. 이를 통해 시스템 콜 후반부의 객체 삽입, 조회, `copy_to_user()` 연산 등을 발견한다.

각 심볼릭 실행에는 10분의 시간 제한을 설정하였다. 또한 Linux와 macOS의 커널 함수 256개를 모델링하였으며, 이 중 `printk()`와 같이 분석에 불필요한 175개 함수는 Dummy Function으로 대체하였다

### **3. Dependency Pair Identification (§3.2.3)**

SyzGen++는 입력 구조와 제약 조건을 복원하는 동시에 심볼릭 실행 과정에서 발생하는 메모리 읽기, 쓰기 및 비교 연산을 수집한다.

동일한 인터페이스에서 새롭게 할당한 힙 객체의 포인터를 저장하는 메모리 쓰기를 Insertion 후보로 분류한다.

Lookup의 경우 사용자 입력에 의해 메모리 읽기 주소가 결정되는 Single-memory-read Lookup과, 서로 다른 객체의 동일한 필드를 사용자 입력과 반복적으로 비교하는 Multiple-memory-read Lookup으로 구분하여 분석한다.

이후 각 메모리 접근의 주소를 전역 Root까지 역추적하여 **Symbolic Access Path**를 생성한다.

### **Path Pruning (§4.2)**

정상적인 입력 명세를 복원하는 데 불필요한 오류 처리 경로는 조기에 제거한다.

함수의 반환값과 호출 지점에서의 반환값 사용 여부를 분석하여 실제 오류 반환인지 판단한다. 또한 함수 내부의 역방향 분석(Backward Intra-procedural Analysis)을 통해 오류 반환으로 이어지는 Basic Block을 식별하고, 해당 반환 지점에 도달하기 전에 탐색을 종료한다.

### **Selective Symbolic Execution (§4.3)**

기존 SyzGen은 스냅샷에서 확보한 커널 내부 상태를 Concrete Value로 유지하고 사용자 입력만 심볼릭화한다.

그러나 초기 상태에서 연결 리스트가 비어 있다면 Lookup 경로를 탐색하지 못한다. 반대로 모든 데이터를 심볼릭화하면 경로 폭발이 심해지고 함수 포인터를 해결하기 어려워진다.

SyzGen++는 실제 커널 상태를 기반으로 실행하되, 전역 데이터를 선택적으로 심볼릭화한다. `const` 영역과 같이 특정 메모리 영역에 존재하는 전역 데이터 및 해결하지 못한 포인터는 구체화한다.

이를 통해 실제 초기 상태에서는 접근할 수 없었던 잠재적인 Insertion과 Lookup 경로를 탐색한다.

### **4. Dependency Inference (§3.2.4)**

앞선 단계에서 Producer와 Consumer 사이의 의존성 후보를 확보하면, 실제로 전달되는 핸들의 입력 및 출력 위치를 식별한다.

Consumer의 경우 Symbolic Access Path에 포함된 사용자 입력의 심볼릭 변수를 통해 핸들의 입력 버퍼 Offset을 식별할 수 있다.

그러나 Producer의 핸들은 커널 내부에서 생성되기 때문에 출력 버퍼의 어느 위치로 반환되는지 직접 알기 어렵다.

SyzGen++는 이를 해결하기 위해 수정된 Syzkaller를 이용하여 Producer를 오류 없이 실행할 수 있는 테스트 케이스를 생성한다. 최대 30분 동안 퍼징을 수행하며, 정상적으로 실행할 수 있는 입력을 확보하지 못하면 해당 의존성 후보를 폐기한다.

정상적인 테스트 케이스를 확보하면 동일한 프로그램을 여러 번 실행하면서 출력 버퍼의 각 Offset에서 순차적으로 증가하는 값이 존재하는지 확인한다.

예를 들어 다음과 같은 결과가 나타났다고 가정하자.

| 실행 | Offset 0 | Offset 4 | Offset 8 |
| --- | --- | --- | --- |
| Run 1 | 0 | 128 | **10** |
| Run 2 | 0 | 128 | **11** |
| Run 3 | 0 | 128 | **12** |
| Run 4 | 0 | 128 | **13** |

Offset 8에서 순차적으로 증가하는 값이 나타나므로 해당 위치에 핸들이 존재한다고 추론한다.

이러한 Lightweight Trial-and-Error 방식으로 심볼릭 실행에서 복원하지 못한 Producer의 출력 정보를 실제 실행을 통해 보완한다.

다만 파일 디스크립터의 경우에는 `alloc_fd`와 같은 API를 모니터링하여 일반적인 Insertion–Lookup 매칭 없이도 의존성을 직접 생성할 수 있다

### **5. Specification Generation (§3.2.4)**

SyzGen++는 앞선 단계에서 복원한 입력 구조, 자료형, 제약 조건 및 명시적 의존성을 통합하여 Syzkaller에서 사용할 수 있는 시스템 콜 명세를 생성한다.

예를 들어 Producer의 출력 버퍼와 Consumer의 입력 버퍼에서 동일한 핸들이 사용된다는 사실을 발견하였다면 다음과 같은 Resource 명세를 생성한다.

```
resource request_id[int32]

create_request_data {
    cmd const[0, int32]
    id request_id (out)
}

get_request_data {
    cmd const[1, int32]
    id request_id (in)
}
```

이를 통해 Syzkaller는 Producer에서 생성한 리소스를 Consumer에 전달하는 프로그램을 생성할 수 있다.

### **Iterative Specification Refinement (§4)**

명세 생성은 한 번의 분석으로 종료되지 않는다. 새로운 의존성이 발견되면 해당 인터페이스의 명세를 갱신하고 다시 분석한다.

예를 들어 A가 생성한 핸들을 B가 사용하고, B가 생성한 또 다른 핸들을 C가 사용하는 경우, A와 B의 의존성을 먼저 복원한다. 이후 갱신된 B의 입력 명세를 이용하여 B를 재분석하고, B와 C 사이의 의존성을 추가로 발견한다.

이것이 Figure 3에서 Specification Generation의 결과가 Dependency Pair Identification으로 다시 연결되는 이유이다.