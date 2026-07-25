# 6.2. Tạo Class, this và super Reference

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~30 phút

## Lý thuyết

### Class modifier cho top-level class

Chỉ `public` hoặc package access (không ghi gì) — **không** được `protected`/`private`:
```java
protected class ClownFish {}   // DOES NOT COMPILE
private class BlueTang {}      // DOES NOT COMPILE
```
(`protected`/`private` chỉ hợp lệ cho **nested class** — học ở Gold Chương 7.)

### `this` — tham chiếu tới instance hiện tại

Giải quyết xung đột tên giữa tham số method và field:
```java
public void setColor(String color) {
    color = color;        // BẪY! Chỉ gán tham số cho chính nó, field KHÔNG đổi
}
public void setColor(String color) {
    this.color = color;   // ĐÚNG - field được gán giá trị tham số
}
```
`this` dùng được trong instance method, constructor, instance initializer — **không** dùng được
trong static method/static initializer (không có instance nào để trỏ tới).

### `super` — tham chiếu member được kế thừa từ class cha

Khác `this` (bao gồm cả member hiện tại + kế thừa), `super` **chỉ** thấy member **kế thừa từ
cha**, loại trừ member được khai báo lại (hide) ở class hiện tại:

```java
class Insect {
    protected int numberOfLegs = 4;
    String label = "buggy";
}
public class Beetle extends Insect {
    protected int numberOfLegs = 6;   // "hides" biến cha, không phải override (field không override được)
    short age = 3;
    public void printData() {
        System.out.println(this.label);        // buggy  (label chỉ có ở cha, this thấy được)
        System.out.println(super.label);        // buggy
        System.out.println(this.age);            // 3      (age chỉ có ở Beetle)
        System.out.println(super.age);            // DOES NOT COMPILE - super không thấy age (không có ở cha)
        System.out.println(numberOfLegs);         // 6      (mặc định = this., lấy bản gần nhất)
    }
}
```

Khi 2 field cùng tên tồn tại ở cả cha và con (hiding), `this.field` và `super.field` là **2 biến
khác nhau**, không liên quan gì tới nhau.

## Bài tập

1. Sửa lỗi trong đoạn sau để `setName` gán đúng giá trị vào field:
   ```java
   private String name;
   public void setName(String name) { name = name; }
   ```
2. Với class cha có field `int speed = 10;` và class con override giá trị `int speed = 20;`,
   viết method trong class con trả về giá trị `10` (của cha) bằng `super`.
3. Class top-level `protected class Foo {}` — lỗi gì?
4. Giải thích vì sao `this` không dùng được trong `static void main(String[] args)`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Reptile {
    protected int speed = 10;
}
public class Crocodile extends Reptile {
    protected int speed = 20;
    public int getOwnSpeed() { return this.speed; }   // 20
    public int getParentSpeed() { return super.speed; } // 10
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `super` có thấy được member khai báo ngay trong class hiện tại (không kế thừa) không?

<details><summary>Đáp án</summary>

Không. `super` chỉ thấy member **kế thừa từ class cha**; member chỉ tồn tại ở class hiện tại thì
phải dùng `this` (hoặc gọi trực tiếp không cần từ khoá nào).
</details>

**Q2.** `this` dùng được trong static method không?

<details><summary>Đáp án</summary>

Không. static method không gắn với instance cụ thể nào nên không có "current instance" để `this`
trỏ tới.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
