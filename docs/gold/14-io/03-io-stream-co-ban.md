# 14.3. I/O Stream cơ bản: Byte vs Character, Low-level vs High-level

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~35 phút

## Lý thuyết

**I/O stream** = luồng dữ liệu tuần tự (khác `Stream` ở Chương 10 — 2 khái niệm hoàn toàn riêng,
chỉ trùng tên "stream").

### Byte stream vs Character stream — nhận diện qua TÊN CLASS

| Loại | Tên class kết thúc bằng | Dùng cho |
|---|---|---|
| Byte stream | `InputStream`/`OutputStream` | Dữ liệu nhị phân (ảnh, file thực thi...) |
| Character stream | `Reader`/`Writer` | Dữ liệu văn bản |

### Input vs Output — mỗi class thường có class "cặp đôi"

`FileInputStream` ↔ `FileOutputStream`; `FileReader` ↔ `FileWriter`. **Ngoại lệ cần nhớ**:
`PrintWriter`/`PrintStream` **không có** class Input tương ứng (chỉ ghi, không đọc); `PrintStream`
**không có** chữ "Output" trong tên dù nó là OutputStream.

### Low-level vs High-level — quan hệ "wrapping"

- **Low-level**: nối trực tiếp với nguồn dữ liệu thật (file, mảng, String) — VD `FileInputStream`.
- **High-level**: "bọc" quanh 1 stream khác để thêm tính năng — VD `BufferedReader` bọc
  `FileReader` để có `readLine()`.

```java
new BufferedReader(new FileReader("zoo.txt"))          // 2 tầng
new ObjectInputStream(new BufferedInputStream(new FileInputStream("zoo.txt")))  // 3 tầng
```

### 4 abstract class gốc — mọi I/O stream đều kế thừa 1 trong 4

| Class | Vai trò |
|---|---|
| `InputStream` | Gốc mọi byte input stream |
| `OutputStream` | Gốc mọi byte output stream |
| `Reader` | Gốc mọi character input stream |
| `Writer` | Gốc mọi character output stream |

### Bẫy: KHÔNG được trộn Byte stream với Character stream, hoặc Input với Output

```java
new BufferedInputStream(new FileReader("z.txt"));    // DOES NOT COMPILE - trộn byte và character
new BufferedWriter(new FileOutputStream("z.txt"));    // DOES NOT COMPILE - trộn character và byte
new ObjectInputStream(new FileOutputStream("z.txt"));  // DOES NOT COMPILE - trộn Input và Output
new BufferedInputStream(new InputStream());             // DOES NOT COMPILE - InputStream là abstract, không new được
```

### Bảng class cụ thể cần thuộc

| Class | Low/High | Mô tả |
|---|---|---|
| `FileInputStream`/`FileOutputStream` | Low | Đọc/ghi byte trực tiếp từ file |
| `FileReader`/`FileWriter` | Low | Đọc/ghi ký tự trực tiếp từ file |
| `BufferedInputStream`/`BufferedOutputStream` | High | Đệm byte, tăng hiệu năng |
| `BufferedReader`/`BufferedWriter` | High | Đệm ký tự, có `readLine()` |
| `ObjectInputStream`/`ObjectOutputStream` | High | (De)serialize object |
| `PrintStream` | High | `System.out`, ghi byte có định dạng |
| `PrintWriter` | High | Ghi ký tự có định dạng, dùng `print()`/`println()`/`format()` |

## Bài tập

1. Xác định class nào là Byte stream, class nào là Character stream: `FileWriter`,
   `FileInputStream`, `BufferedReader`, `ObjectOutputStream`.
2. Sửa lỗi (nếu có): `new BufferedWriter(new FileInputStream("a.txt"))`.
3. `PrintWriter` có class Input tương ứng không? Giải thích ngoại lệ này.
4. Vẽ (mô tả bằng chữ) chuỗi wrapping 3 tầng: đọc object từ file, có buffer.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.io.*;

public class IOStreamNamingDemo {
    public static void main(String[] args) throws IOException {
        try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
            System.out.println(br.readLine());
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `new BufferedInputStream(new FileReader("a.txt"))` compile được không?

<details><summary>Đáp án</summary>

**Không.** `BufferedInputStream` chỉ nhận `InputStream` (byte stream), còn `FileReader` là
character stream — trộn 2 nhóm không tương thích.
</details>

**Q2.** Class nào KHÔNG có "Output" trong tên dù nó là `OutputStream`?

<details><summary>Đáp án</summary>

`PrintStream` (`System.out`/`System.err`) — ngoại lệ đặc biệt cần nhớ.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
