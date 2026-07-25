# 15.5. ResultSet: duyệt và đọc dữ liệu

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~35 phút

## Lý thuyết

`ResultSet` có **cursor** (con trỏ) — bắt đầu **TRƯỚC** row đầu tiên. Gọi `next()` di chuyển tới
row kế tiếp, trả `boolean` báo còn dữ liệu hay không.

```java
while (rs.next()) {
    int id = rs.getInt("id");        // theo TÊN cột - RÕ RÀNG, khuyến khích
    String name = rs.getString(2);    // theo INDEX cột - đếm từ 1, không phải 0
}
```

### Quy tắc bắt buộc: LUÔN gọi `next()` trước khi đọc dữ liệu

```java
rs.getInt(1);          // DOES NOT COMPILE? Không! Biên dịch OK nhưng SQLException lúc runtime
                          // vì cursor CHƯA trỏ vào row hợp lệ (còn ở vị trí "trước row đầu")

rs.next();               // trả false (không có row nào khớp)
rs.getInt(1);            // SQLException - cursor đã "vượt qua" hết dữ liệu, không trỏ vào row nào
```
**Luôn** dùng trong `if` (đọc đúng 1 row) hoặc `while` (đọc nhiều row), không bao giờ gọi getter
mà không kiểm tra `next()` trả `true` trước.

### Đọc sai tên cột → SQLException lúc runtime

```java
rs.getInt("total");   // SQLException: Column not found  (nếu cột thật sự tên là "count")
```

### Method `get` — cặp tương ứng với `set` của PreparedStatement

| Method | Kiểu trả về |
|---|---|
| `getBoolean` | `boolean` |
| `getDouble` | `double` |
| `getInt` | `int` |
| `getLong` | `long` |
| `getString` | `String` |
| `getObject` | `Object` (tự autobox nếu là primitive) |

```java
Object idField = rs.getObject("id");
if (idField instanceof Integer id) System.out.println(id);   // pattern matching (Silver Ch3)
```

### Kết hợp bind variable + ResultSet — cần NESTED try-with-resources

```java
try (var ps = conn.prepareStatement("SELECT id FROM exhibits WHERE name = ?")) {
    ps.setString(1, "Zebra");          // PHẢI set TRƯỚC khi executeQuery()
    try (var rs = ps.executeQuery()) {  // try-with-resources LỒNG bên trong
        while (rs.next()) {
            System.out.println(rs.getInt("id"));
        }
    }
}
```
Lý do phải lồng: không thể vừa tạo `PreparedStatement`, set bind variable, VÀ tạo `ResultSet`
trong cùng 1 khai báo try-with-resources (set phải xảy ra **giữa** 2 bước tạo).

## Bài tập

1. Viết vòng lặp đọc toàn bộ row của `SELECT id, name FROM exhibits` vào `Map<Integer, String>`.
2. Giải thích lỗi trong: `rs.getInt(1);` được gọi ngay sau `executeQuery()` mà không gọi `next()`.
3. Viết đoạn dùng bind variable + `ResultSet` với nested try-with-resources.
4. `rs.getString("Name")` khi cột thật sự tên `"name"` (viết thường) — có lỗi không? (gợi ý: tên
   cột SQL thường không phân biệt hoa thường, nhưng phụ thuộc driver — biết đây là điểm cần cẩn
   trọng)

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;
import java.util.*;

public class ResultSetDemo {
    public static void main(String[] args) throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:hsqldb:file:zoo");
             PreparedStatement ps = conn.prepareStatement("SELECT id, name FROM exhibits");
             ResultSet rs = ps.executeQuery()) {

            var map = new HashMap<Integer, String>();
            while (rs.next()) {
                map.put(rs.getInt("id"), rs.getString("name"));
            }
            System.out.println(map);
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Vị trí ban đầu của cursor trong `ResultSet` là ở đâu?

<details><summary>Đáp án</summary>

**Trước** row đầu tiên — phải gọi `next()` ít nhất 1 lần để cursor trỏ vào row hợp lệ đầu tiên.
</details>

**Q2.** `rs.getInt(1)` gọi mà chưa từng gọi `rs.next()` — điều gì xảy ra?

<details><summary>Đáp án</summary>

Ném `SQLException` lúc runtime — cursor chưa trỏ vào row hợp lệ nào.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
