# KnitFuzz: LLM-guided Kernel Fuzzing via Context-Sensitive
Socket System Calls (CODASPY’26)

[KnitFuzz LLM-guided Kernel Fuzzing via Context-Sensitive Socket System Calls.pdf](KnitFuzz_LLM-guided_Kernel_Fuzzing_via_Context-Sensitive_Socket_System_Calls.pdf)

## 서론

커널은 OS의 핵심이고, syscall은 커널과 만나는 주요 인터페이스이므로 중요한 공격 표면이다.  

특히 networking system은 TCP/UDP 뿐만 아니라 RDMA같은 복잡한 기능까지 socker API를 통해 접근하기 때문에 중요한 퍼징 대상이다. 

P : syscall을 많이 호출한다고 깊은 kernel path까지 도달하지 못한다. 

예를 들어 무작위로 생성한다고 하자.

```c
socket();
setsockopt();
bind();
listen();
accept();
```

이렇게 무작위로 생성한다고 해서 테스트가 되는게 아니다. 서로의 context-aware가 되지않으면 그 이후의 syscall들이 의미없어진다. 예를들어 파일 시스템이라고 생각해보자. mount하기도 전에 파일 시스템 truncate와 같은 파일 수정 명령어들을 아무리 호출한다고해도 mount하지 않으면 의미가 없어진다. 

```c
socket family
     ↓
socket type
     ↓
protocol
     ↓
setsockopt level/option
     ↓
bind address
     ↓
listen state
     ↓
accept
```

이런식으로, 명령어마다 순서가 있고, 해당 순서가 맞아야 제대로 된 퍼징이 가능하다.

**즉, socket syscall은 독립적인 API가 아니라 앞선 실행 context에 의존하는 stateful API이다.**

저자는 challenge를 4개로 이야기한다.

### C1 : Abstract Wrappers

```c
listen(fd, backlog);
```

listen()의 함수에 fd가 어떤 socket인지에 따라서 구현이 결정된다. 

```c
socket(AF_INET, SOCK_STREAM, IPPROTO_TCP)
```

로 만들어진 socket 이어야 IPv4/TCP에 맞는 내부 implementation으로 연결된다. 

```c
socket(AF_INET, SOCK_STREAM, ...)
              ↓
             fd
              ↓
           listen(fd)
              ↓
        inet_listen()
```

이런 context가 만들어져야한다. 이런걸 기존은 syzkaller의 syzlang이 직접 다 작성해야했다. 하지만 이건 리서처의 분석 능력에 따라 천차만별이라는 단점이 있다 

#### S1 : LLM의 기존 C networking지식활용

### C2 : Weak Typing

```c
setsockopt(
    int sockfd,
    int level,
    int optname,
    const void *optval,
    socklen_t len
);
```

여기서 optval 타입이 void *다. 하지만, 실제로 void *가 아무나 될 수 있다는 뜻이 아니라

```c
level
+
optname
+
socket 종류
+
protocol
```

여기에 따라 다 의미가 달라진다.

```c
setsockopt(fd,
           SOL_SOCKET,
           SO_REUSEADDR,
           &enable,
           sizeof(enable));
```

에서는 optval이 사실상 int*다. 즉, 이런 암묵적인 semantic type이 존재하므로 랜덤 mutation을 돌려버리면 이런 관계를 쉽게 깨버리게된다.

syzkaller는 이를 리서처가 하나하나 정의하면서 해결한다. 

#### S2 : LLM의 기존 C networking지식활용

LLM에서 C코드를 보고 확인시키도록 하자.

### C3 : Implicit Dependencies

일반적인 dependency는 syzkaller로도 처리 가능하다. 

```c
fd = socket(...);
setsockopt(fd, ...);
```

라면 socket()이 반환한 fd를 setsockopt가 사용한다.

하지만 아래 관계는 다르다.

```c
setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, ...);
bind(fd, ...);
```

setsockopt()의 return value가 bind에 전달되는것은 아니다. 

하지만 커널 내부를 살펴보면

```c
setsockopt()
      ↓
socket internal state 변경
      ↓
bind() 동작에 영향
```

이렇게 코드상에서는 보이지 않지만 커널 내부에서 처리하는 묵시적인 관계가 존재한다. (implicit dependency). 

이는 Syzkaller의 Syzlang 매커니즘에서 발생하는 본질적인 한계다. 

