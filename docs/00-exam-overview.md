# 🗺️ Tổng quan lộ trình Java Silver → Gold (chuẩn Nhật Bản)

## Vì sao Silver → Gold trên nền Java SE 11?

Từ Java SE 17, Oracle gộp Silver + Gold thành một kỳ thi duy nhất (1Z0-829). Nhưng thị trường
Nhật Bản — tài liệu, sách luyện đề, yêu cầu tuyển dụng (bảng lương/JD hay ghi thẳng "Javaシルバー
以上必須") — vẫn chủ yếu xoay quanh cặp kỳ thi hai tầng:

- 🥈 **Java SE 11 Programmer I — 1Z0-815 ("Silver")**
- 🥇 **Java SE 11 Programmer II — 1Z0-816 ("Gold")**

Đây cũng là lộ trình có nhiều đề mock tiếng Nhật nhất (xem
[mock-exam-resources.md](mock-exam-resources.md)), nên repo này bám theo đúng 2 kỳ thi này.

## 8 domain thi Silver (1Z0-815) → map với `silver/`

| # | Domain chính thức | Thư mục trong repo |
|---|---|---|
| 1 | Java Basics | [`silver/01-building-blocks`](silver/README.md#01-building-blocks) |
| 2 | Working With Java Data Types | [`silver/01-building-blocks`](silver/README.md#01-building-blocks), [`silver/04-core-apis`](silver/README.md#04-core-apis) |
| 3 | Using Operators and Decision Constructs | [`silver/02-operators`](silver/README.md#02-operators), [`silver/03-making-decisions`](silver/README.md#03-making-decisions) |
| 4 | Creating and Using Arrays | [`silver/04-core-apis`](silver/README.md#04-core-apis) |
| 5 | Using Loop Constructs | [`silver/03-making-decisions`](silver/README.md#03-making-decisions) |
| 6 | Working with Methods and Encapsulation | [`silver/05-methods`](silver/README.md#05-methods) |
| 7 | Working with Inheritance | [`silver/06-class-design`](silver/README.md#06-class-design) |
| 8 | Handling Exceptions | [`silver/06-class-design`](silver/README.md#06-class-design) (nhập môn — phần sâu ở Gold) |

## Domain thi Gold (1Z0-816) → map với `gold/`

| # | Domain chính thức (rút gọn) | Thư mục trong repo |
|---|---|---|
| 1 | Advanced Java Class Design (abstract, interface, nested class, enum, sealed...) | [`gold/07-beyond-classes`](gold/README.md#07-beyond-classes) |
| 2 | Generics and Collections | [`gold/09-collections-generics`](gold/README.md#09-collections-generics) |
| 3 | Functional Programming (Lambda, Method Reference, Stream) | [`gold/08-lambdas-functional-interfaces`](gold/README.md#08-lambdas-functional-interfaces), [`gold/10-streams`](gold/README.md#10-streams) |
| 4 | Exception Handling nâng cao, Assertions | [`gold/11-exceptions-localization`](gold/README.md#11-exceptions-localization) |
| 5 | Java I/O API, NIO.2 | [`gold/14-io`](gold/README.md#14-io) |
| 6 | JDBC | [`gold/15-jdbc`](gold/README.md#15-jdbc) |
| 7 | Localization | [`gold/11-exceptions-localization`](gold/README.md#11-exceptions-localization) |
| 8 | Modules (module-info, jlink, ServiceLoader...) | [`gold/12-modules`](gold/README.md#12-modules) |
| 9 | Concurrency (Thread, Executor, Concurrent Collections, Parallel Stream) | [`gold/13-concurrency`](gold/README.md#13-concurrency) |

## Thứ tự học đề xuất (dễ → khó)

```
Silver (nền tảng bắt buộc trước khi học Gold)
01 Building Blocks → 02 Operators → 03 Making Decisions
→ 04 Core APIs → 05 Methods → 06 Class Design
        │
        ▼  (thi 1Z0-815, hoặc học xong lý thuyết rồi học tiếp luôn Gold)
        ▼
Gold (nâng cao, giả định đã vững Silver)
07 Beyond Classes → 08 Lambdas & Functional Interfaces
→ 09 Collections & Generics → 10 Streams
→ 11 Exceptions & Localization → 12 Modules
→ 13 Concurrency → 14 I/O → 15 JDBC
        │
        ▼  (thi 1Z0-816)
```

Mỗi chương đi từ khái niệm cơ bản → biến thể/bẫy thi hay gặp → bài tập, nên **học đúng thứ tự
file trong từng thư mục** (đã đánh số `01-`, `02-`...).

## Cách một bài học được trình bày

Mỗi file bài học trong `silver/` và `gold/` theo đúng khung:

1. **Lý thuyết** — giải thích khái niệm, các bẫy thi hay gặp.
2. **Bài tập** — 3-4 bài tự làm trước khi xem đáp án.
3. **Code mẫu** — nằm trong khối `<details>` **ẩn mặc định**, chỉ bấm mở khi cần đối chiếu.
4. **Câu hỏi ôn tập nhanh (mock-style)** — 2-3 câu trắc nghiệm tự soạn theo đúng dạng hay ra thi,
   đáp án cũng giấu trong toggle.
5. **Đề mock liên quan** — link tới đúng phần trong
   [mock-exam-resources.md](mock-exam-resources.md) để luyện thêm đề thật.
