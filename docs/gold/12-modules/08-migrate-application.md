# 12.8. Migrate ứng dụng sang Module

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~30 phút

## Lý thuyết

### Xác định thứ tự migrate

Vẽ đồ thị dependency: mũi tên từ project **cần** (`requires`) trỏ tới project **cung cấp**
(`exports`). Project **không phụ thuộc gì** nằm "dưới cùng"; project **phụ thuộc nhiều nhất**
nằm "trên cùng".

### Bottom-up migration — migrate từ project ít phụ thuộc nhất trước

Các bước:
1. Chọn project cấp thấp nhất **chưa** migrate.
2. Thêm `module-info.java` (đủ `exports`/`requires` cần thiết).
3. Chuyển project đó từ classpath sang module path.
4. Project **chưa** migrate vẫn ở classpath (unnamed module).
5. Lặp lại với project cấp tiếp theo.

Phù hợp khi bạn **kiểm soát được** toàn bộ JAR cần convert.

### Top-down migration — migrate từ project phụ thuộc nhiều nhất trước

Các bước:
1. Đưa **tất cả** project lên module path trước (kể cả chưa có `module-info.java` → tự động
   thành automatic module).
2. Chọn project cấp cao nhất **chưa** migrate, thêm `module-info.java` cho nó (dùng tên automatic
   module của các JAR khác trong `requires`).
3. Lặp lại với project cấp thấp hơn.

Phù hợp khi **không kiểm soát được** hết JAR (VD JAR bên thứ 3 chưa modular hoá).

### Bảng so sánh 2 chiến lược — bắt buộc thuộc

| | Bottom-up | Top-down |
|---|---|---|
| Project phụ thuộc tất cả (cao nhất) | Unnamed module (classpath) | Named module (module path) |
| Project không phụ thuộc gì (thấp nhất) | Named module (module path) | Automatic module (module path) |

### Cyclic dependency — Java KHÔNG cho phép, chặn ngay lúc biên dịch

```java
// module zoo.butterfly
module zoo.butterfly { requires zoo.caterpillar; }
// module zoo.caterpillar
module zoo.caterpillar { requires zoo.butterfly; }   // 2 module CẦN NHAU -> KHÔNG BAO GIỜ compile được
```
Kể cả vòng lặp gián tiếp qua nhiều module (`A→B→C→A`) cũng bị chặn.

**Giải pháp**: tách phần dùng chung ra 1 module thứ 3 (VD `zoo.tickets.etech`), cả 2 module gốc
cùng `requires` module mới đó, xoá bỏ dependency vòng tròn giữa chúng.

> Lưu ý: Cyclic dependency **giữa các package trong cùng 1 module** vẫn được phép — Java chỉ
> chặn cyclic **giữa các module**.

## Bài tập

1. Vẽ đồ thị 4 project A→B→C, D→C (D và B không liên quan) — xác định thứ tự bottom-up hợp lệ.
2. Giải thích khi nào nên chọn top-down thay vì bottom-up.
3. Sửa lỗi cyclic dependency giữa 2 module `orders` và `inventory` cần dùng chung 1 số class —
   đề xuất module thứ 3.
4. Cyclic dependency giữa 2 package trong CÙNG 1 module có bị chặn không?

<details>
<summary>💡 Xem code mẫu</summary>

```java
// Giải pháp tách module chung để phá vỡ cyclic dependency
module zoo.tickets.etech {
    exports zoo.tickets.etech;   // chứa code dùng chung
}
module zoo.tickets.delivery {
    requires zoo.tickets.etech;
}
module zoo.tickets.discount {
    requires zoo.tickets.etech;   // không còn requires lẫn nhau nữa
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Project phụ thuộc vào TẤT CẢ project khác — trong chiến lược top-down, nó thuộc loại
module nào?

<details><summary>Đáp án</summary>

**Named module** (là project đầu tiên được migrate trong top-down, vì đây là project "cao nhất").
</details>

**Q2.** Cyclic dependency giữa 2 module có compile được không?

<details><summary>Đáp án</summary>

**Không bao giờ.** Java chặn cyclic dependency giữa module ngay từ lúc biên dịch (dù cho phép
cyclic giữa các package trong cùng 1 module).
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
