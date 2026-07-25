# 14.1. File & Path — Tạo tham chiếu tới file/thư mục

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~30 phút

## Lý thuyết

2 API song song: **I/O cũ** (`java.io.File`) và **NIO.2 mới** (`java.nio.file.Path`). Cả 2 chỉ là
**tham chiếu** tới vị trí trên đĩa — không tự đọc/ghi nội dung.

### Absolute vs Relative path, path symbol

- `.` = thư mục hiện tại; `..` = thư mục cha.
- Absolute: bắt đầu `/` (Unix) hoặc ổ đĩa `C:` (Windows). Còn lại là relative.
- **Symbolic link**: trỏ tới file/thư mục khác — NIO.2 hỗ trợ đầy đủ, I/O cũ **không hỗ trợ**.

### Tạo `File`

```java
File f1 = new File("/home/tiger/data/stripes.txt");
File f2 = new File("/home/tiger", "data/stripes.txt");
File f3 = new File(new File("/home/tiger"), "data/stripes.txt");
// cả 3 trỏ CÙNG 1 vị trí
```

### Tạo `Path` — interface, không có constructor, dùng factory method

```java
Path p1 = Path.of("/home/tiger/data/stripes.txt");
Path p2 = Path.of("/home", "tiger", "data", "stripes.txt");
Path p3 = Paths.get("/home/tiger/data/stripes.txt");   // Paths (số nhiều) - class cũ hơn, tương đương Path.of()
Path p4 = FileSystems.getDefault().getPath("/home/tiger/data/stripes.txt");  // cách "dài" nhất
```

### Chuyển đổi File ↔ Path

```java
File file = new File("rabbit");
Path path = file.toPath();
File back = path.toFile();
```

### Bảng tương ứng — bắt buộc thuộc để phân biệt class nào tạo class nào

| Tạo | Khai báo trong | Method/Constructor |
|---|---|---|
| `File` | `File` | `new File(String)`, `new File(File, String)`, `new File(String, String)` |
| `File` | `Path` | `path.toFile()` |
| `Path` | `File` | `file.toPath()` |
| `Path` | `Path` | `Path.of(String...)` |
| `Path` | `Paths` | `Paths.get(String...)` |
| `Path` | `FileSystem` | `fs.getPath(String...)` |
| `FileSystem` | `FileSystems` | `FileSystems.getDefault()` |

Mẹo: class **số nhiều** (`Files`, `Paths`) là helper class chứa static method thao tác trên class
**số ít** tương ứng (`File`, `Path`).

## Bài tập

1. Viết 3 cách khác nhau tạo `Path` trỏ tới `/zoo/animal.txt`.
2. `File` và `Path` có tự đọc được nội dung file không? Class nào mới đọc được?
3. Chuyển 1 `File` thành `Path` rồi ngược lại, xác nhận cùng vị trí.
4. I/O cũ (`File`) có hỗ trợ symbolic link không? NIO.2 thì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.io.File;
import java.nio.file.*;

public class FilePathDemo {
    public static void main(String[] args) {
        File file = new File("/data/zoo.txt");
        Path path = Path.of("/data/zoo.txt");
        Path path2 = file.toPath();
        System.out.println(path.equals(path2)); // true
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Path` có constructor `new Path(...)` không?

<details><summary>Đáp án</summary>

Không. `Path` là **interface**, phải dùng factory method như `Path.of()`, `Paths.get()`, hoặc
`FileSystem.getPath()`.
</details>

**Q2.** I/O cũ có hỗ trợ symbolic link không?

<details><summary>Đáp án</summary>

Không. Chỉ NIO.2 (`Path`/`Files`) mới hỗ trợ đầy đủ tạo/phát hiện/điều hướng symbolic link.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
