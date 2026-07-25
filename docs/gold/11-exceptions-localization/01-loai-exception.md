# 11.1. Phân loại Exception: Checked, Unchecked, Error

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Exception Handling · ⏱ ~35 phút

## Lý thuyết

Cây kế thừa: `Throwable` → `Exception` (checked, trừ nhánh `RuntimeException`) / `Error`.
`RuntimeException extends Exception` → **unchecked**.

| Loại | Nhận diện | Bắt buộc handle/declare? |
|---|---|---|
| Unchecked | Subclass `RuntimeException` | Không |
| Checked | Subclass `Exception` nhưng không phải `RuntimeException` | **Có** |
| Error | Subclass `Error` | Không (và không nên catch) |

### "Handle or Declare" — quy tắc bắt buộc với checked exception

```java
void fall(int distance) throws IOException {   // declare
    if (distance > 10) throw new IOException();
}
void fall(int distance) {                        // handle
    try {
        if (distance > 10) throw new IOException();
    } catch (Exception e) { e.printStackTrace(); }
}
```
`throw` = ném exception thật sự (statement); `throws` = khai báo trong method signature (không
đảm bảo có ném hay không).

### Bẫy cú pháp

```java
throw RuntimeException();   // DOES NOT COMPILE - thiếu `new`

try {
    throw new RuntimeException();
    throw new ArrayIndexOutOfBoundsException();  // DOES NOT COMPILE - unreachable code
} catch (Exception e) {}
```

### Caller phải handle/declare checked exception được gọi tới

```java
class NoMoreCarrotsException extends Exception {}
private static void eatCarrot() throws NoMoreCarrotsException {}

public static void main(String[] args) {
    eatCarrot();   // DOES NOT COMPILE - checked exception chưa handle/declare
}
```
Chỉ cần method **khai báo `throws`** (dù thực tế chưa từng ném) là đủ để bắt buộc caller xử lý.

### catch checked exception mà try không thể ném → lỗi unreachable

```java
private void eatCarrot() {}   // KHÔNG throws gì
public void bad() {
    try {
        eatCarrot();
    } catch (NoMoreCarrotsException e) { }   // DOES NOT COMPILE - unreachable, eatCarrot() không thể ném exception này
}
```
Quy tắc này **chỉ áp dụng cho checked exception** — `catch` unchecked exception dù try không rõ
ràng ném gì vẫn compile bình thường (vì unchecked có thể xảy ra ở bất kỳ đâu).

### Override method — không mở rộng checked exception

Ôn lại từ Silver Chương 6: method override **không được khai báo checked exception mới hoặc rộng
hơn** cha. Có thể khai báo **ít hơn** hoặc **hẹp hơn**.

```java
class Hopper { public void hop() {} }
class Bunny extends Hopper {
    public void hop() throws CanNotHopException {}   // DOES NOT COMPILE nếu CanNotHopException là checked
}
```

### In thông tin exception

```java
catch (Exception e) {
    System.out.println(e);              // ClassName: message
    System.out.println(e.getMessage()); // chỉ message
    e.printStackTrace();                  // đầy đủ stack trace
}
```

## Bài tập

1. Phân loại: `NullPointerException`, `IOException`, `StackOverflowError`, `IllegalStateException`
   — checked, unchecked, hay Error?
2. Viết method `void risky() throws MyCheckedException` rồi gọi từ `main()` theo cả 2 cách: handle
   và declare.
3. Giải thích lỗi trong:
   ```java
   class Base { void m() {} }
   class Sub extends Base { void m() throws java.io.IOException {} }
   ```
4. `try { int[] a = new int[0]; a[0]=1; } catch (IOException e) {}` — lỗi gì, vì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
class NoMoreCarrotsException extends Exception {}

public class ExceptionBasicsDemo {
    static void eatCarrot() throws NoMoreCarrotsException {
        throw new NoMoreCarrotsException();
    }
    public static void main(String[] args) {
        try {
            eatCarrot();
        } catch (NoMoreCarrotsException e) {
            System.out.println("sad rabbit: " + e.getMessage());
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Error` có nên bị `catch` trong code ứng dụng không?

<details><summary>Đáp án</summary>

Không nên. `Error` biểu thị lỗi nghiêm trọng (hết bộ nhớ, mất ổ đĩa...) mà chương trình không nên
cố gắng phục hồi.
</details>

**Q2.**
```java
private void a() {}
public void b() {
    try { a(); } catch (Exception e) {}
}
```
Compile được không?

<details><summary>Đáp án</summary>

**Được.** `catch (Exception e)` hợp lệ dù `a()` không throws gì tường minh, vì `Exception` bao
gồm cả các unchecked exception (`RuntimeException`) có thể xảy ra bất cứ đâu — quy tắc
"unreachable catch" chỉ áp dụng khi catch đúng 1 checked exception cụ thể mà try không thể ném.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
