**0. Introduction**  
xv6내부에서 MLFQ와 Stride scheduling을 결합한 스케줄러를 구현하기 위해 새로운 파일들을 추가하기도, 새로운 변수를 추가하기도, 기존의 파일에 새로운 함수를 정의하기도 하였다. 우선 이와 같이 새롭게 정의한 변수와 함수들에 대해 설명할 것이다. 그리고 나서 `scheduler()` 함수의 알고리즘과, 그 알고리즘을 정당화하기 위한 `test_scheduler`를 실행시켰을 때의 시나리오를 작성해 보도록 하겠다. 

**1. Added Things**  
추가된 것들에는 새로운 파일, 새로 추가한 변수, 새롭게 정의한 함수들이 있다. 순서대로 하나씩 설명하겠다.  

**(1) New Files**  
*  queue.c(.h): 구현한 MLFQ에는 총 3개의 큐가 존재하는데, 그 큐와 관련된 구조체와 함수들이 선언, 정의되어 있다.  
`struct node{struct proc *proc; struct node *next};`:링크드 리스트 기반의 큐  
`struct queue{struct node *front; struct node *back; struct node *cur; int quantum; int allotment; int count};`: `cur`(RR에 의해 선택된 현재 프로세스) / `quantum`(RR에서 한 프로세스당 실행 시간) / `allotment`(다음 level Q로 내려가는 기준) / `count`(노드의 수)  
`void initqueue(struct queue *q; int quant; int allot);`: 큐 초기화  
`void createnode(struct proc *p, struct node *n);`: `n`의 `proc` 변수를 `p`로 설정(동적할당이 불가능해서 지역변수 리턴은 의미가 없기 때문에 두번째 인자를 주소값으로 받아와 직접 값을 변경해 주었음.)  
`void push(struct queue *q, struct node *n}`: `q`에 `n`을 `push`하는 함수  
`struct node *pop(struct queue *q, struct proc *p};`: `q`에서 `p`를 `pop`(일반적인 FIFO방식의 큐가 아닌, 특정 노드를 선택해서 pop하는 방식의 큐)  

*  priqueue.c(.h): Stride scheduling방식은 `pass`값이 가장 작은 `proc`이 가장 높은 우선순위를 갖기 때문에, 우선순위 큐를 활용했다.  
`struct priority_queue{struct proc *heap[NPROC]; int count`: `count`(노드의 수)  
`void init_priqueue(struct priority_queue *pq);`: `pq` 초기화  
`void pq_push(struct priority_queue *pq, struct proc *p);`: `pq`에 `p`를 `push`  
`struct proc *pq_pop(struct priority_queue *pq);`: `pq`에서 `pop`  
`struct proc *pq_select_pop(struct priority_queue *pq, int pid);`: `pq`에서 프로세스 id가 `pid`와 같은 프로세스 `pop`  

*  mlfq.c(.h): mlfq의 구현을 위한 구조체 및 함수들이 선언, 정의되어 있다.  
`struct mlfq{struct queue *hqueue; struct queue *mqueue; struct queue *lqueue; int totalticks};`: `hqueue`, `mqueue`, `lqueue`(우선순위가 높은 큐 부터 낮은 큐 까지를 의미) / `totalticks`(boost up을 위한 전체 tick값 저장)  
`void initmlfq(struct mlfq *mlfq, struct queue *h, struct queue *m, struct queue *l);`: `mlfq` 초기화  
 
**(2) New Variables**  
*  proc.h: proc 구조체에 새로운 멤버 변수들을 추가하였다.
`struct proc{...; int tick; int mlfq_level; float pass; float stride; float ticket; int is_mlfq};`: `tick`(scheduler에 의해 선택된 횟수. `quantum`, `allotment`값과 함께 사용된다.) / `pass`(stride scheduling에서의 pass value) / `stride`(stride scheduling에서의 stride) / `ticket`(stride scheduling에서의 ticket) / `is_mlfq`(Milestone1에서 mlfq를 프로세스로 취급한다고 했는데, 이를 실제 프로세스와 구별하기 위한 변수.)  

*  param.h  
`#define LNUM 12000`: `stride = LNUM/ticket` 공식에서 사용된다.  