KnitFuzz는 이런 관계를 static analysis로 완벽하게 추출하려고 하지않는다. (C1,C2처럼)

대신 LLM이 이미 학습한 실제 C socket code의 사용패턴을 활용한다. 

예를들어 LLM은 TCP server를 만드려고하면 흔히 아래를 생성한다.

```c
socket()
setsockopt()
bind()
listen()
accept()
```

이 sequence에는 명시적인 dependency graph를 알려주지 않아도

```c
socket state
address initialization
option setting
bind
listen
```

이라는 의미적인 관계가 자연스럽게 들어가게 된다.

#### S3 : Context-aware C seed program

즉, LLM에게 context 전체를 가진 실행 가능한 프로그램을 합성한다. ⇒ Context-aware C seed program

즉, 이미 잘 작동하는 완성 의미적 관계를 합성한다. 

### C4 : Remote Endpoint Influence

이건 local syscall sequence만 잘 만들어도 해결되지 않는다.

```c
socket();
connect();
send();
```

그런데 연결할 서버가 없다면

```c
connect()
   ↓
실패
   ↓
socket이 connected state에 못 감
   ↓
send()의 깊은 실행 경로에 진입하지 못함
```

즉 kernel state는 local syscall만으로 결정되는 게 아니라 상대 endpoint의 response에도 영향을 받는다. 

기존 Syzkaller 계열은 실제 remote endpoint 대신 syz_emit_ethernet()같은 특수 기능으로 packet을 주입한다. 논문 저자들은 현재 fuzzing context가 이렇게 주입된 packet context가 다르게 될 수 있다고 한다.

TCP를 진행해야 하는데 의미 없는 packet이 들어온다든지, protocol state와 맞지 않는 response가 오면 오히려 깊은 path로 가지 못한다. 

```c
s = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
connect(s, &server, sizeof(server));
send(s, "HELLO", 5, 0);
```

connect를 호출하면 Linux TCP stack은 바로 연결 완료가 되는 게 아니다. 내부적으로 아래와 같은 상태 전이가 필요하다.

```c
Client kernel                     Remote server

CLOSED
  |
connect()
  |
  v
SYN_SENT
  |
  | -------- SYN -------->
  |
  | <----- SYN + ACK -----
  |
  | -------- ACK -------->
  v
ESTABLISHED
  |
send()
```

중요한 것은 `connect()` 성공이 local syscall 하나만으로 결정되지 않는다는 것이다. Linux가 SYN을 보냈으면 상대방이 그 SYN에 맞는 SYN + ACK를 돌려줘야한다. 그래야 커널 내부 TCP socket이 SYN_SENT → ESTABLISHED 상태로 넘어간다. 즉 syscall 결과가 remote endpoint의 반응에 의해 결정될 수 있다.

```c
connect()
   |
   v
kernel: SYN 전송
   |
   v
     아무도 응답하지 않음
   |
   v
SYN_SENT 상태 유지 / 재전송
   |
   v
timeout 또는 connection error
```

그러면 프로그램의 다음 부분인 send까지 의미 있게 진행되지 않는다.

따라서 fuzzer가 아무리 훌륭한

```c
socket → connect → send → recv → close
```

sequence를 생성했더라도, connect()를 받아줄 상대가 없으면 send, recv관련 깊은 kernel path를 탐색하지 못한다. 이제 syz_emit_ethernet()을 단순화하면 실제 서버를 하나 만드는 대신, 특정 Ethernet packet을 커널의 virtual NIC쪽으로 넣는다. 

```c
실제 네트워크

Linux client             Real TCP server
    |                          |
    | -------- SYN ----------> |
    | <----- SYN/ACK --------- |
```

대신 Syzkaller는 

```c
Linux kernel
    ^
    |
syz_emit_ethernet(packet)
```

으로 패킷을 직접 넣는다. 

“패킷을 넣을 수 있다와 현재 TCP 문맥에 맞는 상대방이 존재한다” 는 다르다. 

```c
protocol
source/destination IP
source/destination port
TCP flags
sequence number
ack number
현재 TCP state
직전에 어떤 packet이 송신됐는가
```

패킷에는 여러 문맥들이 존재하는데 이런 문맥들이 kernel state와 맞아야한다.

syzkaller가 패킷을 강제로 주입하는 기능만으로는 현재 syscall 실행이 만들어 놓은 protocol state를 따라가며 적절한 peer response를 계속 생성하는 실제 endpoint 모델링하기 어렵다.

