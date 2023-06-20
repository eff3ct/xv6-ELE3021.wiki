# Project3 Wiki

# Project3

### [Multi-Indirect | Symbolic Link | Sync]

---

## Design

### Multi Indirect

- 기존 Single Indirect 구조를 모방하여 구현.
    - NDIRECT의 크기를 10으로 줄이고, 남는 공간에 Double Indirect, Tripple Indirect 구현.
    - bmap, itrunc 수정하여 구현.

### Symbolic Link

- Soft link 파일에 실제 파일의 위치를 기록하는 것으로 따라가게 구현.
    - 파일 위치를 읽어 해당 파일로 리다이렉트함.
    - 시스템 콜 open 수정
        - 해당 함수에서 recursive하게 파일 위치를 찾아가게 함.
    - 다만, 위의 구현으로 하면, Soft link 자체의 inode status를 찍을 수 없음.
        - ls.c를 수정함.
            - ls를 수정하여 제대로 메타데이터가 출력되도록 시스템콜 구현.

### Sync

- 기존 commit의 일을 sync가 호출되면 하도록 구현.
    - begin_op, end_op를 각각 어떤 트랜잭션의 시작, 끝으로 보는 시각으로 구현.
    - sync에서는 이 트랙잭션들이 올라간 버퍼의 내용을 반영하는 함수로 구현.

---

## Implement

### Overall - [Multi-Indirect]

- Tripple Indirect가 $128^3$ 개의 블록을 가질 수 있기 때문에, `FSSIZE`를 `2097152`로 변경함.
- `dinode` 구조체의 구조를 수정함.
    
    ```c
    #define NDIRECT 10
    #define NINDIRECT (BSIZE / sizeof(uint))
    #define ND_INDIRECT (NINDIRECT * NINDIRECT)
    #define NT_INDIRECT (NINDIRECT * NINDIRECT * NINDIRECT)
    #define MAXFILE (NDIRECT + NINDIRECT + ND_INDIRECT + NT_INDIRECT)
    
    #define S_INDIRECT (NDIRECT + 0)
    #define D_INDIRECT (NDIRECT + 1)
    #define T_INDIRECT (NDIRECT + 2)
    ```
    
    - 기존, `NDIRECT` 값을 10으로 조정하여, 
    Double Indirect, Tripple Indirect를 넣을 공간을 확보함.
    - Single Indirect는 `addrs` 의 10번째 인덱스를 사용하고, 
    Double Indirect는 11번째, Tripple Indirect는 12번째를 사용하도록 조정함.
    - 이에 따라, `inode` 도 `addrs` 에 2개를 더 반영함.
- `bmap, itrunc`를 수정하여, 할당 및 삭제가 가능하도록 함.

### Multi-Indirect

