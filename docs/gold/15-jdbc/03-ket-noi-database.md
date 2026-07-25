# 15.3. Kết nối Database: JDBC URL & DriverManager

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~25 phút

## Lý thuyết

### Cấu trúc JDBC URL — 3 phần, phân cách bởi dấu `:`

```
jdbc : subprotocol : subname
jdbc : hsqldb       : file:zoo
jdbc : postgresql   : //localhost/zoo
jdbc : mysql        : //localhost:3306/zoo
```
- Phần 1: luôn là `jdbc`.
- Phần 2 (**subprotocol**): tên loại database (`hsqldb`, `mysql`, `postgresql`...).
- Phần 3 (**subname**): định dạng riêng theo từng vendor (vị trí, tên database...).

Không cần thuộc định dạng subname cụ thể — chỉ cần nhận diện **đúng 3 phần** theo cấu trúc trên.

### `DriverManager.getConnection()` — factory method, KHÔNG dùng constructor

```java
Connection conn = DriverManager.getConnection(url);
Connection conn2 = DriverManager.getConnection(url, username, password);
```
`DriverManager` tự dò các driver có sẵn trong classpath, tìm driver nào "nhận" được URL đó, rồi
trả về implementation phù hợp — code Java không cần biết tên class thật.

`getConnection()` khai báo checked `SQLException` — bắt buộc handle/declare (VD thiếu driver
JAR trong classpath).

### `DriverManager` vs `DataSource`

| | `DriverManager` | `DataSource` |
|---|---|---|
| Có trong đề thi? | **Có** | Không |
| Tính năng | Cơ bản | Nhiều hơn (connection pooling, cấu hình ngoài code...) |
| Khuyến nghị dùng trong code thật? | Không | **Có** |

> Lưu ý thực tế: `DriverManager` chỉ nên dùng để **học/thi** — code sản phẩm thật nên dùng
> `DataSource`.

## Bài tập

1. Phân tích JDBC URL `jdbc:mysql://localhost:3306/zoo` thành 3 phần.
2. Viết đoạn kết nối database bằng `DriverManager.getConnection()` với username/password.
3. Vì sao không nên `new` trực tiếp implementation của `Connection`?
4. Đề thi khuyến nghị dùng `DriverManager` hay `DataSource`? Thực tế thì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.sql.*;

public class ConnectDemo {
    public static void main(String[] args) throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:hsqldb:file:zoo")) {
            System.out.println(conn);
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** JDBC URL có bao nhiêu phần chính, phân cách bằng gì?

<details><summary>Đáp án</summary>

**3 phần** (`jdbc`, subprotocol, subname), phân cách bằng dấu `:`.
</details>

**Q2.** `DriverManager.getConnection()` khai báo exception nào?

<details><summary>Đáp án</summary>

`SQLException` (checked) — bắt buộc handle hoặc declare.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
