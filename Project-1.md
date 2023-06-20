<html>
<body>
<!--StartFragment--><h1>MLFQ Scheduler Wiki</h1>

<h1>Project 1 [MLFQ Scheduler]</h1>
<hr>
<h2>Design</h2>
<ul>
<li>스케줄러의 큐 대기열은 Linked List 기반의 Circular Queue 자료구조로 구현.</li>
<li>schedulerLock은 따로 전역변수를 사용해 조건문으로 우선 처리 코드영역 생성.</li>
<li>큐의 관리는 기존 <code>ptable</code>락을 사용해 같이 관리.</li>
<li>우선순위 큐는 기존 큐의 구조에 가장 우선이 되는 프로세스를 뽑아올 수 있는 인터페이스 함수로 구현.
<ul>
<li>해당 인터페이스 함수는 완전 탐색을 통해 구현. O(P) 만큼의 시간이 걸림. (P는 프로세스 개수)</li>
<li>프로세스 상태의 변경이 있기 때문에, 자료구조 힙을 통한 구현이 어려울 것으로 생각, 완전탐색이 낫다는 판단.</li>
</ul>
</li>
</ul>
<h2>Implement</h2>
<h3>Overall</h3>
<ul>
<li>기존 <code>proc.c</code>의 <code>scheduler</code>를 MLFQ scheduler로 변경함.</li>
<li><code>queue.c</code>에 큐를 조작하는 API들을 제공하도록 만듦.
<ul>
<li>기본적으로 Circular Queue로 구현되어 있음.</li>
<li>Linked List 기반 구현임.</li>
</ul>
</li>
<li>global tick은 <code>ticks</code>이며, 100이될때마다 0으로 초기화됨.
<ul>
<li>해당 시점에 boosting이 일어남.</li>
</ul>
</li>
</ul>
<hr>
<h3>System Call Implementations</h3>
<ul>
<li>시스템 콜 번호는 다음과 같이 할당되어 있음.</li>
</ul>
<pre><code class="language-c">#define SYS_schedulerLock   22
#define SYS_schedulerUnlock 23
#define SYS_setPriority     24
#define SYS_getLevel        25
#define SYS_yield           26
</code></pre>
<h3>yield</h3>
<ul>
<li><code>proc.c</code>에 구현되어 있음.</li>
<li>기존 system call의 wrapper function을 만들어 구현함.</li>
</ul>
<h3>schedulerLock</h3>
<ul>
<li><code>schedulerlock.c</code>에 구현되어 있음.</li>
<li>패스워드로 받은 값을 검사하고, 락을 거는 방식으로 구현되어 있음.
<ul>
<li>락이 걸려있는데 락을 걸려 시도한다면, <code>panic</code>으로 오류 메세지를 출력하고 비정상 종료함.</li>
<li>패스워드를 잘못 입력할 시 아래와 같은 코드를 실행함. (pid, 사용한 time quantum, queue level 출력 후 현재 프로세스 kill)</li>
</ul>
</li>
</ul>
<pre><code class="language-c">    cprintf(&quot;\\\\n----------------------------------------\\\\n&quot;);
    cprintf(&quot;[ERROR] Scheduler lock failed. Killing current process.\\\\n&quot;);
    cprintf(&quot;[INFO] pid: %d, quantum: %d, level: %d\\\\n&quot;, myproc()-&gt;pid, 2 * myproc()-&gt;queue_level + 4 - myproc()-&gt;run_ticks, myproc()-&gt;queue_level);
    cprintf(&quot;----------------------------------------\\\\n\\\\n&quot;);
    kill(myproc()-&gt;pid);

</code></pre>
<ul>
<li>129번 인터럽트 발생 시, trap 핸들러에서 처리하도록 함.</li>
</ul>
<pre><code class="language-c">  case T_SCHED_LOCK:
    schedulerLock(2021093054);
    break;