- `bmap`
- Single Indirect Block의 구현을 참고하여 구현함.
    
    ```c
    	// Indirect block
      if(bn < NINDIRECT){
        // Load indirect block, allocating if necessary.
        if((addr = ip->addrs[S_INDIRECT]) == 0)
          ip->addrs[S_INDIRECT] = addr = balloc(ip->dev);
        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        if((addr = a[bn]) == 0){
          a[bn] = addr = balloc(ip->dev);
          log_write(bp);
        }
        brelse(bp);
        return addr;
      }
    ```
    
    - Single Indirect Block과 달리 Multi Indirect 같은 경우에는, 
    다계층으로 존재하기 때문에 이 점에 유의하여 코드를 작성하였음.
    - 아래와 같이 Double Indirect의 경우, 먼저 Double Indirect 블럭의 주소를 찾아서 할당을 해주고, 그 이후에 나머지 연산을 통해 주소를 찾아내어 현재 써야할 블럭을 찾아내게 함.
        - [ bn / INDIRECT, bn % INDIRECT ] 좌표가 현재 블럭이 됨.
            
            ```c
            // Double indirect block
              if(bn < ND_INDIRECT){
                // Load double indirect block, allocating if necessary.
                if((addr = ip->addrs[D_INDIRECT]) == 0)
                  ip->addrs[D_INDIRECT] = addr = balloc(ip->dev);
                bp = bread(ip->dev, addr);
                a = (uint*)bp->data;
                uint D_bn = bn / NINDIRECT;
                if((addr = a[D_bn]) == 0){
                  a[D_bn] = addr = balloc(ip->dev);
                  log_write(bp);
                }
                brelse(bp);
            
                bp = bread(ip->dev, addr);
                a = (uint*)bp->data;
                uint S_bn = bn % NINDIRECT;
                if((addr = a[S_bn]) == 0){
                  a[S_bn] = addr = balloc(ip->dev);
                  log_write(bp);
                }
                brelse(bp);
            
                return addr;
              }
            ```
            
    - Tripple Indirect도 이와 유사하게 구현, 다만 계층이 하나 더 늘어남.
        
        ```c
        // Triple indirect block
          if(bn < NT_INDIRECT){
            // Load triple indirect block, allocating if necessary.
            if((addr = ip->addrs[T_INDIRECT]) == 0)
              ip->addrs[T_INDIRECT] = addr = balloc(ip->dev);
            bp = bread(ip->dev, addr);
            a = (uint*)bp->data;
            uint T_bn = bn / ND_INDIRECT;
            if((addr = a[T_bn]) == 0){
              a[T_bn] = addr = balloc(ip->dev);
              log_write(bp);
            }
            brelse(bp);
        
            bp = bread(ip->dev, addr);
            a = (uint*)bp->data;
            // Load double indirect block, allocating if necessary.
            uint D_bn = (bn % ND_INDIRECT) / NINDIRECT;
            if((addr = a[D_bn]) == 0){
              a[D_bn] = addr = balloc(ip->dev);
              log_write(bp);
            }
            brelse(bp);
        
            bp = bread(ip->dev, addr);
            a = (uint*)bp->data;
            // Load indirect block, allocating if necessary.
            uint S_bn = bn % NINDIRECT;
            if((addr = a[S_bn]) == 0){
              a[S_bn] = addr = balloc(ip->dev);
              log_write(bp);
            }
            brelse(bp);
            return addr;
          }
        ```
        
- 이와 같은 부분으로 Multi-Indirection에서 할당 부분을 구현함.
- `itruncate`
    - 삭제에 해당하는 부분을 구현. 기존의 코드를 활용하여 재작성함.
    
    ```c
    // Double indirect block
      if(ip->addrs[D_INDIRECT]) {
        bp = bread(ip->dev, ip->addrs[D_INDIRECT]);
        a = (uint*)bp->data;
        for(i = 0; i < NINDIRECT; i++) {
          if(a[i]) {
            bp = bread(ip->dev, a[i]);
    
            uint* b = (uint*)bp->data;
            b = (uint*)bp->data;
            for(j = 0; j < NINDIRECT; j++) {
              if(b[j]) bfree(ip->dev, b[j]);
            }
            brelse(bp);
            
            bfree(ip->dev, a[i]);
          }
        }
        brelse(bp);
        bfree(ip->dev, ip->addrs[D_INDIRECT]);
        ip->addrs[D_INDIRECT] = 0;
      }
    
      // Triple indirect block
      if(ip->addrs[T_INDIRECT]) {
        bp = bread(ip->dev, ip->addrs[T_INDIRECT]);
        a = (uint*)bp->data;
        for(i = 0; i < NINDIRECT; i++) {
          if(a[i]) {
            bp = bread(ip->dev, a[i]);
    
            uint* b = (uint*)bp->data;
            for(j = 0; j < NINDIRECT; j++) {
              if(b[j]) {
                bp = bread(ip->dev, b[j]);
    
                uint* c = (uint*)bp->data;
                for(int k = 0; k < NINDIRECT; k++) {
                  if(c[k]) bfree(ip->dev, c[k]);
                }
                brelse(bp);
    
                bfree(ip->dev, b[j]);
              }
            }
            brelse(bp);
    
            bfree(ip->dev, a[i]);
          }
        }
        brelse(bp);
        bfree(ip->dev, ip->addrs[T_INDIRECT]);
        ip->addrs[T_INDIRECT] = 0;
      }
    ```
    
    - 이와 같이, 주소가 비어있는 지 확인하여 `bfree`를 차례대로 해줌.
        - 이때, Multi-Indirect 특성 상 아래에 달려있는 블럭들을 같이 `bfree` 해주어야 함.
        - Naive하게 반복문을 돌며 하위 레벨에 블럭이 달려있는 지 확인하고 모두 해제함.

### Overall - [Symbolic Link]

