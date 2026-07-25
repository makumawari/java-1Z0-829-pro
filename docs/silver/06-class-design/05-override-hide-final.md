# 6.5. Override, Hide Method/Variable, final

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~40 phút

## Lý thuyết

### 4 quy tắc override method — thuộc lòng cho kỳ thi

1. **Cùng signature** (tên + kiểu tham số) với method cha.
2. **Access modifier ≥ độ mở của cha** (không được thu hẹp quyền truy cập).
3. **Không khai báo checked exception mới hoặc rộng hơn** exception cha đã khai báo.
4. **Return type phải covariant** (cùng kiểu hoặc **subtype**) với return type cha.

```java
public int getNumberOfHumps() { return 1; }
private int getNumberOfHumps() { return 2; }   // DOES NOT COMPILE - thu hẹp quyền (rule 2)

protected void sleep() throws IOException {}
public void sleep() throws FileNotFoundException {}   // OK - hẹp hơn (rule 3)
public void hide() throws FileNotFoundException {}     // nếu cha KHÔNG throws gì -> DOES NOT COMPILE

protected CharSequence getName() { return "x"; }
public String getName() { return "y"; }   // OK - String là subtype CharSequence (rule 4, covariant)
public CharSequence getColor() { ... }     // nếu cha trả String -> DOES NOT COMPILE (CharSequence KHÔNG phải subtype String)
```

**Test nhanh covariant**: gán được instance kiểu B vào biến kiểu A mà **không cần cast** thì A,
B covariant.

### `@Override` — annotation kiểm tra hộ

Nếu method được đánh dấu `@Override` nhưng thực ra **không override được gì** (sai signature, cha
không có method tương ứng) → **lỗi biên dịch ngay**, giúp bắt lỗi gõ nhầm sớm.

### private method — không override được, chỉ "redeclare" (method độc lập)

```java
private String getSize() { return "Undefined"; }   // ở class cha
private int getSize() { return 5; }                  // ở class con - hợp lệ! Vì private không kế thừa
```
2 method này **hoàn toàn độc lập**, không áp dụng 4 quy tắc override (vì bản chất method cha
không hề "tồn tại" trong tầm nhìn của con).

### Hide static method (khác override) — thêm rule #5

static method **không override được, chỉ "hide"** (ẩn đi). Vẫn áp dụng đủ 4 rule override, cộng
thêm:

5. Method con phải **cùng `static`** với method cha (2 bên đều static hoặc đều instance —
   lệch nhau là lỗi biên dịch).

```java
public static void eat() {}        // cha
public static void eat() {}         // con - HIDE hợp lệ

public static void sneeze() {}      // cha static
public void sneeze() {}              // con instance -> DOES NOT COMPILE (lệch static)
```

Khác biệt hành vi override vs hide: **override** luôn dùng bản của **object thật sự** (runtime
polymorphism); **hide** dùng bản theo **kiểu reference khai báo** (compile-time).

### Hide variable (field) — field KHÔNG BAO GIỜ override được, chỉ hide

```java
class Carnivore { protected boolean hasFur = false; }
public class Meerkat extends Carnivore {
    protected boolean hasFur = true;
    public static void main(String[] args) {
        Meerkat m = new Meerkat();
        Carnivore c = m;                 // CÙNG 1 object, 2 kiểu reference khác nhau
        System.out.println(m.hasFur);    // true  - theo kiểu Meerkat
        System.out.println(c.hasFur);    // false - theo kiểu Carnivore (field theo REFERENCE TYPE, không theo object thật)
    }
}
```

### `final` method/class — chặn override/hide/extend

```java
public final boolean hasFeathers() { return true; }
public final boolean hasFeathers() { return false; }  // DOES NOT COMPILE - final chặn cả override lẫn hide
```
Chỉ áp dụng cho member **được kế thừa**; nếu 2 method cùng tên đều `private` ở 2 class thì không
liên quan gì `final`, vẫn compile bình thường (vì bản chất là redeclare độc lập).

## Bài tập

1. Method cha `protected String getName() throws IOException`. Method con nào **hợp lệ** override?
   ```java
   a) public String getName() throws FileNotFoundException {}
   b) protected CharSequence getName() {}
   c) private String getName() {}
   d) public String getName() throws Exception {}
   ```
2. Field `int x` khai báo cả ở cha và con (hide) — dùng `super.x` và `this.x` trong con, mỗi cái
   trả về giá trị nào?
3. Giải thích tại sao static method không thể `abstract`.
4. Viết ví dụ minh hoạ khác biệt override (dùng theo object thật) vs hide field (dùng theo kiểu
   reference).

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Marsupial {
    public double getAverageWeight() { return 50; }
}
public class Kangaroo extends Marsupial {
    @Override
    public double getAverageWeight() {
        return super.getAverageWeight() + 20;
    }
}
// new Marsupial().getAverageWeight() -> 50.0
// new Kangaroo().getAverageWeight()  -> 70.0
// Marsupial ref = new Kangaroo(); ref.getAverageWeight() -> 70.0 (OVERRIDE luôn theo object thật)
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Field (biến instance) có override được không?

<details><summary>Đáp án</summary>

**Không bao giờ.** Field chỉ có thể bị "hide" (ẩn) — truy cập field luôn theo **kiểu khai báo của
biến tham chiếu**, khác hẳn method override (luôn theo object thật sự tại runtime).
</details>

**Q2.**
```java
Marsupial ref = new Kangaroo(); // Kangaroo override getAverageWeight()
System.out.println(ref.getAverageWeight());
```
In ra giá trị của `Marsupial` hay `Kangaroo`?

<details><summary>Đáp án</summary>

Của `Kangaroo` (70.0). Method override luôn resolve theo **object thật sự lúc runtime**
(polymorphism), bất kể kiểu khai báo của biến tham chiếu là gì — khác hẳn field/static method.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