</code></pre>
<ul>
<li>유저 모드에서 인터럽트를 허용하기 위해 아래 코드를 <code>tvinit</code>에 추가함.</li>
</ul>
<pre><code class="language-c">SETGATE(idt[T_SCHED_LOCK], 1, SEG_KCODE&lt;&lt;3, vectors[T_SCHED_LOCK], DPL_USER);
</code></pre>
<h3>schedulerUnlock</h3>
<ul>
<li><code>schedulerlock.c</code>에 구현되어 있음.</li>
<li>패스워드로 받은 값을 검사하고, 스케줄러 락을 해제함.
<ul>
<li>패스워드가 틀리면 schedulerLock과 동일하게 메세지 출력하고 kill함.</li>
<li>락이 풀려있는데 풀려고 하면, 에러 메세지를 출력하고 종료함.</li>
</ul>
</li>
<li>130번 인터럽트 발생 시, trap 핸들러에서 처리하도록 함.</li>
</ul>
<pre><code class="language-c">  case T_SCHED_UNLOCK:
    schedulerUnlock(2021093054);
    break;
</code></pre>
<ul>
<li>유저 모드에서 인터럽트를 허용하기 위해 아래 코드를 <code>tvinit</code>에 추가함.</li>
</ul>
<pre><code class="language-c">SETGATE(idt[T_SCHED_UNLOCK], 1, SEG_KCODE&lt;&lt;3, vectors[T_SCHED_UNLOCK], DPL_USER);
</code></pre>
<h3>setPriority</h3>
<ul>
<li><code>setpriority.c</code>에 구현되어 있음.</li>
<li>프로세스 테이블을 돌며 pid를 찾아 해당 프로세스의 우선순위를 변경함.</li>
</ul>
<h3>getLevel</h3>
<ul>
<li><code>getlevel.c</code>에 구현되어 있음.</li>
<li><code>myproc()-&gt;queue_level</code>을 리턴하도록 함.</li>
</ul>
<hr>
<h3><code>queue.c</code></h3>
<h3>APIs</h3>


API | 설명 | 구현
-- | -- | --
void init_queue(struct proc_queue* q, int tq) | 큐 초기화 | q에 tq값을 time quantum으로 설정하고, <br> 큐의 앞과 끝을 연결함.
int is_empty(struct proc_queue* q) | 큐가 비어있는지 여부를 리턴 | q의 front가 NULL인지 검사해서 리턴
struct proc* front(struct proc_queue* q) | 큐의 가장 앞을 리턴 | q의 front를 리턴
void pop_proc(struct proc_queue* q) | 큐의 앞을 제거 | q의 front의 다음 노드를 front로 설정함
void unlink_proc(struct proc_queue* q, struct proc* p) | 큐에서 특정 프로세스 제거 | q의 크기가 0이면 panic으로 종료 <br> q의 크기가 1이면 비어있는 큐를 만들고 종료 <br> q의 크기가 2이상이면, p의 이전 노드를 찾아 p의 다음노드랑 연결시켜 p를 제거함.
void push_proc(struct proc_queue* q, sturct proc* p) | 큐의 끝에 프로세스 삽입 | q에 p를 마지막에 삽입함.
void set_front(struct proc_queue* q, struct proc* p) | 큐의 가장 앞을 다른 프로세스로 설정 | q의 front를 p로 설정
int exists(struct proc_queue* q, struct proc* p) | 큐에 해당 프로세스가 존재하는 지 리턴 | q에 p가 있는지를 검사
void clear_queue(struct proc_queue* q) | 큐를 비움 | q를 비어있게 만듦.
struct proc* top_pri_queue(struct proc_queue* pq) | 우선순위 큐의 가장 위를 리턴 | 우선순위 0부터 3까지 순회하면서 가장 먼저 걸리는 프로세스를 찾아 리턴함. <br> 찾지 못할 경우 NULL 리턴


