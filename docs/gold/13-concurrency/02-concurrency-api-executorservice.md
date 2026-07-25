# 13.2. Concurrency API: ExecutorService, Callable, Future

> 🥇 Gold — Chương 13: Concurrency · Domain thi: Concurrency · ⏱ ~45 phút

## Lý thuyết

`java.util.concurrent` cung cấp `ExecutorService` để quản lý thread thay vì tự `new Thread()`.

```java
ExecutorService service = Executors.newSingleThreadExecutor();
try {
    service.execute(printInventory);
} finally {
    service.shutdown();   // BẮT BUỘC gọi, nếu không chương trình KHÔNG BAO GIỜ tự thoát
}
```

### `shutdown()` vs `shutdownNow()`

| Method | Hành vi |
|---|---|
| `shutdown()` | Không nhận task mới, **vẫn chạy hết** task đã submit |
| `shutdownNow()` | Cố **dừng ngay** task đang chạy + huỷ task chưa chạy (không đảm bảo thành công) |

`isShutdown()` = true ngay khi bắt đầu shutdown; `isTerminated()` = true khi **mọi** task đã
xong hẳn.

### `execute()` vs `submit()`

| Method | Nhận | Trả về |
|---|---|---|
| `execute(Runnable)` | Runnable | `void` — "bắn rồi quên" |
| `submit(Runnable)` | Runnable | `Future<?>` |
| `submit(Callable<T>)` | Callable | `Future<T>` |
| `invokeAll(Collection<Callable<T>>)` | Nhiều Callable | `List<Future<T>>`, chờ **hết** xong |
| `invokeAny(Collection<Callable<T>>)` | Nhiều Callable | `T`, chỉ chờ **1** xong đầu tiên |

### `Callable<V>` — khác `Runnable` ở chỗ CÓ trả giá trị VÀ ném được checked exception

```java
@FunctionalInterface
public interface Callable<V> { V call() throws Exception; }

Future<Integer> result = service.submit(() -> 30 + 11);
result.get();   // 41
```
`Future.get()` với `Runnable` **luôn trả `null`** (vì `run()` là `void`).

### `Future<V>` — theo dõi và lấy kết quả task bất đồng bộ

| Method | Ý nghĩa |
|---|---|
| `isDone()` | Đã xong (hoặc lỗi/huỷ) chưa |
| `isCancelled()` | Có bị huỷ trước khi hoàn tất không |
| `cancel(boolean mayInterrupt)` | Cố huỷ task |
| `get()` | Chờ **vô hạn** tới khi có kết quả |
| `get(long timeout, TimeUnit unit)` | Chờ tối đa `timeout`, hết giờ ném `TimeoutException` (checked) |

```java
Future<?> result = service.submit(() -> { for(int i=0;i<1_000_000;i++) counter++; });
result.get(10, TimeUnit.SECONDS);   // ném TimeoutException nếu quá 10s
```

### `ScheduledExecutorService` — chạy task trễ hoặc lặp định kỳ

```java
ScheduledExecutorService s = Executors.newSingleThreadScheduledExecutor();
s.schedule(task, 10, TimeUnit.SECONDS);                        // chạy 1 lần sau 10s
s.scheduleAtFixedRate(task, 5, 1, TimeUnit.MINUTES);            // chạy mỗi 1 phút, KHÔNG quan tâm task trước xong chưa
s.scheduleWithFixedDelay(task, 0, 2, TimeUnit.MINUTES);          // chạy lại sau 2 phút TÍNH TỪ LÚC task trước XONG
```
Khác biệt cốt lõi: `AtFixedRate` tính khoảng cách giữa **lần bắt đầu**; `WithFixedDelay` tính
khoảng cách giữa **lần kết thúc** trước và **lần bắt đầu** sau.

### Thread pool — factory method trong `Executors`

| Method | Ý nghĩa |
|---|---|
| `newSingleThreadExecutor()` | 1 thread, task tuần tự |
| `newCachedThreadPool()` | Tạo thread khi cần, tái dùng thread rảnh |
| `newFixedThreadPool(n)` | Số lượng thread cố định |
| `newScheduledThreadPool(n)` | Pool có lịch, nhiều thread |

## Bài tập

1. Viết đoạn dùng `newFixedThreadPool(3)` chạy 5 task in số thứ tự, quan sát tính bất đồng bộ.
2. So sánh `scheduleAtFixedRate` và `scheduleWithFixedDelay` bằng ví dụ task chạy lâu hơn chu kỳ.
3. `Future<Integer> f = service.submit(() -> 1/0);` — gọi `f.get()` điều gì xảy ra?
4. Viết đoạn dùng `invokeAny` lấy kết quả nhanh nhất từ 3 Callable giả lập độ trễ khác nhau.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.concurrent.*;

public class ExecutorServiceDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService service = Executors.newFixedThreadPool(2);
        try {
            Future<Integer> f = service.submit(() -> 30 + 11);
            System.out.println(f.get()); // 41
        } finally {
            service.shutdown();
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Future.get()` (không tham số) trên task chưa xong — điều gì xảy ra?

<details><summary>Đáp án</summary>

**Chờ vô hạn** tới khi task hoàn tất — nếu cần giới hạn thời gian chờ, dùng
`get(timeout, TimeUnit)`.
</details>

**Q2.** Quên gọi `shutdown()` sau khi dùng `ExecutorService` — hậu quả gì?

<details><summary>Đáp án</summary>

Chương trình sẽ **không bao giờ tự thoát**, vì thread pool tạo ra thread non-daemon vẫn tiếp tục
tồn tại chờ task mới.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
