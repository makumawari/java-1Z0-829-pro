# 15.8. Đóng tài nguyên JDBC đúng cách

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~25 phút

## Lý thuyết

`Connection`, `PreparedStatement`/`CallableStatement`, `ResultSet` đều implement
`AutoCloseable` — dùng try-with-resources là chuẩn.

### Thứ tự đóng — NGƯỢC với thứ tự tạo

```java
try (Connection conn = DriverManager.getConnection(url);
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    // dùng rs
}
// Đóng theo thứ tự: rs -> ps -> conn (đúng chuẩn try-with-resources đã học ở Gold Ch11)
```

### Đóng resource "cha" tự động đóng resource "con"

| Đóng | Tự động đóng theo |
|---|---|
| `Connection` | `PreparedStatement`/`CallableStatement` VÀ `ResultSet` |
| `PreparedStatement`/`CallableStatement` | `ResultSet` |

Vì vậy **về lý thuyết** chỉ cần đóng `Connection` là đủ — nhưng **luôn nên đóng cả 3** tường
minh (qua try-with-resources) để code rõ ràng, tránh phụ thuộc hành vi ngầm định.

### Bẫy resource leak — khai báo resource TRƯỚC try-with-resources

```java
var conn = DriverManager.getConnection(url);
var ps = conn.prepareStatement(sql);      // NẾU dòng này ném exception...
var rs = ps.executeQuery();

try (conn; ps; rs) {   // ...try-with-resources KHÔNG BAO GIỜ được vào -> conn KHÔNG được đóng!
    while (rs.next()) System.out.println(rs.getString(1));
}
```
**Luôn khai báo resource NGAY TRONG** mệnh đề `try (...)`, không tạo trước rồi mới đưa vào —
tránh resource leak khi có exception giữa chừng.

### `ResultSet` tự đóng khi chạy câu lệnh MỚI trên cùng Statement

Chạy `executeQuery()`/`executeUpdate()` lần **thứ 2** trên cùng 1 `PreparedStatement` sẽ tự đóng
`ResultSet` của lần chạy trước đó.

### Xử lý `SQLException` — 3 method lấy thông tin lỗi

```java
catch (SQLException e) {
    System.out.println(e.getMessage());    // thông báo dễ đọc
    System.out.println(e.getSQLState());    // mã lỗi chuẩn hoá (VD "42X04")
    System.out.println(e.getErrorCode());    // mã lỗi riêng của từng vendor database
}
```

## Bài tập

1. Viết đoạn JDBC chuẩn dùng try-with-resources cho cả 3 resource (Connection, PreparedStatement,
   ResultSet).
2. Chỉ ra lỗi resource leak trong đoạn code khai báo resource trước `try (...)`.
3. Đóng `PreparedStatement` có tự đóng `Connection` không? Chiều ngược lại thì sao?
4. Viết `catch (SQLException e)` in đủ 3 loại thông tin lỗi.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;

public class CloseResourcesDemo {
    public static void main(String[] args) {
        String url = "jdbc:hsqldb:file:zoo";
        String sql = "SELECT name FROM exhibits";
        try (Connection conn = DriverManager.getConnection(url);
             PreparedStatement ps = conn.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {
            while (rs.next()) System.out.println(rs.getString(1));
        } catch (SQLException e) {
            System.out.println(e.getMessage());
            System.out.println(e.getSQLState());
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Đóng `Connection` có tự đóng `ResultSet` đang mở không?

<details><summary>Đáp án</summary>

Có — đóng `Connection` tự động đóng theo cả `PreparedStatement`/`CallableStatement` **và**
`ResultSet` liên quan.
</details>

**Q2.** Khai báo resource TRƯỚC mệnh đề `try (...)` rồi mới đưa biến vào try-with-resources — rủi
ro gì?

<details><summary>Đáp án</summary>

**Resource leak** — nếu exception xảy ra ngay lúc khởi tạo (trước khi vào được khối try), resource
đã tạo trước đó sẽ **không bao giờ được đóng** tự động.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
