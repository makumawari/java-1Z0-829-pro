# 8.3. Method Reference (::)

> 🥇 Gold — Chương 8: Lambdas & Functional Interfaces · Domain thi: Functional Programming · ⏱ ~30 phút

## Lý thuyết

Method reference (`::`) là cách viết gọn hơn lambda khi lambda chỉ đơn giản **gọi lại 1 method
có sẵn**. Về bản chất runtime, method reference và lambda tương đương.

### 4 dạng — bảng bắt buộc thuộc

| Dạng | Trước `::` | Ví dụ | Lambda tương đương |
|---|---|---|---|
| Static method | Tên class | `Math::round` | `x -> Math.round(x)` |
| Instance method trên **object cụ thể** | Tên biến instance | `str::startsWith` | `s -> str.startsWith(s)` |
| Instance method trên **tham số sẽ xác định sau** | Tên class | `String::isEmpty` | `s -> s.isEmpty()` |
| Constructor | Tên class | `String::new` | `() -> new String()` |

### Dạng 2 vs Dạng 3 — dễ nhầm nhất

```java
var str = "Zoo";
StringStart methodRef = str::startsWith;   // Dạng 2: instance CÓ SẴN (str), tham số lambda -> param method
StringChecker methodRef2 = str::isEmpty;    // Dạng 2, 0 tham số

StringParameterChecker methodRef3 = String::isEmpty;  // Dạng 3: KHÔNG có instance có sẵn
// tham số của lambda (truyền lúc gọi) SẼ TRỞ THÀNH instance để gọi method
```
Kết hợp cả 2 tham số trong 1 functional interface 2 tham số: tham số **đầu tiên** luôn là instance
(dạng 3), tham số **sau** là argument truyền cho method:
```java
StringTwoParameterChecker methodRef = String::startsWith;  // (text, prefix) -> text.startsWith(prefix)
```

### Không phải lambda nào cũng viết được thành method reference

```java
StringChecker lambda = () -> str.startsWith("Zoo");   // "Zoo" là literal cố định, không map được vào :: nào
StringChecker methodRef = str::startsWith;              // DOES NOT COMPILE - thiếu chỗ truyền "Zoo"
```

### Constructor reference — nhiều overload có thể khớp cùng 1 cú pháp `::new`

```java
Supplier<ArrayList<String>> s = ArrayList::new;   // gọi constructor không tham số
Function<String, String> copy = String::new;       // gọi constructor String(String)
```
Java chọn đúng constructor overload dựa vào **kiểu tham số của functional interface target**,
không nhìn cú pháp `::new` để suy ra.

## Bài tập

1. Viết method reference tương đương `x -> Integer.parseInt(x)`.
2. Viết method reference tương đương `list -> list.size()` (functional interface nhận `List`).
3. Vì sao `str::startsWith("Zoo")` không phải cú pháp method reference hợp lệ?
4. Với `BiFunction<String, String, Boolean> f = String::startsWith;` — gọi `f.apply("chicken",
   "chick")` trả về gì? Giải thích tham số nào đóng vai trò instance.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.function.*;

public class MethodRefDemo {
    public static void main(String[] args) {
        Supplier<StringBuilder> s = StringBuilder::new;      // constructor
        Function<String, Integer> f = String::length;         // instance method trên param
        BiFunction<String, String, Boolean> b = String::startsWith; // instance method trên param + arg

        System.out.println(f.apply("hello"));           // 5
        System.out.println(b.apply("chicken", "chick")); // true
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Math::round` thuộc dạng method reference nào?

<details><summary>Đáp án</summary>

**Static method** — `Math.round()` là static method, gọi qua tên class.
</details>

**Q2.** `String::isEmpty` gán cho `Predicate<String> p` — `p.test("abc")` thực chất gọi gì?

<details><summary>Đáp án</summary>

`"abc".isEmpty()` — tham số truyền vào (`"abc"`) trở thành **instance** để gọi method (dạng 3:
instance method trên tham số xác định sau).
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
