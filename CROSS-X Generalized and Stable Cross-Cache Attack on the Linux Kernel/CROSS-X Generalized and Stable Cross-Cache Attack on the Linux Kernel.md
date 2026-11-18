# CROSS-X Generalized and Stable Cross-Cache Attack on the Linux Kernel

- Cross Cache Attack
    
    리눅스 커널은 메모리를 할당할 때 크게 두 계층의 Allocator를 사용한다.
    
    - Page Allocator (Buddy Allocator): 물리 메모리를 페이지 단위로 할당하고 회수한다.
    - SLUB Allocator: Page Allocator로부터 받은 페이지를 작은 객체들로 나누어 관리한다.
    
    예를 들어 커널에서 256바이트 객체가 필요하다고 가정해 보자.
    
    Page Allocator는 256바이트를 직접 할당하는 것이 아니라, SLUB Allocator에 페이지를 제공한다. SLUB Allocator는 해당 페이지를 여러 개의 256바이트 객체로 분할한다.
    
    ![image.png](image.png)
    
    여기서 `kmalloc-256`은 256바이트 크기의 객체를 관리하는 Object Cache이며, 이 Cache를 표현하는 커널 자료구조가 `struct kmem_cache`다.
    
    따라서 메모리 계층은 다음과 같다.
    
    | 개념 | 역할 |
    | --- | --- |
    | Page Allocator | 물리 페이지 할당 및 회수 |
    | SLUB Allocator | 페이지를 여러 객체로 나누어 관리 |
    | `kmem_cache` | 특정 종류 또는 크기의 객체를 관리하는 Cache |
    | Slab | 하나 이상의 페이지로 구성된 객체 저장 공간 |
    | Object | Slab 내부에 실제로 할당되는 개별 객체 |
    
    중요한 점은 Slab과 Page가 항상 동일하지는 않다는 것이다. Slab 하나가 여러 물리 페이지를 사용할 수도 있다.
    
    ### SLUB Allocator의 내부 구조
    
    SLUB Allocator는 각 Cache에 속한 Slab을 효율적으로 사용하기 위해 CPU별 관리 구조와 NUMA Node별 관리 구조를 둔다.
    
    크게 세 가지 영역을 이해하면 된다.
    
    | 영역 | 의미 |
    | --- | --- |
    | Active Slab | 현재 CPU가 객체 할당에 사용하는 Slab |
    | Per-CPU Partial | 해당 CPU가 재사용하기 위해 보관하는 Partial Slab |
    | Per-Node Partial | 같은 NUMA Node에 속한 CPU들이 공유하는 Partial Slab |
    
    각 Slab은 내부 객체의 할당 상태에 따라 다음과 같이 분류한다.
    
    - Full Slab: 모든 객체가 할당된 상태
    - Partial Slab: 일부 객체는 할당되고 일부는 비어 있는 상태
    - Empty Slab: 모든 객체가 해제된 상태
    
    이 중 Cross-Cache Attack에서 특히 중요한 상태는 Empty Slab이다.
    
    왜냐하면 할당된 객체가 남아 있는 Slab은 Page Allocator로 반환할 수 없기 때문이다.
    
    ### `cpu_partial`과 `min_partial`
    
    SLUB은 성능을 위해 해제된 객체가 포함된 Slab을 즉시 반환하지 않고 보관한다.
    
    `cpu_partial`은 CPU가 보관하는 Partial Slab의 양을 조절하는 설정이다. 논문의 `cpu_partial`은 최근 커널에서 `cpu_partial_slabs`라고 부르는 슬랩 개수 기준을 가리킨다.
    
    `min_partial`은 Node가 재사용을 위해 유지하려는 Partial Slab의 최소 개수를 나타낸다.
    
    예를 들어 다음과 같은 상황을 생각해 보자.
    
    - `cpu_partial = 3`
    - `min_partial = 5`
    
    CPU Partial에 Slab이 충분히 쌓이면 Node Partial로 이동하는 과정이 발생한다.
    
    그러나 Node Partial에 Slab이 2개밖에 없다면, 완전히 비어 있는 Slab이 도착하더라도 재사용을 위해 보관될 수 있다.
    
    반대로 Node Partial에 이미 충분한 Slab이 있다면, 도착한 Empty Slab을 Page Allocator에 반환할 수 있다.
    
    실제 SLUB 코드에서도 중요한 판단 조건은 다음과 같다.
    
    ```jsx
    if (!slab->inuse &&
        n->nr_partial >= s->min_partial) {
        // discard 대상
    }
    ```
    
    즉, 두 조건을 함께 만족해야 한다.
    
    1. Slab 내부에 사용 중인 객체가 없다.
    2. Node Partial에 충분한 Slab이 보관되어 있다.
    
    ### Cross-Cache Attack이 필요한 이유
    
    일반적인 Kernel Heap Exploit에서는 취약한 객체와 공격에 유용한 객체가 같은 메모리 영역에 배치되어야 한다.
    
    그러나 Linux Kernel은 객체를 여러 Cache로 분리한다.
    
    예를 들어 다음과 같이 서로 다른 Cache가 존재한다고 가정하자.
    
    ![image.png](image%201.png)
    
    일반적인 Slab 재사용만으로는 Cache A의 해제된 객체 슬롯에 Cache B의 객체를 할당할 수 없다.
    
    즉, Cache A에 UAF가 존재하더라도 공격에 유용한 객체가 Cache B에 있다면 객체를 직접 겹치게 만들기 어렵다.
    
    Cross-Cache Attack은 이러한 Cache 분리를 우회하기 위해 등장했다.
    
    Cache A의 객체 슬롯을 직접 Cache B에 넘기는 것이 아니라, Cache A가 사용하던 물리 페이지 자체를 Page Allocator에 반환하고 Cache B가 다시 가져오게 하는 것이다.
    
    ### Cross-Cache Attack의 동작 원리
    
    Cross-Cache Attack은 두 단계로 이루어진다.
    
    1. Recycling: 취약한 Slab을 Page Allocator에 반환한다.
    2. Reclaiming: 다른 Cache에서 객체를 할당해 해당 물리 페이지를 재사용한다.
    
    다음 그림이 전체 공격의 핵심이다.
    
    ![image.png](image%202.png)
    
    이 과정에서 공격자가 확보하려는 것은 동일한 물리 페이지의 시간차 재사용이다. CROSS-X 논문의 Figure 3 역시 이런 구조를 보여 준다
    
    ### Recycling — 취약한 Slab 반환
    
    먼저 공격자는 취약 객체가 들어 있는 Slab을 완전히 비워야 한다.
    
    예를 들어 하나의 Slab에 객체가 4개 존재한다고 가정하자.
    
    ```jsx
    초기 상태
    
    [A][A][V][A]    ← V: Vulnerable Object
    
    객체 해제 후
    
    [F][F][F][F]    ← Empty Slab
    ```
    
    이때 중요한 점이 있다.
    
    모든 객체를 해제했다고 해서 Slab이 반드시 Page Allocator로 반환되는 것은 아니다.
    
    앞에서 배운 것처럼 SLUB은 성능을 위해 빈 Slab을 Partial List에 보관할 수 있다.
    
    따라서 공격자는 `cpu_partial`과 `min_partial`의 관계를 이용하여 취약한 Slab이 실제로 반환되도록 유도해야 한다.
    
    이것이 CROSS-X 논문에서 제안한 Complete Free 전략의 핵심이다.
    
    기존 Partial Free는 취약한 Slab을 CPU Partial에서 Node Partial로 이동시키더라도, Node Partial의 보관 기준을 충족하지 못하면 반환에 실패할 수 있었다.
    
    Complete Free는 이 문제를 해결하기 위해 다른 Slab들을 미리 배치하고 일부 객체를 해제하여 Node Partial에 충분한 Slab이 존재하도록 만든다. 이후 취약한 Slab을 완전히 비우고 이동시켜 Page Allocator로 반환되도록 유도한다
    
    ### Reclaiming — 다른 Cache에서 페이지 재사용
    
    취약한 Slab을 반환했다면 다음 단계는 다른 Cache가 해당 페이지를 재사용하도록 만드는 것이다.
    
    예를 들어 Cache A가 사용하던 물리 페이지의 주소가 `0x100000`이라고 가정하자.
    
    | 시점 | 물리 페이지 `0x100000`의 소유 |
    | --- | --- |
    | T1 | Cache A의 Slab |
    | T2 | Page Allocator에 반환 |
    | T3 | Cache B의 새로운 Slab |
    
    T1과 T3에서 사용하는 물리 페이지는 동일하다.
    
    그러나 T1에서는 Cache A의 객체들이 존재하고, T3에서는 Cache B의 객체들이 존재한다.
    
    따라서 이전에 해제된 객체를 참조하는 Dangling Pointer가 남아 있다면, 그 포인터를 통한 잘못된 접근이 Cache B의 객체에 영향을 줄 가능성이 생긴다.
    
    단, Page Allocator가 반환된 페이지를 반드시 Cache B에 다시 할당해 주는 것은 아니다. 이 때문에 재할당의 성공률을 높이는 Spray 전략과 시스템 상태 제어가 중요하다.
    

