**1. Process / Thread**  

**(1) Process / Thread**
*  Process: 실행중인 프로그램. CPU Virtualization을 위해 실행중인 프로그램을 추상화시킨 것이다. OS는 제한적인 CPU를 각 프로세스에게 분배해주기 위해 PCB라는 자료구조를 이용해 프로세스를 관리한다. 각각의 프로세스는 서로 다른 address space를 가지며, 각각이 스케줄링의 대상이 된다. 따라서 context switch시에 초반에는 TLB miss와 Cache miss가 자주 발생하기 때문에 이에 따른 overhead가 있다. 
*  Thread: 프로세스 내에서 실행되는 흐름의 단위. 한 프로세스의 부분집합이다. 멀티 쓰레드를 이용해 병렬 프로그래밍을 구현할 수 있다. 각각의 쓰레드는 address space를 공유하며, 각각 private한 stack을 가지고 있다.  

**(2) Context Switch**
*  Context switch between processes: 프로세스는 각기 다른 address space를 가지고 있고, page table 역시 별도로 존재한다. 따라서 프로세스 간의 context switch시에는 page table도 교체하고, PCB의 context 역시 save & restore 해주어야 한다. Address space를 별도로 가지기 때문에, context switch 직후에는 cache miss가 빈번히 발생하여 성능에 overhead가 존재한다.
*  Context switch between threads: 같은 프로세스 내의 쓰레드는 서로 address space를 공유하고 각각 stack만 추가로 가지고 있기 때문에, page table을 공유한다. 따라서 context switch시에 PCB의 context만 교체해주면 된다. 이렇게 대부분의 자원을 공유하기 때문에, cache를 refresh하지 않고도 사용할 수 있어 cache miss가 상대적으로 줄어든다는 장점이 있다.

**2. POSIX Thread**  

**(1) `int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *), void *arg);`**  
새로운 쓰레드를 생성한다. 새로 생성된 쓰레드의 id를 `thread`에 저장한다. `attr`은 쓰레드 attribute로, 스택의 크기 등을 설정할 수 있다. `start_routine`은 새로 만든 쓰레드가 수행해야 할 함수의 포인터이다. 이는 새로운 쓰레드의 main함수라고 생각할 수 있다. `arg`는 `start_routine`의 argument이다. 마지막으로 정수형을 리턴하는데, 쓰레드 생성에 성공하면 0, 실패하면 1을 리턴한다.  
 
**(2) `int pthread_join(pthread_t thread, void **ret_val);`**  
특정 쓰레드가 종료될 때 까지 기다린다. 여기서 특정 쓰레드는 `thread`로 넘겨받은 id값을 갖는 쓰레드이다. `ret_val`은 종료된 쓰레드가 리턴한 값이다. 마지막으로 성공하면 0을 리턴한다. 예외적으로 타겟 쓰레드가 이미 종료되었다면 즉시 리턴한다.  

**(3) `void pthread_exit(void *ret_val);`**  
쓰레드를 종료시킨다. 쓰레드의 routine은 리턴 대신 위의 함수를 호출한다. `ret_val`에는 리턴값이 들어있고, `pthread_join`이 이 값을 넘겨받는다.  

**3. Design Basic LWP Operations for Xv6**  

**(1)  Create - `int thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg);`**  
새로운 쓰레드를 생성하는 system call. 기본적으로 위에서 살펴본 pthread의 `thread_create`와 유사하지만, `attr`이 빠져있어 더 간소화된 형태라고 할 수 있다. 이 함수를 구현하기 위해 `fork`와 `exec`을 참고하되, 프로세스와 쓰레드의 차이점을 생각하며 몇 군데는 수정을 하면 될 것이라고 생각했다.  

