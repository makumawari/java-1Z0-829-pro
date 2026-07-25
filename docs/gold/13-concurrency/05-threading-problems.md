# 13.5. Vấn đề Threading: Deadlock, Starvation, Livelock, Race Condition

> 🥇 Gold — Chương 13: Concurrency · Domain thi: Concurrency · ⏱ ~25 phút

## Lý thuyết

**Liveness** = khả năng chương trình tiếp tục xử lý (không bị "kẹt"). 3 loại vấn đề liveness +
1 vấn đề dữ liệu:

### Deadlock — 2+ thread khoá CHẶT lẫn nhau, chờ mãi mãi

```
Thread A: giữ lock Food, chờ lock Water
Thread B: giữ lock Water, chờ lock Food
-> cả 2 chờ nhau VĨNH VIỄN
```
Nguyên nhân kinh điển: 2 thread lấy 2 lock theo **thứ tự ngược nhau**. Cách tránh: luôn lấy lock
theo **cùng 1 thứ tự cố định** ở mọi nơi trong code.

### Starvation — 1 thread bị "đói" tài nguyên MÃI MÃI (nhưng vẫn hoạt động)

Thread vẫn `RUNNABLE`, nhưng liên tục bị các thread khác "giành" tài nguyên trước, không bao giờ
tới lượt hoàn thành công việc.

### Livelock — trường hợp đặc biệt của starvation: 2+ thread liên tục PHẢN ỨNG với nhau nhưng
### không ai tiến triển được

```
Fox A: cầm Food, thấy có thể deadlock -> BUÔNG, chạy sang lấy Water
Fox B: cầm Water, thấy có thể deadlock -> BUÔNG, chạy sang lấy Food
-> lặp lại mãi, cả 2 vẫn "hoạt động" (đang chạy qua chạy lại) nhưng KHÔNG BAO GIỜ hoàn tất
```
Khác deadlock: thread **không hề bị block/chờ**, vẫn "bận rộn" nhưng vô ích.

### Race condition — kết quả SAI vì 2 task đáng lẽ chạy TUẦN TỰ lại chạy ĐỒNG THỜI

VD: 2 user cùng đăng ký username `"ZooFan"` cùng lúc → có thể:
1. Cả 2 tạo được (dữ liệu hỏng — tệ nhất).
2. Cả 2 đều lỗi (an toàn nhưng bực).
3. Đúng 1 người tạo được, người kia nhận lỗi (**tốt nhất** — vừa toàn vẹn dữ liệu vừa cho phép
   tiến triển).

Bài học cho kỳ thi: **thà cả 2 đều fail** còn hơn để dữ liệu bị hỏng (outcome 1 luôn tệ nhất).

## Bài tập

1. Viết ví dụ code 2 thread lấy 2 lock theo thứ tự ngược nhau → mô tả (không cần chạy) tại sao
   deadlock.
2. Phân biệt starvation và livelock bằng 1 câu ngắn gọn.
3. Đưa 3 outcome khả dĩ khi 2 thread cùng ghi vào 1 biến không đồng bộ — outcome nào nên tránh
   nhất?
4. Đề xuất cách tránh deadlock khi 2 thread cần giữ 2 lock giống nhau.

<details>
<summary>💡 Xem code mẫu</summary>

```java
// Minh hoạ nguyên nhân deadlock (không nên chạy thật vì sẽ treo)
Object food = new Object();
Object water = new Object();

Runnable eatThenDrink = () -> {
    synchronized (food) {
        synchronized (water) { }
    }
};
Runnable drinkThenEat = () -> {
    synchronized (water) {   // thứ tự NGƯỢC -> nguy cơ deadlock
        synchronized (food) { }
    }
};
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Deadlock và livelock khác nhau ở điểm gì?

<details><summary>Đáp án</summary>

Deadlock: thread **bị block hẳn**, đứng yên chờ mãi. Livelock: thread **vẫn hoạt động** (đổi
trạng thái liên tục) nhưng không bao giờ thật sự tiến triển.
</details>

**Q2.** Cách phổ biến nhất để tránh deadlock giữa 2 lock là gì?

<details><summary>Đáp án</summary>

Luôn lấy các lock theo **cùng 1 thứ tự cố định** ở mọi thread, tránh tình huống 2 thread lấy lock
theo thứ tự ngược nhau.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
