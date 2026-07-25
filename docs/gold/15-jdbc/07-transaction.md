# 15.7. Transaction: commit, rollback, savepoint

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~30 phút

## Lý thuyết

Mặc định, mỗi câu lệnh **tự động commit** ngay sau khi chạy (autocommit mode). **Transaction**
gộp nhiều câu lệnh thành 1 khối, chỉ thật sự lưu (`commit()`) hoặc huỷ hết (`rollback()`) cùng
lúc.

```java
conn.setAutoCommit(false);   // TẮT autocommit -> bắt đầu tự kiểm soát transaction

boolean ok1 = updateRow(conn, 5, "African Elephant");
boolean ok2 = updateRow(conn, -5, "Zebra");

if (!ok1 || !ok2) {
    conn.rollback();   // huỷ HẾT thay đổi từ lúc setAutoCommit(false)
} else {
    conn.commit();      // lưu thật xuống database
}
```

### 2 trường hợp đặc biệt cần nhớ (hay ra thi)

1. Gọi `setAutoCommit(true)` khi đang **ở chế độ tắt autocommit** → **tự động commit ngay** thay
   đổi hiện có trước khi chuyển chế độ.
2. Đóng `Connection` mà **chưa** `commit()`/`rollback()` khi autocommit đang tắt → hành vi
   **không xác định** (tuỳ driver) — **luôn** tự chủ động commit/rollback trước khi đóng.

### Savepoint — điểm "bookmark" để rollback KHÔNG cần lùi về tận đầu transaction

```java
conn.setAutoCommit(false);
Savepoint sp1 = conn.setSavepoint();
// ... code A ...
Savepoint sp2 = conn.setSavepoint("second");
// ... code B ...
conn.rollback(sp2);   // chỉ huỷ code B, giữ nguyên code A
// ... code C ...
conn.rollback(sp1);    // huỷ cả code A và C
```
**Thứ tự quan trọng**: rollback tới savepoint **mới hơn trước**, savepoint **cũ hơn sau**.
Rollback về `sp1` (cũ) rồi cố rollback về `sp2` (mới, đã bị "xoá" theo) → **ném exception**.
Gọi `conn.rollback()` (không tham số) cũng huỷ **mọi savepoint** đã tạo.

### Bảng API transaction — bắt buộc thuộc

| Method | Ý nghĩa |
|---|---|
| `setAutoCommit(boolean)` | Bật/tắt tự động commit |
| `commit()` | Lưu thay đổi |
| `rollback()` | Huỷ hết thay đổi (kể cả mọi savepoint) |
| `rollback(Savepoint)` | Huỷ về đúng savepoint chỉ định |
| `setSavepoint()` / `setSavepoint(String)` | Tạo bookmark (có/không tên) |

## Bài tập

1. Viết transaction: cập nhật 2 bảng, chỉ commit nếu CẢ HAI đều thành công.
2. Tạo 2 savepoint, rollback về savepoint đầu, giải thích tại sao savepoint thứ 2 "biến mất".
3. Giải thích 2 trường hợp đặc biệt: `setAutoCommit(true)` giữa chừng, và đóng Connection chưa
   commit/rollback.
4. Viết đoạn xử lý: nếu `updateRow()` thất bại thì rollback, thành công thì commit.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;

public class TransactionDemo {
    public static void main(String[] args) throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:hsqldb:file:zoo")) {
            conn.setAutoCommit(false);
            try {
                // ... nhiều executeUpdate() ...
                conn.commit();
            } catch (SQLException e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `conn.rollback()` (không tham số) có xoá mọi savepoint đã tạo không?

<details><summary>Đáp án</summary>

Có — huỷ toàn bộ thay đổi từ lúc bắt đầu transaction, kéo theo mọi savepoint đã đặt.
</details>

**Q2.** Gọi `setAutoCommit(true)` khi đang tắt autocommit — điều gì xảy ra với thay đổi hiện có?

<details><summary>Đáp án</summary>

**Tự động commit ngay** trước khi chuyển sang chế độ autocommit.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