- 심볼릭 링크에는 **원래 파일의 위치**를 작성함.
- 심볼릭 링크의 타입은 `T_SOFT`
    
    ```c
    #define T_SOFT 4   // Soft link
    ```
    
- 심볼릭 링크를 만드는 시스템콜은 `sys_link2`
    
    ```c
    #define SYS_link2  22
    #define SYS_sync   23
    #define SYS_issymlink 24
    #define SYS_symopen 25
    ```
    
- 이를 읽어 원래 파일을 열 수 있도록 리디렉션하는 방식으로 구현함.
    - A가 B를 가르키는 심볼릭 링크이면, A에는 B의 path가 저장되어 있어, 
    해당 path를 여는 식으로 구현되어 있다. 이를 위해 `open` 시스템 콜이 수정됨.
- 소프트 링크를 열면 recursive하게 따라감.
    - soft → soft, soft → hard 등의 행위가 가능.
- 위 방법으로 구현하게 되면, symbolic link 파일 자체의 stat은 알기 어려움.
    - 따라서, 이를 확인하기 위해 시스템콜 `issymlink` 와 `symopen` 을 구현하여, 
    `ls.c` 를 수정함.

### Symbolic Link

- `sys_link2`
    - `int link2(char* option, char* old, char* new)`
    - `option`에 맞게 `new`를 `old`에 link 시킴.
    - 하드 링크 옵션의 경우 함수의 내용이 수정 이전 원본과 동일.
    - `option` 에 -s, -h가 들어오면 각 상황에 맞게 바뀜.
        - -s: soft link → 리다이렉션을 위한 파일 생성
        - -h hard link → 기존 link system call과 동일한 시퀀스 실행
    - create로 `T_SOFT` 옵션을 넣어 새롭게 생성함.
        
        ```c
        // 소프트 링크를 생성합니다.
          if(!strncmp(option, "-s", 2)) {
            begin_op();
        
            if((ip = create(new, T_SOFT, 0, 0)) == 0) {
              end_op();
              return -1;
            }
            writei(ip, old, 0, strlen(old));
            iupdate(ip);
            iunlockput(ip);
        
            end_op();
          }
        ```
        
        - 해당 inode를 사용해 `old` 의 디렉토리 주소를 작성해두어 리다이렉션 되도록 함.
        - `create` 가 `T_SOFT` 에 대해 동작해야하기 때문에, 아래와 같이 코드를 수정함.
            
            ```c
            if((ip = dirlookup(dp, name, 0)) != 0){
                iunlockput(dp);
                ilock(ip);
                if(type == T_SOFT)
                  return ip;
                if(type == T_FILE && ip->type == T_FILE)
                  return ip;
                iunlockput(ip);
                return 0;
              }
            ```
            
- `sys_open`
    - 소프트 링크를 여는 경우를 고려하여 작성해야 함.
    - 따라서, recursive하게 찾아가게 구현해야함.
        - soft→soft→soft … 같은 링크의 경우가 있기 때문임.
    
    ```c
    // 소프트 링크를 여는 경우입니다.
      if(ip->type == T_SOFT) {
        do {
          char buf[512];
          memset(buf, 0, sizeof(buf));
          readi(ip, buf, 0, sizeof(buf));
          iunlockput(ip);
          if((ip = namei(buf)) == 0) {
            end_op();
            return -1;
          }
          ilock(ip);
        } 
        while(ip->type == T_SOFT);
      }
    ```
    
    - 위와 같이 iterative하게 코드를 풀어 작성하여, 
    소프트 링크에 적힌 주소를 연쇄적으로 찾아갈 수 있게 함.
    - 다만, 이렇게 수정하면 소프트 링크 파일의 inode stat을 제대로 찍지 못하기 때문에, 
    그렇게 하기 위하여 새로운 시스템콜 `sys_symopen` 을 작성. 
    해당 함수의 내용은 수정 이전의 `sys_open` 과 완전히 동일함.
    - 또한, 어떤 경로의 파일이 `T_SOFT` 타입인지 확인하기 위한 함수를 작성함.
        - 이는 ls 프로그램에서 `open` 을 사용하여 파일을 열기 때문에, 
        소프트 링크의 메타데이터를 제대로 출력하지 못하는 문제가 있음.
        - 따라서 `issymlink` 라는 확인하는 시스템콜을 새로 만들고, 
        이에 해당하는 경우 `symopen` 으로 파일을 열도록 ls를 고침.