![image.png](image%203.png)

리눅스 커널은 메모리를 관리하기 위해  페이지 할당자(Page Allocator)와 SLUB 할당자(SLUB Allocator)를 모두 사용한다.

- Page Allocator: 페이지 단위로 동작하며, 여러 커널 서브시스템에 물리적으로 연속된 페이지들을 제공한다.
- SLUB Allocator: 객체(Object) 단위로 동작하며, 작은 크기의 메모리 할당을 최적화하기 위한 중간 계층 역할을 수행한다.

즉, Page Allocator는 물리 메모리의 페이지를 관리하고, SLUB Allocator는 이러한 페이지를 이용해 커널 객체를 효율적으로 할당하고 해제한다.

## 페이지 할당자 (Page Allocator)

리눅스 커널은 물리 페이지를 관리하기 위해 다음 두 종류의 할당자를 사용한다.

1. Buddy Allocator
2. Per-CPU Pageset(PCP) Allocator

### Buddy Allocator

Buddy Allocator [27]는 페이지 블록을 Order에 따라 관리한다.

블록의 Order는 정수 \(n\)으로 표현되며, 해당 블록이 물리적으로 연속된 \(2^n\)개의 페이지로 구성되어 있음을 의미한다.

예를 들어 페이지 크기가 4KB라면 다음과 같다.

| Order | 페이지 개수 | 전체 크기 |
| --- | --- | --- |
| 0 | 1 | 4KB |
| 1 | 2 | 8KB |
| 2 | 4 | 16KB |
| 3 | 8 | 32KB |
| 4 | 16 | 64KB |
| 5 | 32 | 128KB |

Buddy Allocator는 동일한 Order를 가진 페이지 블록들을 각각의 프리리스트(Free List)에 유지한다.

이를 통해 요청된 크기에 맞는 페이지 블록을 효율적으로 할당할 수 있다.

적절한 크기의 블록이 존재하지 않는 경우에는 다음 작업을 수행한다.

- Split(분할): 더 큰 페이지 블록을 작은 블록으로 나눈다.
- Merge(병합): 작은 페이지 블록들을 합쳐 더 큰 블록으로 만든다.

이러한 작업을 통해 메모리 할당 요청을 처리하고 단편화(Fragmentation)를 줄인다.

### PCP Allocator

PCP Allocator [19]는 Buddy Allocator와 함께 사용하기 위해 나중에 도입되었다.

이름에서 알 수 있듯이, PCP Allocator는 각 CPU마다 작은 Order의 페이지 블록을 관리하는 독립적인 프리리스트를 제공한다.

PCP Allocator를 이용하면 Buddy Allocator에서 사용하는 것과 같은 전역적인 잠금 경합을 피할 수 있으므로, 페이지를 더 빠르게 할당하고 해제할 수 있다.

중요한 점은 Buddy Allocator와 PCP Allocator의 프리리스트가 모두 LIFO(Last-In-First-Out, 후입선출) 순서를 따른다는 것이다.

이러한 LIFO 특성은 안타깝게도 공격자에게 유리하게 작용한다.

커널이 페이지를 할당하고 해제하는 순서에 예측 가능성이 생기기 때문이다.

공격자는 정교하게 설계된 Heap Grooming을 통해 Page Allocator의 프리리스트를 조작함으로써, 익스플로잇에 필요한 페이지가 원하는 시점에 할당되거나 해제되도록 유도할 수 있다.

자세한 내용은 §2.2에서 설명한다.

## SLUB 할당자 (SLUB Allocator)

SLUB Allocator [29]는 커널 객체를 효율적으로 할당하기 위해 설계된 메모리 관리 시스템이다.

핵심 원리는 미리 할당된 객체 캐시(Object Cache)를 유지하는 것이다.

SLUB Allocator는 여러 객체 프리리스트를 사용해 Slab을 관리한다.

여기서 Slab은 하나 이상의 페이지로 구성된 메모리 블록을 동일한 크기의 객체 슬롯(Object Slot)으로 분할한 것이다.

SLUB Allocator는 Page Allocator 위에서 동작한다.

- 새로운 Slab이 필요하면 Page Allocator로부터 페이지를 할당받는다.
- 더 이상 Slab이 필요하지 않으면 해당 Slab을 해제하고 페이지를 Page Allocator에 반환한다.

### 객체 캐시 (Object Caches)

SLUB Allocator는 객체 캐시를 다음 두 유형으로 구분한다.

1. Dedicated Cache (전용 캐시)

커널에서 자주 사용되는 특정 객체를 위해 명시적으로 생성한 캐시이다.

대표적인 예시는 다음과 같다.

- `task_struct`
- `inode`

이러한 캐시는 일반적으로 자신이 저장하는 객체의 이름을 따른다.

2. Generic Cache (범용 캐시)

전용 캐시가 없는 객체, 크기가 유동적인 객체(Elastic Object), 심지어 데이터 버퍼와 같은 비객체 메모리를 저장하는 데 사용한다.

이러한 캐시는 `kmalloc-*` 형식으로 이름이 지정된다.

여기서 `*`는 해당 캐시가 저장할 수 있는 최대 객체 크기를 나타낸다.

예를 들면 다음과 같다.

- `kmalloc-16`
- `kmalloc-32`
- `kmalloc-64`
- `kmalloc-128`
- `kmalloc-256`

객체 크기나 GFP 플래그 등 특성이 비슷한 경우, 여러 캐시는 하나의 캐시로 병합될 수 있다 [44].

반대로 특정 커널 기능이 활성화되면 범용 캐시가 분리될 수도 있다.

예를 들어 메모리 사용량을 계정별로 추적하는 기능인 `MEMCG_KMEM`이 활성화되면, 메모리 사용량 추적 대상 객체는 기존 `kmalloc-*` 캐시 대신 `kmalloc-cg-*` 캐시에서 할당된다 [40].

공격자 관점에서는 이러한 캐시 분리가 중요하다.

공격 대상 객체와 공격자가 배치하려는 객체가 의도치 않게 서로 다른 캐시에 할당된다면 익스플로잇이 제대로 동작하지 않을 수 있기 때문이다.

## 설계와 내부 구조 (Design and Representation)

SLUB Allocator 내부에서는 하나의 Slab에 포함된 객체들이 프리리스트 형태로 연결된다.

즉, 각 Slab은 자신만의 객체 프리리스트를 가지고 있다.

또한 여러 Slab은 서로 연결되어 Slab List를 구성할 수 있다.

Slab은 내부 객체의 할당 상태에 따라 다음과 같이 구분된다.

| 상태 | 설명 |
| --- | --- |
| Full Slab | 모든 객체가 할당된 Slab |
| Empty Slab | 할당된 객체가 하나도 없는 Slab |
| Partial Slab | 할당된 객체와 해제된 객체가 함께 존재하는 Slab |
| Active Slab | 현재 객체 할당에 사용되고 있는 Slab |

SLUB Allocator는 주로 Partial Slab을 관리하며, Slab 내부의 모든 객체가 할당되어 Full Slab이 되면 Partial Slab List에서 제거한다.

현재 할당 작업에 사용되는 Slab을 Active Slab이라고 한다.

