# 6.6. Abstract Class

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~30 phút

## Lý thuyết

```java
public abstract class Canine {
    public abstract String getSound();      // KHÔNG có body, kết thúc bằng ;
    public void bark() { System.out.println(getSound()); }   // method thường vẫn được, gọi polymorphism
}
public class Wolf extends Canine {
    public String getSound() { return "Wooof!"; }
}
```

### Quy tắc cốt lõi

- `abstract class` **không thể `new` trực tiếp**, dù không có method abstract nào:
  ```java
  abstract class Alligator {}
  new Alligator();   // DOES NOT COMPILE
  ```
- Chỉ **instance method** được `abstract` — field, constructor, static method **không được**.
- Method `abstract` **chỉ khai báo được trong class `abstract`** (hoặc interface).
- Class **concrete (không abstract) đầu tiên** kế thừa từ chuỗi abstract phải **implement đủ mọi**
  abstract method còn sót lại (chưa được class abstract trung gian nào implement):
  ```java
  abstract class Mammal { abstract void showHorn(); abstract void eatLeaf(); }
  abstract class Rhino extends Mammal { void showHorn() {} }         // OK - vẫn abstract, chưa cần implement hết
  class BlackRhino extends Rhino { void eatLeaf() {} }                // OK - concrete đầu tiên, implement nốt eatLeaf()
  ```
- Method `abstract` phải kết thúc bằng `;`, **không được có `{}`**, kể cả rỗng:
  ```java
  public abstract long eat()      // DOES NOT COMPILE - thiếu ;
  public abstract void swim() {}; // DOES NOT COMPILE - có {} là sai
  ```
- Method thường (non-abstract) trong class thường **bắt buộc** phải có body — thiếu `abstract`
  mà không có `{}` là lỗi.

### Constructor trong abstract class

Abstract class **vẫn có constructor** (kể cả default constructor tự sinh), chỉ được gọi khi
1 subclass concrete khởi tạo (`super()`), không bao giờ gọi trực tiếp qua `new`.

### Modifier xung đột với `abstract`

| Kết hợp | Hợp lệ? | Lý do |
|---|---|---|
| `abstract` + `final` | ❌ | mâu thuẫn: 1 bên bắt buộc override, 1 bên cấm override |
| `abstract` + `private` | ❌ | `private` không kế thừa được → subclass không "thấy" để override |
| `abstract` + `static` | ❌ | static không override được (chỉ hide), nên không thể abstract |

## Bài tập

1. Class nào compile được?
   ```java
   a) public abstract class A { abstract void run(); }
   b) public class B { abstract void run(); }
   c) public abstract class C { void run() {} }
   d) public abstract final class D {}
   ```
2. Với `abstract class Animal { abstract String getName(); }`, `abstract class BigCat extends
   Animal {}`, `class Lion extends BigCat`: `Lion` cần implement method nào?
3. Giải thích vì sao `abstract` + `private` không hợp lệ trên cùng 1 method.
4. Viết 3 class: `Shape` (abstract, có method abstract `area()`), `Circle` và `Square` implement
   đủ.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public abstract class Shape {
    public abstract double area();
    public void describe() {
        System.out.println("Area = " + area()); // gọi polymorphism, resolve lúc runtime
    }
}
public class Circle extends Shape {
    private double radius;
    public Circle(double radius) { this.radius = radius; }
    public double area() { return Math.PI * radius * radius; }
}
public class Square extends Shape {
    private double side;
    public Square(double side) { this.side = side; }
    public double area() { return side * side; }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `abstract class Foo {}` (không có method abstract nào) — `new Foo()` compile được không?

<details><summary>Đáp án</summary>

Không. Chỉ cần đánh dấu `abstract` là **đã đủ** để không thể `new` trực tiếp, bất kể class đó có
method abstract hay không.
</details>

**Q2.** static method có được đánh dấu `abstract` không?

<details><summary>Đáp án</summary>

Không. static method chỉ "hide" được, không override được — mà `abstract` bắt buộc phải được
override ở subclass, nên 2 khái niệm này mâu thuẫn nhau.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
