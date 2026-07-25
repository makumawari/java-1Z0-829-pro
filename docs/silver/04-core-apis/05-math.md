# 4.5. Math API

> 🥈 Silver — Chương 4: Core APIs · Domain thi: Working With Java Data Types · ⏱ ~15 phút

## Lý thuyết

Chú ý **kiểu trả về** — đây là điểm hay bị đánh bẫy nhất trong chương này.

| Method | Kiểu trả về | Ghi chú |
|---|---|---|
| `Math.min(a, b)` / `Math.max(a, b)` | Cùng kiểu tham số (có overload cho `int/long/float/double`) | |
| `Math.round(double)` | **`long`** | |
| `Math.round(float)` | **`int`** | Overload riêng cho `float` |
| `Math.ceil(double)` | `double` | Làm tròn **lên** |
| `Math.floor(double)` | `double` | Làm tròn **xuống** (bỏ phần thập phân) |
| `Math.pow(double, double)` | `double` | Luôn trả `double`, kể cả kết quả là số nguyên |
| `Math.random()` | `double`, trong khoảng `[0.0, 1.0)` | Không bao giờ ra đúng `1.0` |

```java
long low  = Math.round(123.45);   // 123
long high = Math.round(123.50);   // 124 (từ .5 trở lên làm tròn lên)
int fromFloat = Math.round(123.45f);  // 123 - int, vì tham số là float

double c = Math.ceil(3.14);   // 4.0
double f = Math.floor(3.14);  // 3.0

double squared = Math.pow(5, 2);  // 25.0 (double, không phải 25 int!)
```

## Bài tập

1. Kiểu trả về (không phải giá trị) của `Math.round(3.5)` và `Math.round(3.5f)` là gì?
2. `int x = Math.pow(2, 3);` — compile được không? Giải thích.
3. Tính `Math.ceil(-3.1)` và `Math.floor(-3.1)`.
4. Viết biểu thức dùng `Math.random()` để sinh số nguyên ngẫu nhiên trong khoảng `[1, 6]` (mô
   phỏng xúc xắc).

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class MathDemo {
    public static void main(String[] args) {
        System.out.println(Math.max(3, 7));      // 7
        System.out.println(Math.round(123.50));  // 124 (long)
        System.out.println(Math.round(123.45f)); // 123 (int)
        System.out.println(Math.pow(5, 2));      // 25.0 (double)

        int dice = (int) (Math.random() * 6) + 1; // 1..6
        System.out.println(dice);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `long x = Math.round(4.5f);` — compile được không?

<details><summary>Đáp án</summary>

**Được.** `Math.round(float)` trả `int`, và `int` tự widen lên `long` không cần cast.
</details>

**Q2.** `Math.random()` có thể trả về đúng `1.0` không?

<details><summary>Đáp án</summary>

Không bao giờ. Phạm vi là `[0.0, 1.0)` — bao gồm 0.0 nhưng **loại trừ** 1.0.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