- `issymlink`
    - path를 읽어 타입을 확인하여 리턴하는 함수로 설계
        
        ```c
        int
        sys_issymlink(void)
        {
          char* path;
        
          if(argstr(0, &path) < 0)
            return -1;
        
          struct inode *ip;
        
          if((ip = namei(path)) == 0)
            return -1;
        
          if(ip->type == T_SOFT) return 1;
          else return 0;
        }
        ```
        
- `ls.c` 수정 포인트
    - 소프트 링크에 대해서는 따로 처리하는 로직을 추가함.
    
    ```c
    if(!issymlink(path)) {
        if((fd = open(path, 0)) < 0){
          printf(2, "ls: cannot open %s\n", path);
          return;
        }
      }
      else {
        if((fd = symopen(path, 0)) < 0){
          printf(2, "ls: cannot open %s\n", path);
          return;
        }
      }
    ```
    
    - 또한, `ulib.c` 의 `stat` 도 심볼릭링크 파일 검사를 하여, 따로 처리하게 바꿈.
    
    ```c
    int
    stat(const char *n, struct stat *st)
    {
      int fd;
      int r;
    
      if(!issymlink(n)) fd = open(n, O_RDONLY);
      else fd = symopen(n, O_RDONLY);
      
      if(fd < 0)
        return -1;
      r = fstat(fd, st);
      close(fd);
      return r;
    }
    ```
    
- `ln.c` 수정 포인트
    - 하나의 인자를 더 받게하고, `link` 대신, `link2` 를 호출하게 바꿈.
    
    ```c
    int
    main(int argc, char *argv[])
    {
      if(argc != 4){
        printf(2, "Usage: ln -option old new\n");
        exit();
      }
      if(link2(argv[1], argv[2], argv[3]) < 0)
        printf(2, "link %s %s %s: failed\n", argv[1], argv[2], argv[3]);
      exit();
    }
    ```
    

### Overall - [Sync]

- 기본적으로 `begin_op ~ [operations] ~ end_op` 구조이므로, 
트랜잭션이라 생각할 수 있음. 따라서, 해당 관점에서 함수를 수정함.
- 기존에 `end_op` 에서 트랜잭션 커밋을 하지만, 
이를 수정하여 `end_op` 에서 커밋이 이루어지지 않도록 고침.
- `sync` 에서 커밋을 하도록 바꾸어 Group Flush가 일어나지 않도록 수정함.
- `sync` 는 `end_op` 의 커밋 파트가 되게끔 설계함.

### Sync

- `log.c`
    - 해당 파일에, `sys_sync` 와 `sync` 를 작성함.
    - `begin_op, end_op` 를 수정함.
- `begin_op`
    - 트랜잭션을 시작하는 함수
    - 만약, `sync` 중인 경우에는 충돌을 방지하기 위해 `sleep` 시킴.
    - 로그 공간이 부족한 경우에 `sync` 를 발생시켜 버퍼 플러시를 시킴.
    - 로그 공간이 반대로 충분한 경우 `outstanding++`
    
    ```c
    while(1){
        // 커밋(sync) 중일 경우 재웁니다.
        if(log.committing) {
          sleep(&log, &log.lock);
        }
        // 로그 공간이 부족할 경우 sync를 호출합니다.
        else if(log.lh.n + (log.outstanding+1)*MAXOPBLOCKS > LOGSIZE) {
          release(&log.lock);
          sync();
          acquire(&log.lock);
        } 
        // 로그 공간이 충분할 경우, outstanding을 증가시키고 잠금을 해제합니다.
        else {
          log.outstanding += 1;
          release(&log.lock);
          break;
        }
      }
    ```
    
- `end_op`
    - 트랜잭션을 종료하는 함수
    - `outstanding--` 으로 종료되었다고 표시함.
- `sync`
    - 기존 `end_op` 의 커밋 파트를 담당하는 함수
    
    ```c
    int
    sync(void)
    {
      int do_commit = 0;
      int ret = 0;
    
      acquire(&log.lock);
      if(log.committing)
        panic("log.committing");
      if(log.outstanding == 0) {
        do_commit = 1;
        log.committing = 1;
        ret = log.lh.n;
      } 
      release(&log.lock);
    
      if(do_commit) {
        commit();
        acquire(&log.lock);
        log.committing = 0;
        wakeup(&log);
        release(&log.lock);
      }
      
      return ret;
    }
    ```
    
    - `log.lh.n` 이 flush한 block의 수 이므로 해당 개수를 리턴함.

