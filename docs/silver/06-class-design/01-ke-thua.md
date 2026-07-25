# 6.1. Kế thừa (Inheritance) cơ bản

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~25 phút

## Lý thuyết

```java
public class Mammal {}
public final class Rhinoceros extends Mammal {}
```

- `extends` khai báo class con (subclass/child) kế thừa từ class cha (superclass/parent).
- Kế thừa có tính **bắc cầu**: X extends Y extends Z → X cũng là descendant của Z.
- Class cha đánh dấu `final` → **không class nào được `extends`** nó:
  ```java
  public final class Rhinoceros extends Mammal {}
  public class Clara extends Rhinoceros {}   // DOES NOT COMPILE
  ```

### Quyền truy cập member cha qua kế thừa

| Access modifier cha | Con có thừa hưởng trực tiếp không? |
|---|---|
| `public`, `protected` | ✅ Luôn có |
| package (mặc định) | ✅ Chỉ khi cùng package |
| `private` | ❌ Không bao giờ (dù field vẫn tồn tại trong object, chỉ là con không đụng trực tiếp được) |

### Đơn kế thừa (single inheritance)

Java **chỉ cho phép 1 class cha trực tiếp** (khác C++). Ngoại lệ duy nhất: 1 class được
`implements` **nhiều interface** (Gold Chương 7). Lý do: tránh xung đột khi nhiều class cha có
cùng field/method (Diamond Problem).

### Mọi class đều kế thừa `Object`

```java
public class Zoo {}
// tương đương với:
public class Zoo extends java.lang.Object {}
```
`Object` là class **duy nhất không có class cha**. Mọi class tự động có `toString()`, `equals()`,
`hashCode()` (kế thừa từ `Object`), dù chưa override. Kiểu primitive (`int`, `boolean`...) **không**
kế thừa `Object` — chỉ wrapper class của chúng mới có.

## Bài tập

1. Cho `class A {} class B extends A {} class C extends B {}` — `C` có phải là descendant của
   `A` không? Trực tiếp hay gián tiếp?
2. Giải thích vì sao class sau không compile:
   ```java
   public final class Base {}
   public class Derived extends Base {}
   ```
3. Field `protected int size;` trong class cha — subclass ở package khác đọc được không? Còn nếu
   là package access (không ghi modifier)?
4. Vì sao Java không hỗ trợ multiple inheritance cho class (dù cho phép với interface)?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class BigCat {
    protected double size;
}

public class Jaguar extends BigCat {
    public Jaguar() { size = 10.2; }  // OK - protected được thừa hưởng
    public void printDetails() { System.out.print(size); }
}

public class Spider {
    public void printDetails() {
        // System.out.println(size); // DOES NOT COMPILE - Spider không kế thừa BigCat
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `class X extends Y {}` với `Y` có field `private int a;` — `X` có truy cập trực tiếp
`a` không?

<details><summary>Đáp án</summary>

Không. `private` member **không bao giờ** được thừa hưởng, dù nó vẫn tồn tại bên trong object —
subclass chỉ có thể tác động gián tiếp qua method public/protected của class cha (nếu có).
</details>

**Q2.** Class nào trong Java không có class cha?

<details><summary>Đáp án</summary>

Chỉ `java.lang.Object` — gốc của toàn bộ cây kế thừa class trong Java.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
