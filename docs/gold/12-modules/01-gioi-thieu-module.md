# 12.1. Giới thiệu Java Platform Module System (JPMS)

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~20 phút

## Lý thuyết

**Module** = nhóm 1+ package + file đặc biệt `module-info.java`. Giải quyết "JAR hell" (xung
đột version, thiếu dependency chỉ phát hiện lúc runtime).

### Lợi ích của module

| Lợi ích | Giải thích |
|---|---|
| Kiểm soát truy cập tốt hơn | Package chỉ dùng nội bộ module không cần export ra ngoài |
| Quản lý dependency rõ ràng | Thiếu module báo lỗi lúc **khởi động**, không phải lúc dùng tới |
| Custom Java runtime | Đóng gói chỉ phần JDK cần dùng (nhỏ hơn 150MB nhiều) |
| Bảo mật tốt hơn | Bớt phần JDK không dùng = bớt bề mặt tấn công |
| Hiệu năng tốt hơn | Runtime nhỏ hơn → khởi động nhanh hơn |
| Đảm bảo package duy nhất | 1 package chỉ thuộc đúng 1 module, tránh nhầm lẫn |

### Quy tắc cơ bản của `module-info.java`

- Nằm ở **thư mục gốc** của module (không nằm trong package nào).
- Dùng từ khóa `module` thay vì `class`/`interface`/`enum`.
- Tên module theo quy tắc như tên package (thường có dấu `.`), **không được** chứa dấu `-`.

```java
module zoo.animal.feeding {
}
```

## Bài tập

1. Vẽ sơ đồ (mô tả bằng chữ) 3 module: `app.core`, `app.util`, `app.web` — `app.web` phụ thuộc
   cả 2 module còn lại.
2. Giải thích "JAR hell" là gì và module giải quyết vấn đề đó như thế nào.
3. `module-info.java` có bắt buộc nằm trong 1 package không?
4. Tên module `my-app` có hợp lệ không? Sửa lại nếu cần.

<details>
<summary>💡 Xem code mẫu</summary>

```java
// module-info.java (nằm ở thư mục gốc module, không trong package nào)
module zoo.animal.feeding {
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `module-info.java` dùng từ khóa gì để khai báo?

<details><summary>Đáp án</summary>

`module` — không phải `class`, `interface`, hay `enum`.
</details>

**Q2.** Tên module có được chứa dấu gạch ngang `-` không?

<details><summary>Đáp án</summary>

Không, giống quy tắc tên package — chỉ chữ, số, và dấu chấm `.`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