*  proc.c: 전역변수들을 몇 개 추가하였다.  
`struct mlfq mlfqueue`: mlfq    
`struct queue high_queue`: mlfq내에서 우선순위가 가장 높은 큐    
`struct queue mid_queue`:mlfq내에서 우선순위가 중간인 큐  
`struct queue low_queue`: mlfq내에서 우선순위가 가장 낮은 큐  
`struct node node[NPROC]`:allocproc 함수에서 프로세스가 할당될 때 각 프로세스들을 담을 노드들의 배열  
`int index`: 위의 배열에서 몇 번째 인덱스를 이용할 지 저장하는 변수(`allocproc`에서 선택된 `ptable`의 인덱스와 같다.)  
`struct proc mlfq_proc`: stride scheduling을 위해 mlfq를 하나의 프로세스로 취급  
`struct prioirty_queue priqueue`: 우선순위 큐  

*  xv6 커널 내에서는 동적할당을 이용할 수 없었기 때문에, proc.c 내의 여러 함수에서 공유해야하는 변수들은 전역변수로 설정하였다.  

**(3) New Functions**  
proc.c내에서 몇몇 함수들을 새롭게 정의하기도 하고, 기존의 함수들을 수정하기도 하였다. 하나씩 차례로 설명하도록 하겠다.  

*  `int getlev(void);`: 현재 프로세스의 `mlfq_level`을 리턴하는 system call  
*  `int set_cpu_share(int share);`: `mlfq`로부터 나와 stride scheduling의 관리를 받으며 `share`(%)만큼의 cpu점유율을 보장해주는 system call  
*  `int chkquant(struct queue *q);`: 프로세스 실행 후 `tick`값과 현재 속한 큐의 `quantum`값을 비교하여 큐의 `cur` 멤버 변수를 설정하는 함수. cur이 변경되었으면 1, 아니면 0을 리턴   
*  `int chkallot(struct queue *now, struct queue *low);`: 프로세스 실행 후 `tick`값과 현재 속한 큐의 `allotment`값을 비교하여 `now`에서 `low`로 level을 낮춰주는 함수. level이 낮아졌으면 1, 아니면 0을 리턴  
*  `int chkboost(void);`: `totalticks`의 값이 100이 됐는지 체크하여 전체 프로세스를 `hqueue`로 올려주는 함수. 올려줬으면 1, 아니면 0을 리턴  
*  `void init_mproc(void);`: mlfq process(stride scheduling에 의해 프로세스로 취급당함)의 여러 멤버변수들을 초기화하는 함수. `pid`는 -1, `ticket`은 100, `is_mlfq`는 1로 설정하였다.  
*  `void stride_scheduling(void);`: stride scheduling 알고리즘을 구현. `scheduler()`내에서 call된다. 무한반복문을 돌며 pop, context switch, push를 반복한다. 단 `is_mlfq`값이 1인 프로세스가 pop된 경우에는 `return ;`을 통해 scheduler함수로 돌아간다. 자세한 설명은 '**2. Algorithm**'에서 하도록 하겠다.
  
지금까지 새롭게 추가된 함수에 대한 설명을 마쳤다. 이제부터는 기존의 함수들에서 수정한 부분에 대해 설명하도록 하겠다.  
*  `void userinit(void);`: `userinit` 함수는 `allocproc`을 call하여 프로세스를 할당 받고, 가상메모리와 trap frame을 세팅한 뒤 프로세스의 `state`를 `RUNNABLE`로 바꾼다. 우선 가장 첫(pid=1) 프로세스가 생성되는 함수이기 때문에, `mlfq`과 `hqueue`, `mqueue`, `lqueue를` 초기화하는 코드를 추가하였다. 또 `state`를 `RUNNABLE`로 바꾼 뒤에 해당 프로세스를 `hqueue`에 push하는 코드를 추가하였다. `mlfq`에서 새로 추가된 프로세스는 우선순위가 가장 높은 큐에 들어가기 때문이다.  
*  `static struct proc *allocproc(void);`: `allocproc`함수는 `ptable`에서 `state`가 `UNUSED`인 프로세스를 찾아 새로운 프로세스를 할당하는데, UNUSED 프로세스를 찾는 반복문에서 전역변수인 index를 설정해준다. 혼선이 없게 하기 위해 ptable의 인덱스와 `node`배열의 인덱스를 맞춰주었고, 이 과정을 `allocproc`에 추가해 주었다.  
*  `int fork(void);`: `fork` 함수는 `allocproc`함수를 call하여 프로세스를 할당한 뒤 caller의 `state`를 복사하고 `userinit`과 마찬가지로 새 프로세스의 `state`를 `RUNNABLE`로 변경해준다. 여기서 해당 프로세스를 `hqueue`에 push하는 코드를 추가하였다.  
*  `int wait(void);`: `wait`함수는 `fork`를 통해 생성한 자식 프로세스가 종료될 때까지 기다리는 역할을 수행한다. 자식프로세스는 `exit`을 호출하면 자신의 `state`를 `ZOMBIE`로 변경하고, 부모 프로세스는 `wait`내에서 자식 프로세스중 `ZOMBIE`가 된 프로세스를 탐색한다. 발견하면 커널스택과 메모리를 해제하고 `state`를 `UNUSED`로 변경하는데, 여기서 각 프로세스가 존재하던 queue에서 pop해주는 과정을 추가하였다. 이 프로세스들은 더이상 스케줄링의 대상이 아니기 때문이다.  

