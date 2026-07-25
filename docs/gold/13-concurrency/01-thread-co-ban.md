# 13.1. Thread cơ bản: Runnable, Thread, vòng đời, daemon

> 🥇 Gold — Chương 13: Concurrency · Domain thi: Concurrency · ⏱ ~35 phút

## Lý thuyết

**Thread** = đơn vị thực thi nhỏ nhất OS lập lịch. **Process** = nhóm thread chia sẻ chung bộ
nhớ. **Task** = 1 đơn vị công việc do 1 thread thực hiện.

### Tạo thread — 2 cách

```java
new Thread(() -> System.out.print("Hello")).start();   // cách 1: Runnable + Thread
class MyThread extends Thread {
    public void run() { System.out.print("Hello"); }
}                                                          // cách 2: extends Thread (hiếm dùng)
```
`Runnable` là functional interface: `void run();` — không nhận tham số, không trả giá trị.

### `start()` vs `run()` — BẪY QUAN TRỌNG NHẤT của chương

| Gọi | Hành vi |
|---|---|
| `.start()` | Tạo **thread mới thật sự**, chạy bất đồng bộ (async) |
| `.run()` | Chỉ gọi method như bình thường, **KHÔNG tạo thread mới**, chạy đồng bộ (sync), thứ tự luôn cố định |

```java
new Thread(printInventory).start();   // thứ tự output KHÔNG đoán trước được
new Thread(printInventory).run();      // chạy như gọi method thường, thứ tự LUÔN cố định
```

### daemon thread

Thread daemon **không** ngăn JVM thoát khi chương trình kết thúc. Mặc định thread người dùng tạo
**không phải** daemon — JVM sẽ **chờ** nó hoàn tất trước khi thoát.
```java
var job = new Thread(() -> pause());
job.setDaemon(true);   // đổi thành daemon -> JVM KHÔNG chờ, thoát ngay khi main() xong
job.start();
```

### 6 trạng thái vòng đời thread

`NEW` → `RUNNABLE` (sau `start()`, "có thể chạy" chứ không chắc đang chạy) → có thể tạm dừng ở
`BLOCKED`/`WAITING`/`TIMED_WAITING` → cuối cùng `TERMINATED`.

### Polling & `Thread.sleep()`

Vòng lặp `while` kiểm tra liên tục không nghỉ (busy-wait) lãng phí CPU:
```java
while (counter < 1_000_000) { }   // tệ - chiếm CPU vô ích
```
Dùng `Thread.sleep(ms)` để "nghỉ" định kỳ (polling), chuyển sang `TIMED_WAITING`:
```java
while (counter < 1_000_000) {
    try { Thread.sleep(1_000); } catch (InterruptedException e) { }
}
```

### `interrupt()` — đánh thức thread đang `WAITING`/`TIMED_WAITING` sớm hơn

```java
Thread mainThread = Thread.currentThread();
new Thread(() -> {
    // làm việc xong
    mainThread.interrupt();   // đánh thức main đang sleep() -> ném InterruptedException ngay
}).start();
```
Gọi `interrupt()` trên thread đang `RUNNABLE` **không đổi trạng thái** — chỉ có tác dụng nếu code
tự kiểm tra `Thread.isInterrupted()`.

## Bài tập

1. Giải thích tại sao `new Thread(task).run();` không tạo được tính bất đồng bộ như mong muốn.
2. Viết thread daemon in ra sau 5 giây, chạy chung với `main()` kết thúc ngay — quan sát output.
3. Viết vòng lặp polling dùng `Thread.sleep()` chờ 1 biến `static boolean done` chuyển `true`.
4. Giải thích khác biệt `BLOCKED` và `WAITING`/`TIMED_WAITING` (không cần chi tiết sâu, chỉ khái
   niệm chung: 1 loại chờ giành lock, loại kia chờ điều kiện/thời gian).

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ThreadBasicsDemo {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> System.out.println(Thread.currentThread().getName() + " running");

        Thread t1 = new Thread(task);
        t1.setDaemon(true);
        t1.start();

        Thread.sleep(100); // cho t1 đủ thời gian chạy trước khi main() kết thúc
        System.out.println("Main done");
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `new Thread(task).run();` có tạo thread mới không?

<details><summary>Đáp án</summary>

Không. `run()` chỉ gọi method như bình thường trên thread hiện tại — muốn tạo thread mới thật sự
phải gọi `.start()`.
</details>

**Q2.** JVM có chờ daemon thread hoàn tất trước khi thoát không?

<details><summary>Đáp án</summary>

Không. Chương trình kết thúc ngay khi chỉ còn lại daemon thread đang chạy — khác thread thường
(non-daemon) luôn được JVM chờ.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
