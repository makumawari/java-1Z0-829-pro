# 8.5. Biến trong Lambda (Parameter, Local, Captured Variable)

> 🥇 Gold — Chương 8: Lambdas & Functional Interfaces · Domain thi: Functional Programming · ⏱ ~30 phút

## Lý thuyết

### Tham số lambda — 3 định dạng, KHÔNG được trộn lẫn trong cùng lambda

```java
Predicate<String> p1 = x -> true;                 // không ghi kiểu
Predicate<String> p2 = (var x) -> true;            // var
Predicate<String> p3 = (String x) -> true;         // kiểu tường minh

(var x, y) -> true;                  // DOES NOT COMPILE - trộn var và không ghi kiểu
(var x, Integer y) -> true;          // DOES NOT COMPILE - trộn var và kiểu tường minh
(String x, var y, Integer z) -> true; // DOES NOT COMPILE - trộn 3 kiểu
```
Có thể thêm modifier `final` hoặc annotation cho tham số (giống tham số method), miễn nhất quán
định dạng.

### Local variable trong thân lambda — không được trùng tên biến đã có trong scope bao ngoài

```java
(a, b) -> { int a = 0; return 5; }   // DOES NOT COMPILE - trùng tên tham số a
```
Áp dụng luôn cho biến method/local variable bao ngoài lambda, kể cả khi lambda dùng tên tham số
trùng với biến ở method chứa nó:
```java
public void variables(int a) {
    Predicate<Integer> p1 = a -> a > 0;   // DOES NOT COMPILE - trùng tên tham số method "a"
}
```

### Truy cập biến từ bên ngoài (captured variable) — chỉ final/effectively final

| Loại biến | Lambda truy cập được? |
|---|---|
| Instance variable (field) | ✅ Luôn được |
| Static variable | ✅ Luôn được |
| Local variable | ✅ Chỉ khi `final` hoặc effectively final |
| Method parameter | ✅ Chỉ khi `final` hoặc effectively final |
| Tham số của chính lambda | ✅ Luôn được |

```java
public void caw(String name) {
    String volume = "loudly";                 // effectively final - OK
    Consumer<String> c = s -> System.out.println(name + volume);  // OK nếu name không bị gán lại
}
```

**Bẫy**: lỗi biên dịch xuất hiện **tại dòng lambda dùng biến**, không phải tại dòng gán lại biến
đó (dù dòng gán lại có thể đứng sau về mặt code):
```java
public void caw(String name) {
    String volume = "loudly";
    name = "Caty";      // gán lại -> name KHÔNG còn effectively final
    Consumer<String> c = s -> System.out.println(name);  // DOES NOT COMPILE (lỗi ở đây, dù gán lại ở dòng trên)
    volume = "softly";   // gán lại SAU khi lambda đã dùng volume -> volume cũng mất effectively final
    // -> dòng khai báo lambda phía trên dùng volume CŨNG lỗi, dù dòng gán lại nằm phía SAU
}
```

## Bài tập

1. Sửa lỗi (nếu có) trong:
   ```java
   public void test(int x) {
       Predicate<Integer> p = x -> x > 0;
   }
   ```
2. Đoạn sau có bao nhiêu lỗi biên dịch? Chỉ rõ từng lỗi.
   ```java
   public void variables(int a) {
       int b = 1;
       Predicate<Integer> p1 = a -> {
           int b = 0;
           return a == b;
       }
   }
   ```
3. Viết method có biến local `count`, dùng trong 1 lambda `Runnable`, đảm bảo `count` effectively
   final (không gán lại sau khi khai báo).
4. Trộn định dạng tham số nào dưới đây hợp lệ, cái nào không?
   ```java
   a) (var x, var y) -> x + y
   b) (int x, int y) -> x + y
   c) (x, var y) -> x + y
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.function.Consumer;

public class LambdaVariableDemo {
    private String prefix = "Result: ";

    public void run(int base) {
        final int multiplier = 2;               // effectively final
        Consumer<Integer> printer = n ->
            System.out.println(prefix + (n * multiplier)); // OK: field + effectively final local
        printer.accept(base);
    }

    public static void main(String[] args) {
        new LambdaVariableDemo().run(5); // Result: 10
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Lambda có truy cập được instance field dù field đó bị đổi giá trị nhiều lần không?

<details><summary>Đáp án</summary>

Có. Rule "final hoặc effectively final" **chỉ áp dụng cho local variable và method parameter**,
không áp dụng cho instance/static field.
</details>

**Q2.**
```java
int x = 5;
Runnable r = () -> System.out.println(x);
x = 10;
```
Compile được không?

<details><summary>Đáp án</summary>

**Không.** `x` bị gán lại sau khi lambda đã "chụp" nó (dù gán lại nằm ở dòng sau) → `x` không còn
effectively final, lỗi biên dịch xuất hiện tại dòng khai báo lambda.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