**2. Algorithm**  
위에서는 `void scheduler(void);`함수에 대한 설명은 하지 않았다. 이제부터는 이 스케줄러 함수의 알고리즘을 설명하도록 하겠다. MLFQ 구현 -> stride scheduling과의 결합 순으로 설명할 예정이다.  
스케줄러 함수는 가장 큰 for문(`for(;;)`)과 내부에 3개의 for문으로 이루어져 있다. 스케줄러 함수는 리턴을 하지 않기 때문에 무한반복 for문이 가장 바깥에 존재한다. 그리고 3개의 for문은 각각 `hqueue`, `mqueue`, `lqueue`를 RR방식으로 순회한다. 또, 첫 두개의 for문이 끝나면 조건문이 하나씩 있는데, 각 조건문은 아래로 내려갈지(더 낮은 level 큐를 순회할지) or 맨 위로 올라갈지(`hqueue`를 순회할지)를 결정한다. 전체적인 구조는 이러하고, 각 for문과 조건문에 대해 설명하도록 하겠다.  

*  First `for` Statement  
`hqueue`를 처음부터 순회하여 `state`가 `RUNNABLE`인 프로세스를 탐색한다. 여기서 둘로 나뉘게 된다.  
(a) 하나라도 `RUNNABLE`을 찾은 경우 -> 지역변수 `all_unrunnable`을 0으로 설정하고 `hqueue->cur`을 선택된 프로세스로 설정. context switch한 뒤 `chkboost`, `chkallot`, `chkquant`함수를 call.  
(b) `RUNNABLE`이 하나도 없는 경우 -> `all_unrunnable`이 1인 상태로 for문을 벗어남.  
이 for문을 돌고 빠져나오면, 조건문을 만나게 된다. 이 조건문은 (a)경우 이면서, 큐에 프로세스는 존재하는 경우에 `continue;`를 한다. 즉, `hqueue`에 `RUNNABLE`인 프로세스가 남아있을 확률이 높기 때문에 다시 올라가서 순회하는 것이다. 반면 순회하였을 때 모든 프로세스가 `RUNNABLE`이 아니거나 큐에 프로세스가 하나도 남아있지 않은 경우에는 아래로 내려가 `mqueue`를 순회한다. 

*  Second `for` Statement  
`mqueue`를 `cur`부터 순회하기 시작하는데, 이는 첫 번째 for문과의 차이점이다. 두, 세번째 for문은 `RUNNABLE`인 프로세스를 하나 발견할 때 마다 `cur`값을 해당 프로세스로 변경하고 context switch를 한 뒤 `break` 한다.(세부적인 부분은 생략하였다. 코드 참조) 한 프로세스를 돌린 뒤에는 다시 `hqueue`로 올라가서 탐색해봐야 하기 때문이다. 하지만 항상 그렇지는 않다. `break`한 뒤 if문에서 `mqueue`에서 `RUNNABLE`이 하나도 없거나 큐에 프로세스가 하나도 없는 경우에는 `lqueue`까지 내려가게 된다. `cur`값은 `chkquant`(`break`전에 호출)에서도 변경되는데, 다음에 다시 이 두 번째 for문으로 왔을 때 `cur`에 저장된 프로세스를 보고 실행하게 되면 공평하게 RR을 구현할 수 있게 된다. 첫번째 for문처럼 맨 앞에서부터 순회하게 되면 앞쪽에 있는 프로세스만 편중되어 실행되기 때문이다. 하지만 첫 for문은 `break` 없이 항상 처음부터 끝까지 순회하므로 `front`부터 탐색해도 무방하다.  

