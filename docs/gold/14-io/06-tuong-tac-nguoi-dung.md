# 14.6. Tương tác người dùng: System.in/out/err, Console

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~30 phút

## Lý thuyết

### `System.out`/`System.err` — đều là `PrintStream`

```java
System.out.println("Bình thường");
System.err.println("Lỗi/cảnh báo");   // stream riêng, thường IDE hiển thị màu khác
```

### `System.in` — là `InputStream`, thường bọc bằng `BufferedReader`

```java
var reader = new BufferedReader(new InputStreamReader(System.in));
String userInput = reader.readLine();
```

### KHÔNG nên `close()` các stream hệ thống

`System.out`/`System.err`/`System.in` dùng **chung cho cả chương trình** — đóng 1 trong số đó sẽ
làm nó **mất vĩnh viễn** cho mọi phần code còn lại (kể cả thread khác).

```java
try (var out = System.out) {}
System.out.println("Hello");   // KHÔNG in gì cả! PrintStream nuốt lỗi âm thầm (không ném exception)

var reader = new BufferedReader(new InputStreamReader(System.in));
try (reader) {}
reader.readLine();   // IOException - InputStream KHÔNG "nuốt lỗi" như PrintStream, ném exception thật
```

### `Console` — class chuyên cho tương tác người dùng, là SINGLETON

```java
Console c = new Console();   // DOES NOT COMPILE - constructor private
Console console = System.console();   // ĐÚNG cách lấy - CÓ THỂ trả về null (VD khi chạy trong IDE)
if (console != null) {
    String input = console.readLine();
}
```
**Luôn kiểm tra `null`** trước khi dùng `Console` — không phải môi trường nào cũng có console
thật (IDE, chạy nền...).

### Method của `Console`

| Method | Ý nghĩa |
|---|---|
| `reader()` | Trả `Reader` |
| `writer()` | Trả `PrintWriter` |
| `readLine()` / `readLine(fmt, args)` | Đọc 1 dòng, có/không prompt định dạng |
| `readPassword()` / `readPassword(fmt, args)` | Đọc, **không hiện ký tự gõ**, trả `char[]` (không phải `String`, tránh lưu vào String Pool) |
| `format(fmt, args)` / `printf(...)` | In có định dạng (tương đương nhau) |

```java
char[] pw = console.readPassword("Nhập mật khẩu: ");
```

## Bài tập

1. Giải thích vì sao `readPassword()` trả `char[]` thay vì `String`.
2. Viết đoạn code an toàn kiểm tra `System.console()` trước khi đọc input.
3. `try (var out = System.out) {}` rồi gọi tiếp `System.out.println()` — có ném exception không?
4. Vì sao không nên `close()` `System.in`/`System.out`/`System.err`?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ConsoleDemo {
    public static void main(String[] args) {
        Console console = System.console();
        if (console == null) {
            System.err.println("Console not available");
            return;
        }
        String name = console.readLine("Nhập tên: ");
        console.writer().println("Xin chào " + name);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `System.console()` có luôn trả về khác `null` không?

<details><summary>Đáp án</summary>

Không — có thể trả `null` tuỳ môi trường chạy (VD chạy trong 1 số IDE) — **luôn** kiểm tra `null`
trước khi dùng.
</details>

**Q2.** Đóng `System.out` rồi gọi `System.out.println()` — điều gì xảy ra?

<details><summary>Đáp án</summary>

**Không in gì cả, và cũng không ném exception** — `PrintStream` nuốt lỗi âm thầm (khác
`InputStream`/`Reader` sẽ ném `IOException` thật khi thao tác trên stream đã đóng).
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
