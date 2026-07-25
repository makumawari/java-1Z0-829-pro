# 15.2. 5 Interface cốt lõi của JDBC

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~25 phút

## Lý thuyết

5 interface trong package `java.sql` — code chỉ dùng **interface**, KHÔNG BAO GIỜ đụng tới class
implementation cụ thể của từng vendor database:

| Interface | Vai trò |
|---|---|
| `Driver` | Thiết lập kết nối tới database |
| `Connection` | Gửi lệnh tới database |
| `PreparedStatement` | Thực thi câu lệnh SQL |
| `CallableStatement` | Gọi stored procedure lưu sẵn trong database |
| `ResultSet` | Đọc kết quả trả về từ query |

```java
try (Connection conn = DriverManager.getConnection(url);
     PreparedStatement ps = conn.prepareStatement("SELECT name FROM exhibits");
     ResultSet rs = ps.executeQuery()) {
    while (rs.next()) System.out.println(rs.getString(1));
}
```
Mỗi vendor database (PostgreSQL, MySQL, HyperSQL...) cung cấp 1 file JAR "driver" chứa
implementation riêng của 5 interface này — code Java **không cần biết tên class thật sự** đó là
gì, chỉ cần import `java.sql.*`.

### Module

JDBC nằm trong module `java.sql` (KHÔNG phải `java.base`) — nếu dùng module system, cần thêm:
```java
module myapp {
    requires java.sql;
}
```

## Bài tập

1. Liệt kê 5 interface cốt lõi và vai trò từng cái, không nhìn bài.
2. Vì sao code JDBC không bao giờ new trực tiếp class implementation của driver?
3. `PreparedStatement` và `CallableStatement` interface nào là cha của cả 2?
4. Viết `module-info.java` cho app cần dùng JDBC.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;

public class JdbcInterfacesDemo {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:hsqldb:file:zoo";
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement("SELECT name FROM exhibits");
             ResultSet rs = ps.executeQuery()) {
            while (rs.next()) System.out.println(rs.getString(1));
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** JDBC nằm trong module nào?

<details><summary>Đáp án</summary>

`java.sql` — khác `java.base` (đa số API khác trong đề thi).
</details>

**Q2.** Interface nào dùng để gọi stored procedure?

<details><summary>Đáp án</summary>

`CallableStatement`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
