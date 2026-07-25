# 1.2. Cấu trúc một Class

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Java Basics · ⏱ ~20 phút

## Lý thuyết

Một class Java có 2 thành phần chính, gọi chung là **members**:

- **Field** (biến/thuộc tính): lưu trạng thái.
- **Method** (phương thức): thao tác trên trạng thái đó.

```java
public class Animal {
    String name;                      // field
    public String getName() {         // method
        return name;
    }
}
```

- **Chữ ký phương thức (method signature)** = tên method + kiểu tham số, ví dụ
  `numberVisitors(int)`. Không tính kiểu trả về.
- **Comment** có 3 loại: `// một dòng`, `/* nhiều dòng */`, `/** Javadoc */`. Comment nhiều dòng
  bắt đầu bằng `/*` và **kết thúc ở `*/` đầu tiên gặp được** — lồng comment kiểu
  `/* /* */ */` sẽ **không compile** vì phần dư `*/` cuối bị coi là cú pháp thừa.
- **Quy tắc file/class**: một file `.java` có thể chứa nhiều top-level class, nhưng **tối đa 1**
  class được `public`. Nếu có class `public`, **tên file phải trùng tên class đó**.

```java
public class Animal { private String name; }
class Animal2 {}   // hợp lệ, cùng file với Animal.java
```

## Bài tập

1. Cho đoạn code sau, hãy đếm số comment và xác định loại của mỗi comment:
   ```java
   /*
    * // con voi
    */
   // con gấu
   // /* con chó */
   ```
2. Viết class `Book` với field `title` (String), `pages` (int), và 2 method `getTitle()`,
   `setTitle(String)`.
3. Giải thích vì sao đoạn sau **không** compile:
   ```java
   public class Foo {}
   public class Bar {}   // cùng file Foo.java
   ```
4. Xác định method signature của: `public void feed(String food, int amount)`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Animal {
    String name;
    public String getName() {
        return name;
    }
    public void setName(String newName) {
        name = newName;
    }
}
class Animal2 {} // class thứ 2 trong cùng file, không được public
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** File `Zoo.java` chứa `public class Animal { }`. Kết quả biên dịch?

<details><summary>Đáp án</summary>

**Không compile.** Tên file (`Zoo.java`) phải trùng với tên class `public` (`Animal`).
</details>

**Q2.** Đoạn comment sau có compile không?
```java
/* Multiple */ /* line */ /* comment */
```

<details><summary>Đáp án</summary>

Có, hoàn toàn hợp lệ — đây là 3 comment nhiều dòng riêng biệt nằm trên cùng 1 dòng, mỗi cặp
`/* ... */` đóng đúng trước khi cặp tiếp theo mở.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
