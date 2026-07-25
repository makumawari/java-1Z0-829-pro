# 11.4. Try-with-Resources

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Exception Handling · ⏱ ~40 phút

## Lý thuyết

Tự động đóng resource (implement `AutoCloseable`) mà không cần `finally` thủ công:

```java
try (FileInputStream is = new FileInputStream("myfile.txt")) {
    // đọc file
} catch (IOException e) {
    e.printStackTrace();
}
```
Compiler thay bằng `try` + **implicit finally** (ẩn, tự đóng resource) — chạy **trước** mọi
`catch`/`finally` do người dùng viết.

### `catch`/`finally` là TÙY CHỌN với try-with-resources (khác try thường)

```java
public void readFile(String file) throws IOException {
    try (FileInputStream is = new FileInputStream("myfile.txt")) {
        // đọc file
    }   // KHÔNG cần catch/finally — hợp lệ!
}
```

### Chỉ class implement `AutoCloseable` (hoặc `Closeable`) mới khai báo được trong try-with-resources

```java
public interface AutoCloseable { void close() throws Exception; }
try (String s = "abc") {}   // DOES NOT COMPILE - String không implement AutoCloseable
```
`Closeable` (dùng nhiều ở Gold Chương I/O) `extends AutoCloseable`, chỉ khác `close()` khai báo
`IOException` cụ thể thay vì `Exception` chung chung.

### Khai báo nhiều resource — PHẢI tách bằng dấu `;`, mỗi resource CÓ kiểu riêng (trừ dùng biến có sẵn)

```java
try (MyFileClass a = new MyFileClass(1), b = new MyFileClass(2)) {}   // DOES NOT COMPILE - thiếu kiểu cho b, dùng dấu phẩy
try (MyFileClass a = new MyFileClass(1); MyFileClass b = new MyFileClass(2)) {}   // OK - dấu ; và đủ kiểu
try (var a = new BufferedInputStream(new FileInputStream("f"))) {}   // var hợp lệ
```

### Thứ tự đóng — NGƯỢC với thứ tự khai báo

```java
try (MyFileClass a = new MyFileClass(1); MyFileClass b = new MyFileClass(2)) {
    // ...
}
// Đóng theo thứ tự: b trước (2), rồi a (1)
```

### Resource khai báo TRƯỚC try — cần `final` hoặc effectively final

```java
final var bookReader = new MyFileClass(4);
MyFileClass movieReader = new MyFileClass(5);   // effectively final (không gán lại)
try (bookReader; var tvReader = new MyFileClass(6); movieReader) {
    // Đóng theo thứ tự ngược khai báo: movieReader(5) -> tvReader(6) -> bookReader(4)
}
```
```java
var writer = Files.newBufferedWriter(path);
try (writer) { ... }   // DOES NOT COMPILE nếu writer bị gán lại (writer = null;) sau đó trong method
```

### Scope của resource — chỉ tồn tại trong khối `try`

```java
try (Scanner s = new Scanner(System.in)) {
    s.nextLine();
} catch (Exception e) {
    s.nextInt();   // DOES NOT COMPILE - s đã ra khỏi scope
} finally {
    s.nextInt();    // DOES NOT COMPILE
}
```

### Suppressed Exception — khi cả `try` VÀ `close()` đều ném exception

Exception từ `try` (**primary**) được ưu tiên; exception từ `close()` bị "nén" vào danh sách
`getSuppressed()` của primary:
```java
try (JammedTurkeyCage t = new JammedTurkeyCage()) {   // close() ném IllegalStateException
    throw new IllegalStateException("Turkeys ran off"); // primary
} catch (IllegalStateException e) {
    System.out.println("Caught: " + e.getMessage());     // Turkeys ran off
    for (Throwable sup : e.getSuppressed())
        System.out.println("Suppressed: " + sup.getMessage()); // Cage door does not close
}
```
Nếu primary exception (từ `try`) **không khớp** kiểu `catch` → cả primary lẫn suppressed đều
"thoát" ra ngoài method, không bị bắt.

**Suppressed chỉ áp dụng cho exception từ `try` clause** — nếu `finally` (người dùng viết, không
phải implicit) ném exception mới, nó sẽ **thay thế hoàn toàn** exception cũ (không suppress, mà
"nuốt mất"):
```java
try (JammedTurkeyCage t = new JammedTurkeyCage()) {
    throw new IllegalStateException("Turkeys ran off");   // BỊ MẤT hoàn toàn
} finally {
    throw new RuntimeException("and we couldn't find them"); // exception CUỐI CÙNG duy nhất còn lại
}
```

## Bài tập

1. Viết class `implements AutoCloseable`, dùng trong try-with-resources với 2 resource, xác nhận
   thứ tự đóng.
2. Giải thích vì sao đoạn sau không compile:
   ```java
   var conn = openConnection();
   try (conn) { use(conn); }
   conn = null;
   ```
3. Viết đoạn minh hoạ suppressed exception: `try` ném 1 exception, `close()` ném exception khác,
   in ra cả `getMessage()` và `getSuppressed()`.
4. `try (Scanner s = new Scanner(System.in)) { } finally { s.close(); }` — lỗi gì?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class TryWithResourcesDemo {
    static class Res implements AutoCloseable {
        int id;
        Res(int id) { this.id = id; System.out.println("Open " + id); }
        public void close() { System.out.println("Close " + id); }
    }
    public static void main(String[] args) {
        try (Res a = new Res(1); Res b = new Res(2)) {
            System.out.println("Using resources");
        }
        // Open 1, Open 2, Using resources, Close 2, Close 1
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Nhiều resource được đóng theo thứ tự nào?

<details><summary>Đáp án</summary>

**Ngược** với thứ tự khai báo (resource khai báo sau cùng đóng trước tiên).
</details>

**Q2.** Resource khai báo bên ngoài `try` cần điều kiện gì để dùng trong try-with-resources?

<details><summary>Đáp án</summary>

Phải là biến `final` hoặc **effectively final** — không bị gán lại sau khi khởi tạo.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
