# 6.3. Constructor: this(), super(), default constructor

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~35 phút

## Lý thuyết

### Default constructor

Nếu class **không khai báo constructor nào**, compiler tự sinh constructor rỗng, không tham số:
```java
public class Rabbit1 {}   // có default constructor
public class Rabbit3 { public Rabbit3(boolean b) {} }   // KHÔNG có default (đã có constructor khác)
public class Rabbit4 { private Rabbit4() {} }            // KHÔNG có default (đã tự khai báo, dù private)
```
`private` constructor duy nhất → class không thể `new` từ bên ngoài (thường dùng cho
utility class chỉ có static method).

### `this(...)` — gọi constructor khác trong CÙNG class

```java
public Hamster(int weight) {
    this(weight, "brown");   // gọi Hamster(int, String)
}
```
Quy tắc: `this(...)` (nếu có) **phải là statement đầu tiên**, chỉ được gọi **tối đa 1 lần**, và
**không được gọi vòng** (cycle) — compiler phát hiện và báo lỗi:
```java
public Gopher(int dugHoles) { this(5); }   // gọi chính mình với tham số khác -> DOES NOT COMPILE (cycle)
```

### `super(...)` — gọi constructor của class CHA

```java
public Zebra(int age) { super(age); }   // gọi Animal(int)
```
Quy tắc giống `this()`: phải là statement đầu tiên, tối đa 1 lần.

### Quy tắc tổng hợp — statement đầu tiên của MỌI constructor

**Luôn luôn** là 1 trong 3: `this(...)` tường minh, `super(...)` tường minh, hoặc (nếu không viết
gì) compiler **tự động chèn `super()`** không tham số.

```java
public class Donkey {}
// tương đương
public class Donkey { public Donkey() { super(); } }
```

### Bẫy: class cha không có constructor không-tham-số

```java
public class Mammal { public Mammal(int age) {} }   // KHÔNG có no-arg constructor
public class Seal extends Mammal {}   // DOES NOT COMPILE!
// compiler cố chèn super() nhưng Mammal không có Mammal() không tham số -> lỗi
```
Sửa: subclass phải **tường minh** gọi đúng constructor cha có tham số:
```java
public class Seal extends Mammal {
    public Seal() { super(6); }   // OK
}
```

`super()` luôn trỏ tới **class cha trực tiếp gần nhất**, không "nhảy vượt cấp" qua ông/bà.

## Bài tập

1. Class nào dưới đây có default constructor do compiler sinh?
   ```java
   class A {}
   class B { B(int x) {} }
   class C { private C() {} }
   ```
2. Sửa lỗi (cycle) trong:
   ```java
   public Gopher() { this(5); }
   public Gopher(int dugHoles) { this(); }
   ```
3. Cho `class Mammal { Mammal(int age) {} }`, viết `class Elephant extends Mammal` sao cho
   compile được, có constructor không tham số.
4. Giải thích vì sao đoạn sau không compile:
   ```java
   public Zoo() {
       System.out.println("Zoo created");
       super();
   }
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Animal {
    private int age;
    public Animal(int age) { this.age = age; } // compiler KHÔNG tự chèn super() nữa vì đã có this... thật ra vẫn chèn super() TRƯỚC this.age=age? Không - super() được compiler chèn NGẦM trước dòng đầu constructor này vì không gọi this()/super() tường minh ở constructor NÀY
}
public class Zebra extends Animal {
    public Zebra(int age) { super(age); }
    public Zebra() { this(4); }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Constructor không gọi `this()` hay `super()` tường minh thì điều gì xảy ra?

<details><summary>Đáp án</summary>

Compiler tự động chèn `super()` (không tham số) làm statement đầu tiên.
</details>

**Q2.**
```java
class Mammal { Mammal(int age) {} }
class Elephant extends Mammal { Elephant() {} }
```
Compile được không?

<details><summary>Đáp án</summary>

**Không.** `Elephant()` không gọi `this()`/`super()` tường minh nên compiler cố chèn `super()`
không tham số — nhưng `Mammal` không có constructor không tham số, gây lỗi biên dịch.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
