# 📝 Tổng hợp bộ đề mock thi Java Silver / Gold (Nhật Bản)

> Tài liệu chính thức từ Oracle **không công khai đề thi cũ** cho Java Silver/Gold, nên cộng
> đồng Nhật chủ yếu ôn qua sách "黒本" (kurohon - sách bìa đen nổi tiếng) và các site luyện đề
> dưới đây. Mỗi chương trong `silver/` và `gold/` đều có mục **"Đề mock liên quan"** trỏ ngược
> về đúng nhóm tài nguyên phù hợp với chủ đề đó.

## Kỳ thi hiện hành (mốc để ôn theo)

| Cấp | Tên kỳ thi | Mã thi | Số câu | Điểm đậu | Thời gian |
|---|---|---|---|---|---|
| 🥈 Silver | Java SE 11 Programmer I | **1Z0-815** | ~80 | ~63-68% | 180 phút |
| 🥇 Gold | Java SE 11 Programmer II | **1Z0-816** | ~50 | ~68% | 150 phút |

> Từ Java SE 17 trở đi Oracle gộp lại thành 1 kỳ duy nhất (1Z0-829, không chia Silver/Gold),
> nhưng thị trường Nhật hiện tại (và phần lớn công ty tuyển dụng) vẫn ưu tiên lộ trình
> **Silver → Gold trên nền Java SE 11**, vì đây là combo có nhiều tài liệu/đề luyện tiếng Nhật
> nhất. Repo này bám theo lộ trình đó.

## 🆓 Đề luyện miễn phí

### Silver (1Z0-815)

| Nguồn | Ghi chú |
|---|---|
| [TECH PROjin – Java Silver 練習問題](https://tech.pjin.jp/?s=Java+Silver+%E7%B7%B4%E7%BF%92%E5%95%8F%E9%A1%8C) | ~187 câu miễn phí, mỗi bài viết là 1 câu kèm giải thích chi tiết, tốt để luyện từng chủ đề nhỏ |
| [サキトの花 – 1Z0-815 問題集 (125 câu/8 phân vùng)](https://sakitoo.com/java-se-silver-mondaishu-1z0-815/) | Chia đúng 8 domain thi chính thức, tiện đối chiếu với roadmap chương trong repo này |
| [とけとけ (toke-computer.club) – Java Silver 練習問題](https://www.toke-computer.club/javaSilver/index.html) | Web quiz tương tác, chấm điểm ngay |
| [自走Java – Java Silver 過去問がない？模擬試験の活用法](https://loglog.xyz/java/java-silver-practice-mocktest) | Bài hướng dẫn cách ôn Silver khi không có đề thi thật, tổng hợp thêm nguồn khác |
| [kitamuraDev/javasilver-strategy (GitHub)](https://github.com/kitamuraDev/javasilver-strategy) | Bộ code mẫu minh hoạ từng bẫy thi Silver, đọc song song với code mẫu trong repo này |
| [Ping-t – 最強WEB問題集](https://ping-t.com/) | Nền tảng luyện thi IT lớn nhất Nhật (Oracle Master, CCNA, LPIC...); có gói câu hỏi Java, một phần miễn phí sau khi đăng ký tài khoản — kiểm tra course list hiện tại trên site vì hay cập nhật |

### Gold (1Z0-816)

| Nguồn | Ghi chú |
|---|---|
| [Oracle Univ – 模擬問題で学ぶ Oracle Certified Java Programmer, Gold SE 11](https://go.oracle.com/LP=135811) | Hội thảo online **miễn phí chính chủ Oracle**, đăng ký để xem câu hỏi mẫu sát format thi thật nhất |
| [Qiita – 【Java Gold】(1Z0-816-JPN) 合格体験記](https://qiita.com/tt8811/items/9f90f36a53cc0527ded0) | Kinh nghiệm thi thật + link tài nguyên ôn tập được người đã đậu tổng hợp |
| [Dim雑記 – Java Gold 合格体験記 (3 tháng ôn)](https://dimzakki.com/qualification-javagold-se11/) | Lộ trình ôn 3 tháng, hữu ích để đối chiếu tốc độ học với roadmap repo này |

## 📕 Sách luyện đề (trả phí, phổ biến nhất tại Nhật)

| Sách | Mã thi | Ghi chú |
|---|---|---|
| 徹底攻略 Java SE 11 **Silver** 問題集 [1Z0-815] 対応 (志賀澄人, 通称"黒本") | 1Z0-815 | Sách luyện đề tiêu chuẩn, gần sát đề thi thật nhất hiện có |
| 徹底攻略 Java SE 11 **Gold** 問題集 [1Z0-816] 対応 (志賀澄人) | 1Z0-816 | Bản Gold của bộ "黒本" |
| オラクル認定資格教科書 Javaプログラマ Gold SE11 (翔泳社) | 1Z0-816 | Có bài tập cuối mỗi chương + 1 đề mock online đính kèm |

## Cách dùng phối hợp với repo này

1. Học lý thuyết + làm "Bài tập" + đọc code mẫu (toggle) trong từng bài của `silver/` hoặc `gold/`.
2. Làm mục **"Câu hỏi ôn tập nhanh"** cuối mỗi bài (câu hỏi gốc, tự soạn theo đúng dạng bẫy hay
   gặp — không sao chép từ sách/site nào ở trên).
3. Khi xong hết 1 chương, mở đúng nguồn tương ứng ở bảng trên để làm thêm đề thật, kiểm tra lại
   điểm còn yếu trước khi qua chương tiếp theo.
4. Trước ngày thi ít nhất 1 tuần: làm full mock timed (đúng số câu + thời gian ở bảng "Kỳ thi
   hiện hành") từ Ping-t hoặc sách 黒本 để quen áp lực thời gian thật.

> ⚠️ Lưu ý bản quyền: repo này **không sao chép nguyên văn** câu hỏi từ bất kỳ sách hay site trả
> phí nào ở trên. Các câu "Câu hỏi ôn tập nhanh" trong từng bài là do tự soạn dựa theo dạng bẫy
> phổ biến của exam objective tương ứng.