---

## Result

- 빌드 커맨드
    - make clean; make; make fs.img; ./bootxv6.sh
    - ./bootxv6.sh는 아래와 같음.
    
    ```bash
    #!/usr/bin/zsh
    qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512
    ```
    

### Multi-Indirect

- `fstest.c` 라는 유저 프로그램 작성.
    - Multi-Indirect 테스트케이스 프로그램.
        
        ```c
        int 
        main(int argc, char* argv[])
        {
          DELETE = atoi(argv[1]);
          single_indirect_test();
          double_indirect_test();
          tripple_indirect_test();
          exit();
        }
        ```
        
        - 각각 Single, Double, Tripple Indirect를 테스트할 수 있음.
            - Single → 100개
            - Double → 10000개
            - Tripple → 50000개
            - 블럭을 위와 같은 개수로 W/R 하여 테스트함.
        - DELETE 옵션으로 0을 주면 만든 테스트케이스 파일을 삭제하지 않고, 
        1을 주면 삭제함.
        - ‘a’ to ‘z’까지 512개씩 반복하여 번갈아서 작성하도록 코드를 짰고, 
        이를 검사하여 파일이 유효하게 작성되었는 지 검사하는 프로그램임.
        
        ```c
        // 50000 블록을 write합니다.
          char buf[512];
          int prev = 0;
          for(int i = 0; i < MAX; ++i) {
            memset(buf, 'a' + (i % 26), 512);
            int cnt = i / (MAX / 10);
            if(prev != cnt) {
              printf(1, "Writing... [");
              for(int j = 0; j < cnt; ++j) printf(1, "%c", '#');
              for(int j = cnt; j < 10; ++j) printf(1, "%c", ' ');
              printf(1, "]\n");
              prev = cnt;
            }
            write(fd, buf, 512);
          }
          sync();
          close(fd);
        ```
        
        ```c
        // 해당 블록들을 읽어서 확인합니다.
          fd = open("tripple_indirect_test", O_RDONLY);
          char read_buf[512];
          for(int i = 0; i < MAX; ++i) {
            memset(read_buf, 0, 512);
            int chk = read(fd, read_buf, 512);
            if(chk != 512) {
              printf(1, "[ERROR] Invalid read count.\n");
              exit();
            }
            for(int j = 0; j < 512; ++j) {
              if(read_buf[j] != 'a' + (i % 26)) {
                printf(1, "[ERROR] Invalid read content.\n");
                exit();
              }
            }
          }
        
          close(fd);
          if(DELETE) unlink("tripple_indirect_test");
        ```

  
### Sync

- `synctest.c` 라는 유저프로그램 작성
- 옵션으로 0을 줄 경우 파일에 20자 작성 이후 `sync` 를 하지 않음.
1을 줄 경우에는 0의 파일을 재부팅 후 확인하는 전제로 파일에 제대로 글자가 쓰여지지 않았음을 확인하는 테스트를 진행함.
2를 줄 경우에는 정상적으로 `sync` 를 해서 디스크에 반영이 되는 지 확인함.

```c
int
main(int argc, char* argv[])
{
  int test_n = atoi(argv[1]);
  if(test_n == 0) no_sync_close();
  else if(test_n == 1) check_no_sync_close();
  else sync_close();
  exit();
}
```

### Trouble Shooting

- mkfs.c의 assertion fail
    - 멤버가 추가되어서 나누어떨어지지 않음.
    - direct의 크기를 10으로 만들어 해결함.
- symbolic link의 구현?
    - 처음에는 inode 자체를 공유시키고 reference 카운트를 조절하는 것으로 구현하려 했으나, 생각보다 잘 안되어 방법을 바꿈.
        - 새로 만든 심볼링 링크 파일에 링크시킨 파일의 디렉토리 주소를 쓰는 것으로 정책을 변경함.
- multi-indirect 테스트 fail
    - ‘a’ to ‘z’로 바꾸지 않았을 때는 pass 였지만, 바꾼 이후에 내용 불일치가 발생함.
    - 단순히 `bmap` 에서 나머지 연산을 잘못 적용했던 탓에 
    블럭을 잘못 입력해 그런 문제였음.