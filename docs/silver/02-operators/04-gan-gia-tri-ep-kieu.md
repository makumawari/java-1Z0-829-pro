# 2.4. Gán giá trị & Ép kiểu (Casting)

> 🥈 Silver — Chương 2: Operators · Domain thi: Using Operators and Decision Constructs · ⏱ ~30 phút

## Lý thuyết

### Assignment operator evaluate phải→trái

```java
int x = 1;
int x = 2.0;   // DOES NOT COMPILE - narrowing double -> int cần cast tường minh
```

Java **tự động widen** (nhỏ → lớn) nhưng **bắt buộc cast tường minh** khi narrow (lớn → nhỏ):

```java
int fur = (int) 5;
short tail = (short)(4 + 10);
long feathers = 10 (long);    // DOES NOT COMPILE - cú pháp cast sai vị trí, phải là (long)10
```

### Vì sao không compile — các bẫy kinh điển

```java
int fish = 1.0;        // double -> int cần cast
short bird = 1921222;   // vượt range short, dù la literal int hợp lệ
int mammal = 9f;        // float -> int cần cast
long reptile = 192_301_398_193_810_323; // literal quá lớn cho int (chưa tính long), thiếu hậu tố L
```

Sửa bằng cast (2 case đầu) hoặc thêm hậu tố (`long reptile = 192...L;`) — **cast không cứu được
literal đã tràn `int` ngay từ đầu**:
```java
long reptile = (long) 192301398193810323;  // vẫn KHÔNG COMPILE (192... đã tràn int trước khi cast)
long reptile = 192301398193810323L;        // ĐÚNG
```

### Overflow / Underflow khi cast ép kiểu nhỏ hơn

Số vượt phạm vi kiểu đích sẽ **"wrap around"** (tràn số), không báo lỗi runtime:
```java
short bird = (short) 1921222;  // lưu thành 20678 (do tràn)
System.out.print(2147483647 + 1); // -2147483648 (int overflow, wrap về min)
```

### Cast literal vs cast biến — khác biệt tinh tế

Compiler **cho phép literal vừa khít kiểu nhỏ** mà không cần cast (vì biết chắc giá trị tại
compile-time), nhưng **luôn đòi cast khi là biến** (vì không chắc giá trị runtime):
```java
byte hat = 1;           // OK - literal
byte gloves = 7 * 10;    // OK - cả 2 literal, kết quả 70 vẫn vừa byte

short boots = 2 + hat;   // DOES NOT COMPILE - hat là biến, cả 2 bên bị promote lên int
byte gloves2 = 7 * 100;  // DOES NOT COMPILE - 700 tràn byte (max 127)
```

### Compound assignment operator (`+=`, `-=`, `*=`, `/=`...) tự "cast ngầm"

```java
long goat = 10;
int sheep = 5;
sheep = sheep * goat;   // DOES NOT COMPILE - long gán cho int
sheep *= goat;          // OK! Compound operator tự cast kết quả về kiểu bên trái (int)
```

### Kết quả của phép gán cũng là 1 biểu thức có giá trị

```java
long wolf = 5;
long coyote = (wolf = 3);   // wolf=3, và biểu thức (wolf=3) trả về 3
System.out.println(coyote); // 3
```

Bẫy hay gặp: gán `=` bị nhầm với so sánh `==` trong `if`:
```java
boolean healthy = false;
if (healthy = true)   // gán true cho healthy, KHÔNG PHẢI so sánh! Biểu thức luôn true
    System.out.print("Good!");  // luôn chạy
```

## Bài tập

1. Với mỗi dòng, cho biết compile được không, nếu không thì sửa lại:
   ```java
   a) int a = 100;
   b) byte b = 200;
   c) short s = (short) 40000;
   d) float f = 10 / 3;
   e) int i = (int) 10 / 3;
   ```
2. `byte x = 10, y = 20; byte z = x + y;` — compile được không? Vì sao? Sửa lại nếu cần.
3. Viết lại `sheep = sheep * goat;` (goat là `long`, sheep là `int`) bằng compound operator để
   nó compile được, giải thích compiler đã "cast ngầm" ở đâu.
4. Đoạn code sau in ra gì? Giải thích bẫy `=` vs `==`.
   ```java
   boolean flag = false;
   if (flag = true) System.out.println("A"); else System.out.println("B");
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class CastingDemo {
    public static void main(String[] args) {
        short bird = (short) 1921222; // overflow -> 20678
        System.out.println(bird);

        long goat = 10;
        int sheep = 5;
        sheep *= goat; // tương đương sheep = (int)(sheep * goat)
        System.out.println(sheep); // 50

        long wolf = 5;
        long coyote = (wolf = 3);
        System.out.println(wolf + " " + coyote); // 3 3
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `int x = (int) 5L;` — compile được không?

<details><summary>Đáp án</summary>

Được. `long` → `int` là narrowing nên **bắt buộc** phải cast, và ở đây đã cast đúng bằng `(int)`.
</details>

**Q2.**
```java
byte a = 10;
byte b = 5;
byte c = a * b;
```
Compile được không?

<details><summary>Đáp án</summary>

**Không.** `a * b` bị promote lên `int` (rule 3 của numeric promotion), gán `int` cho `byte` là
narrowing → cần cast tường minh: `byte c = (byte)(a * b);`
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
