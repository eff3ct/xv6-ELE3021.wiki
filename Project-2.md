# LWP Wiki

# Project 2 [Light-Weight Process]

---

## Design

- **********exec2:********** 할당하는 스택의 크기만 변경.
- ********************************setmemorylimit:******************************** process 구조체에 최대 메모리를 나타내는 변수를 하나 추가해서 구현.
- ******************pmanager:****************** 기본적으로 sh.c의 쉘 구현을 참고.
    - 명령어 파싱은 명세에 맞도록 새로 구현.
    - execute의 경우 BACK 명령어 처리를 참고하여 구현.
    - list는 새로운 시스템콜을 만들어 구현할 예정.
        - get_pinfo() 라는 함수로 만듦.
    - kill은 기존의 kill 이용.
    - memlim은 만들어 놓은 시스템콜을 그대로 이용.
    - exit을 통해 루프 탈출 → 프로그램 종료.
    - 명령어의 크기를 고려하여 입력받을 배열의 크기를 512정도로 설정.
- ******************************thread_create:****************************** fork와 exec등의 프로세스를 생성 / 복제하는 함수를 참고하여 섞어 구현.
- ************************thread_join:************************ wait의 매커니즘을 가지고 와서 구현.
- **************************thread_exit:************************** exit의 매커니즘을 가지고 와서 구현.
- **스레드 구조체**는 프로세스 구조체를 가져와 같이 쓰는 것으로 계획.
    - 이를 통해 추가적인 스케줄러 수정 없이 설계 가능함.
    - thread_t는 uint로 설정하여, tid를 돌려주게끔 설정.
    - tid값은 1부터 할당되며, 새로운 스레드가 생길 때마다 1씩 증가하는 형태.
- **fork, exec, sbrk, kill, sleep, pipe, exit**
    - fork → 기존 fork 코드를 크게 고치지 않고 
    새로 복제되는 프로세스를 ‘프로세스’임을 명시하는 것으로 가볍게 수정
    - exec, exit → 모든 스레드 종료 후 같은 루틴을 따라감.
    - kill → 하나만 kill 하는 것을 변경하여, pid를 가진 모든 프로세스를 kill하게 함.
    - sleep, pipe → 건드리지 않아도 됨.
    - sbrk → 가장 끝을 가르키는 sz를 들고 있게 하고, 이 부분부터 할당하도록 설계.

---

## Implement

### Overall

- `exec2` 는 `vstack.c` 에 구현함.
    - 기존 `exec` 함수에서 유저 스택을 `stacksize` 크기 만큼 할당하도록 수정함.
- `setmemorylimit` 는 `memlimit.c` 에 구현함.
    - `proc` 구조체에 `max_memory` 를 추가하여, 해당 항목을 `limit` 만큼 바꾸게 수정함.
- `pmanager` 는 `pmanager.c` 에 구현함.
    - 먼저, 지속적으로 커맨드를 받기 위해 메인 함수에서는 반복문을 돌며 커맨드를 받음.
        - 만약, 명령어가 `exit`이면 종료함.
    - `exit` 이외의 명령어에 대해서는 `fork` 로 자식 프로세스를 만들어 해당 프로세스에서 파싱 및 명령어 처리를 함. 이때, 부모프로세스는 처리하는 동안에는 `wait` 하고 있음.
    - `execute` 명령어의 경우 `fork` 를 한번 더 수행하도록 하여 `sh.c`의 BACK 명령어처럼 처리할 수 있게끔 함.
    - 나머지 명령어는 형식이 맞는다면, 실행시키고 결과를 출력함.
- `thread` 는 `thread.c` 에 구현함.
    - 기존 프로세스 구조체를 그대로 사용하고, 
    `tid, master, ret_val, is_thread` 멤버들로 스레드를 관리함.
    - `thread_create` 는 fork, exec의 코드 부분을 가져와 구현함.
        - [ 스레드 할당 → 유저 스택 할당 →  유저 스택에 함수 할당 ] 의 흐름으로 구현되어 있음.
    - `thread_exit` 은 `proc.c` 의 `exit` 코드를 참고하여 작성.
    - `thread_join` 은 `proc.c` 의 `wait` 코드를 참고하여 작성.
- `fork, exec, sbrk, kill` 등의 함수는 스레드를 고려하여 수정함.

---

## System Calls

```c
#define SYS_exec2  22
#define SYS_setmemorylimit 23
#define SYS_thread_create 24
#define SYS_thread_exit 25
#define SYS_thread_join 26
#define SYS_get_pinfo 27
```

- 새로운 시스템콜들은 이와 같이 번호를 할당함.
- `get_pinfo` 함수는 `pmanager` 에서 `list` 명령어에 사용하기 위해 설계함.