### Figure 1: SLUB Allocator의 내부 구조

![image.png](image%204.png)

Figure 1은 SLUB Allocator의 내부 표현을 보여준다.

**kmem_cache**

`kmem_cache` 구조체는 객체 캐시를 나타내며, 내부적으로 다음 두 수준의 관리 구조를 가진다.

```jsx
struct kmem_cache {
    struct **kmem_cache_cpu** __percpu *c;
    unsigned int cpu_partial_slabs;

    struct **kmem_cache_node** *n[];
    unsigned long min_partial;
    ...
};
```

1. `kmem_cache_cpu`
2. `kmem_cache_node`

**1. kmem_cache_cpu**

`kmem_cache_cpu`는 각 CPU별 캐시 상태를 관리한다.

```jsx
struct kmem_cache_cpu {
    void **freelist;
    struct slab *slab;
    struct slab *partial;
    ...
};
```

여기에는 다음과 같은 정보가 포함된다.

- `c->slab`: 현재 CPU에서 사용하는 Active Slab
- `c->partial`: CPU별 Partial Slab List
- `c->freelist`: Active Slab 내부에서 사용하는 CPU별 Lockless Freelist

여기서 Lockless Freelist는 별도의 잠금 없이 객체를 빠르게 할당하거나 해제하기 위해 사용하는 프리리스트이다.

1. **kmem_cache_node**

```jsx
struct kmem_cache_node {
    struct list_head partial;
    ...
};
```

`kmem_cache_node`는 각 NUMA 노드의 캐시 상태를 관리한다.

대표적으로 `n->partial`을 유지한다.

이 리스트에는 여러 CPU에 공급할 수 있는 Partial Slab들이 저장된다.

CPU별 Partial Slab List와 NUMA 노드별 Partial Slab List의 길이는 각각 다음 매개변수의 영향을 받는다.

- `cpu_partial`: Per-CPU Partial Slab 관리 임계값
- `min_partial`: Per-Node Partial Slab 관리 임계값

논문에서 설명하는 모델에서는 이러한 임계값을 초과할 때 리스트가 가득 찬 것으로 간주한다.

마지막으로 논문에서는 하나의 Slab에 포함된 객체의 개수를 `OBJS_PER_SLAB`이라고 정의한다.

`OBJS_PER_SLAB`은 객체 크기에 따라 달라진다.

객체 크기가 Slab의 크기, 즉 하나의 Slab을 구성하는 페이지 수를 결정하는 데 영향을 미치기 때문이다.

![image.png](image%205.png)

### Active Slab과 Freelist

![image.png](image%206.png)

리눅스 커널의 SLUB Allocator는 메모리를 효율적으로 관리하기 위해 여러 객체를 하나의 Slab에 저장하고, 해제된 객체를 재사용할 수 있도록 관리한다. 여기서 Slab은 하나 이상의 메모리 페이지를 동일한 크기의 객체 슬롯으로 나눈 메모리 관리 단위이다. SLUB Allocator는 객체를 할당할 때마다 새로운 페이지를 요청하는 대신, 기존 Slab에 남아 있는 빈 객체 슬롯을 우선적으로 사용한다.

SLUB Allocator는 이러한 객체들을 효율적으로 관리하기 위해 CPU별 프리리스트와 Partial Slab List를 유지한다. Figure 1의 상단에 표시된 Active Slab은 현재 CPU가 객체를 할당하는 데 사용하고 있는 Slab을 의미한다. 이 Active Slab에는 사용 중인 객체와 해제된 객체가 함께 존재할 수 있으며, 해제된 객체들은 프리리스트를 통해 연결된다. `c->freelist`는 현재 CPU가 빠르게 객체를 할당할 수 있도록 관리하는 Lockless Freelist이며, Active Slab 자체에도 별도의 프리리스트가 존재한다. 예를 들어 사용 가능한 객체 A, B, C가 프리리스트에 연결되어 있다면, 새로운 객체 할당 요청이 발생했을 때 가장 앞에 있는 객체부터 순차적으로 가져와 사용할 수 있다. 반대로 객체가 해제되면 해당 객체는 조건에 따라 프리리스트에 다시 연결되어 이후 할당 요청에서 재사용될 수 있다.

Slab은 내부 객체들의 할당 상태에 따라 Full Slab, Partial Slab, Empty Slab으로 구분된다. Full Slab은 모든 객체 슬롯이 할당된 상태이고, Partial Slab은 할당된 객체와 해제된 객체가 함께 존재하는 상태이며, Empty Slab은 모든 객체가 해제된 상태를 의미한다. SLUB Allocator는 객체를 재사용하기 위해 Partial Slab을 별도의 목록으로 관리한다. Figure 1의 `c->partial`은 CPU별 Partial Slab List를 나타내며, `n->partial`은 NUMA 노드별 Partial Slab List를 나타낸다. 현재 Active Slab에서 더 이상 객체를 할당할 수 없으면 SLUB Allocator는 이러한 Partial Slab List에서 사용 가능한 Slab을 찾아 새로운 Active Slab으로 전환한다. 이처럼 여러 단계의 프리리스트와 Partial Slab List를 사용하는 이유는 Page Allocator에 새로운 페이지를 요청하는 횟수를 줄이고 객체 할당 성능을 높이기 위해서이다.

한편 SLUB Allocator가 관리하는 객체 캐시는 Dedicated Cache와 Generic Cache로 구분된다. Dedicated Cache는 `task_struct`, `inode`와 같이 특정 커널 객체를 위해 생성된 전용 캐시이며, Generic Cache는 일반적인 크기의 메모리 할당 요청을 처리하는 캐시로 `kmalloc-64`, `kmalloc-128`, `kmalloc-256` 등이 대표적이다. 이러한 캐시는 커널 설정과 객체 특성에 따라 병합되거나 분리될 수 있다. 예를 들어 메모리 사용량을 추적하는 기능이 활성화된 환경에서는 일부 객체가 기존 `kmalloc-*` 캐시가 아닌 `kmalloc-cg-*` 캐시에 할당된다. 이처럼 캐시가 분리되면 서로 다른 캐시에 속한 객체들이 같은 객체 슬롯을 직접 재사용하기 어려워지므로, 기존의 Same-Cache 방식의 익스플로잇에는 제약이 발생한다. 그러나 캐시가 분리되어 있더라도 SLUB Allocator가 사용하는 페이지들은 하위 계층인 Page Allocator를 통해 반환되고 재할당될 수 있기 때문에, 이러한 페이지 재사용 특성을 이용하는 Cross-Cache Attack은 여전히 가능하다.

![image.png](image%207.png)

Figure 2는 SLUB Allocator가 객체를 할당하고 해제하는 과정을 보여준다. 먼저 객체 할당 요청이 발생하면 SLUB Allocator는 현재 CPU의 `c->freelist`를 확인하여 사용 가능한 객체가 있는지 검사한다. 해당 프리리스트에 객체가 존재하면 이를 즉시 반환하며, 객체가 없다면 현재 Active Slab의 프리리스트를 확인한다. 여기에도 사용 가능한 객체가 없다면 CPU별 Partial Slab List인 `c->partial`에서 새로운 Slab을 가져온다. CPU별 목록에도 사용할 수 있는 Slab이 없다면 NUMA 노드별 Partial Slab List인 `n->partial`을 확인한다. 마지막으로 이러한 목록에서도 사용 가능한 Slab을 찾지 못한 경우에는 Page Allocator로부터 새로운 페이지를 할당받아 Slab을 생성한다. 따라서 SLUB Allocator는 기존에 확보한 객체와 Slab을 최대한 재사용한 뒤, 필요한 경우에만 Page Allocator에 새로운 페이지를 요청하는 구조로 동작한다.