우선 `fork`를 살펴보면, `allocproc`을 이용해 프로세스를 할당한다. 이 부분은 유지해야 한다. `allocproc` 내부를 보면, `UNUSED`인 `proc`을 찾아 할당하고, kernel stack을 할당하는 일을 수행한다. 쓰레드 역시 독립적인 `pid`를 가지고 있고, kernel stack 역시 독립적으로 필요하기 때문에 `thread_create`에서도 역시 `allocproc`을 호출하게 될 것이다. 그리고 `fork`에서는 `copyuvm`을 호출하는데, 이 부분은 수정되어야 한다. `fork`는 내용은 동일하지만 별개의 address space를 가지는 프로세스를 생성하는 것이기 때문에 `copyuvm`을 호출하였다. 하지만 쓰레드는 마스터 쓰레드와 동일한 address space를 공유하므로 `pgdir` 역시 공유하게 된다. 따라서 마스터 쓰레드의 `pgdir` 값을 그대로 새로운 쓰레드의 `pgdir`에 할당해주면 된다. 그 다음으로 `fork`에서는 여러가지 `PCB`의 멤버 변수들을 초기화 하는데, 여기서 바뀌어야 할 부분이 `tf(trapframe)`이다. `fork`에서는 `tf`를 그대로 복사해 주는데, `thread_create`에서는 `userinit`의 `tf`를 초기화 하는 부분을 참고해야 할 것 같다. 현재 대략적인 디자인을 하는 단계에서 확실한 것은 `tf`의 `eip` field에 `start_routine`을 넣어줘야 한다는 것이다.  

다음으로 `exec`에서 참고할 부분은 user stack을 할당하는 부분과 매개변수 `arg`를 stack에 넣어주는 부분이다. 쓰레드는 각각 스택을 갖기 때문에 `thread_create`에서도 스택을 할당해 주어야 한다. 인자로 받은 `arg`는 스택에 넣어주면 calling convention에 따라 자동으로 함수가 실행될 것이다. `exec`에서 fake return address를 넣어주었는데, 쓰레드 역시 `thread_exit`라는 system call을 호출하여 종료되기 때문에 return address는 큰 의미가 없다.  

**(2) Join - `int thread_join(thread_t thread, void **retval);`**  
특정 쓰레드가 종료될 때 까지 기다리는 system call. Pthread의 `thread_join`과 인터페이스는 동일하다. 첫 번째 인자로 넘겨받은 쓰레드가 종료될 때 까지 기다리다가, 종료되면 메모리 정리 등의 일을 수행한다. 구체적인 디자인 계획은 `wait` system call을 참고하였다. 하지만 `thread_join`도 `thread_create`와 마찬가지로 프로세스와 쓰레드의 차이점에 주목하며 `wait` 함수를 일부 수정해야 할 것이다.  

`wait`를 살펴보면 자식 프로세스 중 `exit`를 호출한 프로세스를 탐색한다. 이 부분은 동일하지만, 기다려야 하는 쓰레드가 인자로 넘어왔기 때문에 어떤 프로세스의 부모가 자신인지 확인하는 것이 아니라 어떤 프로세스가 인자로 받은 쓰레드인지 확인하는 것으로 수정해야 한다. 그리고 찾은 쓰레드의 state가 `ZOMBIE`(`thread_exit`에서 바꿀 예정)라면 스케줄링 큐에서 빼주고 할당한 메모리를 해제해주어야 한다. `wait`에서는 `pgdir`도 해제하는데, `thread_join`에서는 `pgdir`은 해제해서는 안된다. `thread_exit`은 `exit`과 다르게 하나의 쓰레드만 종료되기 때문에, 동일 프로세스 내에 나머지 쓰레드는 남아있을 수도 있기 때문이다. 따라서 kernel stack과 user stack만 해제해주어야 한다. 또 추가해야 하는 부분도 있는데, `eax`에 담겨있는 값을 두 번째 인자인 `retval`이 가리키는 곳에 담아줘야 한다. 리턴값을 `eax`에 담는 역할은 `thread_exit`에서 할 것이다. 그리고 마지막에 조건문을 통해 `sleep` 여부를 결정하는데, 이것도 유지하고 `thread_exit`에서 `wakeup1`을 호출해주면 된다. 다만 자고 있는 채널을 변경해주어야 한다. `exit-wait`의 관계는 항상 자식프로세스-부모프로세스의 관계이지만, `thread_exit-thread_join`의 관계는 그렇지 않다. 자신이 기다릴 쓰레드를 매개변수로 넘겨주는 것이 가능하기 때문에, 같은 프로세스 내의 모든 쓰레드 사이의 관계에서도 일어날 수 있다. 따라서 `thread_join`에서는 **자신이 기다리고 있는 쓰레드의 채널**에서 자고 있고, `thread_exit`에서는 **자신의 채널**에서 자고 있는 쓰레드를 깨우면 된다.  

**(3) Exit - `void thread_exit(void *retval);`**  
호출한 쓰레드를 종료시키는 system call. Pthread의 `thread_exit`과 인터페이스는 동일하다. `exit`과 거의 유사하게 설계하면 될 것이다. 하나하나 살펴보자.  

