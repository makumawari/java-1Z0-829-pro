# 1.3. Viết phương thức main()

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Java Basics · ⏱ ~20 phút

## Lý thuyết

`main()` là điểm khởi đầu (entry point) mà JVM tìm và gọi:

```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

```bash
javac Zoo.java
java Zoo
```

- `public`: bắt buộc để JVM (bên ngoài class) gọi được.
- `static`: gắn method vào class, JVM gọi `Zoo.main()` mà **không cần tạo object**.
- `void`: không trả dữ liệu về cho JVM.
- Tham số có thể viết 3 dạng tương đương: `String[] args`, `String args[]`, `String... args`
  (varargs).
- Modifier `final` là **tùy chọn**, thêm được cho cả method và tham số:
  `public final static void main(final String[] args) {}` vẫn hợp lệ.
- **Truyền tham số dòng lệnh**: `java Zoo Bronx Zoo` → `args[0]="Bronx"`, `args[1]="Zoo"`. Muốn
  1 tham số chứa khoảng trắng, dùng dấu ngoặc kép: `java Zoo "San Diego" Zoo`.
- Truy cập `args[i]` khi không đủ phần tử → biên dịch **được** nhưng chạy **ném ngoại lệ**
  `ArrayIndexOutOfBoundsException` lúc runtime — khác với lỗi biên dịch.
- **Single-file source-code**: `java Zoo.java Bronx Zoo` chạy thẳng không cần `javac` trước
  (chỉ tiện cho test nhanh 1 file).

## Bài tập

1. Viết class `Greet` in ra `"Xin chao " + args[0]`, chạy thử với `java Greet.java World`.
2. Cho biết lỗi gì (compile-time hay runtime) khi chạy `java Zoo` (không truyền tham số) với
   class có `System.out.println(args[0]);`.
3. Trong 4 khai báo `main()` sau, khai báo nào **không** phải entry point hợp lệ?
   ```java
   a) public static void main(String[] args)
   b) static public void main(String[] args)
   c) public void main(String[] args)
   d) public static final void main(String... args)
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
    }
}
```

```bash
javac Zoo.java
java Zoo "San Diego" Zoo
# In ra:
# San Diego
# Zoo
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Đâu là các thành phần **bắt buộc** trong khai báo `main()` chuẩn?

<details><summary>Đáp án</summary>

`public`, `static`, `void`, tên `main`, tham số kiểu mảng/varargs `String`. Thứ tự `public
static` hay `static public` đều hợp lệ (thứ tự modifier không bắt buộc).
</details>

**Q2.** `java Zoo Zoo` chạy class có `System.out.println(args[1]);` — kết quả?

<details><summary>Đáp án</summary>

Biên dịch được nhưng **runtime lỗi** `ArrayIndexOutOfBoundsException: Index 1 out of bounds for
length 1`, vì chỉ truyền 1 tham số (`args[0]="Zoo"`) nhưng code đòi `args[1]`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
