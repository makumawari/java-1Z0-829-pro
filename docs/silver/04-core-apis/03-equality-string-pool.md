# 4.3. Equality, == vs equals(), và String Pool

> 🥈 Silver — Chương 4: Core APIs · Domain thi: Working With Java Data Types · ⏱ ~30 phút

## Lý thuyết

### == trên object luôn so sánh reference

```java
var one = new StringBuilder();
var two = new StringBuilder();
var three = one.append("a");
System.out.println(one == two);    // false - 2 object khác nhau
System.out.println(one == three);  // true  - append() trả về CHÍNH one
```

`StringBuilder` **không override `equals()`** → gọi `equals()` trên 2 `StringBuilder` khác nhau
cũng chỉ so sánh reference như `==`. Muốn so nội dung, gọi `.toString()` rồi `equals()`.

`String` **có override `equals()`** → so sánh nội dung thật sự:
```java
"Hello World".equals(" Hello World".trim());  // true
```

So sánh 2 kiểu **hoàn toàn không liên quan** bằng `==` → compiler biết chắc luôn `false` nên
**không cho compile**:
```java
String name = "a";
StringBuilder sb = new StringBuilder("a");
System.out.println(name == sb);   // DOES NOT COMPILE
```

### String Pool

Literal (`"..."`) và hằng số biết trước lúc compile được đưa vào **String Pool** để tái sử dụng:
```java
var x = "Hello World";
var y = "Hello World";
System.out.println(x == y);   // true - cùng object trong Pool
```

Chuỗi **tính ra lúc runtime** (dù giá trị giống hệt) → **không** vào Pool tự động, tạo object mới:
```java
var x = "Hello World";
var z = " Hello World".trim();  // .trim() chạy lúc runtime
System.out.println(x == z);      // false

var concat = "hello ";
concat += "world";                // += giống gọi method, runtime
System.out.println("hello world" == concat);  // false

var y = new String("Hello World");
System.out.println(x == y);       // false - new luôn tạo object mới, bỏ qua Pool
```

`intern()` ép 1 String vào/lấy từ Pool:
```java
var name2 = new String("Hello World").intern();
System.out.println(x == name2);   // true
```

### Bẫy kinh điển: biểu thức hằng số (compile-time constant) vẫn được gộp vào Pool

```java
var first  = "rat" + 1;                     // compile-time constant -> Pool: "rat1"
var second = "r" + "a" + "t" + "1";          // cũng compile-time constant -> Pool: "rat1"
var third  = "r" + "a" + "t" + new String("1"); // có new String -> KHÔNG phải compile-time constant

System.out.println(first == second);          // true  - cùng vào Pool
System.out.println(first == third);            // false - third tạo runtime, ngoài Pool
System.out.println(first == third.intern());   // true  - ép third vào Pool để so
```

> ⚠️ Trong thực tế công việc: **không bao giờ** dùng `==` để so sánh nội dung `String`, luôn dùng
> `.equals()`. Quy tắc String Pool ở trên **chỉ cần biết để đi thi**.

## Bài tập

1. Dự đoán kết quả từng dòng:
   ```java
   String a = "test";
   String b = "test";
   String c = new String("test");
   String d = c.intern();
   System.out.println(a == b);
   System.out.println(a == c);
   System.out.println(a == d);
   System.out.println(a.equals(c));
   ```
2. Vì sao `new StringBuilder("a").equals(new StringBuilder("a"))` trả về `false`?
3. Giải thích tại sao `"5" + 5` là compile-time constant nhưng `"5" + getFive()` (method trả về 5)
   thì không, dù kết quả cuối cùng giống nhau.
4. Viết đoạn code minh hoạ đúng cách so sánh nội dung 2 `StringBuilder`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class EqualityDemo {
    public static void main(String[] args) {
        String x = "Hello World";
        String y = "Hello World";
        String z = new String("Hello World");

        System.out.println(x == y);          // true
        System.out.println(x == z);          // false
        System.out.println(x.equals(z));     // true
        System.out.println(x == z.intern()); // true

        StringBuilder sb1 = new StringBuilder("abc");
        StringBuilder sb2 = new StringBuilder("abc");
        System.out.println(sb1.equals(sb2));                  // false (reference)
        System.out.println(sb1.toString().equals(sb2.toString())); // true (nội dung)
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `String x = "Hello"; String y = "Hel" + "lo";` — `x == y` trả về gì?

<details><summary>Đáp án</summary>

`true`. `"Hel" + "lo"` là 2 literal ghép nhau — compiler tính luôn lúc compile thành `"Hello"`,
đưa vào Pool giống `x`.
</details>

**Q2.** So sánh nội dung 2 `StringBuilder` đúng cách là gì?

<details><summary>Đáp án</summary>

Gọi `.toString()` trên cả 2 rồi dùng `.equals()` của `String`, vì `StringBuilder` không override
`equals()` (mặc định kế thừa từ `Object`, chỉ so sánh reference).
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