`exit`을 보면, 먼저 열려있는 파일을 닫아준다. 이것은 쓰레드의 경우에도 필요한 작업이므로 수행해주어야 한다. 그리고 자신의 부모 프로세스를 깨워주는데, 이 부분은 수정되어야 한다. 위에서 언급한 것과 같이, 자신의 부모 프로세스가 아닌 자신의 채널에서 자고 있는 쓰레드를 깨워야 한다. `thread_join`에서 항상 첫 번째 인자로 받은 쓰레드의 채널에서 자고 있을 것이기 때문에, 엉뚱한 쓰레드를 깨울 일도 없다. 그리고 버려진 children을 `initproc`의 자식프로세스로 넘기는데, 이 부분도 쓰레드가 `fork`를 호출했을 수도 있기 때문에 유지해도 무방하다. 마지막으로 `state`를 `ZOMBIE`로 바꾸고 스케줄러로 넘어가는데, 스케줄러로 넘어가는 부분은 스케줄링 정책에 따라 달라질 수도 있을 것으로 생각된다. 예를 들어 아직 해당 LWP group의 time quantum이 다 지나지 않았다면 스케줄러로 넘어가는 것 보다는 같은 LWP group 내의 다른 쓰레드를 실행하는 것이 합당하다고 생각한다.  

**4. Interaction with Other Services in Xv6**  

**(1) Interaction with System Calls in Xv6**  
*  Exit: LWP group내의 어떤 쓰레드가 exit을 호출하면, 해당 그룹 내의 모든 쓰레드를 종료시켜야 한다. 이를 위해서는 LWP group을 하나의 자료구조 내에 같이 저장해야 할 것이다. 그렇다면 exit을 호출한 LWP와 동일한 자료구조에 포함된 모든 LWP을 처리해 주어야 한다. 또한 원래 xv6에서 메모리 정리는 exit이 아닌 자식 프로세스가 exit하기를 기다리고 있는 wait에서 하게 된다. 하지만 LWP는 fork가 아닌 thread_create에 의해 생성될 수도 있기 때문에, 자신을 wait해줄 부모 프로세스가 존재하지 않을 수도 있다. 그러나 이 경우에도 최소한 LWP group 내의 마스터 쓰레드는 fork에 의해 생성됐을 것이므로 LWP의 메모리 정리 역시 wait에서 해도 무방하다.(마스터 쓰레드가 아닌 LWP가 exit을 호출해도 마스터 쓰레드 역시 종료되기 때문)  

*  Fork: 여러 개의 쓰레드를 가진 LWP group의 한 쓰레드가 fork를 호출할 경우 그 프로세스의 쓰레드를 모두 가지는 프로세스를 만들어야 하는지, 아니면 fork를 호출한 쓰레드만 복제할 건지가 issue가 될 수 있다고 생각했다. 그래서 이 과제의 모태인 pthread를 찾아보니 fork를 호출한 쓰레드만 복제하는 동작을 한다고 한다. 따라서 fork를 호출하면 위에서 말한 자료구조(LWP group을 관리)를 할당해야 하는데, 해당 자료구조에는 쓰레드가 1개만 포함될 것이다. 예를 들어, fork를 호출한 쓰레드를 포함하는 프로세스가 총 3개의 쓰레드를 가지고 있다고 하더라도, fork의 결과로는 쓰레드 1개만 가진 프로세스가 나와야 한다. 이렇게 하고 해당 프로세스(마스터 쓰레드)를 스케줄러 큐에 push 해주면 스케줄러가 실행시켜줄 것이다. 또한 기존 fork 내용은 유지시키면 parent-child 관계가 성립하기 때문에 wait도 큰 무리 없이 동작할 것이라고 생각한다.  

*  Exec: exec system call은 호출한 LWP가 속한 그룹 내의 모든 쓰레드를 정리하고, 인자로 넘겨받은 프로그램을 메모리에 load하는 동작을 수행해야 한다. 또한 결과적으로 단 하나의 쓰레드만을 가진 프로세스(일반적인 프로세스와 동의어)가 되어야 한다. 이를 구현하기 위해서 위에서 말한 fork와 유사하게 LWP 자료구조에는 하나의 쓰레드만 존재하게 설정해야 한다. 이렇게 하고 스케줄러 큐에 push 해주면 스케줄러가 실행시켜줄 것이다.  

