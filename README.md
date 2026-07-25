# ☕ Java Silver & Gold — Lộ trình luyện thi (chuẩn Nhật Bản)

Dự án ôn luyện **Java SE 11 Silver (1Z0-815)** và **Java SE 11 Gold (1Z0-816)** — hai kỳ thi mà
thị trường IT Nhật Bản vẫn dùng làm chuẩn tuyển dụng/xét lương. Nội dung được xây lại từ bộ ghi
chú [OCP Java SE 17 Study Guide](reading/) gốc, tổ chức theo hướng **dễ → khó**, mỗi bài đều có
lý thuyết, bài tập tự làm, code mẫu ẩn sẵn, và câu hỏi ôn tập kiểu mock.

Lấy cảm hứng cấu trúc "mỗi chủ đề một bài học chuẩn hoá" từ
[java-backend-interview-handbook](https://github.com/makumawari/java-backend-interview-handbook),
rút gọn lại còn đúng những gì cần cho ôn thi: **lý thuyết → bài tập → code mẫu (ẩn) → mock quiz**.

## 🎯 Mục tiêu

Ôn nhanh, đúng trọng tâm để lấy **Java Gold**, đi qua Silver trước làm nền.

## ✅ Trạng thái

Đã viết đầy đủ **101 bài học** (41 bài Silver + 60 bài Gold), theo đúng khung lý thuyết → bài
tập → code mẫu ẩn → mock quiz mô tả bên dưới.

## 🌐 Xem online

Toàn bộ nội dung được build thành trang web bằng MkDocs Material:
**https://makumawari.github.io/java-1Z0-829-pro/**

## 📂 Cấu trúc

```
docs/                         Nguồn nội dung cho trang MkDocs
  index.md                    Trang chủ
  00-exam-overview.md         Tổng quan 2 kỳ thi, map domain thi ↔ thư mục bài học
  mock-exam-resources.md      Tổng hợp đề mock Silver/Gold miễn phí + sách luyện đề (Nhật)

  silver/                     🥈 Java SE 11 Programmer I (1Z0-815) — 6 chương, 41 bài, dễ trước
    01-building-blocks/  02-operators/        03-making-decisions/
    04-core-apis/         05-methods/          06-class-design/
    → xem mục lục đầy đủ: docs/silver/README.md

  gold/                       🥇 Java SE 11 Programmer II (1Z0-816) — 9 chương, 60 bài, nâng cao
    07-beyond-classes/                08-lambdas-functional-interfaces/  09-collections-generics/
    10-streams/                       11-exceptions-localization/        12-modules/
    13-concurrency/                   14-io/                              15-jdbc/
    → xem mục lục đầy đủ: docs/gold/README.md

mkdocs.yml                   Cấu hình MkDocs (theme, nav, plugin)
reading/, images/, src/      Tài liệu & code gốc (OCP SE 17 study guide) — nguồn tham khảo,
                              giữ lại vì nhiều hình minh hoạ được các bài học mới trỏ tới.
```

👉 [docs/silver/README.md](docs/silver/README.md) — mục lục đầy đủ 41 bài Silver
👉 [docs/gold/README.md](docs/gold/README.md) — mục lục đầy đủ 60 bài Gold

👉 Bắt đầu từ [docs/00-exam-overview.md](docs/00-exam-overview.md) để biết thứ tự học và cách
một bài học được trình bày.

## 📖 Mỗi bài học gồm

1. **Lý thuyết** — khái niệm + bẫy thi hay gặp.
2. **Bài tập** — tự làm trước.
3. **Code mẫu** — nằm trong toggle `<details>`, **ẩn mặc định**, bấm để mở khi cần đối chiếu.

   <details>
   <summary>💡 Ví dụ toggle trông như thế này</summary>

   ```java
   System.out.println("Bấm vào tiêu đề trên để ẩn/hiện code mẫu");
   ```
   </details>

4. **Câu hỏi ôn tập nhanh** — 2-3 câu trắc nghiệm tự soạn theo đúng dạng bẫy hay ra thi, đáp án
   cũng giấu trong toggle.
5. **Đề mock liên quan** — trỏ tới [docs/mock-exam-resources.md](docs/mock-exam-resources.md).

## 🚀 Build & chạy code mẫu

Project dùng Maven, target Java 17 (tương thích code Java 11 dùng trong bài học):

```bash
mvn -q compile
```

## Nguồn tham khảo

- [khoahd7621/oracle-certified-professional-java-se-17-practice](https://github.com/khoahd7621/oracle-certified-professional-java-se-17-practice) —
  repo chứa bộ ghi chú & code mẫu OCP Java SE 17 gốc, dùng làm nguồn để chuyển thể nội dung
  `reading/`, `images/`, `src/` trong dự án này.
- [makumawari/java-backend-interview-handbook](https://github.com/makumawari/java-backend-interview-handbook) —
  nguồn cảm hứng cho cấu trúc "mỗi chủ đề một bài học chuẩn hoá".
- [OCP Oracle Certified Professional Java SE 17 Developer Study Guide (Wiley)](https://www.wiley.com/en-us/OCP+Oracle+Certified+Professional+Java+SE+17+Developer+Study+Guide%3A+Exam+1Z0+829-p-9781119864585) —
  sách gốc mà repo tham khảo ở trên dựa theo.
