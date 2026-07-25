# 7.1. Interface — Abstract/Default/Static/Private Method

> 🥇 Gold — Chương 7: Beyond Classes · Domain thi: Advanced Class Design · ⏱ ~45 phút

## Lý thuyết

### Implicit modifier — điểm khác biệt cốt lõi so với abstract class

```java
public interface Soar {
    int MAX_HEIGHT = 10;              // ngầm định: public static final
    void fly(int speed);               // ngầm định: public abstract
    abstract void takeoff();
    public abstract double dive();
}
```

| Thành phần | Modifier ngầm định |
|---|---|
| Interface | `abstract` |
| Field | `public static final` (constant, phải khởi tạo ngay) |
| Method không có body | `public abstract` |
| Method không ghi modifier | `public` (trừ khi ghi `private`) |

**Không được** khai báo ngược lại implicit modifier (VD `private` field, `protected` method) →
lỗi biên dịch vì xung đột với modifier ngầm định compiler tự chèn.

Interface **không thể** `final` (mâu thuẫn: final nghĩa là không ai implement được) và **không
thể** `new` trực tiếp.

### implements nhiều interface — class có thể, class KHÔNG extends được interface

```java
public class FieldMouse implements Climb, CanBurrow { ... }   // OK, nhiều interface
public class Cheetah extends CanRun {}       // DOES NOT COMPILE - class không extends interface
public interface HasFur extends Hyena {}     // DOES NOT COMPILE - interface không extends class
```
Interface `extends` được **nhiều interface khác** (khác class chỉ 1 cha).

### Abstract method trùng lặp khi kế thừa nhiều nguồn

- **Tương thích** (có thể viết 1 method override cả 2) → OK.
- **Không tương thích** (VD return type khác nhau không covariant) → **luôn lỗi biên dịch**, bất
  kể class con viết gì.

### 6 loại thành viên trong interface — bảng bắt buộc thuộc

| Loại | Thuộc về | Modifier bắt buộc | Ngầm định | Có body/giá trị? |
|---|---|---|---|---|
| Constant | Class | — | `public static final` | Có |
| Abstract method | Instance | — | `public abstract` | Không |
| Default method | Instance | `default` | `public` | Có |
| Static method | Class | `static` | `public` | Có |
| Private method | Instance | `private` | — | Có |
| Private static method | Class | `private static` | — | Có |

### default method

Rule: chỉ trong interface, phải có `default` + body, ngầm `public`, **không được** `abstract`,
`final`, hay `static`.

```java
public interface IsColdBlooded {
    boolean hasScales();
    default double getTemperature() { return 10.0; }
}
```

**Xung đột default method khi implement nhiều interface cùng chữ ký** → **bắt buộc override**:
```java
interface Walk { default int getSpeed() { return 5; } }
interface Run  { default int getSpeed() { return 10; } }
class Cat implements Walk, Run {}                    // DOES NOT COMPILE - xung đột
class Cat implements Walk, Run {
    public int getSpeed() { return 1; }               // OK - override giải quyết xung đột
    public int getWalkSpeed() { return Walk.super.getSpeed(); }  // gọi bản gốc qua Interface.super
}
```

### static method — KHÔNG được kế thừa, phải gọi qua tên interface

```java
public interface Hop { static int getJumpHeight() { return 8; } }
public class Bunny implements Hop {
    void x() { System.out.println(getJumpHeight()); }        // DOES NOT COMPILE
    void y() { System.out.println(Hop.getJumpHeight()); }    // OK
}
```

### private / private static method — chỉ dùng nội bộ interface, giảm trùng lặp

```java
public interface Schedule {
    default void wakeUp() { checkTime(7); }
    private void haveBreakfast() { checkTime(9); }      // private: chỉ default/private khác gọi được
    static void workOut() { checkTime(18); }
    private static void checkTime(int hour) { ... }      // private static: default/static/private đều gọi được
}
```

## Bài tập

1. Xác định implicit modifier bị thiếu/sai trong:
   ```java
   public interface Fly {
       protected void takeOff();
       private int MAX_SPEED = 100;
   }
   ```
2. Viết 2 interface `Herbivore`/`Omnivore` cùng có `void eatPlants()` — cho biết class implement
   cả 2 có compile được không, giải thích.
3. `interface A { default int x() { return 1; } } interface B { default int x() { return 2; } }
   class C implements A, B {}` — sửa để compile được, đồng thời gọi lại được cả 2 bản gốc.
4. static method trong interface có kế thừa xuống class implement không? Viết ví dụ minh hoạ
   cách gọi đúng.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public interface Walk { default int getSpeed() { return 5; } }
public interface Run  { default int getSpeed() { return 10; } }

public class Cat implements Walk, Run {
    public int getSpeed() { return 1; }
    public int getWalkSpeed() { return Walk.super.getSpeed(); } // 5
    public int getRunSpeed()  { return Run.super.getSpeed(); }  // 10
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** static method khai báo trong interface, class `implements` interface đó gọi trực tiếp
(không ghi tên interface) được không?

<details><summary>Đáp án</summary>

Không. static interface method **không được kế thừa**, phải gọi qua `TênInterface.method()`.
</details>

**Q2.**
```java
public interface Foo {
    private int bar() { return 1; }
}
```
Interface method `private` có ngầm định `public` không?

<details><summary>Đáp án</summary>

Không — đây là trường hợp ngoại lệ duy nhất: method **có** `private` thì giữ nguyên `private`,
không bị compiler ép thành `public` như các method khác không ghi modifier.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