*  Last `for` Statement  
마지막 for문은 두 번째 for문과 큰 차이점은 없다. 가장 낮은 level의 큐이기 때문에 `chkallot`을 호출할 필요가 없다는 점과, 마지막 for문이기 때문에 for문이 끝나고 조건문이 존재하지 않는다는 점에서 다르다.  

*  Combination with Stride Scheduling  
지금까지 MLFQ를 구현한 알고리즘을 설명하였다. 이제부터 이를 stride scheduling과 어떻게 결합하였는지 설명하도록 하겠다.  
우선 위에 설명한 `scheduler`내에서 몇 군데에 `stride_scheduling`를 추가해야 한다. 이는 총 4군데인데, 두가지로 분류할 수 있다.  
(a) context switch 직후(매 tick마다): 3번  
(b) 세번째 for문이 끝난 뒤: 1번  
`stride_scheduling`의 경우 위에서 대략 설명하였는데, 무한 반복문을 돌며 `RUNNABLE`인 프로세스를 pop하고, mlfq면 리턴(`scheduler`로 돌아옴) , 아니면 context switch 를 반복한다. 따라서 (a)는 쉽게 이해가 가능하다. 매 tick마다 `stride_scheduling`을 호출하면 mlfq를 하나의 프로세스로 생각함으로써 두 알고리즘의 결합이 가능하다. context switch는 3번의 for문 내에서 발생하므로 4번의 호출 중 3번이 해결되었다. 그렇다면 (b)는 무엇일까?  
3개의 for문 시작에는 `RUNNABLE`인지 확인하는 조건문이 있다. 따라서 for문 내부(context switch를 포함)가 한번도 실행되지 않는 경우가 존재한다. 예를 들어 쉘이 자식프로세스의 종료를 기다리고 있는데, 자식프로세스가 mlfq에는 더이상 존재하지 않고 stride scheduling의 관리를 받고 있다면, 더이상 mlfq에는 `RUNNABLE`인 프로세스가 존재하지 않게 된다. 따라서 이 경우를 위해 for문 바깥에도 `stride_scheduling`을 추가해 준것이다.  

**3. Scenario**  
앞서 '**2.Algorithm**'에서 설명한 이론적인 알고리즘이 실제로 어떻게 동작하는지를 test_scheduler의 실행 시나리오를 통해 설명해 보도록 하겠다.  

*  5 Calls of `fork()`  
우선 xv6의 부팅까지는 이상 없이 완료되었다고 가정하자. 즉, 쉘이 사용자의 입력을 기다리고 있는 상태이다. 이때 userinit에 의해 생성된 프로세스의 pid는 1, 그 프로세스에 의해 fork되어 생성된 프로세스(sh)의 pid는 2이다. 여기서 ./test_scheduler를 입력하면 총 5번의 fork 호출이 일어난다. 첫 번째 호출은 커널영역에서, 그 뒤의 네 번의 호출은 유저프로그램에서 호출된다.   
(a)첫 번째 프로세스: sh.c의 main함수에서 fork1()이 호출. fork1() 내부에서 fork()를 호출한다.  
(b)나머지 네 개의 프로세스: test_scheduler.c의 main함수의 반복문에서 확인할 수 있다.  
결과적으로 총 5번의 호출이 이루어지고, 이 프로세스들은 default로 mlfq의 hqueue로 push 된다. fork()에 해당 코드를 추가하였기 때문이다. 물론 그 이전에 allocproc을 호출하여 프로세스가 할당되고, 각 할당된 프로세스의 ptable 인덱스를 전역변수 index에 저장한다. 그러면 fork() 내부에서 node배열(마찬가지로 전역변수)의 해당 인덱스에 노드를 만들어 hqueue에 push한다. 이렇게 fork()를 모두 마치면 네 개의 자식 프로세스는 test_stride(5), test_stride(15), test_mlfq(MLFQ_LEVCNT), test_mlfq(MLFQ_NONE)을 호출한다. 따라서 pid 3은 부모프로세스이고, 4,5,6,7번은 위의 순서대로 4개의 함수를 실행한다. 또한 3번 프로세스는 자식프로세스가 종료될 때 까지 wait으로 대기한다. 여기까지 진행되면, mlfq에는 RUNNABLE한 프로세스 4개(pid = 4,5,6,7) 존재하는 상태이다.  

