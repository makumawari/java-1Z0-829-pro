# 8.1. Cú pháp Lambda

> 🥇 Gold — Chương 8: Lambdas & Functional Interfaces · Domain thi: Functional Programming · ⏱ ~35 phút

## Lý thuyết

Lambda = "method không tên" truyền như dữ liệu, dùng cho **deferred execution** (khai báo bây giờ,
chạy sau).

```java
print(animals, a -> a.canHop());
```
Java suy luận kiểu tham số `a` từ **context** — ở đây là chữ ký method abstract của functional
interface tham số thứ 2 đang mong đợi.

### 2 dạng cú pháp tương đương

```java
a -> a.canHop()                        // gọn nhất
(Animal a) -> { return a.canHop(); }   // đầy đủ nhất
```

Quy tắc bỏ dấu ngoặc `()`: **chỉ bỏ được khi có đúng 1 tham số VÀ không ghi kiểu tường minh**.

| Lambda | Hợp lệ? | Lý do |
|---|---|---|
| `() -> true` | ✅ | 0 tham số |
| `x -> x.startsWith("a")` | ✅ | 1 tham số, không ghi kiểu |
| `(String x) -> x.startsWith("a")` | ✅ | 1 tham số, có ghi kiểu → bắt buộc có `()` |
| `x, y -> x > y` | ❌ | 2 tham số bắt buộc phải có `()` |
| `String x -> x.isEmpty()` | ❌ | có ghi kiểu nhưng thiếu `()` |

### Return/semicolon chỉ bỏ được khi thân là 1 expression, KHÔNG dùng `{}`

```java
x -> { x.startsWith("a"); }        // DOES NOT COMPILE - thiếu return trong block
x -> { return x.startsWith("a") }  // DOES NOT COMPILE - thiếu ; trong block
s -> {}                             // OK - block rỗng hợp lệ (không trả gì)
```

### `var` không dùng được để suy luận kiểu của cả biểu thức lambda

```java
var invalid = (Animal a) -> a.canHop();   // DOES NOT COMPILE
```
Lý do: `var` cũng cần suy luận từ context, nhưng lambda **tự nó** không có đủ thông tin kiểu
(không biết target functional interface là gì) — phải gán vào biến có kiểu tường minh (interface
cụ thể) trước.

## Bài tập

1. Sửa các lambda sai cú pháp sau:
   ```java
   a) x, y -> x + y
   b) String x -> x.length()
   c) x -> { return x; }
   ```
2. Viết lambda 0 tham số trả về chuỗi `"hello"`.
3. Viết lambda 2 tham số `int` trả về giá trị lớn hơn (dùng block với `return`).
4. Giải thích vì sao `var f = () -> 5;` không compile.

<details>
<summary>💡 Xem code mẫu</summary>

```java
interface CheckTrait { boolean test(String s); }

public class LambdaSyntaxDemo {
    public static void main(String[] args) {
        CheckTrait c1 = s -> s.isEmpty();
        CheckTrait c2 = (String s) -> { return s.isEmpty(); };
        System.out.println(c1.test("")); // true
        System.out.println(c2.test("")); // true
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `(var x, y) -> x + y` compile được không?

<details><summary>Đáp án</summary>

Không. Nếu dùng `var` cho tham số này, **tất cả** tham số trong cùng lambda phải cùng định dạng
(đều `var`, đều có kiểu tường minh, hoặc đều không ghi gì) — không trộn lẫn.
</details>

**Q2.** `s -> {}` có phải lambda hợp lệ không?

<details><summary>Đáp án</summary>

Có, nếu functional interface tương ứng có return type là `void`. Block rỗng hợp lệ, không cần
`return`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
