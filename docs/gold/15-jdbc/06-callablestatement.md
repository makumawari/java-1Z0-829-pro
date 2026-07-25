# 15.6. CallableStatement: gọi Stored Procedure

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~35 phút

## Lý thuyết

**Stored procedure** = code SQL biên dịch sẵn, lưu trong database. Gọi bằng `CallableStatement`
(qua `conn.prepareCall()`, khác `prepareStatement()`).

### Cú pháp gọi — cú pháp `{call ...}` đặc biệt

```java
String sql = "{call read_e_names()}";                 // không tham số
String sql = "{call read_names_by_letter(?)}";           // có tham số IN
String sql = "{?= call magic_number(?)}";                  // có tham số OUT (dấu ?= tùy chọn nhưng nên dùng)
```

### 3 loại tham số — bảng bắt buộc thuộc

| Loại | Dùng cho input? | Dùng cho output? | Bắt buộc `set...()`? | Bắt buộc `registerOutParameter()`? |
|---|---|---|---|---|
| `IN` | ✅ | ❌ | ✅ | ❌ |
| `OUT` | ❌ | ✅ | ❌ | ✅ |
| `INOUT` | ✅ | ✅ | ✅ | ✅ |

```java
// IN - chỉ cần set
cs.setString("prefix", "Z");   // Có thể dùng TÊN tham số hoặc SỐ THỨ TỰ (khác PreparedStatement chỉ có số)
cs.setString(1, "Z");           // tương đương

// OUT - chỉ cần register
cs.registerOutParameter(1, Types.INTEGER);
cs.execute();                     // KHÔNG dùng executeQuery() vì không trả ResultSet
System.out.println(cs.getInt("num"));

// INOUT - cần CẢ HAI
cs.setInt(1, 8);
cs.registerOutParameter(1, Types.INTEGER);
cs.execute();
System.out.println(cs.getInt("num"));
```

### `execute()` cho OUT/INOUT — không dùng `executeQuery()`/`executeUpdate()`

Vì stored procedure với OUT/INOUT parameter không trả về `ResultSet` truyền thống hay số row —
dùng `execute()` rồi lấy giá trị qua `cs.getXxx()`.

## Bài tập

1. Viết `CallableStatement` gọi stored procedure không tham số, đọc `ResultSet`.
2. Viết gọi stored procedure có 1 tham số IN.
3. Viết gọi stored procedure có 1 tham số OUT, đọc kết quả.
4. Vì sao tham số INOUT cần **cả** `set...()` lẫn `registerOutParameter()`?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;

public class CallableStatementDemo {
    public static void main(String[] args) throws SQLException {
        Connection conn = DriverManager.getConnection("jdbc:hsqldb:file:zoo");

        // IN parameter
        try (CallableStatement cs = conn.prepareCall("{call read_names_by_letter(?)}")) {
            cs.setString(1, "Z");
            try (ResultSet rs = cs.executeQuery()) {
                while (rs.next()) System.out.println(rs.getString(3));
            }
        }

        // OUT parameter
        try (CallableStatement cs = conn.prepareCall("{?= call magic_number(?)}")) {
            cs.registerOutParameter(1, Types.INTEGER);
            cs.execute();
            System.out.println(cs.getInt(1)); // 42
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Tham số `IN` cần gọi `registerOutParameter()` không?

<details><summary>Đáp án</summary>

Không. Chỉ `OUT` và `INOUT` cần `registerOutParameter()`. `IN` chỉ cần `set...()`.
</details>

**Q2.** Gọi stored procedure có OUT parameter dùng method nào để thực thi?

<details><summary>Đáp án</summary>

`execute()` — không dùng `executeQuery()` (vì không có `ResultSet` truyền thống) hay
`executeUpdate()`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
