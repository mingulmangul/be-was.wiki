### Concurrency

- `동시성. 여러 개를 한 번에 다루는 것`
- parallel은 병렬성으로, 여러 개가 한 번에 진행되는 것을 의미

### 스레드

- `프로세스 내에서 실행되는 흐름의 단위` (프로세스 내에서 실제로 작업을 수행하는 주체를 의미)
- 자바의 기본적인 동시성 단위는 `Thread`
- 동일한 리소스를 공유하는 여러 스레드가 동시에 작업을 수행한다면(멀티스레드 환경), race condition 문제가 발생할 수 있음

> race condition: 여러 개의 프로세스가 동시에 접근을 시도할 때 접근 순서 등이 결과값에 영향을 줄 수 있는 상태 (데이터의 일관성을 해침)

## 자바의 동시성 모델

### 1. Intrinsic Locks

- 자바는 자바 1부터 Thread와 intrinsic lock으로 동시성을 지원
- 고유 락(intrinsic lock)은 자바의 모든 객체가 갖고 있음
- 모니터처럼 동작한다는 의미로 모니터 락(monitor lock)이라고도 함
- `synchronized` 키워드를 통해 블록 단위로 고유 락을 획득/해제할 수 있음 ➡️ 구조적인 락(structured lock)
- 락을 통해 공유 변수에 대한 모든 접근을 동기화

> monitor: 한 번에 하나의 스레드만 메소드/변수에 접근 가능하도록 mutex(lock)로 감싸서 thread-safe하게 만든 class나 object

- `synchronized` 사용 예시
```java
public class Counter {
  private Object lock = new Object();
  private int count;

  // 스레드 안전하지 않음
  public int increase() {
    return ++count;
  }

  // 한 스레드가 락을 획득하면 다른 스레드는 락이 해제될 때까지 기다려야 함 (block)
  public int increase1() {
    synchronized(lock) {
      return ++count;
    }
  }

  // 모든 객체는 고유 락을 갖고 있으므로 this 또한 락으로 사용할 수 있음
  public int increase2() {
    synchronized(this) {  
      return ++count;
    }
  }

  // 메소드 단위로 lock할 수 있음
  public synchronized int increase3() {  
    return ++count;
  }
}
```

**Thread-safe하지 않은 이유**

- 한 줄의 연산인 것처럼 보이지만, 실제로는 변수를 메모리에서 읽고, 증가시키고, 다시 메모리에 쓰는 3가지 작업이 일어난다. (read-modify-write 패턴) ➡️ race condition 발생

**Reentrancy**

- `재진입 가능성`
- 자바의 고유 락은 재진입 가능하다는 특징이 있음
- 락을 획득하는 것이 스레드 단위임을 의미 ➡️ 해당 스레드가 이미 락을 갖고 있으면 같은 락에 대한 `synchronized` 블록을 그냥 통과

**주의 사항**

- 락이 많아질수록 성능 하락과 데드락의 위험성 증가
- 락은 최대한 짧게 가지는 것이 좋음
- 여러 개의 락을 획득해야 한다면, 획득에 대한 고정 순서를 지정하는 것이 좋음

**고유 락의 한계**

- block된 스레드를 인터럽트할 수 없음 ➡️ 데드락 해제 불가
- `synchronized`가 유일한 방법 ➡️ `synchronized`는 structured lock이므로 하나의 메소드 안에 블록이 존재해야 함
- 여러 스레드가 경쟁 상태일 때 어떤 스레드가 락을 획득할 지 알 수 없음 ➡️ implicit lock

### 2. concurrent 패키지

- 자바 5부터 `java.util.concurrent`를 도입하면서 향상된 락 메커니즘 제공

**`concurrent.locks.ReentrantLock`**

```java
class X {
  private final ReentrantLock lock = new ReentrantLock();
  
  public void m() {
    lock.lock();  // block until condition holds      
    try {        
      // ... method body
    } finally {        
      lock.unlock()
    }
  }
}
```

- block 상태의 스레드에 인터럽트가 가능
- 락을 요구하는 데 시간 제한이 가능
- `lock()`, `unlock()`으로 락을 획득/해제 ➡️ 여러 메소드에 나눠 작성할 수 있음
- 락을 획득할 스레드의 순서를 지정할 수 있음 ➡️ explicit lock

**주의 사항**

- try-finally 문으로 락 해제를 보장해야 함

## concurrent 패키지 더 자세히 알아보기

### 스레드 풀

- Thread 사용 코드
```java
Socket connection;
while ((connection = listenSocket.accept()) != null) {
  Thread thread = new Thread(new RequestHandler(connection));
  thread.start();
}
```
- 단점
  - 연결 만큼 커넥션을 생성함
  - 커넥션이 처리될 수 있는 양보다 빠르게 들어오면 서버가 고장날 수 있음

- 스레드 풀을 사용해 해결한 코드
```java
int POOL_SIZE = Runtime.getRuntime().availableProcessors();
ExecutorService executor = Executors.newFixedThreadPool(POOL_SIZE);
Socket connection;
while ((connection = listenSocket.accept()) != null) {
  executor.execute(new RequestHandler(connection));
}
```

---
> 참고<br>
[7가지 동시성 모델(스레드와 락)](https://jwher.github.io/posts/concurrency-models-4)<br>
[Java의 concurrent 패키지 알아보기 (1) Lock을 사용한 동기화](https://zion830.tistory.com/57)<br>
[Java의 고유 락(intrinsic lock)에 대해](http://happinessoncode.com/2017/10/04/java-intrinsic-lock/)<br>
[java.util.concurrent 개요 - 그날그날메모 - 티스토리](https://memo-the-day.tistory.com/120)<br>