<h3><code>proc.h</code></h3>
<ul>
<li>수정한 점
<ul>
<li>기존 proc 구조체를 큐의 노드 하나로 쓰기위해 수정을 가함.
<ul>
<li><code>struct proc* next</code> - 링크드 리스트 기반 구현이기 때문에 다음 노드를 저장하는 멤버임.</li>
<li><code>int priority</code> 현재 우선순위 값.</li>
<li><code>int run_ticks</code> 현재 얼마만큼의 틱을 사용했는지 저장한 값.</li>
<li><code>int queue_level</code> 현재 프로세스가 속한 큐의 레벨.</li>
</ul>
</li>
<li><code>struct proc_queue</code>를 추가함.
<ul>
<li><code>struct proc* front</code> 큐의 앞</li>
<li><code>struct proc* end</code> 큐의 끝</li>
<li><code>int time_quantum</code> 큐의 time quantum 값</li>
<li><code>int size</code> 큐의 크기</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h3><code>proc.c</code></h3>
<h3>MLFQ scheduler</h3>
<ul>
<li>
<p>큐는 다음과 같은 정책을 따름.</p>
<ul>
<li>큐의 유효한 오브젝트는 RUNNABLE / RUNNING 프로세스이다.
<ul>
<li>이외의 오브젝트는 유효하지 않은 것으로 판단하여 큐에서 제거한다.</li>
</ul>
</li>
<li>L0, L1은 1 tick씩 들어온 순서대로 돌아가며 프로세스를 처리한다.</li>
<li>L2는 우선순위에 따라 힝상 가장 높은 우선순위를 먼저 처리한다.</li>
</ul>
</li>

<li>
<p><strong>priority boosting은 <code>ticks</code>가 100(=0)이 될 때 동작함.</strong></p>
<ul>
<li>모든 큐를 비워주고, 프로세스 테이블을 돌아보면서 RUNNABLE들을 priority = 3으로 만든 후 L0 큐에 삽입하도록함.</li>
</ul>
</li>
<li>
<p><strong>기본적으로 L0, L1은 front를 바꾸면서 서비스할 프로세스들을 선택함.</strong></p>
<ul>
<li>항상 큐의 가장 앞을 보고, 해당 프로세스가 RUNNABLE이면 실행함.</li>
<li>1 tick 실행 이후 해당 프로세스의 next를 front로 설정해줌.</li>
<li>큐에서 꺼낸 프로세스의 상태가 RUNNABLE이 아니면 큐에서 제거하고 다시 큐를 보도록 짬.</li>
</ul>
</li>
<li>
<p><strong>만약, 프로세스의 run_ticks가 큐의 time quantum과 같아지면, 해당 프로세스를 다음 큐에 삽입하고 현재 큐에서는 제거함.</strong></p>
<ul>
<li>L2 큐에서 프로세스의 run_ticks가 time quantum이 되면, 프로세스의 priority를 1 감소시킴 0이면 그대로 유지함.</li>
</ul>
</li>
<li>
<p><strong>schedulerLock이 호출된 경우 해당 프로세스만 100 tick 만큼 run 시키되, &lt;br&gt; 이전에 프로세스가 종료되면 락을 풀고 원래의 MLFQ scheduler로 돌아감.</strong></p>
<ul>
<li>우선적으로 처리했던 프로세스가 RUNNABLE일 경우 <code>reserved</code> 변수로 잠시 저장해두고, L0의 가장 앞에 들어가도록 코드를 짬.</li>
</ul>
</li>
<li>
<p><strong>큐에 넣는 시점은, <code>userinit</code>과 <code>fork</code>가 이루어질 때임.</strong></p>
</li>
<li>
<p><strong><code>yield</code>를 시스템 콜에 등록하기 위해 <code>sys_yield</code>라는 wrapper 함수를 만듦.</strong></p>
</li>
</ul>
<hr>
<h2>Result</h2>
<ul>
<li>빌드 커맨드
<ul>
<li>make clean; make; make fs.img; ./bootxv6.sh</li>
<li>./bootxv6.sh 는 아래와 같음.</li>
</ul>
</li>
</ul>
<pre><code class="language-bash">#!/usr/bin/zsh
qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512
</code></pre>
<ul>
<li>

