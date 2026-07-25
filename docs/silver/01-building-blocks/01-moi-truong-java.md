# 1.1. Môi trường Java (JDK/JRE/JVM)

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Java Basics · ⏱ ~15 phút

## Lý thuyết

**JDK (Java Development Kit)** là bộ tối thiểu cần để phát triển Java, gồm các lệnh:

| Lệnh | Chức năng |
|---|---|
| `javac` | Biên dịch file `.java` → bytecode `.class` |
| `java` | Chạy chương trình (khởi động JVM rồi thực thi bytecode) |
| `jar` | Đóng gói nhiều file thành 1 file `.jar` |
| `javadoc` | Sinh tài liệu từ comment |

- **Bytecode**: định dạng trung gian mà `javac` sinh ra, không phụ thuộc hệ điều hành.
- **JVM (Java Virtual Machine)**: "hộp phép" biết cách chạy bytecode trên máy/OS cụ thể — đây
  là lý do "viết một lần, chạy mọi nơi".
- Từ Java 9, **JRE không còn được phân phối riêng** — trước đó JRE là bản rút gọn của JDK,
  chỉ chạy được chương trình chứ không biên dịch được.
- **API**: hàng loạt lớp/thư viện có sẵn (`StringBuilder`, `Collections`...) giúp không phải tự
  viết lại thuật toán cơ bản.
- Oracle phát hành phiên bản Java mới mỗi 6 tháng; đề thi Silver/Gold hiện dựa trên
  **Java SE 11** — cần cài đúng JDK 11 khi luyện tập để tránh học nhầm hành vi của bản mới hơn.

## Bài tập

1. Cài JDK 11 (hoặc dùng JDK 17 nhưng biên dịch với `--release 11` để mô phỏng đúng hành vi thi),
   kiểm tra bằng `javac -version` và `java -version`.
2. Giải thích khác biệt giữa **biên dịch** (`javac`) và **thực thi** (`java`) bằng lời của bạn.
3. Vì sao một file `.class` biên dịch trên Windows lại chạy được trên Linux mà không cần biên
   dịch lại?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class HelloJDK {
    public static void main(String[] args) {
        System.out.println("JDK version: kiểm tra bằng java -version");
    }
}
```

```bash
javac HelloJDK.java   # sinh ra HelloJDK.class (bytecode)
java HelloJDK         # JVM nạp bytecode và chạy
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Lệnh nào trong JDK chịu trách nhiệm biến `.java` thành bytecode?

<details><summary>Đáp án</summary>

`javac`. Lệnh `java` chỉ **thực thi** bytecode đã có sẵn, không biên dịch.
</details>

**Q2.** Đúng hay sai: Từ Java 9 trở đi, bạn vẫn có thể tải riêng JRE để chạy chương trình mà
không cần JDK đầy đủ.

<details><summary>Đáp án</summary>

Sai. JRE độc lập chỉ tồn tại ở Java 8 trở về trước. Từ Java 9, người dùng cần JDK đầy đủ (hoặc
một bản runtime tùy biến do nhà phát triển tự đóng gói).
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
