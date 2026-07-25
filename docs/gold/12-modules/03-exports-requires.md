# 12.3. exports và requires — nhiều Module phối hợp

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~30 phút

## Lý thuyết

### `exports` — cho phép module khác dùng package này

```java
module zoo.animal.feeding {
    exports zoo.animal.feeding;
}
```
Không `exports` → package đó **chỉ dùng được nội bộ module**, module khác không `import` được
dù có `requires`.

### `requires` — khai báo phụ thuộc module khác

```java
module zoo.animal.care {
    exports zoo.animal.care.medical;
    requires zoo.animal.feeding;
}
```
1 module có thể `requires` **nhiều** module khác, mỗi dòng riêng:
```java
module zoo.animal.talks {
    exports zoo.animal.talks.content;
    exports zoo.animal.talks.media;
    exports zoo.animal.talks.schedule;
    requires zoo.animal.feeding;
    requires zoo.animal.care;
}
```

### Package KHÔNG export vẫn tồn tại trong module bình thường

Package nội bộ (VD `zoo.animal.care.details`) vẫn compile/dùng được **trong chính module đó**,
chỉ là module khác không `import` được.

### Đặt tên package theo module — không bắt buộc nhưng khuyến nghị

Thường package con nằm dưới tên module (VD module `zoo.animal.care` chứa package
`zoo.animal.care.medical`), giúp dễ quản lý dù Java **không ép buộc** quy tắc này.

## Bài tập

1. Viết `module-info.java` cho module `shop.inventory` export package `shop.inventory.api`, giữ
   riêng `shop.inventory.internal`.
2. Module `shop.order` cần dùng `shop.inventory` và `shop.payment` — viết đủ 2 dòng `requires`.
3. Package không `exports` có compile trong chính module chứa nó không?
4. Giải thích tại sao thiếu `exports` sẽ khiến module khác `requires` được nhưng vẫn không
   `import` được class bên trong.

<details>
<summary>💡 Xem code mẫu</summary>

```java
module zoo.animal.care {
    exports zoo.animal.care.medical;   // dùng được từ module khác
    // zoo.animal.care.details KHÔNG export -> chỉ nội bộ module này
    requires zoo.animal.feeding;
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Module A `requires` module B nhưng B không `exports` package nào — A dùng được gì từ B?

<details><summary>Đáp án</summary>

**Không dùng được gì** — `requires` chỉ cho phép biên dịch/link module B, nhưng phải có
`exports` tương ứng ở B thì A mới `import` được class cụ thể.
</details>

**Q2.** 1 module có `requires` được nhiều module khác không?

<details><summary>Đáp án</summary>

Có, mỗi dependency là 1 dòng `requires` riêng biệt trong `module-info.java`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
