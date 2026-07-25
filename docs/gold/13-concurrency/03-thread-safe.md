# 13.3. Viết code Thread-safe: volatile, Atomic, synchronized, Lock

> 🥇 Gold — Chương 13: Concurrency · Domain thi: Concurrency · ⏱ ~45 phút

## Lý thuyết

**Thread-safe** = an toàn khi nhiều thread cùng truy cập. Toán tử `++` **không** atomic (thật ra
là đọc + ghi 2 bước riêng) → nhiều thread cùng `++` cùng biến sẽ **mất mát dữ liệu (race
condition)**.

### `volatile` — chỉ đảm bảo VISIBILITY, KHÔNG đảm bảo atomic

```java
private volatile int sheepCount = 0;
```
`volatile` đảm bảo mọi thread đọc thấy giá trị mới nhất, nhưng `++sheepCount` vẫn là 2 thao tác
riêng → **vẫn không thread-safe** dù có `volatile`.

### Atomic class — atomic THẬT SỰ cho 1 biến đơn lẻ

```java
private AtomicInteger sheepCount = new AtomicInteger(0);
sheepCount.incrementAndGet();   // tương đương ++sheepCount, NHƯNG atomic
```

| Class | Kiểu |
|---|---|
| `AtomicBoolean` | boolean |
| `AtomicInteger` | int |
| `AtomicLong` | long |

| Method | Ý nghĩa |
|---|---|
| `get()` | Đọc giá trị |
| `set(v)` | Gán giá trị |
| `getAndSet(v)` | Gán, trả giá trị CŨ |
| `incrementAndGet()`/`getAndIncrement()` | Giống `++x`/`x++` |
| `decrementAndGet()`/`getAndDecrement()` | Giống `--x`/`x--` |

Chỉ đảm bảo an toàn **cho từng thao tác đơn lẻ** — không giải quyết được khi cần đồng bộ **nhiều
bước** liên tiếp.

### `synchronized` — monitor/lock cho khối code hoặc cả method

```java
synchronized(manager) {
    // chỉ 1 thread vào đây tại 1 thời điểm, các thread khác chờ (BLOCKED)
}
```
Áp dụng cho method (đồng bộ trên `this`), hoặc `static` method (đồng bộ trên **class object**):
```java
synchronized void sing() { ... }             // tương đương synchronized(this) { ... }
static synchronized void dance() { ... }      // tương đương synchronized(ClassName.class) { ... }
```
**Bẫy**: synchronized khối tạo thread (submit task) KHÔNG bằng synchronized việc THỰC THI task —
đồng bộ đúng chỗ phải bọc quanh code **bên trong** task, không phải quanh lệnh `submit()`.

### `Lock`/`ReentrantLock` — linh hoạt hơn `synchronized`

```java
Lock lock = new ReentrantLock();
try {
    lock.lock();
    // protected code
} finally {
    lock.unlock();
}
```

| Method | Ý nghĩa |
|---|---|
| `lock()` | Chờ vô hạn tới khi lấy được lock |
| `unlock()` | Trả lock |
| `tryLock()` | Thử lấy ngay, trả `boolean`, KHÔNG chờ |
| `tryLock(timeout, unit)` | Thử lấy trong giới hạn thời gian |

Gọi `unlock()` **nhiều hơn** số lần `lock()` thành công → `IllegalMonitorStateException`. Gọi
`lock()` 2 lần liên tiếp (reentrant) thì phải `unlock()` đúng 2 lần để thật sự nhả lock.

### `CyclicBarrier` — đồng bộ NHIỀU thread tại 1 "điểm chờ chung"

```java
CyclicBarrier c1 = new CyclicBarrier(4);   // chờ đủ 4 thread gọi await() mới cho qua
task: removeLions(); c1.await(); cleanPen(); c2.await(); addLions();
```
Khi đủ số thread quy định gọi `await()`, tất cả được giải phóng cùng lúc — dùng để chia công
việc thành các **giai đoạn** đồng bộ (tất cả xong bước 1 mới cùng sang bước 2).

## Bài tập

1. Viết `SheepManager` dùng `AtomicInteger` thay vì `++sheepCount` thường, xác nhận không mất số.
2. Giải thích vì sao `volatile` không đủ để thay thế `synchronized` trong bài toán tăng biến đếm.
3. Viết đoạn minh hoạ lỗi phổ biến: `synchronized` bọc quanh `service.submit(...)` thay vì bọc
   quanh code thật sự bên trong task.
4. Dùng `ReentrantLock.tryLock()` viết logic "nếu lấy được lock thì làm A, không thì làm B".

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class ThreadSafeDemo {
    private final AtomicInteger counter = new AtomicInteger(0);

    void increment() {
        System.out.print(counter.incrementAndGet() + " ");
    }

    public static void main(String[] args) {
        var demo = new ThreadSafeDemo();
        ExecutorService service = Executors.newFixedThreadPool(10);
        try {
            for (int i = 0; i < 10; i++) service.submit(demo::increment);
        } finally {
            service.shutdown();
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `volatile int x; x++;` trên nhiều thread có thread-safe không?

<details><summary>Đáp án</summary>

**Không.** `volatile` chỉ đảm bảo thread khác thấy giá trị mới nhất (visibility), không biến
`x++` (đọc + ghi 2 bước) thành atomic.
</details>

**Q2.** `lock.unlock();` gọi khi chưa từng `lock()` thành công — điều gì xảy ra?

<details><summary>Đáp án</summary>

Ném `IllegalMonitorStateException` lúc runtime.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