객체 해제 과정에서는 객체가 속한 Slab의 상태에 따라 처리 경로가 달라진다. 예를 들어 커널에서 `kfree(ptr)`를 호출하면 해당 객체는 해제되지만, 객체가 속한 Slab 전체가 즉시 Page Allocator로 반환되는 것은 아니다. 해제된 객체는 상황에 따라 CPU별 프리리스트 또는 해당 Slab의 프리리스트에 다시 연결된다. 만약 모든 객체가 할당되어 있던 Full Slab에서 객체 하나가 해제된다면, 해당 Slab은 사용 가능한 객체 슬롯이 생기면서 Partial Slab으로 전환된다. 이때 SLUB Allocator는 해당 Slab을 CPU별 Partial Slab List에 보관하여 이후 객체 할당에서 재사용할 수 있도록 한다. CPU별 Partial Slab List가 관리 임계값에 도달하면 일부 Slab은 NUMA 노드별 Partial Slab List로 이동할 수 있다.

이후 Slab에 남아 있던 객체들이 모두 해제되면 해당 Slab은 Empty Slab이 된다. 그러나 Empty Slab이 되었다고 해서 반드시 즉시 Page Allocator로 반환되는 것은 아니다. SLUB Allocator는 향후 객체 할당 요청에 대비해 일정 수의 Slab을 유지할 수 있으며, Slab의 실제 반환 여부는 CPU별 Partial Slab List와 NUMA 노드별 Partial Slab List의 상태, 그리고 `cpu_partial`과 `min_partial` 등의 관리 조건에 영향을 받는다. Figure 2 오른쪽 하단의 `Discard the slab`은 이러한 조건에 따라 Slab이 실제로 폐기되는 경로를 나타낸다. 이 단계에 도달하면 Slab을 구성하던 페이지들이 Page Allocator로 반환되어 다른 메모리 할당 요청에서 재사용될 수 있다.

이러한 객체 해제와 페이지 반환의 차이는 Cross-Cache Attack을 이해하는 데 가장 중요한 개념이다. 객체 하나가 해제된 상태와 Slab 내부의 모든 객체가 해제된 상태, 그리고 Slab 자체가 폐기되어 Page Allocator로 반환된 상태는 서로 구분해야 한다. 특히 UAF 취약점이 존재하는 객체가 해제되더라도 해당 Slab이 여전히 기존 캐시에 속해 있다면, 다른 캐시의 객체가 그 메모리를 직접 재사용하기는 어렵다. 따라서 Cross-Cache Attack에서는 취약한 객체가 포함된 Slab을 비우는 것뿐 아니라, 해당 Slab이 실제로 Page Allocator에 반환되도록 하는 과정이 필요하다. 이 과정을 Recycling이라고 하며, 이후 다른 캐시에서 객체를 할당하여 반환된 페이지를 다시 확보하는 과정을 Reclaiming이라고 한다. 즉, Cross-Cache Attack은 SLUB Allocator의 객체 관리 구조와 Page Allocator의 페이지 재사용 메커니즘을 함께 이용하여 서로 다른 캐시 사이의 메모리 재사용을 가능하게 하는 익스플로잇 기법이다.

![image.png](image%208.png)

- Cache A: UAF 취약점이 발생한 객체가 속한 캐시
- Cache B: 공격자가 UAF 객체의 메모리에 배치하려는 새로운 객체가 속한 캐시

Cross-Cache Attack은 리눅스 커널의 SLUB Allocator와 Page Allocator 사이에서 발생하는 메모리 재사용 특성을 이용하여, 서로 다른 캐시에 속한 객체들이 동일한 메모리 영역을 사용하도록 유도하는 익스플로잇 기법이다. 앞서 살펴본 것처럼 SLUB Allocator는 객체를 효율적으로 관리하기 위해 여러 객체를 하나의 Slab에 저장하며, Slab 내부의 객체가 모두 해제되더라도 해당 Slab을 즉시 Page Allocator로 반환하지 않을 수 있다. 그러나 일정한 조건을 만족하면 Slab이 폐기되고, 이를 구성하던 페이지가 Page Allocator로 반환된다. 이후 다른 캐시에서 새로운 Slab을 생성할 때 반환된 페이지를 다시 할당받을 수 있는데, Cross-Cache Attack은 이러한 메모리 재사용 과정을 활용한다.

Figure 3은 Use-After-Free(UAF) 취약점을 이용한 Cross-Cache Attack의 동작 과정을 보여준다. 먼저 Cache A에 속한 Slab에는 여러 객체가 할당되어 있으며, 그중 빨간색 테두리로 표시된 객체에서 UAF 취약점이 발생한 상태를 가정한다. 해당 객체는 이미 해제되었지만 커널 내부에는 여전히 객체의 메모리 주소를 가리키는 참조가 남아 있다. 이처럼 해제된 메모리를 계속 가리키는 참조를 Dangling Reference라고 한다. 그러나 UAF가 발생했다고 해서 공격자가 원하는 다른 종류의 객체를 해당 위치에 즉시 할당할 수 있는 것은 아니다. 해당 메모리는 여전히 Cache A의 Slab에 속해 있으며, 같은 Slab에 존재하는 다른 객체들도 사용 중일 수 있기 때문이다.

따라서 공격자는 먼저 취약 객체와 동일한 Slab에 존재하는 다른 객체들을 해제하여 Slab을 비우는 과정을 수행한다. Figure 3에서 `ptr1`과 `ptr2`를 해제하는 과정이 이에 해당한다. 이 객체들이 해제되어 Slab 내부에 더 이상 할당된 객체가 존재하지 않으면 해당 Slab은 Empty Slab 상태가 된다. 하지만 앞서 설명한 것처럼 Empty Slab이 되었다고 해서 반드시 Page Allocator로 반환되는 것은 아니다. SLUB Allocator는 메모리 할당 성능을 높이기 위해 사용하지 않는 Slab을 재사용 목적으로 유지할 수 있기 때문이다. 따라서 Cross-Cache Attack에서는 Slab 내부의 객체를 모두 해제하는 것뿐 아니라, 해당 Slab이 실제로 폐기되어 Page Allocator로 반환되도록 하는 과정이 필요하다.

이 과정을 Recycling이라고 한다. Recycling은 UAF 취약점이 존재하는 객체를 포함한 Slab을 SLUB Allocator에서 제거하고, 해당 Slab을 구성하던 페이지를 Page Allocator에 반환하는 단계이다. Figure 3의 `recycling (SLUB → page)`가 이를 나타낸다. Recycling이 성공하면 기존에 Cache A에서 사용하던 페이지는 더 이상 Cache A의 Slab으로 유지되지 않으며, 다른 메모리 할당 요청에 사용될 수 있는 상태가 된다. 이때 Page Allocator는 Buddy Allocator와 PCP Allocator의 프리리스트를 통해 반환된 페이지들을 관리한다. 이러한 프리리스트는 LIFO(Last-In-First-Out) 특성을 가지므로 최근에 반환된 페이지가 다시 할당될 가능성을 제공한다. 다만 실제 페이지 재할당은 다른 메모리 요청이나 CPU, NUMA 노드, 페이지 Order 등의 영향을 받으므로 특정 페이지가 반드시 재사용된다고 보장할 수는 없다.

Recycling 이후에는 Reclaiming 단계가 진행된다. Reclaiming은 다른 캐시에서 새로운 객체들을 할당하여 앞서 반환된 페이지를 다시 확보하는 과정이다. Figure 3에서는 Cache B에서 여러 객체를 할당하는 상황을 나타낸다. Cache B에서 사용할 수 있는 객체 슬롯이 부족하여 새로운 Slab이 필요해지면, SLUB Allocator는 Page Allocator에 페이지를 요청한다. 이때 Cache A가 Recycling 과정에서 반환했던 페이지를 Cache B가 다시 할당받을 수 있다. 이러한 재할당이 성공하면 과거 Cache A의 객체가 사용하던 메모리 영역을 이제 Cache B의 객체가 사용하게 된다. 그러나 기존 UAF 취약점에서 발생한 Dangling Reference는 여전히 과거 객체의 메모리 위치를 가리키고 있으므로, 해당 위치에 Cache B의 객체가 배치된다면 기존 참조를 통해 새로운 객체에 접근할 수 있는 상황이 발생한다. 다만 동일한 페이지를 재사용하더라도 객체의 크기와 배치가 달라질 수 있으므로, 실제로 원하는 객체가 UAF 참조와 겹치는지는 별도로 고려해야 한다.

