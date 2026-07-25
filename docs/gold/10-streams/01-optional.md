# 10.1. Optional

> 🥇 Gold — Chương 10: Streams · Domain thi: Functional Programming (Stream) · ⏱ ~30 phút

## Lý thuyết

`Optional<T>` biểu diễn "có thể có hoặc không có giá trị" — thay thế việc trả `null` mập mờ.

```java
public static Optional<Double> average(int... scores) {
    if (scores.length == 0) return Optional.empty();
    int sum = 0;
    for (int s : scores) sum += s;
    return Optional.of((double) sum / scores.length);
}
```

### Tạo Optional

| Method | Khi nào dùng |
|---|---|
| `Optional.empty()` | Không có giá trị |
| `Optional.of(value)` | Có giá trị, **`value` không được `null`** (ném `NullPointerException` nếu null) |
| `Optional.ofNullable(value)` | Tự động: `null` → empty, khác `null` → wrap giá trị |

### Method đọc giá trị — bảng bắt buộc thuộc

| Method | Khi rỗng | Khi có giá trị |
|---|---|---|
| `get()` | Ném `NoSuchElementException` | Trả giá trị |
| `isPresent()` | `false` | `true` |
| `ifPresent(Consumer)` | Không làm gì | Gọi Consumer với giá trị |
| `orElse(T other)` | Trả `other` | Trả giá trị |
| `orElseGet(Supplier)` | Gọi Supplier, trả kết quả | Trả giá trị |
| `orElseThrow()` | Ném `NoSuchElementException` | Trả giá trị |
| `orElseThrow(Supplier)` | Ném exception do Supplier tạo | Trả giá trị |

```java
Optional<Double> opt = average();       // rỗng
opt.orElse(Double.NaN);                  // NaN
opt.orElseGet(() -> Math.random());       // số ngẫu nhiên
opt.orElseThrow();                         // NoSuchElementException
opt.orElseThrow(() -> new IllegalStateException());  // custom exception
```

### Bẫy: `orElseGet` vs `orElse` kiểu tham số khác nhau

```java
opt.orElseGet(() -> new IllegalStateException());   // DOES NOT COMPILE
// opt là Optional<Double> -> Supplier phải trả Double, không phải Exception
```

## Bài tập

1. Viết method `Optional<String> findFirstUpperCase(List<String> words)` trả về từ đầu tiên bắt
   đầu bằng chữ hoa (rỗng nếu không có).
2. `Optional<Integer> o = Optional.of(5); o.get();` sau khi gọi `o = Optional.empty();` — dòng
   `o.get()` (chạy lại) ném gì?
3. Giải thích khác biệt giữa `orElse(compute())` và `orElseGet(() -> compute())` khi Optional
   **có** giá trị (gợi ý: `compute()` có luôn được gọi hay không?).
4. Viết đoạn dùng `ifPresent` in ra giá trị Optional nếu có, không dùng `if`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class OptionalDemo {
    public static void main(String[] args) {
        Optional<Double> opt = average(90, 100);
        opt.ifPresent(System.out::println); // 95.0

        Optional<Double> empty = average();
        System.out.println(empty.orElse(Double.NaN)); // NaN
    }

    static Optional<Double> average(int... scores) {
        if (scores.length == 0) return Optional.empty();
        int sum = 0;
        for (int s : scores) sum += s;
        return Optional.of((double) sum / scores.length);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Optional.of(null)` điều gì xảy ra?

<details><summary>Đáp án</summary>

Ném `NullPointerException` ngay lập tức — `of()` không chấp nhận `null`. Muốn an toàn với giá trị
có thể `null`, dùng `Optional.ofNullable()`.
</details>

**Q2.** `orElse(x)` và `orElseGet(() -> x)` khác nhau quan trọng nhất ở điểm gì?

<details><summary>Đáp án</summary>

`orElse(x)` **luôn evaluate `x`** dù Optional có giá trị hay không (tốn chi phí nếu `x` là phép
tính nặng); `orElseGet()` chỉ gọi Supplier khi Optional **thật sự rỗng** — hiệu quả hơn.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
