# 15.1. Relational Database & SQL cơ bản

> 🥇 Gold — Chương 15: JDBC · Domain thi: JDBC · ⏱ ~20 phút

## Lý thuyết

**Relational database**: dữ liệu tổ chức thành **table** (bảng) gồm row (hàng) và column (cột).
Truy cập qua **JDBC** (đọc/ghi row-column trực tiếp — **có** trong đề thi) hoặc **JPA**
(object-relational mapping — **không** có trong đề thi).

### 4 loại câu lệnh SQL — CRUD

| Thao tác | SQL keyword | Ý nghĩa |
|---|---|---|
| **C**reate | `INSERT` | Thêm row mới |
| **R**ead | `SELECT` | Đọc dữ liệu |
| **U**pdate | `UPDATE` | Sửa 0 hoặc nhiều row |
| **D**elete | `DELETE` | Xoá 0 hoặc nhiều row |

> Lưu ý: kỳ thi **không** yêu cầu viết hay soát lỗi cú pháp SQL — chỉ cần biết **loại lệnh nào**
> tương ứng **method Java nào** (học ở bài PreparedStatement).

SQL **không phân biệt hoa/thường** (`SELECT` = `select` = `Select`) — khác Java.

## Bài tập

1. Ghép đúng cặp: `INSERT`/`SELECT`/`UPDATE`/`DELETE` với chữ cái tương ứng trong CRUD.
2. SQL có phân biệt hoa thường không? Còn tên bảng/cột thì tuỳ thuộc điều gì?
3. JDBC và JPA khác nhau cơ bản ở điểm gì? Loại nào có trong đề thi?
4. Liệt kê 4 keyword SQL cơ bản cần nhận diện (không cần viết được).

<details>
<summary>💡 Xem code mẫu</summary>

```sql
-- Chỉ cần NHẬN DIỆN loại câu lệnh, không cần tự viết cho kỳ thi
INSERT INTO exhibits VALUES (3, 'Asian Elephant', 7.5);
SELECT * FROM exhibits WHERE id = 3;
UPDATE exhibits SET num_acres = num_acres + 0.5 WHERE name = 'Asian Elephant';
DELETE FROM exhibits WHERE name = 'Asian Elephant';
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Kỳ thi có yêu cầu viết hoặc phát hiện lỗi cú pháp SQL không?

<details><summary>Đáp án</summary>

Không. Chỉ cần nhận diện **loại lệnh** (INSERT/SELECT/UPDATE/DELETE) để chọn đúng Java method
tương ứng.
</details>

**Q2.** JPA có nằm trong phạm vi kỳ thi Gold không?

<details><summary>Đáp án</summary>

Không. Chỉ **JDBC** nằm trong phạm vi thi.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
