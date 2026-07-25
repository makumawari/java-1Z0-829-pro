# 5.2. Biến Local & Instance, final và Effectively Final

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~20 phút

## Lý thuyết

### `final` trên local variable

Chỉ cần gán giá trị **đúng 1 lần** trước khi dùng — có thể khai báo trước, gán sau (miễn compiler
chắc chắn gán đủ mọi nhánh):
```java
public void checkup(boolean isWeekend) {
    final int rest;
    if (isWeekend) rest = 5; else rest = 20;   // OK - mọi nhánh đều gán đúng 1 lần
    System.out.print(rest);
}
public void checkupBad(boolean isWeekend) {
    final int rest;
    if (isWeekend) rest = 5;                    // thiếu nhánh else
    System.out.print(rest);                     // DOES NOT COMPILE - có thể chưa gán
}
```

`final` chỉ khoá **reference**, không khoá nội dung object/mảng:
```java
final int[] friends = new int[5];
friends[2] = 2;        // OK - sửa nội dung
friends = null;         // DOES NOT COMPILE - đổi reference
```

### Effectively final

Biến **không có `final`** nhưng **không hề bị gán lại** sau khi khởi tạo → "effectively final".
**Test nhanh**: thử thêm `final` vào khai báo, nếu vẫn compile thì nó effectively final.

```java
String name = "Harry";   // effectively final (không bao giờ gán lại)
var size = 10;
if (size > 100) size++;   // size CÓ THỂ bị gán lại -> KHÔNG effectively final
```

Effectively final quan trọng vì: local class và lambda expression (Chapter 7-8) chỉ được truy
cập biến local `final` hoặc effectively final.

### `final` trên instance variable

Bắt buộc gán giá trị **đúng 1 lần**, qua 1 trong 3 cách: khai báo, instance initializer, hoặc
constructor — nhưng **chỉ 1 trong số đó**, không được gán 2 nơi:
```java
public class PolarBear {
    final int age = 10;          // gán khi khai báo
    final int fishEaten;
    final String name;
    { fishEaten = 10; }          // gán trong instance initializer
    public PolarBear() {
        name = "Robert";          // gán trong constructor
    }
}
```

Khác instance/static variable thường: **field `final` không nhận default value tự động** — bắt
buộc phải gán tường minh, thiếu là lỗi biên dịch.

## Bài tập

1. Biến nào trong đoạn sau là effectively final?
   ```java
   String a = "x";
   int b = 5;
   b = b + 1;
   boolean c;
   c = true;
   ```
2. Viết class `Config` có field `final String env;` được gán trong constructor.
3. Giải thích lỗi trong:
   ```java
   public class Zoo {
       final int capacity = 100;
       public Zoo() {
           capacity = 200; // ?
       }
   }
   ```
4. `final int[] nums = {1,2,3}; nums = new int[]{4,5,6};` — compile được không?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class FinalDemo {
    final String name;
    final int age = 5;

    public FinalDemo(String name) {
        this.name = name; // gán đúng 1 lần trong constructor
    }

    public static void main(String[] args) {
        final int rest;
        boolean weekend = true;
        if (weekend) rest = 5; else rest = 20;
        System.out.println(rest);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `final int[] arr = new int[3]; arr[0] = 1;` — compile được không?

<details><summary>Đáp án</summary>

Được. `final` chỉ khoá reference `arr`, nội dung mảng vẫn sửa được thoải mái.
</details>

**Q2.** Field `final` không được gán ở bất kỳ đâu (khai báo/initializer/constructor) thì sao?

<details><summary>Đáp án</summary>

**Lỗi biên dịch.** Không giống field thường (tự có default value), field `final` bắt buộc phải
được gán tường minh đúng 1 lần.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
