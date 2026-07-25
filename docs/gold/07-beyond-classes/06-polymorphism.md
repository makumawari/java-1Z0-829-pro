# 7.6. Polymorphism

> 🥇 Gold — Chương 7: Beyond Classes · Domain thi: Advanced Class Design · ⏱ ~35 phút

## Lý thuyết

Polymorphism: 1 object truy cập được qua nhiều kiểu reference — kiểu chính nó, kiểu class cha,
hoặc kiểu interface nó implement/kế thừa.

### 2 quy tắc cốt lõi

1. **Kiểu của OBJECT** quyết định thuộc tính nào **tồn tại** trong bộ nhớ.
2. **Kiểu của REFERENCE** quyết định method/field nào **truy cập được** từ code.

```java
Lemur lemur = new Lemur();
HasTail hasTail = lemur;               // implicit cast lên interface
Primate primate = lemur;                // implicit cast lên class cha

hasTail.age;             // DOES NOT COMPILE - HasTail không biết field age
primate.isTailStriped(); // DOES NOT COMPILE - Primate không biết method này
```
Chỉ 1 object `Lemur` tồn tại — chỉ đổi **góc nhìn (reference type)**, object thật không đổi.

### Cast object — 4 quy tắc

1. Subtype → Supertype: **không cần cast** tường minh (implicit, luôn an toàn).
2. Supertype → Subtype: **cần cast** tường minh.
3. Cast sai lúc runtime → `ClassCastException`.
4. Compiler **từ chối biên dịch** nếu 2 kiểu **chắc chắn không liên quan** (unrelated class).

```java
Primate primate = lemur;         // implicit, OK
Lemur lemur2 = (Lemur) primate;   // explicit, OK
Lemur lemur3 = primate;            // DOES NOT COMPILE - thiếu cast

Fish fish = new Fish();
Bird bird = (Bird) fish;   // DOES NOT COMPILE - Fish/Bird không liên quan (rule 4)
```

### Cast với interface — compiler "nương tay" hơn class

Vì 1 class có thể `implements` nhiều interface (đa hình phức tạp hơn), compiler **cho phép biên
dịch** cast giữa 2 interface không liên quan (có thể vẫn lỗi runtime `ClassCastException`):
```java
interface Canine {} interface Dog {}
class Wolf implements Canine {}
Wolf wolfy = new Wolf();
Dog badWolf = (Dog) wolfy;   // COMPILE ĐƯỢC (dù Wolf không implements Dog) -> ClassCastException lúc chạy
```
Compiler chỉ chặn cast interface khi class đích là **`final`** và chắc chắn không thể có subclass
nào implement interface đó.

### `instanceof` — kiểm tra an toàn trước khi cast (đã học pattern matching ở Silver Ch3)

```java
if (rodent instanceof Capybara c) { ... }   // an toàn, không ném ClassCastException
```
Cũng áp dụng rule "unrelated type bị chặn lúc compile" giống cast.

### Override luôn theo OBJECT thật (runtime polymorphism) — khác hide (theo REFERENCE TYPE)

```java
class Penguin {
    public int getHeight() { return 3; }
    public void printInfo() { System.out.print(this.getHeight()); }
}
public class EmperorPenguin extends Penguin {
    public int getHeight() { return 8; }   // OVERRIDE
}
new EmperorPenguin().printInfo();   // in 8 - dù printInfo() định nghĩa ở Penguin, getHeight() vẫn resolve theo object thật
```

So sánh với **static method hiding** — resolve theo **kiểu reference**, không theo object:
```java
class Marsupial {
    protected int age = 2;
    public static boolean isBiped() { return false; }
}
class Kangaroo extends Marsupial {
    protected int age = 6;
    public static boolean isBiped() { return true; }
}
Kangaroo joey = new Kangaroo();
Marsupial moey = joey;              // CÙNG 1 object!
joey.isBiped();  // true  - theo kiểu Kangaroo
moey.isBiped();  // false - theo kiểu Marsupial (static hiding, field hiding đều vậy)
joey.age;         // 6
moey.age;          // 2
```

## Bài tập

1. `Bird`, `Fish` không liên quan gì nhau. `Fish f = new Fish(); Bird b = (Bird) f;` — lỗi khi
   nào (compile hay runtime)?
2. `interface A{} interface B{} class C implements A{}` — `A a = new C(); B b = (B) a;` compile
   được không? Runtime thế nào?
3. Viết ví dụ minh hoạ khác biệt giữa override (method) và hide (static method) khi truy cập qua
   2 kiểu reference khác nhau trên cùng 1 object.
4. Method `getHeight()` override ở subclass — gọi qua reference kiểu class cha có luôn ra bản
   subclass không? Giải thích bằng 2 quy tắc cốt lõi.

<details>
<summary>💡 Xem code mẫu</summary>

```java
class Penguin {
    public int getHeight() { return 3; }
    public static boolean canFly() { return false; }
}
class EmperorPenguin extends Penguin {
    public int getHeight() { return 8; }      // override
    public static boolean canFly() { return true; } // hide
}
public class PolyDemo {
    public static void main(String[] args) {
        Penguin p = new EmperorPenguin();
        System.out.println(p.getHeight()); // 8 - override theo object thật
        System.out.println(p.canFly());     // false - hide theo kiểu reference (Penguin)
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Method override và static method hide khác nhau cốt lõi ở điểm gì?

<details><summary>Đáp án</summary>

Override resolve theo **object thật sự lúc runtime** (polymorphism thật); hide resolve theo
**kiểu khai báo của reference** (compile-time), bất kể object thật là gì.
</details>

**Q2.** Compiler cho phép cast giữa 2 interface không liên quan khi nào bị chặn?

<details><summary>Đáp án</summary>

Chỉ khi class đích được đánh dấu `final` và compiler chắc chắn **không thể tồn tại** subclass nào
implement được interface kia — còn lại compiler thường cho biên dịch, để runtime tự ném
`ClassCastException` nếu sai.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