*  Sbrk: 멀티 쓰레드 프로그래밍의 경우 race condition으로 인한 오류가 발생할 수 있다. sbrk역시 그런 상황이 발생할 수 있다. 우선 sbrk의 동작에 대해 살펴보자. sys_sbrk를 보면, 내부에서 growproc을 호출한다. growproc을 따라가보면 curproc의 sz를 받아와 이 값을 이용해 allocuvm 또는 deallocuvm의 인자로 넘겨주는 모습을 볼 수 있다. 이 부분이 문제가 될 수 있다. 쓰레드 A가 sz를 읽어 왔는데, 쓰레드 B에 의해 선점당해 B가 allocuvm까지 호출했다고 해보자. 그러면 sz값은 변경될 것이다. 따라서 뒤늦게 A가 allocuvm을 호출하면 잘못된 인자를 넘겨주게 되버린다. 이를 방지하기 위해, ptable.lock을 걸어 다른 쓰레드가 접근하지 못하도록 해야 한다.

*  Kill: LWP group내의 하나의 LWP만 kill되어도 모든 LWP를 종료시켜주어야 한다. 기존 kill system call을 보면 killed를 1로 표시해 주고, trap함수에서 killed가 1이라면 exit을 호출해주는 것을 확인할 수 있다. 그러면 kill 당한 LWP의 killed가 1로 세팅되고, 사실 바로 종료되지는 않는다. trap에서 exit되기 때문에 마지막으로 실행할 기회가 한 번 남아 있다. 한 번 실행하고 나면 timer interrupt에 의해 trap으로 넘어오게 될 것이고, 그제서야 exit될 것이다. 하여튼 우리는 kill당한 LWP가 속한 group 내의 모든 LWP를 종료시켜야 한다. 그런데 exit에서 이미 그것을 구현해놓았다. 즉, kill당한 LWP가 exit되어도 위에서 봤듯이 해당 group내의 모든 프로세스가 exit될 것이다. 따라서 killed는 큰 무리 없이 정상 작동할 것으로 보인다.  

*  Pipe: pipe에서는 read와 write가 동기화 되어야 한다. sys_read와 sys_write를 따라가보자. 두 system call의 wrapper 함수는 각각 fileread와 filewrite를 호출한다. 두 함수는 pipe인 경우 각각 piperead, pipewrite를 호출한다. 두 함수 모두 시작하자마자 lock을 잡는 것을 확인할 수 있다. 따라서 read와 write를 하는 데에 있어서 race condition은 발생하지 않을 것으로 생각된다. 하지만 추후에 문제가 될 수 있는 상황을 발견한다면 고쳐야 할 것이다.  

*  Sleep: sleep은 호출한 쓰레드만 자고 있어야 한다. 즉, LWP group 내의 다른 쓰레드들은 정상적으로 실행되어야 한다는 이야기 이다. 이것은 스케줄링과 관련이 있다.(아래의 (2) interaction with the scheduler 먼저 보고 오시는 게 좋을 것 같습니다.) 스케줄러 큐에는 마스터 쓰레드만 담아 놓을 것이다. 같은 priority의 큐를 RR로 순회하되, 마스터 쓰레드가 sleeping이어도 해당 LWP group의 다른 쓰레드들은 sleeping 상태가 아닐 수 있기 때문에 살펴보아야 한다. LWP 내부적으로도 RR 방식이므로, 순회하다가 RUNNABLE인 LWP를 골라 실행한다. 그리고 나서 다음 실행할 LWP는 scheduler로 넘어오지 않고 sched에서 골라주기로 했다.(아래 참조) 이 과정에서도 마찬가지로 RUNNABLE인 LWP를 RR방식으로 실행해주면 된다. 만약 모든 LWP가 RUNNABLE이 아니라면 scheduler로 점프하여 다음 LWP group에게 기회를 준다.  