### exec2

- `vstack.c`

```c
// Allocate (stacksize + 1) pages at the next page boundary.
  sz = PGROUNDUP(sz);
  if((sz = allocuvm(pgdir, sz, sz + (stacksize + 1) * PGSIZE)) == 0)
    goto bad;
  clearpteu(pgdir, (char*)(sz - (stacksize + 1) * PGSIZE));
  sp = sz;
```

- exec 함수를 가져와 위 부분을 수정함.
    - 이를 통해 `stacksize` 개의 페이지를 할당함.

### setmemorylimit

- `memlimit.c`

```c
for(p = ptable.proc; p < &ptable.proc[NPROC]; ++p) {
    if(p->pid == pid) {
      p->max_memory = limit;
      release(&ptable.lock);
      return 0;
    }
  }
```

- `proc` 구조체에 `max_memory` 를 만들고 `pid` 를 순회하며 찾아서 해당 값으로 설정해줌.

## Thread (LWP)

### thread_create

- `thread.c`
- `alloc_thread -> alloc_ustack -> ustack 설정 -> sz 공유` 순으로 실행됨.
    - `alloc_thread()`
        - `allocproc` 을 들고와서 수정함.
        - 먼저 처음에는 사용하지 않는 프로세스를 찾아 이렇게 기본 설정을 함.
        현재 프로세스가 스레드인 경우에는 마스터(메인 스레드)를 현재의 마스터로 설정.
            
            ```c
            // 스레드를 할당합니다.
                  p->max_memory = 0;
                  p->tid = ++thread_id;
                  p->is_thread = 1;
                  p->pid = myproc()->pid;
                  p->state = EMBRYO;
            
            // 스레드의 부모를 설정합니다.
                  p->parent = curproc;
                  p->master = (curproc->is_thread == 1) ? curproc->master : curproc;
            
            // 커널 스택을 할당합니다.
                  if((p->kstack = kalloc()) == 0) {
                    p->state = UNUSED;
                    return (void*)0;
                  }
            ```
            
        - 이후 fork의 루틴을 따라가며, 현 프로세스의 트랩프레임을 넣어줍니다. 
        마지막에 `pgdir` 를 공유시켜 `LWP` 를 만듭니다.
            
            ```c
            // 스택 포인터 입니다.
                  char* sp = p->kstack + KSTACKSIZE;
            
                  // 트랩 프레임 크기 만큼 할당합니다.
                  sp -= sizeof *p->tf;
                  p->tf = (struct trapframe*)sp;
            
                  // 스레드의 트랩 프레임을 설정합니다.
                  *p->tf = *curproc->tf;
            
                  sp -= 4;
                  *(uint*)sp = (uint)trapret;
            
                  // 컨텍스트 크기 만큼 할당합니다.
                  sp -= sizeof *p->context;
                  p->context = (struct context*)sp;
                  memset(p->context, 0, sizeof *p->context);
                  p->context->eip = (uint)forkret;
            
                  // 페이지 테이블을 공유합니다.
                  p->pgdir = curproc->pgdir;
            ```
            
    - `alloc_ustack()`
        - `exec` 에서 코드 일부분을 가져옴.
            
            ```c
            trd->master->sz = PGROUNDUP(trd->master->sz);
              if((trd->master->sz = allocuvm(trd->master->pgdir, trd->master->sz, trd->master->sz + 2 * PGSIZE)) == 0) {
            ...
            ```
            
        - 유저 스택을 할당하고 종료.
    - `ustack` 설정
        - `exec` 에서 코드 일부분을 가져와서 상황에 맞게 수정함.
        - `start_routine(arg)` 를 실행할 수 있게 변형.
            
            ```c
            // 스레드의 스택에 실행할 함수와 인자를 넣습니다.
              uint sp = trd->sz;
              uint ustack[2];
              ustack[0] = 0xffffffff;
              ustack[1] = (uint)arg;
              sp -= 2 * sizeof(uint);
              if(copyout(trd->pgdir, sp, ustack, 2 * sizeof(uint)) < 0) {
                return -1;
              }
              trd->tf->eip = (uint)start_routine;
              trd->tf->esp = sp;
            ```
            
    - `sz` 공유
        - 현재 생성된 모든 스레드에 같은 `sz` 를 공유시킴.
            
            ```c
            // 모든 스레드에서 sz를 공유합니다.
              for(struct proc* p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
                if(p->pid == trd->pid) 
                  p->sz = trd->sz;
              }
            ```
            
    - 이후, 마무리 설정을 하고 함수를 끝마침.

### thread_exit