*  2 Calls of `set_cpu_share(...)`  
4개의 RUNNABLE한 프로세스들이 mlfq에 의해 스케줄링 되다보면(설명의 편의를 위해 함수 호출 별로 나누어 설명하고 있지만, 실제로는 스케줄러에 의해 선택되어야 set_cpu_share를 호출할 수 있다. 위의 fork에서도 마찬가지인데, 예를들어 5번 프로세스의 fork가 진행되기도 전에 4번 프로세스는 이미 cpu를 사용하고 있을 수도 있는 것이다.), 4번과 5번은 `set_cpu_share(5)`와 `set_cpu_share(15)`을 호출한다. 그러면 mlfq_proc이 가지고 있던 100장의 티켓 중 4번 프로세스가 5장, 5번 프로세스가 15장을 가지고 mlfq에서 pop 된다. 그리고 나서 stride scheduling을 위한 우선순위 큐에 push 된다. 그러면 결과적으로 mlfq에는 1,2,3,6,7번 프로세스가 남게 되고, 4,5번은 stride scheduling에 의해 관리 받게 된다.  

*  Scheduling Scenario  
이제 본격적인 스케줄링을 위한 사전 작업들이 끝이 났다. `mlfq_proc`,4,5번 프로세스는 우선순위 큐에 들어가 있는 상태이고, 6,7번은 `hqueue`에 있다고 가정하자.(4,5번이 `mlfq`에서 빠져나가기 까지는 약간의 시간이 필요하기 때문에 실제로 `hqueue`에 존재하지 않을 수도 있다. 하지만 어디에 존재하던 시나리오 자체는 큰 차이가 없다.)  
우선 첫 번째 for문을 돌기 시작할텐데. 6번이 먼저 선택될 것이다. `RUNNABLE`이므로 1tick 실행된다. 그리고 나서 우선순위 큐에 2개 이상(`mlfq_proc`은 항상 들어있다.)이 존재하므로 `stride_scheduling()`을 호출한다. `pass`값을 key로 갖는 min heap 기반이므로 `pass` 값이 가장 작은 프로세스를 pop한다. 두 경우로 나누어 생각해 보자.  
(a)`mlfq_proc`이 뽑히는 경우: `stride_scheduling`에서 나가서 하던 일을 하면 된다. 따라서 `pass`값 증가, 우선순위 큐에 `push` 후 `return ;`수행  
(b)다른 프로세스가 뽑히는 경우: 해당 프로세스로 context를 switch하면 된다. 1tick실행 후 `pass`값 증가, 우선순위 큐에 `push` 후 무한반복문의 맨 위로 올라가 같은 과정을 반복한다.  
우여곡절 끝에 `mlfq_proc`이 뽑혀 `return` 되었다고 하자. 그러면 이제 `hqueue`에서 7번 프로세스가 선택되어 실행된다. 1tick 실행되었으므로 마찬가지로 `stride_scheduling()`을 실행시켜 주어야 한다. 어차피 `mlfq`의 `pass` value가 가장 작다면 다시 나와서 실행하게 될 것이기 때문에 상관이 없다.   
6,7번 프로세스가 실행되어 for문을 빠져나오면, 조건문을 만나게 된다. 그런데 6,7번을 실행시킨 뒤 이므로 `all_unrunnable == 0`일 것이고, 다시 첫 번째 for문을 돌게 된다. 이 과정을 반복하다가. `hqueue`의 `allotment`인 5tick이 지나면 두 프로세스는 `mqueue`로 내려가게 될 것이다. 그러면 `count`값은 0이 아닐 수 있지만(1,2,3번 프로세스가 `RUNNABLE`이 아닌 상태로 있을 수 있음), `all_unrunnable`은 1로 유지되므로 이 때 비로소 두 번째 for문을 순회하게 된댜. 이 상황은 `mlfq` 알고리즘과 잘 맞는다는 것을 보여준다.  
이제 `mqueue`를 순회하는 시나리오이다. 6,7번이 `mqueue`로 떨어졌다고 하자. `mqueue`는 `cur`부터 순회하는데, 초기값은 `front`이므로 6번이 선택된다. 그러면 실행해주고, `stride_scheduling()`을 call하는 것 까진 동일하다. 그런데 `mlfq_proc`이 선택되어 빠져나왔을 때, 두 번째 for문에서는 `break`를 하게 된다. 그럼 조건문에 의해 맨 위로 올라가게 되고, 다시 `hqueue`를 순회한다. 이 과정은 I/O를 사용하던 `hqueue` 프로세스의 `state`가 `RUNNABLE`로 바뀌거나, 새로운 프로세스가 생성되는 상황을 생각해보면 반드시 필요하다. 또한 `mlfq`의 정의만 보더라도 당연한데, 자신보다 우선순위가 높은 프로세스가 존재하는지는 매 tick마다 체크해야 한다. 그런데 현재 `hqueue`에는 `RUNNABLE`인 프로세스가 없기 때문에 다시 if문을 지나쳐서 `mqueue`로 내려오게 된다. 여기서 두, 세번째 for문은 `cur`부터 순회해야 하는 이유가 나온다. 아직 6번 프로세스를 1tick밖에 실행하지 않았기 때문에 `cur`이 6번 프로세스이지만, 6번을 한 번 더 실행해보자. 그러면 `break`를 만나기 전에 `chkquant`에 의해 `cur`값이 7번 프로세스로 변경된다.(`mqueue`의 `quantum`값은 2이므로) 그런 뒤에 `break`를 만나면 위의 상황을 반복하게 되고, 결국 다시 `mqueue`로 돌아오게 된다. 이 때 6번을 실행하면 안 된다. RR에 의해 같은 큐 내에서는 공평하게 실행되어야 하기 때문에, `cur`에 7번 프로세스가 저장되어있는 것이 합당하다. 이 과정을 반복하면 6,7번 프로세스는 `chkallot`에 의해 `lqueue`로 떨어지게 되고, `all_unrunnable`값이 1로 유지되므로 마지막 for문으로 이동하게 된다.  
`lqueue`는 `mqueue`와 크게 다를 바가 없다. `lqueue`에서 6번 실행->`stride_scheduling()`(내부에서 4,5번 실행 가능)->`lqueue`에서 7번 실행->`stride_scheduling()`->6번 실행...을 반복한다. 그러다가 `total_ticks`가 100이 되면 `chkboost`에 의해 두 개의 프로세스가 `hqueue`로 이동하게 된다. 이때부터는 위에서 설명한 것을 반복하게 된다.  
마지막으로 이렇게 4,5,6,7번 프로세스가 각자의 점유율을 가지고 실행되다가, 종료되는 상황을 설명하도록 하겠다. test_scheduler.c를 살펴보면 `exit()` system call이 호출되는 것을 볼 수 있다. `exit`은 내부에서 호출한 프로세스의 `state`를 `ZOMBIE`로 변경한다. 그러면 부모 프로세스(여기서는 3번)는 `wait`내에서 자신의 자식 프로세스 중 `state`가 `ZOMBIE`인 프로세스를 찾아내 메모리와 커널스택을 해제하고 `state`를 `UNUSED`로 변경해 재할당될 수 있도록 만들어 준다. `ZOMBIE`가 된 자식 프로세스를 찾으면 각자가 들어있는 큐에서 `pop` 해주었기 때문에, 4,5,6,7번이 `exit()`을 호출하면 큐에서 빠져나와 스케줄링의 대상이 아니게 된다. `wait`가 끝나면 3번 부모 프로세스도 `exit()`을 호출하는데, 그러면 3번의 부모프로세스인 2번(sh)에 의해 `state`가 `UNUSED`로 바뀌게 되고, 다시 쉘이 실행된다. 이렇게 되면 `./test_scheduler` 명령어를 호출하기 전 상태로 돌아오게 되는 것이다.  

