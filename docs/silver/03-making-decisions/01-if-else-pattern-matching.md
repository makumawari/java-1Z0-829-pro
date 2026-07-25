# 3.1. if/else & Pattern Matching với instanceof

> 🥈 Silver — Chương 3: Making Decisions · Domain thi: Using Operators and Decision Constructs · ⏱ ~30 phút

## Lý thuyết

### if / else cơ bản

Target của `if`/`else` có thể là **1 statement** hoặc **1 block `{}`**:
```java
if (hourOfDay < 11)
    System.out.println("Good Morning");   // chỉ dòng này thuộc if

if (hourOfDay < 11) {
    System.out.println("Good Morning");
    morningGreetingCount++;
}
```

**Bẫy thụt lề (indentation)**: Java **không quan tâm tab/khoảng trắng**. Đoạn sau trông như 2
dòng cùng thuộc `if`, nhưng thật ra chỉ dòng đầu thuộc `if`, dòng `morningGreetingCount++`
**luôn luôn chạy**:
```java
if (hourOfDay < 11)
    System.out.println("Good Morning");
    morningGreetingCount++;     // KHÔNG thuộc if, luôn chạy!
```

Điều kiện `if` **bắt buộc phải là `boolean`** — không như C/JS, số nguyên **không** tự chuyển
thành boolean:
```java
int hourOfDay = 1;
if (hourOfDay) { }   // DOES NOT COMPILE
```

### Pattern Matching với `instanceof` (Java 16+)

Rút gọn cặp "kiểm tra kiểu rồi cast":
```java
// Cách cũ
if (number instanceof Integer) {
    Integer data = (Integer) number;
    System.out.print(data.compareTo(5));
}
// Cách mới - pattern variable
if (number instanceof Integer data) {
    System.out.print(data.compareTo(5));
}
```

Quy tắc quan trọng:
- **Không được gán lại** pattern variable (bad practice); nếu khai báo `final` thì gán lại
  **sẽ lỗi biên dịch**.
- Kiểu pattern variable phải là **subtype thực sự** của biến gốc — cùng kiểu thì **không
  compile**:
  ```java
  Integer value = 123;
  if (value instanceof Integer data) {}   // DOES NOT COMPILE (Integer không phải subtype của chính nó)
  ```
- Có thể kết hợp điều kiện lọc thêm bằng `&&` ngay trên dòng khai báo:
  ```java
  if (number instanceof Integer data && data.compareTo(5) > 0) { ... }
  ```

### Flow scoping — phần khó nhất, hay ra thi nhất

Pattern variable chỉ **còn scope** khi compiler **chắc chắn xác định được kiểu**:
```java
// KHÔNG compile - nếu input không phải Integer, data không tồn tại nhưng vẫn được đọc
if (number instanceof Integer data || data.compareTo(5) > 0) { }

// KHÔNG compile - data hết scope sau khi if kết thúc
if (number instanceof Integer data) { System.out.print(data.intValue()); }
System.out.print(data.intValue());

// CÓ compile - nếu không phải Integer thì return ngay, nên sau if chắc chắn number LÀ Integer
if (!(number instanceof Integer data)) return;
System.out.print(data.intValue());   // data vẫn còn scope ở đây!
```

## Bài tập

1. Viết lại đoạn dùng `instanceof` + cast truyền thống thành pattern matching:
   ```java
   if (obj instanceof String) {
       String s = (String) obj;
       System.out.println(s.length());
   }
   ```
2. Giải thích tại sao đoạn sau không compile:
   ```java
   void check(Number n) {
       if (n instanceof Integer i || i.intValue() > 0) System.out.print(i);
   }
   ```
3. Sửa đoạn ở bài 2 để nó compile được và giữ đúng ý định lọc số nguyên dương.
4. Dự đoán output (chú ý bẫy thụt lề):
   ```java
   int x = 3;
   if (x > 5)
       System.out.println("big");
       System.out.println("done");
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class PatternMatchingDemo {
    static void printIfPositiveInteger(Number number) {
        if (number instanceof Integer data && data > 0) {
            System.out.println("Positive integer: " + data);
        }
    }

    static void printOnlyIntegers(Number number) {
        if (!(number instanceof Integer data)) return;
        System.out.println(data.intValue()); // data vẫn trong scope nhờ flow scoping
    }

    public static void main(String[] args) {
        printIfPositiveInteger(10);
        printOnlyIntegers(42);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
Object obj = "hello";
if (obj instanceof String s) {
    System.out.println(s.length());
}
```
Compile và chạy được không?

<details><summary>Đáp án</summary>

Được, in ra `5`. `String` là subtype thực sự của `Object`, và `s` chỉ dùng trong scope của `if`.
</details>

**Q2.**
```java
if (obj instanceof String s)
    System.out.println(s.length());
System.out.println(s.length());
```

<details><summary>Đáp án</summary>

**Không compile.** `s` hết scope ngay khi khối `if` kết thúc — dòng `println` thứ 2 nằm ngoài
`if` nên không thấy `s`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
