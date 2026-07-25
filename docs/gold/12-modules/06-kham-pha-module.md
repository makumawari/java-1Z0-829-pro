# 12.6. Khám phá Module: describe-module, list-modules, jdeps, jlink

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~35 phút

## Lý thuyết

### `java.base` — module đặc biệt, tự động có sẵn cho MỌI module

Chứa collections, IO, concurrency... Không cần `requires java.base` tường minh (dù viết cũng
không lỗi, chỉ dư thừa) — giống `java.lang` tự động import ở cấp class.

### Tên module JDK có sẵn — nhận diện 2 tiền tố

| Tiền tố | Ý nghĩa |
|---|---|
| `java.*` | API dành cho ứng dụng dùng (`java.sql`, `java.desktop`, `java.xml`...) |
| `jdk.*` | Công cụ/API riêng của JDK (`jdk.compiler`, `jdk.jshell`...) |

Không cần thuộc lòng hết danh sách, chỉ cần **nhận diện được** module nào là hợp lệ khi thấy
trong đề thi.

### Lệnh `java` liên quan module — bảng bắt buộc thuộc

| Mục đích | Cú pháp |
|---|---|
| Mô tả module | `java -p mods -d zoo.animal.feeding` hoặc `--describe-module` |
| Liệt kê module khả dụng | `java -p mods --list-modules` |
| Xem cách resolve module | `java --show-module-resolution -p mods -m ...` |

### Lệnh `jar` mô tả module — tương đương `java --describe-module`

```bash
jar -f mods/zoo.animal.feeding.jar -d
jar --file mods/zoo.animal.feeding.jar --describe-module
```

### `jdeps` — phân tích dependency của JAR CHƯA modular hoá

```bash
jdeps zoo.dino.jar          # liệt kê module cần requires + bảng package->module
jdeps -s zoo.dino.jar        # chỉ tóm tắt module (dạng ngắn -s hoặc -summary)
jdeps --jdk-internals zoo.dino.jar   # cảnh báo dùng API nội bộ JDK không nên dùng
```
Hữu ích khi **migrate ứng dụng cũ** sang module — biết trước cần `requires` những gì.

### `jmod` — chỉ dùng khi cần đóng gói tài nguyên native, HIẾM dùng (không cần nhớ cú pháp chi
tiết, chỉ cần biết: create/extract/describe/list/hash)

### `jlink` — tạo custom Java runtime chỉ chứa module cần thiết

```bash
jlink --module-path mods --add-modules zoo.animal.talks --output zooApp
```

| Option | Ý nghĩa |
|---|---|
| `-p`/`--module-path` | Nơi chứa module custom |
| `--add-modules` | Module muốn đóng gói (kéo theo dependency) |
| `--output` | Thư mục output chứa runtime rút gọn |

Kết quả: runtime nhỏ hơn nhiều so với full JDK (150MB → có thể chỉ ~15MB).

## Bài tập

1. Viết lệnh mô tả module `com.example.app` nằm trong thư mục `mods`.
2. Viết lệnh liệt kê toàn bộ module khả dụng (built-in + custom) trong `mods`.
3. Viết lệnh `jdeps` xem tóm tắt dependency của `app.jar`.
4. Viết lệnh `jlink` tạo runtime rút gọn cho module `com.example.app`, output vào thư mục
   `dist`.

<details>
<summary>💡 Xem code mẫu</summary>

```bash
# Mô tả module
java -p mods --describe-module zoo.animal.feeding

# Liệt kê module khả dụng
java -p mods --list-modules

# Xem dependency của 1 JAR chưa modular hoá
jdeps -s zoo.dino.jar

# Tạo custom runtime
jlink --module-path mods --add-modules zoo.animal.talks --output zooApp
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Module nào tự động có sẵn cho mọi module khác, không cần `requires`?

<details><summary>Đáp án</summary>

`java.base`.
</details>

**Q2.** Công cụ nào giúp phân tích dependency của 1 JAR **chưa** modular hoá để hỗ trợ migrate?

<details><summary>Đáp án</summary>

`jdeps`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