- `thread.c`
- `exit` 코드를 가져와 변형함.
    - 스레드만 종료시키게 하였고, 나머지 매커니즘은 `exit` 과 동일함.
    - `retval` 은 `proc` 구조체에 `ret_val` 을 만들어 해당 멤버에 저장함.

### thread_join

- `thread.c`
- `wait` 코드를 가져와 변형함.
    - `pgdir` 은 `free` 하지 않고 (공유되고 있으니까) 나머지 자원을 회수함.
    - 저장된 `retval` 을 꺼내 돌려줌.
    - 이외의 흐름은 `wait` 과 크게 다르지 않음.

### get_pinfo

- `get_pinfo.c`
- `RUNNING, RUNNABLE` 만 찾아서 출력하는 시스템 콜로 구현함
    
    ```c
    cprintf("\n[INFO] Running processes.\n");
      for(i = 0, p = ptable.proc; p < &ptable.proc[NPROC]; ++p, ++i) {
        // RUNNABLE 혹은 RUNNING인 프로세스들만 출력합니다.
        if(p->state == RUNNABLE || p->state == RUNNING) {
          cprintf("========================\n");
          cprintf("Name: %s\n", p->name);
          cprintf("pid: %d\n", p->pid);
          cprintf("The number of stack pages: %d\n", p->stack_size);
          cprintf("Allocated memory: %d\n", p->sz);
          cprintf("Max limit of memory: %d\n", p->max_memory);
        }
      }
      cprintf("========================\n\n");
    ```
    

## Pmanager

- 기본적으로 `sh.c` 의 구현을 참고함.

### 명령어 파싱

- `run_cmd()` 초반부에 파싱함.
    - 공백 기준으로 3개의 단어만 보면 되므로 3개만 읽도록 설계함.
    - `cmd, arg0, arg1` 으로 구분되어 있음.
        - `cmd` 는 명령어,  `arg0, arg1` 은 각각 명령어별로 필요한 인자들.
    - 공백으로 구분하여 파싱함.
    - 이때, 엔터를 고려하여 (10번) 값을 파싱하도록 설계함.
        
        ```c
        char* p = buf;
          char* e = p + strlen(p);
          for(int i = 0, j = 0; p < e; ++p) {
            if(*p != ' ' && *p != 10) {
              // printf(1, "[DEBUG]: *p: %d\n", *p);
              tmp[i++] = *p;
            }
            else {
              tmp[i] = 0;
              if(j == 0) strcpy(cmd, tmp);
              else if(j == 1) strcpy(arg0, tmp);
              else if(j == 2) strcpy(arg1, tmp);
              j++; i = 0;
            }
          }
        ```
        

### 메인 함수

- `while` 문을 돌며, 반복하여 커맨드를 받도록 설계함.
- 이때, `exit` 은 따로 처리해줌. (`fork` 이후에 처리하면 종료시키기 곤란함.)
- `fork` 로 자식 프로세스가 명령어 처리를 하도록 함.
    
    ```c
    while(get_cmd(buf, BUF_SZ) >= 0) {
        if(buf[0] == 'e' && buf[1] == 'x' && buf[2] == 'i' && buf[3] == 't' && buf[4] == 10 && buf[5] == 0)
          exit();
        // 명령어는 자식 프로세스에서 실행됩니다.
        if(_fork() == 0)
          run_cmd(buf);
        wait();
      } 
    ```
    

### 명령어 처리

- `run_cmd` 의 후반부에서 처리함.
- 명령어가 없으면 무시함.
- 공백으로 시작하면, 에러 처리.
- `kill, list, memlim, list` : 각자의 시스템콜로 실행함.
- `execute` : `fork` 를 한번 더 하고, 자식 프로세스에서 해당 시스템콜을 실행함.
    - 이때, 부모는 기다리지 않고 계속 실행하여 함수를 종료함.
    - 이렇게 하면, 자식프로세스는 혼자서 돌게 되고, `pmanager` 가 기다리지 않게 됨.
    - 해당 부분은 `BACK` 의 처리를 참고함.
        
        ```c
        // exec2 시스템콜을 이용해 path의 프로그램을 실행합니다.
          else if(!strcmp(cmd, "execute")) {
            if(strlen(arg0) == 0 || strlen(arg0) > 50) err("exec: invalid path");
            if(!check_str(arg0)) err("exec: invalid path");
            if(strlen(arg1) == 0 || strlen(arg1) > 10) err("exec: invalid stacksize");
            if(atoi(arg1) < 0 || atoi(arg1) > UPPER_BOUND) err("exec: invalid stacksize");
        
            char* argv[] = { arg0, 0 };
        
            if(_fork() == 0 
            && exec2(arg0, argv, atoi(arg1)) != 0) printf(2, "[ERROR] exec: %s failed.\n", arg0);
          }
        ```
        

