# ☕ Java Silver & Gold — Lộ trình luyện thi (chuẩn Nhật Bản)

Dự án ôn luyện **Java SE 11 Silver (1Z0-815)** và **Java SE 11 Gold (1Z0-816)** — hai kỳ thi mà
thị trường IT Nhật Bản vẫn dùng làm chuẩn tuyển dụng/xét lương. Nội dung được xây lại từ bộ ghi
chú OCP Java SE 17 Study Guide gốc, tổ chức theo hướng **dễ → khó**, mỗi bài đều có lý thuyết,
bài tập tự làm, code mẫu ẩn sẵn, và câu hỏi ôn tập kiểu mock.

Lấy cảm hứng cấu trúc "mỗi chủ đề một bài học chuẩn hoá" từ
[java-backend-interview-handbook](https://github.com/makumawari/java-backend-interview-handbook),
rút gọn lại còn đúng những gì cần cho ôn thi: **lý thuyết → bài tập → code mẫu (ẩn) → mock quiz**.

## 🎯 Mục tiêu

Ôn nhanh, đúng trọng tâm để lấy **Java Gold**, đi qua Silver trước làm nền.

## ✅ Trạng thái

Đã viết đầy đủ **101 bài học** (41 bài Silver + 60 bài Gold), theo đúng khung lý thuyết → bài
tập → code mẫu ẩn → mock quiz mô tả bên dưới.

## 🚀 Bắt đầu từ đâu?

1. [Tổng quan kỳ thi](00-exam-overview.md) — map domain thi chính thức ↔ thư mục bài học, thứ tự
   học đề xuất.
2. [🥈 Silver — mục lục 41 bài](silver/README.md)
3. [🥇 Gold — mục lục 60 bài](gold/README.md)
4. [Đề mock & tài liệu ôn thi tiếng Nhật](mock-exam-resources.md)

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
5. **Đề mock liên quan** — trỏ tới [mock-exam-resources.md](mock-exam-resources.md).

## Nguồn tham khảo sách gốc

- [OCP Oracle Certified Professional Java SE 17 Developer Study Guide (Wiley)](https://www.wiley.com/en-us/OCP+Oracle+Certified+Professional+Java+SE+17+Developer+Study+Guide%3A+Exam+1Z0+829-p-9781119864585)

---

Mã nguồn đầy đủ (kể cả code mẫu Java biên dịch được bằng Maven):
[github.com/makumawari/java-1Z0-829-pro](https://github.com/makumawari/java-1Z0-829-pro)