**(2) Interaction with The Scheduler**  
*  MLFQ Scheduling  
동일한 프로세스 내에 속하는 LWP들을 하나의 LWP group으로 정의하고, 동일 group 내에서는 1tick마다 RR방식으로 동작한다. 또한 각각의 MLFQ 큐 마다 time quantum과 time allotment가 존재하고, 동일한 LWP group 내에 있는 LWP들은 time quantum과 time allotment를 공유해야 한다. 즉, LWP group은 항상 동일한 큐에 존재하고, time allotment가 지나면 다같이 priority가 내려가야 한다. scheduler의 동작 방식을 더 구체적으로 생각해보자. 각 MLFQ의 큐마다 time quantum이 존재하는데, 이는 LWP group의 실행 시간의 총 합이 time quantum이 지나면 다음 LWP group에게 넘겨준다는 것으로 이해할 수 있다. 예를 들어 middle priority queue에 LWP group A와 LWP group B가 있고, A에는 2개의 쓰레드, B에는 3개의 쓰레드가 있다고 가정해보자. 동일 큐 내에서는 RR방식이 적용되므로 A와 B는 10tick 주기로 실행될 것이다. 그리고, 하나의 LWP group 내에서는 1tick마다 RR방식이 적용된다고 했으므로 A 내에서는 두 개의 쓰레드가 5tick씩 실행되면 LWP group B로 CPU를 사용할 권리가 넘어가게 될 것이다. 그리고 B에는 3개의 쓰레드가 있기 때문에, 각각 4tick, 3tick, 3tick씩 실행되면 다시 A에게 CPU가 넘어가게 될 것이다.  
이를 구현하기 위해서는 같은 LWP group 내에 있는 쓰레드를 하나의 자료구조에 담아 관리해야 할 것이다. 그리고, MLFQ의 큐에는 마스터 쓰레드만 push 해놓을 예정이다. 왜냐하면 어떤 LWP group이 스케줄러에 의해 선택되면 time quantum동안은 반드시 실행되기 때문이다. 또한 MLFQ의 큐 내에서는 LWP group 단위로 RR이 적용되므로 LWP group내의 모든 LWP를 push 해놓을 필요가 없다. 그렇다면 어떤 LWP group가 실행되기로 결정된 후에는 어떻게 해야할까? 우선 LWP내에서 다음으로 실행되어야 할 차례인 쓰레드가 있을 것이다. 그 쓰레드로 context switch를 한다. 그 다음부터는 time quantum동안 동일 group 내의 context switch이므로 scheduler로 switch를 하지 않아야 한다고 되어있다. LWP내에서 어떤 쓰레드가 1tick 실행되면 trap이 발생하고 결국 yield, sched까지 호출하게 될 것이다. 이때 sched에서 scheduler로 context switch를 하지 않고, 자신이 속한 group 내의 다음 쓰레드로 context switch를 해준다. 이 과정은 page table의 교체가 필요하지 않다. 이 과정을 time quantum만큼 실행하고 나면, 그 때 scheduler로 switch를 해주고 스케줄러에 의해 다음 LWP group이 선택될 것이다. Time allotment가 지나면 우선순위가 더 낮은 큐로 내려보내야 하는데, 이 과정 역시 LWP group을 통째로 다뤄주면 된다. 다시 말해, LWP group 전체의 실행 시간이 각 group이 속한 큐의 allotment가 지나면 마스터 쓰레드를 아래 큐로 내려주면 된다. Priority boosting은 전체 마스터 쓰레드를 highest priority queue로 올려주면 된다.  

*  Stride Scheduling  
Stride scheduling 역시 바뀌는 부분은 크게 다르지 않다. Project1에서 구현한 MLFQ와 Stride scheduling의 결합은 유지한다. Stride scheduling을 위한 우선순위 큐에도 마스터 쓰레드만 push 해놓고, 각 group별로 ticket, stride, pass value를 가진다고 생각하면 된다. 여기서 ticket은 LWP group 내의 어떤 LWP가 set_cpu_share의 인자로 넘겨준 값이 될 것이다. stride queue의 프로세스들의 CPU time의 총 합이 80%가 넘으면 안 된다는 조건 역시 MLFQ가 가진 ticket이 20장 이상이어야 한다는 조건으로 처리가 가능하다.  
그러면 이제 구체적으로 동작을 생각해보자. Pass value가 가장 작은 LWP group을 실행하기로 선택하면, time quantum인 5tick동안 해당 group이 CPU이용권을 갖는다.이 과정 역시 sched에서 scheduler로 switch하지 않고 5tick 연속으로 쓰레드간의 context switch를 수행하게 될 것이다. 그리고 이전에는 매 tick마다 scheduler로 넘어왔기 때문에 pass value를 각 프로세스의 stride값 만큼씩만 더해주면 됐지만, 이번에는 약간 상황이 다르다. Time quantum동안 scheduler로 넘어오지 않기 때문에 각 LWP group의 time quantum 비율을 고려하여 stride값을 더해줘야 한다. 예를 들어, stride scheduling을 이용하는 LWP group은 5tick 실행하지만, lowest priority queue에 있는 LWP group은 20tick동안 실행되기 때문에 1:4의 비율을 고려하여 pass value를 업데이트 해주어야 한다.  