이러한 Cross-Cache Attack이 중요한 이유는 기존의 Same-Cache 방식에서 발생하는 캐시 분리 문제를 극복할 수 있기 때문이다. 일반적인 Same-Cache 재할당에서는 해제된 객체의 메모리 슬롯을 동일한 캐시에 속한 다른 객체가 재사용하도록 유도한다. 그러나 현대 리눅스 커널에서는 Dedicated Cache, `kmalloc-cg-*` 등의 캐시 분리 메커니즘이 존재하며, 이러한 구조는 서로 다른 캐시에 속한 객체들이 동일한 객체 슬롯을 직접 재사용하기 어렵게 만든다. 반면 Cross-Cache Attack은 객체를 관리하는 SLUB Allocator보다 하위 계층에 존재하는 Page Allocator의 페이지 재사용 메커니즘을 활용한다. 따라서 객체 수준에서 서로 다른 캐시로 분리되어 있더라도, 기존 Slab의 페이지가 반환된 후 다른 캐시에서 재할당되는 과정을 통해 캐시 간 메모리 재사용이 가능해진다.

결과적으로 Cross-Cache Attack은 Recycling과 Reclaiming이라는 두 단계로 구성된다. Recycling은 UAF 취약점이 존재하는 Slab을 Page Allocator로 반환하는 과정이며, Reclaiming은 반환된 페이지를 다른 캐시의 객체가 다시 사용하도록 하는 과정이다. 이 두 단계가 성공적으로 수행되면 기존 UAF 취약점에서 발생한 Dangling Reference가 다른 캐시에 속한 객체의 메모리와 겹칠 수 있으며, 이를 통해 기존 Same-Cache 방식에서는 활용하기 어려웠던 객체들도 익스플로잇 대상으로 사용할 가능성이 생긴다. 다만 Cross-Cache Attack의 성공 여부는 Slab이 실제로 반환되는 조건, 페이지 재할당 순서, 객체 크기 및 시스템의 메모리 할당 상태 등에 따라 달라진다. 따라서 CROSS-X 논문은 이러한 불확실성을 줄이고, Recycling과 Reclaiming을 안정적으로 수행할 수 있는 방법을 체계적으로 분석하는 것을 주요 연구 목표로 삼는다.

## Technical Overview & Challenges

![image.png](image%209.png)

Figure 4에 나타난 CVE-2022-2585 [47]는 실제로 발견된 Use-After-Free(UAF) 취약점으로, 기존에는 객체 기반(Object-Based) 익스플로잇 기법으로 활용하기 어렵다고 여겨져 Page Spraying 기법이 필요했던 취약점이다.

사용자가 CPU Timer를 생성하면, 내부에 `cpu_timer` 구조체를 포함하는 `k_itimer` 객체가 `posix_timers_cache`라는 전용 캐시(Dedicated Cache)에 할당된다(①). 이후 사용자는 타이머를 활성화(Arm)할 수 있으며, 이 과정에서 `cpu_timer`가 Firing List에 삽입된다(②).

정상적인 동작에서는 프로세스 정리(Cleanup) 과정에서 Firing List가 비워지고, 관련된 모든 타이머 객체가 해제되어야 한다(③). 그러나 특정 버그로 인해 리더 스레드가 아닌 스레드(Non-Leader Thread)가 `execve()`를 호출하면, 이미 해제된 타이머 객체가 Firing List에 남아 있는 문제가 발생한다. 이로 인해 UAF 상태가 만들어진다(④).

이러한 취약점은 `exit`를 호출하여 `cpu_timer`를 리스트에서 제거하는 과정이나, 설정된 시간이 경과하여 타이머가 실제로 동작할 때 트리거될 수 있다.

![image.png](image%2010.png)

Figure 5에 나타난 것처럼, 본 연구의 익스플로잇은 연속된 두 번의 Cross-Cache Attack을 통해 권한 상승(Privilege Escalation)을 달성한다.

연구진은 `kmalloc-cg-256` 캐시에 속한 `msg_msg` 객체를 재할당 대상(Target Object)으로 선정하였다. 그 이유는 `msg_msg`가 강력한 OOB(Out-of-Bounds) 읽기 기능을 제공할 수 있기 때문이다 [35]. 구체적으로 메시지 길이를 나타내는 `m_ts` 필드를 손상시키면 정상적인 메시지 경계를 벗어나는 메모리 읽기가 가능해진다.

먼저 취약 객체를 할당한 스레드를 종료하여 UAF를 트리거한다. 이때 `cpu_timer`가 연결 리스트에서 제거되는 과정에서 자신의 주소를 자신의 메모리 영역에 기록하게 된다. 이후 `msg_msg` 객체를 통해 해당 주소를 유출함으로써 Physmap 주소를 획득한다(Figure 5a~5d).

이렇게 유출한 주소를 이용해 페이로드를 구성한 뒤 UAF를 다시 트리거한다. 이를 통해 가짜 `msg_msg` 객체를 생성하고, `shmid_kernel` 객체를 이용하여 KASLR 주소를 유출한다(Figure 5e~5h).

마지막으로 Unlinking Attack [39]을 수행하여 `modprobe_path`를 손상시킴으로써 권한 상승을 달성한다.

관심 있는 독자들을 위해 연구진은 전체 익스플로잇 코드를 온라인에 공개하였다 [12].

Figure 5는 CVE-2022-2585를 이용한 전체 익스플로잇 과정을 보여준다.

아래첨자 \(x\)와 \(y\)는 각각 취약 Slab의 번호와 해당 Slab 내부의 객체 슬롯 번호를 나타낸다. 예를 들어 \(T_{12}\)는 첫 번째 취약 Slab의 두 번째 슬롯에 존재하는 객체를 의미한다.

그림에서 노란색 객체는 정보 유출에 사용되는 객체를, 빨간색 객체는 공격자가 의도적으로 기록한 악성 페이로드를 나타낸다.

첫 번째 Cross-Cache Attack

(a) 취약 Slab을 객체로 채운다. 이때 \(T_{12}\)가 UAF 취약점이 존재하는 객체이다.

(b) 취약 Slab을 폐기하여 Recycling을 수행한다.

(c) 해당 Slab을 다른 캐시의 객체로 Reclaiming한다. 이 과정에서도 \(M_{12}\)를 가리키는 Dangling Reference는 유지된다.

(d) UAF를 트리거하여 `cpu_timer` 구조체 C가 자신의 주소를 자신의 메모리 영역에 기록하도록 한다. 이후 \(M_{12}\)를 이용해 해당 주소를 읽어 Physmap 주소를 유출한다.

두 번째 Cross-Cache Attack

(e) 두 번째 취약 Slab을 객체로 채운다. 이때 \(T_{22}\)가 취약 객체이다.

(f) Recycling과 Reclaiming을 다시 수행한 뒤, \(M_{22}\)를 이용하여 C의 메모리 영역에 페이로드를 기록한다.

(g) UAF를 트리거하여 \(M_{11}\)의 위치에 가짜 `msg_msg` 객체를 생성한다. 이후 \(M_{11}\)을 이용해 해당 객체의 `m_ts` 필드를 조작한다.

(h) \(M_{23}\)과 \(M_{24}\)를 `shmid_kernel` 객체인 S로 대체한다. 이후 \(M_{11}\)의 Out-of-Bounds Read를 이용하여 KASLR 주소를 유출한다.

Figure 5에서는 설명을 단순화하기 위해 (h) 단계 이후 수행되는 Unlinking Attack 과정은 생략하였다.

§3.1의 사례는 Cross-Cache Attack의 효과를 보여준다. 전용 캐시(Dedicated Cache)에 존재하는 단일 UAF 취약점만으로도 전체 익스플로잇 체인을 구성할 수 있음을 입증한 것이다.

이러한 실제 익스플로잇에서는 주소 유출(Address Leakage)이나 Unlinking Attack과 같은 핵심 공격 기능을 활용하기 위해 재할당 대상 객체(Target Object)가 취약 객체(Vulnerable Object)와 동일한 메모리 위치에 겹치도록 배치해야 한다.

따라서 익스플로잇의 안정성은 객체의 Recycling과 Reclaiming이 성공적으로 이루어지는지에 크게 의존한다.

그러나 여기서 중요한 질문이 하나 발생한다.

