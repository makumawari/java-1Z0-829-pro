# 12.7. 3 loại Module: Named, Automatic, Unnamed

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~30 phút

## Lý thuyết

### Bảng so sánh — HỌC THUỘC LÒNG, dạng câu hỏi so sánh rất hay ra thi

| Đặc điểm | Named | Automatic | Unnamed |
|---|---|---|---|
| Có `module-info.java`? | Có | Không | Bị bỏ qua nếu có |
| Package export cho module khác | Chỉ package trong `module-info.java` | **Tất cả** package | **Không** package nào |
| Module khác đọc được không? | Có | Có | Không |
| JAR trên classpath đọc được không? | Có | Có | Có |
| Nằm trên | Module path | Module path | **Classpath** |

### Named module

Có `module-info.java` đàng hoàng, nằm trên **module path**. Đây là loại "chuẩn" đã học ở các bài
trước.

### Automatic module

JAR **thường** (không có `module-info.java`) nhưng được đặt trên **module path** — Java tự động
coi nó là 1 module, **tự export hết mọi package**.

Tên module được xác định:
1. Nếu `META-INF/MANIFEST.MF` có khai báo `Automatic-Module-Name` → dùng tên đó.
2. Nếu không: lấy tên file JAR → bỏ đuôi `.jar` → bỏ phần version (`-1.0.0`, `-1.0-RC`...) → thay
   ký tự đặc biệt bằng `.` → gộp nhiều dấu `.` liên tiếp thành 1 → bỏ dấu `.` đầu/cuối.

```
holiday-calendar-1.0.0.jar
→ bỏ .jar: holiday-calendar-1.0.0
→ bỏ version: holiday-calendar
→ thay ký tự đặc biệt: holiday.calendar
→ (không có dấu . liên tiếp/đầu/cuối để xử lý thêm)
= holiday.calendar
```

### Unnamed module

JAR thường nằm trên **classpath** (không phải module path) — hoạt động như code Java "kiểu cũ",
trước khi có module. Nếu vô tình có `module-info.java` bên trong, file đó **bị bỏ qua hoàn toàn**
vì đang ở classpath.

### Quy tắc truy cập QUAN TRỌNG NHẤT

**Code trên classpath (unnamed) đọc được module path.** **Code trên module path KHÔNG đọc được
classpath.** Đây là quan hệ 1 chiều — cần nhớ chính xác chiều nào đọc được chiều nào.

## Bài tập

1. JAR `my-lib-2.3.1.jar` không có `Automatic-Module-Name` — tên automatic module tự sinh là gì?
2. Đặt cùng 1 JAR có `module-info.java` lên classpath thay vì module path — nó là loại module
   nào?
3. Code trên module path có gọi được class trong JAR nằm trên classpath không?
4. Vì sao automatic module luôn export hết mọi package, khác named module?

<details>
<summary>💡 Xem code mẫu</summary>

```
# JAR: commons2-x-1.0.0-SNAPSHOT.jar (không có Automatic-Module-Name)
# Bước xử lý tên automatic module:
# 1. Bỏ .jar         -> commons2-x-1.0.0-SNAPSHOT
# 2. Bỏ version       -> commons2-x
# 3. Thay ký tự đặc biệt -> commons2.x
# Kết quả: commons2.x
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Automatic module export bao nhiêu package?

<details><summary>Đáp án</summary>

**Tất cả** package trong JAR đó — khác named module chỉ export những gì khai báo trong
`module-info.java`.
</details>

**Q2.** Code trên classpath có đọc được code trên module path không? Chiều ngược lại thì sao?

<details><summary>Đáp án</summary>

Classpath **đọc được** module path. Ngược lại, module path **không đọc được** classpath —
quan hệ 1 chiều.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
