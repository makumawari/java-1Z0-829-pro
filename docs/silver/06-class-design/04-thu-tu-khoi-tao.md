# 6.4. Thứ tự khởi tạo đầy đủ (Order of Initialization)

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~35 phút

## Lý thuyết

### Khởi tạo CLASS (chỉ chạy tối đa 1 lần, khi class được load)

```
Initialize Class X:
1. Nếu có class cha Y, khởi tạo Y trước.
2. Chạy static variable declaration theo thứ tự xuất hiện.
3. Chạy static initializer theo thứ tự xuất hiện.
```

### Khởi tạo INSTANCE (mỗi lần `new` đều chạy lại)

```
Initialize Instance của X:
1. Khởi tạo class X nếu chưa từng khởi tạo.
2. Nếu có class cha Y, khởi tạo INSTANCE của Y trước.
3. Chạy instance variable declaration theo thứ tự xuất hiện.
4. Chạy instance initializer theo thứ tự xuất hiện.
5. Chạy constructor (kể cả constructor overload khác được gọi qua this()).
```

### Ví dụ không kế thừa

```java
public class ZooTickets {
    private String name = "BestZoo";
    { System.out.print(name + "-"); }
    private static int COUNT = 0;
    static { System.out.print(COUNT + "-"); }
    static { COUNT += 10; System.out.print(COUNT + "-"); }
    public ZooTickets() { System.out.print("z-"); }
    public static void main(String... p) { new ZooTickets(); }
}
// In ra: 0-10-BestZoo-z-
```
Static chạy trước (khi load class) → instance field/initializer → constructor.

### Ví dụ có kế thừa — luôn khởi tạo CHA trước CON, ở CẢ 2 giai đoạn (class và instance)

```java
class Primate { public Primate() { System.out.print("Primate-"); } }
class Ape extends Primate {
    public Ape(int fur) { System.out.print("Ape1-"); }
    public Ape() { System.out.print("Ape2-"); }
}
public class Chimpanzee extends Ape {
    public Chimpanzee() { super(2); System.out.print("Chimpanzee-"); }
    public static void main(String[] args) { new Chimpanzee(); }
}
// In ra: Primate-Ape1-Chimpanzee-
```
Chú ý: `Chimpanzee()` gọi `super(2)` → chỉ `Ape(int fur)` chạy, **không** chạy `Ape()`.

### final field — bắt buộc gán đúng 1 lần trước khi constructor kết thúc

```java
public class MouseHouse {
    private final int volume;
    private final String name;
    { volume = 10; }                       // gán trong instance initializer
    public MouseHouse() { name = "Empty"; } // gán trong constructor -> OK, đủ cả 2 field
    public MouseHouse(String type) { }      // DOES NOT COMPILE - thiếu gán "name"
}
```
Mỗi constructor được xét **độc lập** — constructor này gán đủ không có nghĩa constructor khác
cũng gán đủ.

## Bài tập

1. Dự đoán output:
   ```java
   public class Cuttlefish {
       private String name = "swimmy";
       { System.out.println(name); }
       private static int COUNT = 0;
       static { System.out.println(COUNT); }
       { COUNT++; System.out.println(COUNT); }
       public Cuttlefish() { System.out.println("Constructor"); }
       public static void main(String[] args) {
           System.out.println("Ready");
           new Cuttlefish();
       }
   }
   ```
2. Với 3 class kế thừa `A → B → C` (C extends B extends A), mỗi class có 1 static initializer in
   ra tên class — thứ tự in ra khi `new C()` lần đầu là gì?
3. Sửa lỗi (nếu có) trong:
   ```java
   public class House {
       private final int rooms;
       public House() { this(3); }
       public House(int rooms) { this.rooms = rooms; }
   }
   ```
4. Class được load (static init chạy) khi nào? Nêu 2 tình huống.

<details>
<summary>💡 Xem code mẫu</summary>

```java
class GrandParent { static { System.out.print("GP-"); } { System.out.print("gp-"); } GrandParent() { System.out.print("GPctor-"); } }
class Parent extends GrandParent { static { System.out.print("P-"); } { System.out.print("p-"); } Parent() { System.out.print("Pctor-"); } }
public class Child extends Parent {
    static { System.out.print("C-"); }
    { System.out.print("c-"); }
    Child() { System.out.print("Cctor-"); }
    public static void main(String[] args) { new Child(); }
}
// In ra: GP-P-C-gp-GPctor-p-Pctor-c-Cctor-
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** static initializer của class cha và class con, cái nào chạy trước?

<details><summary>Đáp án</summary>

Class cha luôn khởi tạo (cả static lẫn instance) **trước** class con.
</details>

**Q2.** `final` field được gán trong 1 constructor overload nhưng không gán trong constructor
overload khác — có compile được không?

<details><summary>Đáp án</summary>

**Không** — trừ khi constructor "thiếu" đó gọi `this(...)` sang 1 constructor khác **có** gán đủ.
Mỗi đường dẫn khởi tạo phải đảm bảo field `final` được gán đúng 1 lần trước khi constructor
hoàn tất.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
