# 14.7. API nâng cao: mark/reset, File Attributes, walk/find

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~40 phút

## Lý thuyết

### `mark()`/`reset()`/`skip()` trên InputStream/Reader

```java
if (is.markSupported()) {          // LUÔN kiểm tra trước, không phải stream nào cũng hỗ trợ
    is.mark(100);                    // đánh dấu, cho phép đọc tối đa 100 byte trước khi reset() còn hợp lệ
    // đọc vài byte...
    is.reset();                       // quay lại đúng vị trí đã mark()
}
is.skip(2);                           // đọc và loại bỏ 2 phần tử, trả về SỐ LƯỢNG thực sự đã skip
```

### Kiểm tra thuộc tính file — method trên `Files`

| Method | Ý nghĩa |
|---|---|
| `isSymbolicLink(path)` | Chỉ NIO.2 mới phát hiện được (I/O `File` không có) |
| `isHidden(path)` | File ẩn — **duy nhất** khai báo `IOException` trong nhóm này |
| `isReadable`/`isWritable`/`isExecutable(path)` | Quyền truy cập — trả `false` nếu path không tồn tại (không ném exception) |

`isDirectory()`/`isRegularFile()` vẫn trả `true` nếu path là **symbolic link trỏ tới** thư
mục/file thật.

### Đọc nhiều thuộc tính 1 lần — hiệu quả hơn gọi nhiều method riêng lẻ

```java
BasicFileAttributes attrs = Files.readAttributes(path, BasicFileAttributes.class);
attrs.isDirectory(); attrs.size(); attrs.lastModifiedTime();
```
3 loại attribute: `BasicFileAttributes` (mọi hệ điều hành), `DosFileAttributes` (Windows),
`PosixFileAttributes` (Unix/Linux/Mac) — chỉ cần biết **basic** cho kỳ thi.

Muốn **sửa** thuộc tính (VD đổi thời gian sửa cuối), dùng **view** thay vì attributes (read-only):
```java
BasicFileAttributeView view = Files.getFileAttributeView(path, BasicFileAttributeView.class);
view.setTimes(newTime, null, null);   // null = không đổi giá trị đó
```

### `Files.walk()` — duyệt CẢ CÂY thư mục (khác `list()` chỉ 1 cấp)

```java
try (Stream<Path> s = Files.walk(source)) {           // mặc định depth = Integer.MAX_VALUE
    s.filter(p -> !Files.isDirectory(p))
     .forEach(System.out::println);
}
try (Stream<Path> s = Files.walk(source, 3)) { }       // giới hạn độ sâu tối đa 3
```
- `walk()` dùng **depth-first search**, lazy evaluation.
- **KHÔNG** theo symbolic link mặc định — cần `FileVisitOption.FOLLOW_LINKS` để bật, và khi bật,
  Java tự phát hiện **cycle** (vòng lặp thư mục) → ném `FileSystemLoopException`.

### `Files.find()` — như `walk()` nhưng lọc luôn bằng `BiPredicate`

```java
try (Stream<Path> s = Files.find(path, 10,
        (p, attrs) -> attrs.isRegularFile() && p.toString().endsWith(".java"))) {
    s.forEach(System.out::println);
}
```
Tham số `BiPredicate<Path, BasicFileAttributes>` — Java tự cung cấp sẵn attributes, không cần tự
gọi `readAttributes()` thêm.

## Bài tập

1. Viết đoạn dùng `mark()`/`reset()` đọc lại 3 byte đầu của 1 `InputStream`.
2. Viết đoạn `Files.walk()` liệt kê tất cả file `.txt` trong 1 cây thư mục, không giới hạn độ sâu.
3. Giải thích vì sao bật `FOLLOW_LINKS` có nguy cơ vòng lặp vô hạn, và Java xử lý thế nào.
4. Viết `Files.find()` tìm file lớn hơn 1MB trong cây thư mục, độ sâu tối đa 5.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.nio.file.*;
import java.nio.file.attribute.*;
import java.util.stream.*;

public class AdvancedIODemo {
    public static void main(String[] args) throws Exception {
        Path root = Path.of(".");
        try (Stream<Path> s = Files.find(root, 5,
                (p, a) -> a.isRegularFile() && p.toString().endsWith(".java"))) {
            s.forEach(System.out::println);
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Files.walk()` mặc định có theo symbolic link không?

<details><summary>Đáp án</summary>

**Không.** Phải bật tường minh `FileVisitOption.FOLLOW_LINKS`; khi bật, Java tự phát hiện vòng
lặp và ném `FileSystemLoopException` nếu gặp cycle.
</details>

**Q2.** Trước khi gọi `mark()`/`reset()`, nên kiểm tra gì?

<details><summary>Đáp án</summary>

Gọi `markSupported()` trước — không phải mọi implementation của `InputStream`/`Reader` đều hỗ
trợ, gọi `reset()` khi không hỗ trợ có thể ném exception.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
