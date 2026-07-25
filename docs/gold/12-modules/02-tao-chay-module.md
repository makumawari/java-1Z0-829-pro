# 12.2. Tạo, biên dịch, chạy và đóng gói Module

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~30 phút

## Lý thuyết

### Biên dịch — `javac` + `--module-path` (`-p`)

```bash
javac --module-path mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java
javac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java   # tương đương
```

| Option | Dạng ngắn | Dạng dài |
|---|---|---|
| Thư mục output | `-d <dir>` | — |
| Module path | `-p <path>` | `--module-path <path>` |

### Chạy — `java` + `-m`/`--module` theo cú pháp `tênModule/tên.lớp.đầyĐủ`

```bash
java --module-path feeding --module zoo.animal.feeding/zoo.animal.feeding.Task
java -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task   # tương đương
```

| Option | Dạng ngắn | Dạng dài |
|---|---|---|
| Tên module chạy | `-m <name>` | `--module <name>` |
| Module path | `-p <path>` | `--module-path <path>` |

### Đóng gói — `jar` (cú pháp giống JAR thường, không có gì đặc thù module)

```bash
jar -cvf mods/zoo.animal.feeding.jar -C feeding/ .
```
Sau khi đóng gói, chạy bằng module path trỏ tới thư mục chứa file `.jar`:
```bash
java -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task
```

## Bài tập

1. Viết đầy đủ 3 lệnh (compile, chạy trực tiếp từ thư mục compiled, đóng gói + chạy từ JAR) cho
   1 module tên `com.example.hello` chứa class `com.example.hello.Main`.
2. Sự khác biệt giữa `-cp`/`-classpath`/`--class-path` (non-module) và `-p`/`--module-path`
   (module) là gì?
3. Lệnh `java -m app.main/app.main.App` (thiếu `-p`) — chạy được không nếu app.main không nằm
   trong thư mục hiện tại?
4. Viết lệnh `jar` đóng gói module từ thư mục `build/` thành `mods/app.jar`.

<details>
<summary>💡 Xem code mẫu</summary>

```bash
# 1. Biên dịch
javac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java

# 2. Chạy trực tiếp (chưa đóng gói)
java -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task

# 3. Đóng gói thành JAR
jar -cvf mods/zoo.animal.feeding.jar -C feeding/ .

# 4. Chạy từ JAR đã đóng gói
java -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Cú pháp tham số cho `-m` khi chạy module là gì?

<details><summary>Đáp án</summary>

`tênModule/tên.lớp.đầyĐủ.chứaMain` — ví dụ `zoo.animal.feeding/zoo.animal.feeding.Task`.
</details>

**Q2.** `-p` khi dùng với `javac`/`java` là viết tắt của option nào?

<details><summary>Đáp án</summary>

`--module-path`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
