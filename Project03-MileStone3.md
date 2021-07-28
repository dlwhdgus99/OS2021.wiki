**1. Design Rationale**  
* `int pread(int fd, void *addr, int n, int off)`  
`pread` system call은 `read` system call에 원하는 곳 부터 읽을 수 있도록 하는 기능을 추가한 system call이라고 할 수 있다. 그렇다면 한 가지 의문이 생긴다. 인자로 받은 `off`부터 읽는다고 쳐도, 다 읽고 난 뒤에 파일의 현재 `offset`을 수정해주어야 할까? 이는 Linux man page에서 답을 얻을 수 있었다. 결론은 **`pread` system call은 현재 파일의 `offset`과는 무관하다.** 따라서 현재 `offset`은 전혀 신경쓰지 않고 인자로 받은 `off`부터 `n`만큼 읽어주기만 하면 될 것이다. 사실 `pwrtie`도 마찬가지로 현재 `offset`과 무관하다.  
xv6에서는 `read` system call이 호출되면 call path를 따라 `fileread`까지 도달하게 된다. 그리고 `fileread` 내부에서 `readi` 함수를 호출하는데, 여기서 `f->off`을 인자로 넘겨주어 file offset부터 읽도록 하는 것을 확인할 수 있다. `readi`의 해당 인자를 수정하면 `pread`가 구현 가능할 것이라 생각했다.  
* `int pwrite(int fd, void *addr, int n, int off)`  
`pwrite` system call은 `write` system call에 원하는 곳 부터 쓸 수 있도록 하는 기능을 추가한 system call이라고 할 수 있다. 앞서 언급하였듯이, `pwrite` system call 역시 현재 file offset의 변경을 수반하지 않는다. 따라서 `off`부터 `n`만큼 해당 파일에 써주면 된다.  
xv6에서는 `write` system call이 호출되면 call path를 따라 `filewrite`까지 도달하게 된다. 그리고 `filewrite` 내부에서 `writei` 함수를 호출하는데, 여기서도 마찬가지로 `f->off`을 인자로 넘겨준다. 해당 인자를 수정하여 `pwrite`를 구현할 수 있을 것이다.  

**2. Implementation**  
* `int pread(int fd, void *addr, int n, int off)`  
이제부터 실제 구현을 어떻게 하였는지에 대해 작성해 보겠다. 대부분 `filewread`와 동일하고 크게 두 부분이 변경되었다. 첫번째는 `pipe`인 경우는 고려하지 않았다는 점이다. `pipe`는 `offset`의 개념이 없기 때문에 `pipe`에 대해 `pread`를 호출하는 경우는 -1을 리턴하였다. 그리고 두번째는 앞서 설명한 `readi`의 인자 변경이다. `readi`에서 `f->off`대신 `off`를 넣어주었다. 그리고 `fileread`에서는 `readi`의 리턴값 만큼 `f->off`을 증가시켜 주었는데, 이를 생략하였다.  
* `int pwrite(int fd, void (addr, int n, int off)`  
`pwrite`역시 대부분 `filewrite`와 동일하다. `pread`와 마찬가지로 `pipe`에 대해 `pwrite`을 호출하는 경우는 -1을 리턴하였다. 그리고 `writei`의 인자를 변경해 주었는데, `pread`와 다르게 `curoff`라는 변수를 새로 사용하였다. `filewrite`는 한 번에 로그에 쓸 수 있는 크기를 고려하여 여러번 나누어 `writei`를 호출한다. 따라서 그때 그때 `writei`의 인자가 변경되어야 한다. 그 역할을 `curoff`가 해주었고, `writei`의 리턴값이 양수인 경우 그 값을 `f->off`에 더해주는 것이 아니라 `curoff`에 더해줌으로써 구현이 가능했다.  

