# 7.5. Nested Class (Inner, Static Nested, Local, Anonymous)

> 🥇 Gold — Chương 7: Beyond Classes · Domain thi: Advanced Class Design · ⏱ ~40 phút

## Lý thuyết

4 loại nested class:

| Loại | Định nghĩa |
|---|---|
| Inner class | Non-static, khai báo ở member level |
| Static nested class | static, khai báo ở member level |
| Local class | Khai báo trong 1 method |
| Anonymous class | Local class không tên, khai báo + khởi tạo cùng lúc |

### Inner class — cần instance của outer class để tạo

```java
public class Home {
    private String greeting = "Hi";
    protected class Room {                 // 4 access modifier đều dùng được (khác top-level class)
        public void enter() { greet(greeting); }  // truy cập thẳng field private của Home
    }
    public void enterRoom() {
        var room = new Room();              // OK - đang ở trong instance method của Home
        room.enter();
    }
}
// Từ bên ngoài:
Home home = new Home();
Room room = home.new Room();   // cú pháp đặc biệt: outer.new Inner()
```
Không thể `new Room()` trong `static main()` nếu không có tham chiếu `Home` cụ thể.

### Static nested class — không cần instance outer, KHÔNG truy cập được instance member của outer

```java
public class Park {
    static class Ride { private int price = 6; }
    public static void main(String[] args) {
        var ride = new Ride();   // KHÔNG cần new Park() trước
        System.out.println(ride.price);
    }
}
```

### Local class — khai báo trong method, chỉ sống trong method đó

```java
public void calculate() {
    final int width = 20;
    class Calculator {                     // local class
        public void multiply() { System.out.print(length * width); }  // truy cập field outer + biến local
    }
    new Calculator().multiply();
}
```
Chỉ truy cập được biến local **final hoặc effectively final** của method chứa nó (lý do: compiler
sinh `.class` riêng, phải "chụp" giá trị biến local tại thời điểm tạo).

### Anonymous class — không tên, tạo + implement/extend cùng lúc

```java
abstract class SaleTodayOnly { abstract int dollarsOff(); }
SaleTodayOnly sale = new SaleTodayOnly() {
    int dollarsOff() { return 3; }
};   // ĐỪNG QUÊN dấu ; — đây là 1 statement khai báo biến local
```
Chỉ được `extends` **đúng 1 class** hoặc `implements` **đúng 1 interface** — không kết hợp cả 2
(trừ `java.lang.Object` không tính).

### Bảng modifier & quyền truy cập — thuộc lòng

| | Inner | Static nested | Local | Anonymous |
|---|---|---|---|---|
| Access modifier | Cả 4 | Cả 4 | Không có | Không có |
| `abstract`/`final` | Có | Có | Có | Không |
| Truy cập instance member outer | Có | **Không** | Có (nếu trong instance method) | Có (nếu trong instance method) |
| Truy cập local variable | N/A | N/A | Có (final/effectively final) | Có (final/effectively final) |

## Bài tập

1. Viết `Library` (outer) chứa inner class `Book` truy cập field private `libraryName` của
   `Library`.
2. Sửa lỗi:
   ```java
   public class Fox {
       private class Den {}
       public static void visitFriend() { new Den(); }
   }
   ```
3. Viết static nested class `Counter.Snapshot` không truy cập được field instance của `Counter`
   — giải thích tại sao đúng như thiết kế.
4. Viết 1 local class trong method, cố tình gán lại 1 biến local sau khi local class dùng nó —
   dự đoán lỗi.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ZooGiftShop {
    interface SaleTodayOnly { int dollarsOff(); }
    public int admission(int basePrice) {
        SaleTodayOnly sale = new SaleTodayOnly() {   // anonymous class
            public int dollarsOff() { return 3; }
        };
        return basePrice - sale.dollarsOff();
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Static nested class có truy cập trực tiếp instance field của outer class không?

<details><summary>Đáp án</summary>

Không. static nested class hoạt động độc lập, không gắn với instance nào của outer class — muốn
truy cập phải có tham chiếu tường minh tới 1 instance outer.
</details>

**Q2.** Local class truy cập được biến local nào của method chứa nó?

<details><summary>Đáp án</summary>

Chỉ biến **`final` hoặc effectively final** — biến bị gán lại sau khi khai báo thì không truy
cập được từ local class.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