과연 이 과정은 생각만큼 간단하게 수행될 수 있는가?

앞서 살펴본 사례처럼 하나의 익스플로잇에서 Recycling과 Reclaiming을 여러 차례 반복해야 하는 경우가 많다. 이러한 과정이 불안정하다면 전체 익스플로잇의 성공률도 크게 감소할 수 있다.

이 문제를 해결하기 위해 본 연구에서는 다음 두 가지 핵심 요소를 분석한다.

1. 취약 Slab의 안정적인 Recycling
2. Cross-Cache Attack에 적합한 Target Object 식별

### 안정적인 Recycling (Reliable Recycling)

취약 Slab의 Recycling을 수행하려면 SLUB Allocator에서 해당 Slab을 실제로 폐기하는 코드 경로에 도달해야 한다.

기존 연구와 공개된 익스플로잇들은 이 문제를 해결하기 위해 다양한 방법을 제안해 왔다.

그러나 연구진의 분석 결과, 이러한 방법들은 항상 효과적인 것은 아니었으며 특정한 상황에서만 적용할 수 있는 한계가 존재했다.

예를 들어 Guo 등의 연구 [21]에서는 취약 Slab에 포함된 모든 객체를 해제하면 해당 Slab이 Recycling될 수 있다고 제안하였다.

하지만 Figure 2에서 확인할 수 있듯이, Per-CPU Partial Slab List나 Per-Node Partial Slab List가 가득 차 있지 않은 경우에는 이러한 방법이 실패할 수 있다.

이는 SLUB Allocator가 모든 객체가 해제된 Slab이라도 즉시 Page Allocator로 반환하지 않고, 향후 재사용을 위해 내부 목록에 유지할 수 있기 때문이다.

따라서 객체를 모두 해제하는 것만으로는 Slab의 Recycling을 보장할 수 없다.

§4에서는 기존 공개 익스플로잇들을 분석하여 서로 다른 접근 방식으로 Recycling을 유도하는 방법들을 살펴본다.

이러한 분석에서 얻은 결과를 바탕으로 다양한 환경에서도 높은 안정성을 제공할 수 있는 개선된 전략을 제안한다.

## Public Exploits Review

그림에서 빨간색 Slab은 UAF 취약 객체가 포함된 Vulnerable Slab을 의미합니다. 각 전략을 살펴보겠습니다.

### 1. Naïve — 단순 대량 할당·해제

![image.png](image%2011.png)

그림 6의 a는 단순한 방법이다. 

공격자는 취약 객체 주변에 많은 객체를 할당한 다음, 이를 대량으로 해제하여 취약 Slab이 Page Allocator로 반환되기를 기대합니다. 그림에는 `100 (?) × slabs`, `300 (?) × slabs`라는 표현이 있습니다. 이는 할당할 Slab의 수가 정확한 공식으로 결정되는 것이 아니라, 시행착오에 따라 정해지는 경우가 많다는 의미입니다.

문제는 SLUB Allocator의 내부 상태를 정확하게 고려하지 않는다는 것입니다.

앞서 Figure 2에서 살펴봤듯이 SLUB는 해제된 Slab을 `c->partial`이나 `n->partial`에 보관할 수 있습니다. 따라서 객체를 대량으로 해제하더라도 취약 Slab이 실제로 폐기된다고 보장할 수 없습니다.

특히 취약 객체를 해제하기 직전에 Per-CPU Partial Slab의 Migration이 발생하면, 예상했던 Slab 위치와 해제 순서가 달라질 수 있습니다. 논문에서는 이러한 불안정성이 잘못된 할당 개수 계산 때문에 발생할 수 있다고 설명합니다. 

핵심 한계: 경험적으로 결정한 할당·해제 개수에 의존하므로 커널 버전이나 메모리 상태가 바뀌면 성공률이 떨어질 수 있습니다.

### 2. Partial Free — 일부 객체를 해제하여 Migration 유도

![image.png](image%2012.png)

그림 6의 b는 Partial Free 전략이다. 이 전략은 CVE-2020-29661 익스플로잇에서 사용되었으며, Naïve보다 체계적인 방법을 제안합니다. 이해를 위해 먼저 Migration이라는 개념을 알아야 합니다.

SLUB에서 Migration은 Per-CPU Partial Slab List에 보관된 Slab을 Per-Node Partial Slab List로 이동시키는 과정입니다. 논문의 단순화된 모델에서는 다음과 같은 흐름이 중요합니다.

![image.png](image%2013.png)

Partial Free 전략은 이러한 Migration이 발생하도록 Slab의 상태를 조정합니다. 먼저 메모리 단편화를 줄이기 위한 Defragmentation을 수행합니다. 이후 `cpu_partial + 1`개에 해당하는 Slab을 할당하고, 취약 객체가 포함된 Slab을 추가로 배치합니다. 다음으로 취약 Slab과 관련된 객체들을 모두 해제하여 해당 Slab을 Per-CPU Partial List에 넣습니다. 그 후 미리 준비한 다른 Slab들에서 객체를 하나씩 해제합니다.

이렇게 하면 Full Slab들이 Partial Slab으로 바뀌면서 `c->partial`에 추가됩니다. Per-CPU Partial List에 보관할 수 있는 Slab 수를 초과하면 Migration이 발생할 수 있습니다. 이 전략의 목적은 취약 Slab을 `n->partial`로 이동시키고, 최종적으로 Page Allocator에 반환되도록 만드는 것입니다.

Partial Free가 중요한 이유는 경험적인 객체 개수 대신 `cpu_partial`을 이용한 일반화 가능한 공식을 최초로 제안했다는 점입니다.

그러나 최신 커널에서는 이 전략이 항상 성공하지 않았습니다. 일부 공개 익스플로잇에서는 기존 공식 대신 `2 × (cpu_partial + 1)`개의 Slab을 할당하는 등 경험적인 수정을 적용하기도 했습니다.

### 3. Interleaving Cores — CPU를 교차 활용하는 방법

그림 6(c)는 여러 CPU를 활용하는 전략입니다. 먼저 CPU0에서 Active Slab을 객체로 채워 Full Slab으로 만듭니다. 이후 CPU Affinity 또는 CPU Pinning을 이용해 작업을 CPU1으로 이동합니다. CPU1에서 앞서 할당했던 객체들을 해제하면, 해당 Slab이 CPU1의 Per-CPU Partial Slab List로 이동할 수 있습니다. 

이 과정을 반복하면서 Partial Slab의 배치를 조정합니다.

이 전략은 한 번에 많은 객체를 할당하기 어려운 환경에서 유용합니다. 예를 들어 시스템 자원 제한 때문에 대규모 Heap Spray가 어려운 경우에 적용할 수 있습니다.

핵심은 Slab의 할당과 해제를 서로 다른 CPU에서 수행하여 Per-CPU Partial List의 상태를 조정한다는 점입니다.

### 4. Timing Side-Channel — 할당 시간으로 Slab 생성 탐지

그림 6(d)는 앞선 세 전략과 접근 방식이 다릅니다.

기존 전략들은 주로 할당과 해제 횟수를 조절했습니다. 반면 Timing Side-Channel은 객체 할당에 걸리는 시간을 관찰합니다. SLUB에서 기존 프리리스트의 객체를 가져오는 작업은 일반적으로 빠르게 완료됩니다. 그러나 새로운 Slab을 생성해야 하는 경우에는 Page Allocator로부터 페이지를 확보하는 등의 추가 작업이 필요하므로 상대적으로 시간이 오래 걸릴 수 있습니다. Pspray는 이러한 시간 차이를 이용하는 SLUB Timing Side-Channel 개념을 제안했습니다.

이후 SLUBStick은 의도적으로 잘못된 인자를 사용해 시스템 콜 내부에서 객체가 할당된 직후 바로 해제되도록 만들었습니다. 이를 통해 다른 작업에 의한 시간 변동을 줄이고 SLUB의 동작과 관련된 시간을 더 정밀하게 측정하려고 했습니다.

그러나 논문은 이 전략에 두 가지 중요한 전제조건이 있다고 지적합니다.

