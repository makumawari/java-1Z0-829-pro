# 5.4. Access Modifiers

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~35 phút

## Lý thuyết

4 mức, từ chặt → lỏng: **private → package (mặc định, không ghi gì) → protected → public**.

| Gọi từ đâu | private | package | protected | public |
|---|---|---|---|---|
| Cùng class | ✅ | ✅ | ✅ | ✅ |
| Class khác, cùng package | ❌ | ✅ | ✅ | ✅ |
| Subclass, khác package | ❌ | ❌ | ✅ | ✅ |
| Class không liên quan, khác package | ❌ | ❌ | ❌ | ✅ |

### private — chỉ trong chính class đó, kể cả 2 class trong cùng 1 file cũng không được

```java
public class FatherDuck {
    private void quack() {}
}
public class BadDuckling {
    public void makeNoise() {
        new FatherDuck().quack();   // DOES NOT COMPILE
    }
}
```

### package (mặc định) — thêm quyền cho class cùng package

```java
package pond.duck;
public class MotherDuck { void quack() {} }   // không ghi modifier = package access

package pond.swan;
import pond.duck.MotherDuck;
public class BadCygnet {
    void x() { new MotherDuck().quack(); }    // DOES NOT COMPILE - khác package
}
```

### protected — bẫy khó nhất chương này

Thêm quyền cho **subclass ở khác package**, nhưng có 1 quy tắc tinh tế: quyền chỉ áp dụng khi
truy cập **qua kế thừa trực tiếp** hoặc **qua reference kiểu chính class đang đứng (hoặc subclass
của nó)** — **KHÔNG** áp dụng khi truy cập qua reference kiểu **class cha**:

```java
package pond.goose;
import pond.shore.Bird;
public class Goose extends Bird {
    public void helpGooseSwim() {
        Goose other = new Goose();
        other.floatInWater();          // OK - reference kiểu Goose (subclass)
    }
    public void helpOtherGooseSwim() {
        Bird other = new Goose();
        other.floatInWater();          // DOES NOT COMPILE - reference kiểu Bird (class cha)!
    }
}
```

Ghi nhớ 2 kịch bản áp dụng `protected`:
- Dùng member **không qua biến tham chiếu** (gọi trực tiếp trong subclass, thừa hưởng) → luôn OK.
- Dùng member **qua biến tham chiếu** → chỉ OK nếu **kiểu khai báo của biến** là subclass (cùng
  class hiện tại hoặc subclass của nó), không quan tâm object thật sự là gì lúc runtime.

Một class **thứ 3** không kế thừa, dù gọi tới object của subclass, vẫn **không** truy cập được
member `protected` nếu khác package:
```java
package pond.duck;
import pond.goose.Goose;
public class GooseWatcher {
    void x() { new Goose().floatInWater(); }  // DOES NOT COMPILE
}
```

### public — không giới hạn (trong cùng module — xem thêm Gold Chương 12: Modules)

## Bài tập

1. Với `Bird` (package `pond.shore`, field `protected String text`) và `Swan extends Bird`
   (package `pond.swan`), cho biết dòng nào compile được:
   ```java
   // trong Swan
   Swan s = new Swan(); System.out.print(s.text);
   Bird b = new Bird(); System.out.print(b.text);
   ```
2. Điền vào bảng: method `private` trong class A có gọi được từ subclass B (khác package)
   không? Vì sao?
3. Viết ví dụ minh hoạ đúng 2 kịch bản áp dụng `protected` đã nêu trong lý thuyết.
4. Sửa lỗi truy cập trong đoạn code sau (nếu có), giải thích:
   ```java
   package a;
   public class Base { protected void greet() {} }
   package b;
   import a.Base;
   public class Sub extends Base {
       void test(Base other) { other.greet(); }
   }
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
// package pond.shore
package pond.shore;
public class Bird {
    protected String text = "floating";
    protected void floatInWater() { System.out.print(text); }
}

// package pond.goose
package pond.goose;
import pond.shore.Bird;
public class Gosling extends Bird {
    public void swim() {
        floatInWater();          // OK - kế thừa trực tiếp
        Gosling other = new Gosling();
        other.floatInWater();    // OK - reference kiểu Gosling
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `protected` cho phép truy cập từ đâu, ngoài cùng package?

<details><summary>Đáp án</summary>

Từ **subclass ở package khác**, nhưng chỉ khi truy cập qua kế thừa trực tiếp hoặc qua reference
kiểu subclass — không qua reference kiểu class cha.
</details>

**Q2.**
```java
package b;
import a.Base; // Base có method package-access void greet() {}
public class Sub extends Base {
    void test() { greet(); }
}
```
Compile được không?

<details><summary>Đáp án</summary>

**Không.** `greet()` là package access (mặc định), chỉ dùng được trong cùng package `a` — kế
thừa (`extends`) không mở rộng quyền package-access sang package khác, khác với `protected`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
