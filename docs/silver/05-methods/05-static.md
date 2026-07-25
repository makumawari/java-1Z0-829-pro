# 5.5. static — Field, Method, Initializer, Import

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~35 phút

## Lý thuyết

`static` gắn field/method vào **class**, không phải instance — dùng chung cho mọi object.

```java
public class Penguin {
    String name;                          // riêng mỗi instance
    static String nameOfTallestPenguin;   // DÙNG CHUNG cho mọi instance
}
```

### Truy cập static qua biến instance — bẫy "false NullPointerException"

Compiler nhìn vào **kiểu khai báo của biến**, không quan tâm object có tồn tại hay không:
```java
Snake s = new Snake();   // static long hiss = 2;
System.out.println(s.hiss);  // 2 - OK bình thường
s = null;
System.out.println(s.hiss);  // VẪN 2! Không ném NullPointerException
```
Vì `hiss` là `static`, Java chỉ cần biết `s` **khai báo kiểu** `Snake` để tìm field, không cần
đọc giá trị thật của `s` lúc runtime.

### static không gọi được instance member trực tiếp

```java
public class MantaRay {
    private String name = "Sammy";
    public static void first() {}
    public void third() { System.out.print(name); }
    public static void main(String[] args) {
        first();   // OK - static gọi static
        third();   // DOES NOT COMPILE - static không tự gọi instance method
    }
}
```
2 cách sửa: thêm `static` cho cả method lẫn field liên quan, **hoặc** gọi qua 1 instance cụ thể
(`new MantaRay().third()`).

| Method gọi | Method được gọi | Hợp lệ? |
|---|---|---|
| static | static | ✅ |
| static | instance (không qua reference) | ❌ |
| static | instance (qua `obj.method()`) | ✅ |
| instance | static | ✅ |
| instance | instance | ✅ |

### static final = hằng số

```java
private static final int NUM_BUCKETS = 45;
NUM_BUCKETS = 5;   // DOES NOT COMPILE
```
Mảng/object `static final` vẫn sửa được **nội dung** (chỉ khoá reference, giống `final` thường):
```java
private static final String[] treats = new String[10];
treats[0] = "popcorn";   // OK
```

### static initializer — chạy 1 lần khi class được load, theo đúng thứ tự khai báo

```java
private static final int A;
private static final int B;
static { A = 60; B = 60; }
static { /* dùng A, B đã gán ở block trước */ }
```

### static import — import STATIC MEMBER (method/field), khác import class thường

```java
import static java.util.Arrays.asList;   // đúng cú pháp: import static
static import java.util.Arrays.*;        // DOES NOT COMPILE - sai thứ tự từ khoá

import static java.util.Arrays;          // DOES NOT COMPILE - Arrays là class, không phải static member
```
Import 2 static member **trùng tên** từ 2 nơi khác nhau → lỗi ambiguous, giống import class
thường.

## Bài tập

1. Dự đoán output:
   ```java
   static int count;
   count = 4;
   Gorilla g = new Gorilla();
   g.count = 6;
   Gorilla g2 = new Gorilla();
   g2.count = 5;
   System.out.println(count);
   ```
2. Sửa lỗi:
   ```java
   public class A {
       private int total;
       public static double average() { return total / 2; }
   }
   ```
3. Viết static initializer khởi tạo 1 `static final Map` rỗng rồi thêm 2 phần tử (giả lập bằng
   comment vì chưa học Map chi tiết, chỉ cần đúng cú pháp static block).
4. Vì sao `import static java.util.Arrays.asList;` cho phép gọi `asList(...)` mà không cần viết
   `Arrays.asList(...)`?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Counter {
    private static int count;
    public Counter() { count++; }
    public static void main(String[] args) {
        new Counter(); new Counter(); new Counter();
        System.out.println(count); // 3
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
Snake s = null;
System.out.println(s.hiss); // hiss là static
```
Có ném `NullPointerException` không?

<details><summary>Đáp án</summary>

Không. Truy cập `static` member qua biến null vẫn hoạt động bình thường vì Java chỉ dựa vào
**kiểu khai báo** của biến, không truy cập object thật sự.
</details>

**Q2.** static method có gọi trực tiếp (không qua reference) instance method cùng class không?

<details><summary>Đáp án</summary>

Không. static method không gắn với instance nào nên không thể tự động biết "instance nào" để
gọi — phải tạo/nhận 1 reference cụ thể rồi gọi qua reference đó.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