“UDP fuzzing 중 TCP packet” 같은 context mismatch를 들고, TCP sequence number 같은 일부 값을 재사용하더라도 현실적인 상호작용을 충분히 모델링하지 못한

#### S4 : 실제 서버를 하나 만드는 대신, 특정 Ethernet packet을 kernel의 virtual NIC 쪽으로 집어넣는다.

패킷을 하나하나 독립적으로 만들어 넣는 대신

```c
             KnitFuzz endpoint
                    |
                    | protocol-aware response
                    |
Linux kernel <------+
    |
 test C program
```

이렇게 상대방 역할을 하는 endpoint를 실행한다.

그럼 test program이 connect를 호출하면서 SYN을 보낼 때 endpoint가 그것을 보고 TCP 의미에 맞게 응답한다. 

```c
Test kernel                       KnitFuzz endpoint

connect()
   |
   | -------- SYN ------------->
   |
   | <------- SYN/ACK -----------
   |
 ESTABLISHED
   |
 send()
   |
   | ------ mutated data ------->
```

이렇게 하면 문맥에 맞게 send까지 자연스럽게 갈 수 있다.

논문에서는 AF_INET/AF_INET6에 대해 이런 lightweight endpoint를 두고, IP/TCP/UDP semantics에 따라 의미 있는 response를 생성하여 protocol finite-state machine의 다음 상태로 test program을 진행시킨다고 설명한다.

상대 커널을 넣어 대답을 자연스러운 문맥에 맞는 대답을 야기시킨다. 

## 4 Our Approach: KnitFuzz

```c
[1] Syscall 조합 생성
        ↓
[2] LLM으로 C seed 생성
        ↓
[3] Verifier로 검증 / 수정
        ↓
[4] LLM으로 fuzz() instrumentation
        ↓
[5] 필요하면 Remote Peer 생성
        ↓
[6] Program Vault 저장
        ↓
========================
        ↓
[7] AFL++가 seed 실행
        ↓
[8] syscall argument mutation
        ↓
[9] Linux Kernel 실행
        ↓
[10] KCOV coverage 수집
        ↓
[11] coverage 기반 다음 mutation
```

![image.png](image.png)

seed generation과 kernel fuzzing이 분리되어 있다. 

LLM이 시드를 미리 만들고, fuzzing은 AFL++이 해당 시드를 동작한다.

1. 사용자가 target socket domain과 사용할 syscall 집합을 정한다.
2. Dataset Generator가 syscall 중 5~9개를 랜덤하게 조합하고, Prompt Generator가 이 조합을 LLM에 전달한다.
    - LLM은 syscall을 단순 나열하는 것이 아니라 실제 실행 가능한 C socket program을 생성한다.
    - 이를 통해 C1~C3의 context 문제를 해결한다.
3. 생성된 C seed는 Verifier를 거친다.
    - Clangd → GCC/Clang → custom syscall verifier로 검사한다.
    - 실패하면 `실패한 프로그램 + 에러 메시지`를 다시 LLM에 주어 수정하게 한다.
    - 즉 Verifier 자체가 LLM인 것은 아니고, LLM은 생성과 수정(refinement)을 담당한다.
4. Seed가 완성되면 LLM이 mutation 가능한 위치를 선정한다.
    - 정확히는 LLM이 값을 mutation하는 것이 아니라, syscall argument로 들어가는 적절한 memory에 `fuzz()`를 삽입한다.
    - 중요한 pointer나 구조적 관계는 필요하면 보존한다.
5. 실제 mutation은 AFL++가 수행한다.
    - AFL++ input → STDIN → `fuzz()` → syscall argument 순으로 전달된다.
    - 따라서 C program의 전체 context는 유지하면서 특정 syscall argument만 반복적으로 변화시킨다.
6. 통신이 필요한 domain에는 Remote Endpoint를 붙인다.
    - INET/INET6은 lightweight state-aware endpoint를 사용하고,
    - AF_UNIX/AF_SMC는 LLM이 seed와 통신 가능한 peer program을 생성한다.
7. 실제 퍼징에서는 AFL++가 프로그램을 반복 실행하고, KCOV의 kernel coverage를 feedback으로 사용한다.
    - coverage가 계속 증가하면 더 오래 fuzzing하고,
    - plateau가 발생하면 다음 seed로 전환한다