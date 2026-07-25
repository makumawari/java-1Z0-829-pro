# 15.4. PreparedStatement: execute, bind variable

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~40 phút

## Lý thuyết

`PreparedStatement` **luôn ưu tiên hơn** `Statement` thô: hiệu năng tốt hơn (database cache
execution plan), an toàn hơn (chống SQL injection), dễ đọc hơn (không cần nối chuỗi thủ công).

```java
try (PreparedStatement ps = conn.prepareStatement("SELECT * FROM exhibits")) { }
try (var ps = conn.prepareStatement()) { }   // DOES NOT COMPILE - SQL bắt buộc truyền ngay khi tạo
```

### 3 method thực thi — bảng bắt buộc thuộc, RA THI RẤT NHIỀU

| Method | Dùng cho | Trả về |
|---|---|---|
| `executeQuery()` | Chỉ `SELECT` | `ResultSet` |
| `executeUpdate()` | Chỉ `INSERT`/`UPDATE`/`DELETE` | `int` (số row bị ảnh hưởng) |
| `execute()` | Cả 2 loại | `boolean` (`true` = có `ResultSet`) |

```java
boolean isResultSet = ps.execute();
if (isResultSet) {
    try (ResultSet rs = ps.getResultSet()) { }
} else {
    int count = ps.getUpdateCount();
}
```
Gọi **sai** method cho loại SQL → biên dịch **vẫn OK** (vì SQL chỉ là `String`) nhưng **ném
`SQLException` lúc runtime**:
```java
ps.executeUpdate();   // SQL là SELECT -> SQLException: "statement does not generate a row count"
ps.executeQuery();     // SQL là UPDATE -> SQLException: "statement does not generate a result set"
```

### Bind variable (`?`) — đếm từ **1**, không phải 0

```java
String sql = "INSERT INTO names VALUES(?, ?, ?)";
ps.setInt(1, key);
ps.setString(3, name);
ps.setInt(2, type);      // thứ tự SET không quan trọng, miễn đủ trước khi executeUpdate()
ps.executeUpdate();
```
Thiếu 1 bind variable chưa `set` → biên dịch OK, `executeUpdate()` ném `SQLException`. Set
**thừa** so với số `?` trong SQL → cũng ném `SQLException`.

### Method `set` — bảng bắt buộc thuộc

| Method | Kiểu tham số |
|---|---|
| `setBoolean` | `boolean` |
| `setDouble` | `double` |
| `setInt` | `int` |
| `setLong` | `long` |
| `setString` | `String` |
| `setNull` | `int` (loại cột) |
| `setObject` | `Object` (mọi kiểu, tự autobox) |

## Bài tập

1. Viết `PreparedStatement` INSERT với 3 bind variable, set theo thứ tự tuỳ ý.
2. Gọi `executeUpdate()` cho SQL `SELECT` — biên dịch được không, chạy có lỗi không?
3. `conn.prepareStatement("INSERT INTO t VALUES(?,?)")` set 3 giá trị — điều gì xảy ra?
4. Giải thích tại sao `PreparedStatement` an toàn hơn `Statement` trước SQL injection.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;

public class PreparedStatementDemo {
    public static void register(Connection conn, int key, int type, String name) throws SQLException {
        String sql = "INSERT INTO names VALUES(?, ?, ?)";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, key);
            ps.setInt(2, type);
            ps.setString(3, name);
            int rows = ps.executeUpdate();
            System.out.println(rows + " row(s) inserted");
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Bind variable trong `PreparedStatement` đếm từ số mấy?

<details><summary>Đáp án</summary>

**1**, không phải 0 — giống cột trong `ResultSet`, khác index mảng/List trong Java thường.
</details>

**Q2.** `ps.executeQuery()` gọi trên SQL `UPDATE` — điều gì xảy ra?

<details><summary>Đáp án</summary>

Biên dịch được (SQL chỉ là `String`), nhưng **ném `SQLException`** lúc runtime vì `UPDATE` không
tạo ra `ResultSet`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
