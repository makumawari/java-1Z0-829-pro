# 12.4. exports to, requires transitive, opens

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~35 phút

## Lý thuyết

### `exports ... to ...` — export CÓ ĐIỀU KIỆN, chỉ cho module cụ thể

```java
module zoo.animal.talks {
    exports zoo.animal.talks.content to zoo.staff;   // CHỈ zoo.staff dùng được
    exports zoo.animal.talks.media;                    // mọi module đều dùng được
}
```

### Cấp độ truy cập trong hệ thống module — bảng bắt buộc thuộc

| Modifier | Trong module | Ngoài module |
|---|---|---|
| `private` | Chỉ trong class | Không |
| package (mặc định) | Chỉ trong package | Không |
| `protected` | Trong package + subclass | Chỉ nếu package được export |
| `public` | Mọi class trong module | Chỉ nếu package được export |

### `requires transitive` — "kế thừa" dependency cho module dùng lại mình

```java
module zoo.animal.care {
    exports zoo.animal.care.medical;
    requires transitive zoo.animal.feeding;   // module nào requires zoo.animal.care
}                                                // cũng TỰ ĐỘNG có quyền dùng zoo.animal.feeding
```
Hệ quả: module `zoo.animal.talks` (nếu `requires zoo.animal.care`) **không cần** tự khai báo
`requires zoo.animal.feeding` nữa — vẫn compile/chạy được với package của `zoo.animal.feeding`.

**Không được khai báo trùng module** dưới cả 2 dạng thường và transitive:
```java
module bad.module {
    requires zoo.animal.talks;
    requires transitive zoo.animal.talks;   // DOES NOT COMPILE - trùng lặp
}
```

### `opens` — cho phép reflection (không cần hiểu sâu, chỉ cần biết cú pháp)

```java
module zoo.animal.talks {
    opens zoo.animal.talks.schedule;              // mọi module reflect được
    opens zoo.animal.talks.media to zoo.staff;      // chỉ zoo.staff reflect được
}
```
`open module` (modifier ở cấp module, số ít `open` không `opens`) mở **toàn bộ** module cho
reflection — khi đã dùng `open module` thì **không được** dùng thêm `opens` (dư thừa, lỗi biên
dịch):
```java
open module zoo.animal.talks {
    opens zoo.animal.talks.schedule;   // DOES NOT COMPILE - đã open cả module rồi
}
```

## Bài tập

1. Viết `exports ... to ...` cho package chỉ dùng bởi 2 module cụ thể (liệt kê được nhiều module
   không? — gợi ý: có, phân tách dấu phẩy).
2. Vẽ chuỗi 3 module A→B→C (A requires B, B requires C với `transitive`) — A có cần tự
   `requires C` không?
3. Sửa lỗi:
   ```java
   module app { requires lib; requires transitive lib; }
   ```
4. `open module` khác `opens` (số nhiều, per-package) ở điểm gì?

<details>
<summary>💡 Xem code mẫu</summary>

```java
module zoo.animal.care {
    exports zoo.animal.care.medical;
    requires transitive zoo.animal.feeding;
}
module zoo.animal.talks {
    requires zoo.animal.care;   // KHÔNG cần thêm requires zoo.animal.feeding nhờ transitive
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `requires transitive X` ở module B nghĩa là gì đối với module A (A requires B)?

<details><summary>Đáp án</summary>

A tự động có quyền dùng module X mà **không cần** tự khai báo `requires X`.
</details>

**Q2.** Đã dùng `open module` ở cấp module, còn thêm được `opens` cho từng package không?

<details><summary>Đáp án</summary>

Không — dư thừa và gây lỗi biên dịch, vì `open module` đã mở toàn bộ package sẵn rồi.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
