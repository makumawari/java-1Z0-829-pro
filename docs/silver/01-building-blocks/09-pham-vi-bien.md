# 1.9. Phạm vi biến (Variable Scope)

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Working With Java Data Types · ⏱ ~25 phút

## Lý thuyết

Local variable **không bao giờ có scope lớn hơn method chứa nó**, nhưng có thể nhỏ hơn (giới hạn
trong 1 block `{}` cụ thể):

```java
public void eatIfHungry(boolean hungry) {
    if (hungry) {
        int bitesOfCheese = 1;
    } // bitesOfCheese hết scope ở đây
    System.out.println(bitesOfCheese); // DOES NOT COMPILE
}
```

**Cách xác định scope nhanh**: đếm cặp `{}`, khớp từ trong ra ngoài. Block con **đọc được** biến
của block cha bao quanh nó, block cha **không đọc được** biến khai báo trong block con.

| Loại biến | Scope |
|---|---|
| Local variable | Từ lúc khai báo đến hết block chứa nó |
| Method parameter | Toàn bộ method |
| Instance variable (field) | Từ lúc khai báo đến khi object bị GC |
| Class variable (`static`) | Từ lúc khai báo đến khi chương trình kết thúc |

Ví dụ tổng hợp — xác định dòng vào/ra scope của từng biến:

```java
11: public void eatMore(boolean hungry, int amountOfFood) {
12:     int roomInBelly = 5;
13:     if (hungry) {
14:         var timeToEat = true;
15:         while (amountOfFood > 0) {
16:             int amountEaten = 2;
17:             roomInBelly -= amountEaten;
18:             amountOfFood -= amountEaten;
19:         }
20:     }
21:     System.out.println(amountOfFood);
22: }
```

- `hungry`, `amountOfFood`: scope cả method (dòng 11–22).
- `roomInBelly`: dòng 12–22.
- `timeToEat`: dòng 14–20 (hết khi `if` đóng).
- `amountEaten`: dòng 16–19 (hết khi `while` đóng).

## Bài tập

1. Với class dưới, xác định dòng vào/ra scope của `MAX_LENGTH`, `length`, `inches`, `newSize`:
   ```java
   1:  public class Mouse {
   2:      final static int MAX_LENGTH = 5;
   3:      int length;
   4:      public void grow(int inches) {
   5:          if (length < MAX_LENGTH) {
   6:              int newSize = length + inches;
   7:              length = newSize;
   8:          }
   9:      }
   10: }
   ```
2. Đoạn code sau có compile không? Chỉ ra dòng gây lỗi (nếu có):
   ```java
   public void eatIfHungry(boolean hungry) {
       if (hungry) {
           int bitesOfCheese = 1;
           { var teenyBit = true; System.out.println(bitesOfCheese); }
       }
       System.out.println(teenyBit);
   }
   ```
3. Viết 1 method có 3 block lồng nhau (method → if → while), mỗi block khai báo 1 biến riêng,
   rồi tự vẽ bảng scope như ví dụ trong Lý thuyết.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ScopeDemo {
    static int classVar = 100;      // scope: toàn chương trình
    int instanceVar = 10;           // scope: đời sống của object

    public void method(int param) { // param: scope toàn method
        int local = 1;              // scope: từ đây đến hết method
        if (param > 0) {
            int innerLocal = 2;     // scope: chỉ trong khối if
            System.out.println(local + innerLocal);
        }
        // innerLocal không truy cập được ở đây
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Biến khai báo trong khối `while` có dùng được ở khối `if` bao ngoài nó không?

<details><summary>Đáp án</summary>

Không. Block con (while) có thể đọc biến của block cha (if), nhưng ngược lại thì không — biến
trong while hết scope ngay khi block while đóng.
</details>

**Q2.** Instance variable hết scope khi nào?

<details><summary>Đáp án</summary>

Khi object chứa nó đủ điều kiện để **garbage collection** (không còn reference nào trỏ tới),
không phải khi method kết thúc.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
