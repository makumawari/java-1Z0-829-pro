# 14.4. Đọc & Ghi File (I/O Stream và Files/NIO.2)

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~40 phút

## Lý thuyết

### `read()`/`write()` cơ bản — dùng `int`, không phải `byte`/`char`

```java
void copyStream(InputStream in, OutputStream out) throws IOException {
    int b;
    while ((b = in.read()) != -1) {   // -1 báo hết stream
        out.write(b);
    }
}
```
Lý do dùng `int`: `byte` chỉ có 256 giá trị, không đủ chỗ cho giá trị đặc biệt `-1` báo kết thúc.

### Đọc/ghi hàng loạt (batch) — hiệu quả hơn từng byte 1

```java
byte[] buffer = new byte[1024];
int lengthRead;
while ((lengthRead = in.read(buffer, 0, 1024)) > 0) {
    out.write(buffer, 0, lengthRead);   // PHẢI dùng đúng lengthRead, không cố định 1024
    out.flush();
}
```
`flush()` ép ghi ngay xuống đĩa (giảm rủi ro mất dữ liệu nhưng tốn hiệu năng nếu gọi quá thường
xuyên).

### High-level stream — code gọn hơn nhiều

```java
try (var reader = new BufferedReader(new FileReader(src));
     var writer = new BufferedWriter(new FileWriter(dest))) {
    String line;
    while ((line = reader.readLine()) != null) {
        writer.write(line);
        writer.newLine();
    }
}
```
`FileWriter` mặc định **ghi đè** file đích; muốn append, truyền tham số `boolean` thứ 2:
`new FileWriter(dest, true)`.

### `PrintWriter`/`PrintStream` — tiện nhất, KHÔNG ném checked exception

```java
try (var reader = new BufferedReader(new FileReader(src));
     var writer = new PrintWriter(new FileWriter(dest))) {
    String line;
    while ((line = reader.readLine()) != null) writer.println(line);
}
```
`System.out`/`System.err` chính là `PrintStream` — vì thế `System.out.println()` không bao giờ
bắt buộc `try/catch`.

### NIO.2 `Files` — đọc/ghi cực gọn

```java
String content = Files.readString(path);          // đọc hết vào String
byte[] bytes = Files.readAllBytes(path);            // đọc hết vào byte[]
List<String> lines = Files.readAllLines(path);       // đọc hết vào List<String>
Files.writeString(path, content);
Files.write(path, bytes);
Files.write(path, lines);
```
> ⚠️ Cả 3 cách trên đọc **TOÀN BỘ** file vào bộ nhớ cùng lúc — file lớn có thể gây
> `OutOfMemoryError`.

### `Files.lines()` — đọc LAZY (từng dòng khi cần), tránh OutOfMemoryError

```java
try (Stream<String> s = Files.lines(path)) {
    s.filter(l -> l.startsWith("WARN:"))
     .map(l -> l.substring(5))
     .forEach(System.out::println);
}
```
**Bẫy hay ra thi**: `readAllLines()` trả `List<String>` (**không** có `.filter()`);
`lines()` trả `Stream<String>` (**có** `.filter()`). Nhầm lẫn 2 cái này gây lỗi biên dịch.

```java
Files.readAllLines(path).filter(s -> s.length() > 2)...  // DOES NOT COMPILE - List không có filter()
```

### Kết hợp NIO.2 + I/O stream

```java
try (var reader = Files.newBufferedReader(input);
     var writer = Files.newBufferedWriter(output)) {
    // giống BufferedReader/BufferedWriter thường
}
```

## Bài tập

1. Viết đoạn copy file text bằng `BufferedReader`/`BufferedWriter`, giữ nguyên từng dòng.
2. Giải thích tại sao dùng biến `int` thay vì `byte` để lưu kết quả `read()`.
3. So sánh bộ nhớ sử dụng giữa `Files.readAllLines()` và `Files.lines()` với file 5GB.
4. Viết đoạn lọc log chỉ giữ dòng chứa `"ERROR"` dùng `Files.lines()`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.nio.file.*;
import java.util.stream.*;

public class ReadWriteDemo {
    public static void main(String[] args) throws Exception {
        Path path = Path.of("sharks.log");
        try (Stream<String> s = Files.lines(path)) {
            s.filter(l -> l.startsWith("WARN:"))
             .map(l -> l.substring(5))
             .forEach(System.out::println);
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Files.readAllLines(path).filter(...)` — compile được không?

<details><summary>Đáp án</summary>

**Không.** `readAllLines()` trả `List<String>`, không có method `filter()` (đó là method của
`Stream`). Phải dùng `Files.lines(path)` để có `Stream<String>`.
</details>

**Q2.** Vì sao `read()` trả về `int` thay vì `byte`?

<details><summary>Đáp án</summary>

Để dành riêng giá trị `-1` (nằm ngoài phạm vi 256 giá trị của `byte`) báo hiệu **kết thúc
stream** — nếu dùng `byte` sẽ không đủ chỗ biểu diễn giá trị đặc biệt này.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
