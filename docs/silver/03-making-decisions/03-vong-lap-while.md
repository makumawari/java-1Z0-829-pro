# 3.3. Vòng lặp while / do-while

> 🥈 Silver — Chương 3: Making Decisions · Domain thi: Using Loop Constructs · ⏱ ~15 phút

## Lý thuyết

### while — kiểm tra điều kiện TRƯỚC khi chạy thân vòng lặp

```java
while (booleanExpression) {
    // Body
}
```

Có thể chạy **0 lần** nếu điều kiện sai ngay từ đầu:
```java
int full = 5;
while (full < 5) {
    System.out.println("Not full!");
    full++;
}
// KHÔNG in gì cả - điều kiện sai ngay lần kiểm tra đầu tiên
```

### do/while — chạy thân vòng lặp TRƯỚC, kiểm tra điều kiện SAU

```java
do {
    // Body
} while (booleanExpression);
```

**Luôn chạy ít nhất 1 lần**, dù điều kiện sai ngay từ đầu:
```java
int lizard = 0;
do {
    lizard++;
} while (false);
System.out.println(lizard); // 1 - vẫn chạy 1 lần dù điều kiện luôn false
```

### Vòng lặp vô hạn (infinite loop)

Xảy ra khi biến điều kiện **không bao giờ thay đổi** theo hướng làm điều kiện sai:
```java
int pen = 2, pigs = 5;
while (pen < 10)
    pigs++;   // pen không đổi -> lặp mãi mãi
```

Luôn kiểm tra: biến trong điều kiện có được cập nhật trong thân vòng lặp không, và cập nhật đó
có chắc chắn dẫn tới điều kiện sai ở một thời điểm nào đó không.

## Bài tập

1. So sánh output của 2 đoạn sau:
   ```java
   int a = 10;
   while (a < 10) { System.out.print("X"); a++; }
   ```
   ```java
   int b = 10;
   do { System.out.print("Y"); b++; } while (b < 10);
   ```
2. Viết vòng lặp `while` in các số chẵn từ 0 đến 10.
3. Chỉ ra lỗi vòng lặp vô hạn trong đoạn sau và sửa lại:
   ```java
   int count = 0;
   while (count < 5) {
       System.out.println(count);
   }
   ```
4. Viết 1 đoạn `do/while` đảm bảo luôn hỏi lại người dùng cho tới khi nhập số dương (giả lập bằng
   mảng giá trị mẫu, không cần đọc input thật).

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class WhileDemo {
    public static void main(String[] args) {
        int full = 5;
        while (full < 5) {
            System.out.println("Not full!");
            full++;
        }
        System.out.println("while xong, full = " + full); // full = 5, không in "Not full!"

        int lizard = 0;
        do {
            lizard++;
        } while (false);
        System.out.println("do/while chạy: " + lizard); // 1
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `while` và `do/while` khác nhau cơ bản ở điểm gì?

<details><summary>Đáp án</summary>

`while` kiểm tra điều kiện **trước** khi chạy thân vòng lặp (có thể 0 lần); `do/while` chạy thân
vòng lặp **trước**, kiểm tra điều kiện **sau** (luôn chạy tối thiểu 1 lần).
</details>

**Q2.**
```java
int x = 0;
do {
    x++;
} while (x < 3);
System.out.println(x);
```

<details><summary>Đáp án</summary>

`3`. Vòng lặp chạy khi `x=0→1` (điều kiện `1<3` đúng, lặp tiếp), `x=1→2` (`2<3` đúng, lặp tiếp),
`x=2→3` (`3<3` sai, dừng). Kết quả cuối `x=3`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
