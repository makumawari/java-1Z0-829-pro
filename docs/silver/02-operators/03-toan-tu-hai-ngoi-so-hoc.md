# 2.3. Toán tử số học & Numeric Promotion

> 🥈 Silver — Chương 2: Operators · Domain thi: Using Operators and Decision Constructs · ⏱ ~30 phút

## Lý thuyết

### Toán tử số học

| Toán tử | Ví dụ | Ghi chú |
|---|---|---|
| `+` | `a + b` | Cũng dùng để nối `String` |
| `-` | `c - d` | |
| `*` | `e * f` | Ưu tiên cao hơn `+`, `-` |
| `/` | `g / h` | Chia nguyên → lấy **floor** (bỏ phần thập phân, không làm tròn) |
| `%` | `i % j` | Phần dư; áp dụng được cho cả số âm và số thực |

Ngoặc `()` không cân bằng → **luôn lỗi biên dịch**; Java **không** chấp nhận `[]` thay cho `()`.

### 4 quy tắc Numeric Promotion — thuộc lòng

1. Hai kiểu khác nhau → giá trị nhỏ được **promote lên kiểu lớn hơn**.
2. Một bên số nguyên, một bên số thực (floating-point) → bên nguyên promote lên kiểu thực.
3. `byte`, `short`, `char` khi dùng trong **binary operator** đều promote lên **`int`** trước,
   dù cả 2 toán hạng đều nhỏ hơn `int` (không áp dụng cho unary, ví dụ `++` trên `short` vẫn ra
   `short`).
4. Sau khi promote xong, kết quả mang đúng kiểu đã được promote.

```java
int x = 1; long y = 33;
var z = x * y;              // z: long (rule 1)

short x2 = 10, y2 = 3;
var z2 = x2 * y2;           // z2: int, KHÔNG phải short! (rule 3)

short w = 14; float x3 = 13; double y3 = 30;
var z3 = w * x3 / y3;       // w->int->float (nhân với x3) -> double (chia với y3): double
```

> ⚠️ `double x = 39.21; float y = 2.1;` — **không compile**! Literal thập phân mặc định là
> `double`, gán cho `float` mà thiếu hậu tố `f` đã sai ngay từ dòng khai báo `y`, chưa cần tới
> phép cộng.

## Bài tập

1. Xác định kiểu kết quả (không cần tính giá trị) của từng biểu thức:
   ```java
   a) byte b1 = 5, b2 = 10; var r1 = b1 + b2;
   b) int i = 5; long l = 10; var r2 = i + l;
   c) float f = 5f; double d = 10; var r3 = f + d;
   d) char c1 = 'a'; int r4 = c1 + 1;
   ```
2. `System.out.println(7 % 3);` và `System.out.println(-7 % 3);` in ra gì?
3. Giải thích vì sao `short x2 = 10, y2 = 3; short z2 = x2 * y2;` **không compile** nếu không
   cast, dù cả `x2`, `y2` đều là `short`.
4. `int price = 2 * ((5 + 3) * 4 - 8);` — tính tay giá trị `price`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class PromotionDemo {
    public static void main(String[] args) {
        short w = 14;
        float x = 13;
        double y = 30;
        var z = w * x / y;   // int(w) -> float -> double
        System.out.println(z); // 6.066666666666666 (double)

        System.out.println(9 % 3);    // 0
        System.out.println(11 % 3);   // 2
        System.out.println(-11 % 3);  // -2 (dấu theo số bị chia)
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
byte b = 10;
byte c = 20;
var result = b + c;
```
Kiểu của `result` là gì?

<details><summary>Đáp án</summary>

`int`. Theo rule 3, `byte`/`short`/`char` luôn promote lên `int` khi dùng trong binary operator,
bất kể cả 2 toán hạng đều là `byte`.
</details>

**Q2.**
```java
int a = 5;
double b = 2.0;
var c = a / b;
```
`c` bằng bao nhiêu và kiểu gì?

<details><summary>Đáp án</summary>

`2.5`, kiểu `double`. `a` được promote lên `double` trước khi chia (rule 2), nên phép chia là
chia thực, không phải chia nguyên lấy floor.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