<h2>Trouble Shooting</h2>
<h3><strong>큐의 구현은 어떻게 할 것인가?</strong></h3>
<ul>
<li>힙에 동적할당이 어려워 보임.</li>
<li>프로세스 구조체 자체를 노드로 만들어 해결함.</li>
<li><code>proc_queue</code> struct를 만들고 큐를 관리함.</li>
</ul>
<h3><strong>시스템콜 테스트</strong></h3>
<ul>
<li>시스템콜을 테스트하기 위해 유저프로그램을 만들어서 테스트 함.
<ul>
<li><code>syscall_test.c</code>에 테스트 커맨드들을 구현함.</li>
<li><code>syscall_test [command] [arg]</code> 형식으로 받음.</li>
<li>lock, set, get, intlock, intunlock, longlock, unlocktest 정도를 구현해서 테스트해봤고, 각각 schedulerLock 테스트, setPrority 테스트, getLevel 테스트, 129번 시스템콜 테스트, 130번 시스템콜 테스트, 스케줄러락을 걸고 긴 task를 수행하는 테스트, 스케줄러락을 걸었다가 푸는 테스트를 의미함.</li>
</ul>
</li>
</ul>
<h3><strong>큐의 프로세스 관리는 어떻게 할 것인가?</strong></h3>
<ul>
<li>RUNNABLE한 프로세스만 놓여있는 디자인으로 설계하고 싶었음.</li>
<li><code>fork</code>, <code>userinit</code>함수에서 RUNNABLE로 바뀔 때, 큐에 프로세스를 삽입함.</li>
<li>다른 상태로 바뀌는 프로세스들은 따로 처리하고 있지 않다가, 스케줄링할 때 RUNNABLE하지 않으면 프로세스를 내보냄.</li>
<li><code>wakeup</code>, <code>kill</code>에서 상태가 바뀔 때 큐에 있는지 확인하고 처리해줌.</li>
</ul>
<h3><strong>현재 프로세스가 속한 큐 레벨을 어떻게 가져올 것인가?</strong></h3>
<ul>
<li>myproc() 이라는 함수가 있었음. 해당 함수를 가져와서 사용함.</li>
</ul>
<h3>락의 처리</h3>
<ul>
<li>락을 가지고 진입하면 에러가 나는데 처리할 방법이 필요함.
<ul>
<li>원래 큐에 거는 락이 따로 있었지만, 해당 락을 <code>ptable.lock</code>에 합쳐서 좀더 편하게 구현하고 데드락 방지가 되게끔 간단한 락 구현을 함.</li>
</ul>
</li>
</ul>
<h3><strong>우선순위의 구현은 어떻게 할 것인가?</strong></h3>
<ul>
<li>처음에는 우선순위큐를 만들어야겠다고 생각함.</li>
<li>따라서, 자료구조 힙을 만들어 관리했으나, 중간에 우선순위 변경 및 노드 삭제가 이루어진다는 점을 고려하지 못해서 금방 폐기함.</li>
<li>기존 큐 구조체를 사용하되 우선순위를 고려해 첫 프로세스를 가져오는 인터페이스 함수를 작성해서 해결함.
<ul>
<li><code>queue.c</code>의 <code>top_pri_queue</code>라는 함수로 해결함.</li>
</ul>
</li>
</ul>
<h3><strong>schedulerLock은 어떻게 할 것인가?</strong></h3>
<ul>
<li>락이 걸려있는 지를 나타내는 변수를 하나 추가하여 해결함.</li>
<li>스케줄러에서 가장 우선으로 체크해서 락이 걸려있으면 해당 프로세스를 우선 처리함.</li>
<li>락을 걸고 실행할 프로세스는 하나의 원소만을 허용하는 큐를 만들어 해당 큐에 저장하여 기존 API들을 다 사용할 수 있도록 함.</li>
</ul>
<!--EndFragment-->
</body>
</html>