첫째, 객체가 할당된 직후 즉시 해제될 수 있어야 합니다. SLUBStick은 범용 캐시에서 `add_key` 시스템 콜을 활용했지만, 모든 Dedicated Cache의 객체가 이러한 동작을 지원하는 것은 아닙니다.

둘째, 객체 해제가 지연되지 않아야 합니다. RCU나 별도 스레드를 통한 Deferred Free가 발생하면 실제 해제 시점이 늦어지므로 측정 결과가 불안정해질 수 있습니다.

따라서 CROSS-X는 이 두 조건을 만족하는 경우에 한해서 SLUBStick의 시간 측정 기법을 Complete Free 전략과 결합했습니다.

| 전략 | 핵심 아이디어 | 주요 한계 |
| --- | --- | --- |
| Naïve | 대량 할당과 해제 | 경험적인 객체 개수에 의존 |
| Partial Free | `cpu_partial`을 이용해 Migration 유도 | Per-Node Partial List 상태를 충분히 고려하지 않음 |
| Interleaving Cores | CPU를 바꾸며 Partial List 조정 | CPU별 상태 및 실행 환경의 영향을 받음 |
| Timing Side-Channel | 할당 시간으로 Slab 생성 탐지 | 즉시 해제 가능한 객체와 신뢰할 수 있는 타이밍이 필요 |

![image.png](image%2014.png)

- Per-CPU Partial List는 Slab 3개를 보관하는 상태를 가득 찬 것으로 표시합니다.
- Per-Node Partial List는 Slab 5개를 보관하는 상태를 가득 찬 것으로 표시합니다.

| 기호 | 의미 |
| --- | --- |
| N | Per-Node Partial List를 채우기 위해 준비한 Slab |
| C | Per-CPU Partial List의 Migration을 유도하기 위한 Slab |
| E | 취약 객체를 포함하도록 준비한 Slab |
| 빨간 E | 실제로 Recycling하려는 Vulnerable Slab |

### 1. Partial Free의 동작

먼저 Defragmentation을 수행하고, `cpu_partial + 1`개에 해당하는 Slab을 준비합니다.

현재 예시에서는 `cpu_partial = 3`이므로 4개의 Slab을 준비합니다.

논문에서는 이 객체 배열을 C라고 표시합니다.

이후 취약 객체를 포함한 Slab을 추가로 할당합니다. 그림의 E가 바로 그 Slab입니다.

다음으로 E에 포함된 객체들을 모두 해제합니다.

그러면 취약 Slab이 Per-CPU Partial List로 이동합니다.

Figure 7 가운데 왼쪽을 보면 이 상태는 다음과 같습니다.

- Per-CPU Partial List: `1/3`
- Per-Node Partial List: `0/5`

이제 미리 준비한 C Slab들에서 객체를 하나씩 해제합니다.

이 과정에서 Full Slab이 Partial Slab으로 바뀌고, CPU별 Partial List에 추가되면서 Migration이 발생합니다.

그 결과 그림에서는 다음 상태가 됩니다.

- Per-CPU Partial List: `2/3`
- Per-Node Partial List: `3/5`

여기서 중요한 문제가 발생합니다.

Vulnerable Slab인 E가 Per-Node Partial List로 이동했지만, 해당 목록에는 아직 여유 공간이 남아 있습니다. 따라서 E가 Page Allocator로 반환되지 않고 `n->partial`에 계속 보관됩니다. 결국 Partial Free는 Migration 자체는 성공했지만, 실제 Recycling에는 실패한 것입니다.

이것이 연구진이 지적한 기존 Partial Free 전략의 한계입니다.

### 2. Complete Free의 동작

Complete Free의 핵심적인 차이는 취약 Slab을 이동시키기 전에 Per-Node Partial List의 상태까지 고려한다는 점입니다.

기존 Partial Free는 주로 `cpu_partial`을 기준으로 Slab 개수를 계산했습니다.

반면 Complete Free는 `cpu_partial`과 `min_partial`을 함께 고려합니다.

그림의 예시에서는 먼저 N으로 표시된 Slab 6개를 준비합니다.

이는 `min_partial = 5`, `cpu_partial = 3`인 조건에서 Partial List를 채우기 위한 개수입니다.

이후 CPU별 목록의 Migration을 유도할 C Slab 3개를 추가로 준비합니다.

그리고 취약 객체가 포함된 E Slab을 배치합니다.

다음으로 N Slab에서 객체를 하나씩 해제합니다.

이렇게 하면 일부 N Slab이 Per-CPU Partial List에 들어가고, Migration을 통해 Per-Node Partial List에도 배치됩니다.

Figure 7 가운데 오른쪽에서는 이 과정을 거쳐 다음 상태가 만들어집니다.

- Per-CPU Partial List: `3/3`
- Per-Node Partial List: `3/5`

이제 취약 Slab E의 객체들을 해제합니다.

그러면 추가적인 Migration이 발생하면서 Per-Node Partial List가 `5/5`까지 채워집니다. 마지막으로 C Slab들의 객체를 해제하여 다시 Migration을 유도합니다. 이때 취약 Slab E가 이미 가득 찬 Per-Node Partial List로 이동하려는 상황이 만들어집니다. 논문 그림에서는 E가 목록에 유지되지 못하고 `Discard`되는 것으로 나타납니다.

결과적으로 E Slab이 Page Allocator로 반환되어 Recycling이 성공합니다.

| 비교 항목 | Partial Free | Complete Free |
| --- | --- | --- |
| 주요 고려 사항 | `cpu_partial` 중심 | `cpu_partial`과 `min_partial` |
| Migration 유도 | 성공 | 성공 |
| Per-Node List 상태 | `3/5` | `5/5` |
| Vulnerable Slab | 목록에 남음 | Discard됨 |
| Recycling | 실패 | 성공 |

여기서 얻어야 할 핵심적인 통찰은 Migration과 Recycling은 서로 다른 사건이라는 점입니다. 기존 Partial Free는 취약 Slab을 CPU별 Partial List에서 노드별 Partial List로 이동시키는 데 집중했습니다. 그러나 Slab이 노드별 목록으로 이동했다고 해서 Page Allocator에 반환되는 것은 아닙니다.

반면 Complete Free는 노드별 Partial List의 상태까지 조정하여 취약 Slab이 실제로 폐기되는 경로를 유도합니다. 따라서 Complete Free의 개선점은 단순히 더 많은 객체를 할당하고 해제하는 것이 아닙니다.

Slab이 어떤 목록에 존재하며, 언제 Migration과 Discard가 발생하는지를 고려하여 Recycling을 체계적으로 유도한다는 점이 중요합니다.

## Our Approach: Complete Free

| Object Cache | Linux 5.15 | Linux 6.1 |
| --- | --- | --- |
| kmalloc-16 | 30 > 5 | 1 < 5 |
| kmalloc-32 | 30 > 5 | 2 < 5 |
| kmalloc-64 | 30 > 5 | 4 < 5 |
| kmalloc-96 | 30 > 5 | 6 > 5 |
| kmalloc-128 | 30 > 5 | 8 > 5 |
| kmalloc-192 | 30 > 5 | 12 > 5 |
| kmalloc-256 | 13 > 5 | 7 > 5 |
| kmalloc-512 | 13 > 5 | 7 > 5 |
| kmalloc-1024 | 6 > 5 | 3 < 5 |
| kmalloc-2048 | 6 > 5 | 3 < 5 |
| kmalloc-4096 | 2 < 6 | 2 < 6 |

![image.png](image%2015.png)

기존 Partial Free는 주로 `cpu_partial`을 기준으로 Slab 개수를 계산했어.

따라서 CPU별 Partial List에서 Migration을 발생시킬 수는 있었지만, 노드별 Partial List의 상태를 충분히 채우지 못했어. 이 때문에 Figure 7(a)처럼 취약 Slab E가 `n->partial`에 남아 Recycling이 실패했던 거야.

논문에서는 이러한 조건을 갖는 6개 범용 캐시에서 기존 Partial Free가 Recycling 성공률 0%를 기록했다고 설명해. 즉, 기존 알고리즘은 `cpu_partial > min_partial`인 환경에서는 잘 동작했지만, 두 값의 크기 관계가 역전되면 실패하는 구조적인 문제가 있었던 거야.