*  CNT Analysis  
마지막으로 내가 구현한 스케줄러에 의해 스케줄링된 프로세스들의 출력 결과를 분석해보도록 하겠다. 10번 연속 실행시켜 얻은 cnt 값들의 평균은 다음과 같다.  
`STRIDE(5%), cnt: 90102`  
`STRIDE(15%), cnt: 252991`  
`MLFQ(compute), cnt: 419670`  
`MLFQ(compute), cnt: 239992, lev[0] : 24904, lev[1]: 51646, lev[2]: 163442`  
각각의 점유율을 계산해보면 다음과 같다.(소수점 아래 셋째 자리에서 반올림)  
`STRIDE(5%), 8.99%`  
`STRIDE(15%), 25.23%`  
`MLFQ(compute), 41.85%`  
`MLFQ(compute), 23.93%`  
맨 위 두 프로세스의 점유율은 `set_cpu_share`을 통해 요청한 점유율의 1.5배 이상이 되는 점유율이다. 하지만 여기서 주의해야할 점이 있다.  
**`cnt`의 비율과 `tick`의 비율은 다르다.**  
출력된 것은 `cnt`의 비율이다. 하지만 실제 cpu점유율은 tick값으로 하는 것이 더 정확하다.(물론 `yield`의 호출이 많아지면 이도 정확한 점유율이라고 할 수는 없다. 하지만 구현은 `tick`값을 기준으로 하였고, `cnt`보다는 나은 기준이라고 할 수 있다.) 실제로 `test_mlfq(MLFQ_LEVCNT)`에서 level별로 따로 `cnt`값을 계산하지 않고 전체 `cnt`값만 계산하면, `STRIDE(5%)`의 `cnt` 점유율은 **7.3%**, `STRIDE(15%)`의 `cnt` 점유율은 **21.6%**정도로 감소하게 된다. 즉, 함수 내부에서 `cnt`값을 증가시키는 것이 아닌, 다른 동작을 하는 데에 쓰이는 `tick`도 존재하기 때문에 `cnt`의 비율로 cpu점유율을 따지는 것은 정확하지 않다는 것이다.  
다음으로 `lev[0] : 24904, lev[1]: 51646, lev[2]: 163442` 이부분을 분석해 보았다. 과연 전체 `tick`이(앞서 말했듯이, 출력값은 `cnt`의 비율이긴 하지만) level별로 어느 정도의 비율로 나눠 실행 되는지를 따져보자. 이를 위해서는 `allotment`의 비율을 생각해보면 된다. 해당 과제의 `allotment` 비율은 `lev[0]:lev[1] = 5:10`이다. 또한 boost up의 주기 또한 중요한데, 여기서는 **100**이었다. `mlfq`에는 2개의 프로세스가 존재했기 때문에, 각각 50tick정도씩 실행하고 나면 boost up이 될 것이다. 그 50tick은 어떤 level에서 얼만큼씩 실행될까? lev[0]과 lev[1]에서는 `allotment`만큼 실행된다.(boost up 이전이므로)그러면 남은 35tick이 lev[2]에서 실행되게 된다. 따라서 level 별 실행 시간의 비는 다음과 같다.  
**lev[0]: lev[1]: lev[2] = 5: 10: 35**  
실제 결과는 lev[0]: lev[1]: lev[2] = 5: 10.37: 32.81이 나온다. 이는 위의 결과와 충분히 유사한 결과라고 할 수 있다.  
단, 5:10:35를 구한 방법으로 비율을 계산하기 위해서는 `mlfq` 내의 프로세스들이 유사한 특성을 가져야 한다는 조건이 있어야 할 것이다. 여기서 유사한 특성이란, 사용자와의 상호작용이 많은 프로세스인지, 대부분의 시간을 혼자 실행하는 데 사용하는 프로세스인지가 유사해야 한다는 의미이다. 애초에 각 프로세스가 50tick씩 실행되고 나면 boost up 될것이라고 한 것 부터가 두 프로세스의 cpu 점유율이 유사할 것이라고 가정한 것이다. 하지만 user와 상호작용이 많아 `yield`를 자주 호출하는 프로세스의 경우 cpu점유율이 낮아져 위와 같은 단순한 방식으로 구하기는 어려울 것이다.  

 



