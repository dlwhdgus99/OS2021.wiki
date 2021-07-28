**1.  MLFQ**

MLFQ의 5가지 규칙은 다음과 같다.
*  Rule1. Priority(A) > Priority(B) -> A실행
*  Rule2. Priority(A) = Priority(B) -> Round Robin
*  Rule3. 어떤 job이 시스템에 들어오면, 우선순위가 가장 높은 큐로 들어간다.
*  Rule4. 어떤 job이 위치한 level에서 해당 level의 time allotment를 모두 사용하면, 우선순위가 하락한다.
*  Rule5. 주기 S마다 시스템의 모든 job들을 우선순위가 가장 높은 큐로 옮긴다.

**<구체적인 구현 계획>**

우선순위가 가장 높은 큐를 Q0, 우선순위가 중간인 큐를 Q1, 우선순위가 가장 낮은 큐를 Q2라고 하자.
*  Rule1의 구현: 스케줄러는 Q0, Q1, Q2 순서대로 탐색한다. 다만 우선순위가 높은 큐에 job이 있으면 아래로 내려가지 않고 그 job을 실행한다.
*  Rule2의 구현: 위에서부터 탐색하며 내려오다가 여러개의 job이 발견되면 RR알고리즘을 적용한다. 다만 이는 level에 따라 다르게 구현된다.

Q0: 1tick 주기로 Q0에 있는 job들을 돌아가며 실행시켜 준다. 즉, 매 timer interrupt마다 context switch를 해야 한다.

Q1: 2ticks 주기로 Q1에 있는 job들을 돌아가며 실행시켜 준다. 즉, tick값이 2의 배수일 때마다 context switch를 해야 한다.

Q2: 4ticks 주기로 Q2에 있는 job들을 돌아가며 실행시켜 준다. 즉, tick값이 4의 배수일 때마다 context switch를 해야 한다.
*  Rule3의 구현: 처음 system에 들어온 job은 Q0에 push 한다.
*  Rule4의 구현: Q0나 Q1에 있는 job들은 time allotment가 지나면 아래 큐로 내려가야 하는데, 이 역시 level에 따라 다르게 구현된다.

Q0: 5ticks가 지나면 Q0에서 pop하고 Q1로 push한 뒤 tick값을 0으로 초기화한다.

Q1: 10ticks가 지나면 Q1에서 pop하고 Q2로 push한 뒤 tick값을 0으로 초기화한다.
*  Rule5의 구현: 각 프로세스별로 가지고 있는 tick값 외에, 전체 cpu가 받은 timer interrupt 횟수를 count하는 tick 변수를 새로 생성한다. 이 값이 100의 배수가 될 때마다 모든 job들을 현재 큐에서 pop하고 Q0으로 push한다.

**2.  Stride scheduling**

Stride scheduling 알고리즘에 의해 스케줄링되는 프로세스들은 Ticket, Stride, Pass값을 통해 관리받는다. Stride scheduling 알고리즘 입장에서는 MLFQ 알고리즘 자체를 하나의 프로세스로 생각한다. 다시 말해 MLFQ 또한 Ticket, Stride, Pass 값을 갖는 것이다.

*  Ticket 관리

초기값으로 MLFQ가 100장의 티켓을 가지도록 설정한다. 이 상태에서 MLFQ에 의해 스케줄링되고 있던 ProcessA가 set_cpu_share(20)을 call 했다고 가정해보자. 그러면 A는 20장의 티켓을 가지고 MLFQ에서 빠져나가는 것으로 생각한다. 결과적으로 MLFQ는 80장의 티켓을 갖게 되고 A는 20장의 티켓을 갖게 된다. 이 상태에서 ProcessB가 set_cpu_share(30)을 call하면 MLFQ는 50장, A는 20장, B는 30장의 티켓을 갖게 되도록 한다. 
추가적으로 MLFQ가 최소 20%의 cpu점유율을 가져야 한다는 조건은 MLFQ가 최소 20장의 티켓을 가져야 한다는 조건을 통해 예외처리가 가능하다.

*  Stride 관리

Stride = 12000/(# of tickets)를 이용해 계산한다. 위의 예시를 이용해 MLFQ, A, B의 Stride를 계산해보면 다음과 같다. 

MLFQ: 12000/50 = 240

A: 12000/20 = 600

B: 12000/30 = 400

분자를 12000으로 설정한 이유는 약수의 개수가 많은 수를 설정한 것이다.
Stride값은 set_cpu_share 이 call될 때 마다 업데이트해주면 된다.

*  Pass 관리

Pass값은 프로세스가 한번 실행될 때마다 해당 프로세스의 Stride만큼 더해주면 된다. 다만 set_cpu_share를 통해 MLFQ에서 막 빠져나온 프로세스의 경우 Pass값을 0으로 설정해서는 안된다. CPU를 독점하게 되어 공정성을 잃기 때문이다. 따라서 현재 Stride scheduling에 의해 관리받고 있는 프로세스들(MLFQ 포함)의 Pass 값들 중 최솟값과 같게 설정 해준다.