### Complete Free의 핵심 아이디어

![image.png](image%2016.png)

연구진은 이 문제를 해결하기 위해 Partial Free에 두 단계를 추가했어.

핵심은 취약 Slab E를 해제하기 전에 `n->partial`에 충분한 Slab을 배치하여, E가 Migration될 때 실제로 Discard되도록 만드는 것이야. 이를 위해 Complete Free는 세 종류의 Slab을 사용해.

| 기호 | 역할 |
| --- | --- |
| N | Per-Node Partial List의 상태를 미리 준비 |
| C | 마지막에 Migration을 유도 |
| E | 실제로 Recycling할 취약 Slab |

이제 `cpu_partial=3`, `min_partial=5`라는 Figure 7의 예시를 그대로 따라가 보자.

### Complete Free 알고리즘 6단계

#### Step 1. N Slab 할당

![image.png](image%2017.png)

왜 5개가 아니라 6개일까?

CPU별 Partial List에서는 여러 Slab이 묶여 Migration될 수 있기 때문에, CPU별 임계값인 3의 배수를 기준으로 노드별 임계값 5를 충분히 채울 수 있는 개수를 계산하는 거야.

이 단계는 기존 Slab 상태에 대한 의존성을 줄이기 위한 Defragmentation 역할도 수행해.

#### Step 2. C Slab 할당

다음으로 `cpu_partial`에 해당하는 C Slab을 준비해.

현재 값이 3이므로 C Slab 3개를 준비하는 거야.

이 Slab들은 마지막에 Migration을 유도하는 데 사용돼.

#### Step 3. E Slab 할당

이제 취약 객체가 포함된 E Slab을 준비해.

논문의 알고리즘은 두 개의 Slab에 걸쳐 객체를 할당하고, 그 사이에 취약 객체를 배치하도록 구성되어 있어.

이 단계가 끝나면 N, C, E Slab들이 준비된 상태야.

#### Step 4. N Slab에서 객체 하나씩 해제

이제 Step 1에서 준비한 N Slab들에서 객체를 하나씩 해제해.

그러면 Full Slab이었던 N Slab들이 Partial Slab으로 바뀌면서 CPU별 Partial List로 들어가.

이 과정에서 Migration이 발생하고 일부 N Slab이 노드별 목록으로 이동해.

Figure 7에서는 이 단계가 끝난 뒤 다음 상태가 만들어져.

| 록 | 상태 |
| --- | --- |
| Per-CPU Partial List | 3/3 |
| Per-Node Partial List | 3/5 |

여기까지는 노드별 목록이 완전히 준비된 것은 아니야. 하지만 기존 Partial Free와 달리, 취약 Slab을 해제하기 전에 노드별 목록에 N Slab들을 미리 배치했다는 것이 중요해.

#### Step 5. E Slab의 객체 모두 해제

다음으로 취약 Slab E에 속한 객체들을 해제해. 그러면 E Slab이 Empty 상태가 되고 Partial List에 들어가게 돼. 이 과정에서 추가 Migration이 발생해.

Figure 7에서는 이때 노드별 목록이 다음 상태에 도달해.

![image.png](image%2018.png)

즉, 노드별 Partial List가 논문의 임계 상태에 도달한 거야.

하지만 아직 취약 Slab E가 실제로 폐기된 것은 아니야.

E는 이후 발생할 Migration에서 폐기될 수 있는 위치에 놓인 상태라고 이해하면 돼.

#### Step 6. C Slab에서 객체 하나씩 해제

마지막으로 Step 2에서 준비했던 C Slab에서 객체를 하나씩 해제해.

그러면 C Slab들이 Partial Slab으로 바뀌고 CPU별 Partial List에 추가돼.

이 과정에서 또다시 Migration이 발생해.

그런데 이번에는 이전과 상황이 달라.

이미 Step 5에서 Per-Node Partial List가 임계 상태에 도달했기 때문이야.

따라서 E가 노드별 목록으로 이동하는 과정에서 더 이상 유지되지 않고 Discard돼.

결과적으로 E Slab이 Page Allocator로 반환되고 Recycling이 성공해.

#### SLUBStick + Complete Free

논문에서는 Complete Free를 더 안정적으로 만들기 위해 SLUBStick의 Timing Side-Channel을 결합한 하이브리드 전략도 제안해.

SLUBStick은 새로운 Slab을 생성하는 메모리 할당이 기존 프리리스트에서 객체를 가져오는 할당보다 오래 걸릴 수 있다는 점을 이용해. 이를 통해 객체를 할당하는 동안 예상치 못한 Slab 생성이나 다른 객체의 할당 간섭이 발생했는지 추정할 수 있어.

CROSS-X에서는 Figure 7(b)의 Step 1~3, 즉 N·C·E Slab을 준비하는 과정에 이러한 측정 기법을 적용해.

예를 들어 `OBJS_PER_SLAB`번째 객체를 할당했을 때 새로운 Slab 생성에 해당하는 시간 차이가 관찰되지 않는다면, 예상했던 객체 배치가 이루어지지 않았을 가능성을 의심할 수 있어.

이러한 측정은 예기치 않은 메모리 할당 간섭을 탐지하는 데 도움이 돼.

다만 이 기법은 다음 조건을 만족해야 해.

- 해당 객체를 할당 직후 즉시 해제할 수 있어야 함
- RCU 등으로 인해 객체 해제가 지연되지 않아야 함

이 조건이 충족되는 경우에만 SLUBStick의 시간 측정 기법을 결합했고, 일부 실험 환경에서 Complete Free보다 더 높은 성공률을 얻었다고 설명해.

#### 이 절의 핵심 정리

§4.2에서 연구진은 기존 Partial Free가 최신 커널에서 실패하는 근본 원인이 `cpu_partial`과 `min_partial`의 크기 관계가 역전된 데 있음을 확인했어.

특히 Linux 6.1에서는 여러 캐시의 `cpu_partial`이 감소하면서 기존 공식으로는 Per-Node Partial List를 충분히 채우지 못하는 상황이 발생했지.

Complete Free는 이 문제를 해결하기 위해 `cpu_partial`과 `min_partial`을 모두 고려하여 N Slab의 개수를 계산하고, N과 C Slab의 해제 순서를 조정하여 취약 Slab E가 실제로 Discard되도록 만들었어.

따라서 이 연구의 핵심적인 기여는 단순히 더 많은 메모리를 할당하거나 해제하는 것이 아니라, SLUB Allocator의 내부 Slab 관리 상태를 고려하여 Recycling이 발생하도록 일반화된 전략을 설계했다는 점이야.

논문에서는 Complete Free가 기존 전략들과 달리 실험 대상 캐시 전반에서 안정적으로 동작했으며, 커널 버전과 시스템 부하가 달라지는 환경에서도 높은 성공률을 유지했다고 보고해. 이러한 결과는 이후 §6.1과 §6.3에서 자세히 검증해.

#### 의의

**Slab에 객체가 어떻게 배치되었는지 정확히 알아도, 그 Slab이 Page Allocator로 반환된다는 보장은 없다.**

예를 들어 앞에서 공부한 `cpu_partial=3`, `min_partial=5` 상황을 생각해 보자.

Partial Free는 취약한 Slab을 `per-CPU partial`에서 `per-node partial`로 이동시키는 데 성공하더라도, `per-node partial`에 여유가 있으면 해당 Slab을 그대로 보관하게 돼. 결국 다른 Cache에서 재사용할 수 있는 페이지가 되지 않는 거지.

CROSS-X는 이 문제를 해결하기 위해 Complete Free를 제안했어.

Complete Free는 `cpu_partial`과 `min_partial`의 관계를 고려해 Slab을 배치하고 해제하는 순서를 설계해. 먼저 `per-node partial`이 충분히 채워지도록 만들고, 그다음 취약한 Slab이 이동하는 과정에서 반환되도록 유도하는 거야.

여기서 중요한 것은 단순히 할당 개수를 늘리는 것이 아니라, 왜 기존 알고리즘이 실패했는지 SLUB의 내부 동작으로 설명하고 그에 맞춰 할당·해제 순서를 설계했다.