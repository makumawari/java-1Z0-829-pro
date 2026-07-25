# 11.3. try/catch/finally, Multi-catch

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Exception Handling · ⏱ ~40 phút

## Lý thuyết

### Cú pháp cơ bản — dấu ngoặc `{}` LUÔN bắt buộc (khác if/loop)

```java
try {
    fall();
} catch (RuntimeException e) {
    getUp();
}
```
```java
try            // DOES NOT COMPILE - thiếu {}
    fall();
catch (Exception e)
    System.out.println("get up");

try { fall(); }   // DOES NOT COMPILE - thiếu catch/finally
```

### Nhiều catch block — thứ tự QUAN TRỌNG khi có quan hệ cha-con

Chỉ **tối đa 1** catch block chạy. Catch **subclass phải đứng trước** catch **superclass**:
```java
try { seeAnimal(); }
catch (ExhibitClosedForLunch e) { }   // subclass - đứng TRƯỚC
catch (ExhibitClosed e) { }            // superclass - đứng SAU

// Ngược lại -> DOES NOT COMPILE (unreachable catch block)
```
Áp dụng cả với exception chuẩn: `NumberFormatException` phải đứng trước
`IllegalArgumentException`; `FileNotFoundException` phải đứng trước `IOException`.

Biến exception chỉ **scope trong catch block chứa nó**:
```java
catch (NumberFormatException e1) { }
catch (IllegalArgumentException e2) { System.out.println(e1); }  // DOES NOT COMPILE - e1 hết scope
```

### Multi-catch — 1 catch xử lý nhiều loại exception KHÔNG liên quan

```java
catch (ArrayIndexOutOfBoundsException | NumberFormatException e) { ... }
```
Quy tắc:
- Chỉ **1 tên biến**, đặt **cuối cùng** — không lặp lại theo từng exception.
- Các exception trong multi-catch **không được có quan hệ cha-con** (redundant):
  ```java
  catch (FileNotFoundException | IOException e) { }  // DOES NOT COMPILE - FileNotFoundException đã bị IOException bao trùm
  ```
- Thứ tự các exception trong 1 multi-catch **không quan trọng** (khác chaining nhiều catch block
  riêng).

```java
catch (Exception1 e | Exception2 e | Exception3 e)   // DOES NOT COMPILE - lặp tên biến
catch (Exception1 e1 | Exception2 e2 | Exception3 e3) // DOES NOT COMPILE - nhiều tên biến
catch (Exception1 | Exception2 | Exception3 e)         // OK
```

### finally — LUÔN chạy, dù try/catch có return hay không

```java
try { sb.append("t"); }
catch (Exception e) { sb.append("c"); }
finally { sb.append("f"); }
sb.append("a");
// không exception -> "tfa"
```

**`return` trong `finally` "nuốt" mọi `return`/exception trước đó** — bẫy kinh điển nhất chương:
```java
int goHome() {
    try { return -1; }
    catch (Exception e) { return -2; }
    finally { return -3; }   // LUÔN thắng, kết quả CUỐI CÙNG luôn là -3
}
```
`finally` có thể **không hoàn tất** nếu chính nó ném exception (VD `NullPointerException`) —
những dòng sau đó trong `finally` sẽ không chạy.

### `System.exit()` — ngoại lệ DUY NHẤT khiến `finally` KHÔNG chạy

```java
try { System.exit(0); }
finally { System.out.print("Never"); }   // KHÔNG BAO GIỜ chạy
```

## Bài tập

1. Sửa lỗi thứ tự catch:
   ```java
   try {} catch (IllegalArgumentException e) {} catch (NumberFormatException e) {}
   ```
2. Viết multi-catch xử lý cùng lúc `ArithmeticException` và `ArrayIndexOutOfBoundsException`.
3. Dự đoán giá trị trả về:
   ```java
   int test() {
       try { return 1; }
       finally { return 2; }
   }
   ```
4. Giải thích vì sao `try { } finally { }` (không có catch) vẫn compile được.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class TryCatchFinallyDemo {
    public static void main(String[] args) {
        System.out.println(goHome());
    }
    static int goHome() {
        try {
            System.out.print("1");
            return -1;
        } catch (Exception e) {
            System.out.print("2");
            return -2;
        } finally {
            System.out.print("3");
            return -3;   // luôn thắng
        }
    }
}
// In: 13, trả về -3
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `finally` có `return` — điều gì xảy ra với `return`/exception từ `try`/`catch`?

<details><summary>Đáp án</summary>

Bị **"nuốt"/ghi đè hoàn toàn** — kết quả cuối cùng luôn theo `return` trong `finally`. Đây được
coi là bad practice trong thực tế dù compile hợp lệ.
</details>

**Q2.** `catch (FileNotFoundException | IOException e) {}` compile được không?

<details><summary>Đáp án</summary>

**Không.** `FileNotFoundException` là subclass của `IOException` — multi-catch không cho phép
liệt kê 2 exception có quan hệ cha-con (dư thừa).
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