## System Call Modifications

### fork

- `fork` 가 일어나면, `is_thread` 를 0으로 변경하여 `process` 상태로 바꿈.

### exec

- `exec` 이 일어나면, 현재 프로세스를 메인 스레드로 변경하고, 모든 스레드를 정리함.
    - `inherit_master, thread_clear` 을 차례로 실행하여 구현함.
- 이를 통해, 하나의 프로세스만 남기고 모두 정리된 상태에서 `exec` 이 가능하도록 함.

### sbrk

- `growproc` 에서 `sz` 를 다르게 바꿈.
    - 스레드인 경우 `master` 의 `sz` 를 가져오게 하였고, 그렇지 않은 경우 그대로 사용함.
- 이후, 스레드인 경우에 모든 `sz` 를 공유시킴.

### kill

- 한 프로세스만 `kill` 하던 부분을 변경하여, `pid` 를 가진 모든 프로세스/스레드를 kill함.

### sleep, pipe

- 현재 구현으로는 변경점 없음.

### exit

- `exec` 과 마찬가지로 `inherit_master, thread_clear` 로 스레드를 정리하고 구현함.
- 나머지 프로세스들을 종료시키고 본인을 종료시키는 식으로 구현되어있음.
- `inherit_master` 는 다음과 같음.
    - 현재 프로세스로 `master` 를 변경하고, 종료함.
    
    ```c
    acquire(&ptable.lock);
      if(curproc->is_thread == 0) {
        release(&ptable.lock);
        return;
      }
      curproc->parent = curproc->master->parent;
      curproc->master = 0;
      curproc->is_thread = 0;
      for(struct proc* p = ptable.proc; p < &ptable.proc[NPROC]; ++p) {
        if(p == curproc) continue;
        if(p->pid == curproc->pid)
          p->master = curproc;
      }
      release(&ptable.lock);
    ```
    
- `thread_clear` 는 `wait` 에서 자원 정리하는 것과 같이 자신을 제외한 모든 스레드를 찾아내어 자원회수하여 종료시킴.
    
    ```c
    acquire(&ptable.lock);
      for(p = ptable.proc; p < &ptable.proc[NPROC]; ++p) {
        if(p->pid == pid && p != curproc) {
          kfree(p->kstack);
          p->kstack = 0;
          p->pid = 0;
          p->parent = 0;
          p->name[0] = 0;
          p->killed = 0;
          p->state = UNUSED;
          p->master = 0;
          p->is_thread = 0;
          p->tid = 0;
          p->stack_size = 0;
          p->max_memory = 0;
    
          for(int fd = 0; fd < NOFILE; fd++){
            if(p->ofile[fd]){
              fileclose(p->ofile[fd]);
              p->ofile[fd] = 0;
            }
          }
        }
      }
      release(&ptable.lock);
    ```
    

---

## Result

- 빌드 커맨드
    - make clean; make; make fs.img; ./bootxv6.sh
    - ./bootxv6.sh는 아래와 같음.
    
    ```bash
    #!/usr/bin/zsh
    qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512
    ```
---

## Trouble Shooting

- `pmanager` 의 `list` : `get_plist` 시스템콜 구현 후 코드 작성 시 trap 14 발생
    - 기존 설계에서 공용으로 사용하는 구조체를 없애고 
    시스템콜에서 그냥 출력하도록 하여 해결함.
- 스레드가 함수를 실행하는 것을 어떻게 만들 것인가?
    - exec 함수를 분석하는 것이 핵심이었음.
        - 스택 포인터를 직접 조작해 함수를 넣어주고 인자도 넣을 수 있음.
        - 아래 링크 자료를 참고했음.
        - https://oslab.kaist.ac.kr/wp-content/uploads/2020/11/week14-call-stack.pdf
            
- 함수가 실행되고 혼자 부팅이 다시 되는 현상?
    - join함수를 만들 때, pgdir을 free해주는 실수를 함.
- background 실행 시 zombie 해결 방법
    - 기본 xv6에서도 & 넣어서 실행하니 zombie 발생함.
    - 시스템 설계이므로 괜찮은 것을 알게 됨.
- sbrk 동작 설계
    - main thread를 master를 설정하고 해당 master의 sz를 사용하게끔함.
        - 모든 스레드가 이 sz를 사용하게끔 만들어서 해당 부분부터 메모리를 늘릴 수 있도록 만듦.
        - 해당 방법이 잘 먹히지 않아, **모든 스레드의 sz를 공유**시켰더니 해결함.
- kill, exec, exit 설계
    - 해당 함수를 부른 프로세스를 master로 바꾸고 해당 프로세스 이외의 스레드를 모두 강제 종료 시키고 함수 흐름을 따라가도록 바꿈.