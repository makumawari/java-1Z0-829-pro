# 14.8. Tổng ôn Key APIs của Chương I/O

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~25 phút

## Lý thuyết

### Bảng tổng hợp — HỌC THUỘC TRƯỚC KHI THI

| Class | Vai trò |
|---|---|
| `File` | I/O — tham chiếu vị trí trên đĩa |
| `Files` | NIO.2 — helper method thao tác trên `Path` |
| `Path` | NIO.2 — tham chiếu vị trí trên đĩa (interface) |
| `Paths` | NIO.2 — factory method tạo `Path` (cũ hơn `Path.of()`) |
| `URI` | Định danh tài nguyên (file, URL...) |
| `FileSystem` | NIO.2 — đại diện hệ thống file |
| `FileSystems` | NIO.2 — factory tạo `FileSystem` |
| `InputStream` | Gốc đọc byte |
| `OutputStream` | Gốc ghi byte |
| `Reader` | Gốc đọc ký tự |
| `Writer` | Gốc ghi ký tự |

### Ghi nhớ nhanh 3 cặp trục dễ nhầm

1. **I/O (`File`) vs NIO.2 (`Path`/`Files`)** — `Files` thao tác trên `Path`, KHÔNG thao tác trên
   `File`.
2. **Số ít (`File`, `Path`, `FileSystem`) vs số nhiều (`Files`, `Paths`, `FileSystems`)** — số
   nhiều luôn là helper/factory class chứa static method.
3. **Byte (`InputStream`/`OutputStream`) vs Character (`Reader`/`Writer`)** — không trộn lẫn
   được khi wrapping.

### `InputStreamReader`/`OutputStreamWriter` — CẦU NỐI duy nhất giữa 2 nhóm

Đây là 2 class DUY NHẤT có **cả** `Stream` và `Reader`/`Writer` liên quan trong tên — dùng để
chuyển đổi byte stream ↔ character stream:
```java
new BufferedReader(new InputStreamReader(System.in));   // System.in là InputStream (byte) -> bọc thành Reader
```

### Checklist ôn thi nhanh cho cả chương 14

- Phân biệt `File`/`Path` (tham chiếu) vs I/O stream (đọc/ghi nội dung thật).
- Nhớ bảng method `File` ↔ `Files` tương ứng.
- Nhớ `resolve()`/`relativize()`/`normalize()` khác nhau ra sao.
- Nhớ quy tắc serialization: `transient`, constructor không chạy lúc deserialize.
- Nhớ `readAllLines()` (List) khác `lines()` (Stream) ra sao.
- Nhớ `walk()` mặc định không theo symbolic link.

## Bài tập

1. Liệt kê lại (không nhìn bài) bảng 11 class ở phần Lý thuyết cùng vai trò của chúng.
2. Giải thích tại sao `Files` không thao tác trực tiếp trên `File`.
3. Vẽ sơ đồ 4 abstract class gốc (`InputStream`/`OutputStream`/`Reader`/`Writer`) và 2-3 class cụ
   thể mỗi nhánh.
4. Tự đặt 3 câu hỏi dạng "class nào KHÔNG có cặp tương ứng" và tự trả lời (gợi ý: `PrintWriter`,
   `PrintStream`).

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.io.*;

public class ReviewDemo {
    public static void main(String[] args) throws IOException {
        // InputStreamReader: cầu nối byte stream (System.in) -> character stream (Reader)
        try (BufferedReader br = new BufferedReader(new InputStreamReader(System.in))) {
            System.out.println("Nhập gì đó rồi Enter (Ctrl+D để thoát demo)...");
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Files` (NIO.2) thao tác trên class nào?

<details><summary>Đáp án</summary>

`Path` — **không phải** `File`. Đây là bẫy hay gặp nhất chương do tên "Files" dễ khiến liên tưởng
nhầm tới `File`.
</details>

**Q2.** 2 class nào là cầu nối DUY NHẤT giữa byte stream và character stream?

<details><summary>Đáp án</summary>

`InputStreamReader` và `OutputStreamWriter`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
