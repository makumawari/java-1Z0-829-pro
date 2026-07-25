# 5.1. Thiết kế phương thức (Method Declaration)

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~30 phút

## Lý thuyết

```java
public final void nap(int minutes) throws InterruptedException {
    System.out.println("Taking a nap now.");
}
```

| Thành phần | Ví dụ | Bắt buộc? |
|---|---|---|
| Access modifier | `public` | Không |
| Optional specifier | `final` | Không |
| Return type | `void` | **Có** |
| Tên method | `nap` | **Có** |
| Parameter list | `(int minutes)` | **Có** (có thể rỗng `()`) |
| Method signature | `nap(int)` | **Có** (= tên + kiểu tham số, KHÔNG gồm return type) |
| Exception list | `throws InterruptedException` | Không |
| Method body | `{ ... }` | **Có**, trừ method `abstract` |

**Thứ tự bắt buộc**: access modifier & specifier (thứ tự tự do giữa 2 nhóm này) → return type →
tên → parameter list → exception list → body.

```java
void public skip3() {}   // DOES NOT COMPILE - sai thứ tự
public modifier void bike5() {}  // DOES NOT COMPILE - "modifier" không phải specifier hợp lệ
public void final bike6() {}     // DOES NOT COMPILE - final phải đứng TRƯỚC return type
```

### Return type

- **Không được bỏ trống** — không trả gì thì phải ghi `void`, không có chuyện omit hoàn toàn.
- Return type khác `void` → **bắt buộc** có `return` kèm giá trị tương thích kiểu.
- Return type `void` → `return;` (không giá trị) là tùy chọn, có thể dùng để thoát sớm.

```java
public String hike4() {}    // DOES NOT COMPILE - thiếu return
String hike7(int a) {       // DOES NOT COMPILE - nhánh nào đó của if có thể không return
    if (1 < 2) return "orange";
}
int getHeight3() {
    long temp = 9L;
    return temp;             // DOES NOT COMPILE - long không tự narrow về int
}
```

### Method signature — chỉ gồm tên + KIỂU tham số, không gồm tên tham số

```java
public void visitZoo(String name, int waitTime) {}
public void visitZoo(String attraction, int rainFall) {}  // DOES NOT COMPILE - trùng signature!
public void visitZoo(int rainFall, String attraction) {}  // OK - đổi THỨ TỰ kiểu là signature khác
```

## Bài tập

1. Chỉ ra lỗi trong từng dòng:
   ```java
   a) default void skip2() {}
   b) public string hike4() {}
   c) public void run4(int a; int b) {}
   d) public void() {}
   ```
2. Viết method `computeArea(double width, double height)` trả về `double`, tuân thủ đúng thứ tự
   thành phần.
3. Vì sao đoạn sau không compile? Sửa lại.
   ```java
   String pick(int a) {
       if (a > 0) return "positive";
   }
   ```
4. `int getHeight2() { int temp = 9L; return temp; }` — lỗi ở dòng nào, vì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class MethodDeclDemo {
    public final void nap(int minutes) throws InterruptedException {
        System.out.println("Taking a nap now.");
    }

    public String pick(int a) {
        if (a > 0) return "positive";
        return "non-positive"; // bắt buộc có nhánh return cuối cùng
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Method signature có bao gồm access modifier và return type không?

<details><summary>Đáp án</summary>

Không. Method signature chỉ gồm **tên method + kiểu (và thứ tự) tham số**.
</details>

**Q2.**
```java
public class A {
    public void run(int a) {}
    public int run(int a) { return 1; }
}
```
Compile được không?

<details><summary>Đáp án</summary>

**Không.** 2 method có cùng signature `run(int)` — chỉ khác return type, mà return type không
phải một phần của signature nên Java coi đây là khai báo trùng lặp.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
