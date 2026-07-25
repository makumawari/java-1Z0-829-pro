# 11.5. Định dạng số & ngày tháng (DecimalFormat, DateTimeFormatter)

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Localization · ⏱ ~35 phút

## Lý thuyết

### DecimalFormat — 2 ký hiệu bắt buộc thuộc

| Ký hiệu | Ý nghĩa |
|---|---|
| `#` | Bỏ qua vị trí nếu không có chữ số |
| `0` | Điền `0` vào vị trí nếu không có chữ số |

```java
double d = 1234.567;
new DecimalFormat("###,###,###.0").format(d);       // "1,234.6"
new DecimalFormat("000,000,000.00000").format(d);   // "000,001,234.56700"
new DecimalFormat("Balance $#,###,###.##").format(d); // "Balance $1,234.57"
```

### DateTimeFormatter — dùng sẵn hoặc custom pattern

```java
date.format(DateTimeFormatter.ISO_LOCAL_DATE);      // 2022-10-20
dt.format(DateTimeFormatter.ofPattern("MMMM dd, yyyy 'at' hh:mm"));  // October 20, 2022 at 11:12
```

### Symbol thường gặp — bảng bắt buộc thuộc

| Symbol | Ý nghĩa | Ví dụ |
|---|---|---|
| `y` | Năm | 22, 2022 |
| `M` | Tháng | 1, 01, Jan, January |
| `d` | Ngày | 5, 05 |
| `h` | Giờ | 9, 09 |
| `m` | Phút | 45 |
| `s` | Giây | 52 |
| `a` | AM/PM | AM, PM |
| `z` | Tên múi giờ | EST |
| `Z` | Offset múi giờ | -0400 |

Số lượng ký tự lặp lại quyết định độ dài hiển thị: `M`=1 (1), `MM`=2 (01), `MMM`=viết tắt (Jul),
`MMMM`=đầy đủ (July). **Phân biệt hoa/thường tuyệt đối**: `m` (phút) ≠ `M` (tháng).

### Kiểu dữ liệu nào hỗ trợ symbol nào — BẪY HAY RA THI

| Symbol | `LocalDate` | `LocalTime` | `LocalDateTime` | `ZonedDateTime` |
|---|---|---|---|---|
| `y`,`M`,`d` | ✅ | ❌ | ✅ | ✅ |
| `h`,`m`,`s`,`a` | ❌ | ✅ | ✅ | ✅ |
| `z`,`Z` | ❌ | ❌ | ❌ | ✅ |

```java
date.format(DateTimeFormatter.ofPattern("hh:mm"));   // DateTimeException - LocalDate không có giờ
dt.format(DateTimeFormatter.ofPattern("h:mm z"));     // DateTimeException - LocalDateTime không có time zone
```

### Escape text — dùng dấu nháy đơn `'...'`

```java
DateTimeFormatter.ofPattern("MMMM dd, yyyy 'at' hh:mm");   // "at" là text literal, không phải symbol
DateTimeFormatter.ofPattern("The time is hh:mm");            // lỗi runtime - 'T' bị hiểu nhầm là symbol
DateTimeFormatter.ofPattern("'Time is: hh:mm: ");             // lỗi - thiếu dấu nháy đóng escape
```
Muốn in dấu nháy đơn thật sự trong output: dùng **2 dấu nháy đơn liên tiếp** `''`.

## Bài tập

1. Format `1234567.891` bằng `DecimalFormat("#,###.##")` — kết quả gì?
2. Viết `DateTimeFormatter.ofPattern` in ngày dạng `"dd-MM-yyyy"`.
3. `LocalTime.of(10,30).format(DateTimeFormatter.ofPattern("yyyy-MM-dd"))` — chạy có lỗi không, lỗi gì?
4. Escape text `"Report: "` trong pattern chứa symbol ngày giờ — viết đúng cú pháp.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.text.DecimalFormat;
import java.time.*;
import java.time.format.DateTimeFormatter;

public class FormattingDemo {
    public static void main(String[] args) {
        System.out.println(new DecimalFormat("#,###.##").format(1234567.891)); // 1,234,567.89

        var dt = LocalDateTime.of(2022, Month.OCTOBER, 20, 6, 15, 30);
        var f = DateTimeFormatter.ofPattern("MMMM dd, yyyy 'at' hh:mm");
        System.out.println(dt.format(f)); // October 20, 2022 at 06:15
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `LocalDate` có format được với symbol `z` (time zone) không?

<details><summary>Đáp án</summary>

Không. Chỉ `ZonedDateTime` hỗ trợ `z`/`Z` — dùng với `LocalDate` ném `DateTimeException` lúc
runtime.
</details>

**Q2.** Cách viết text literal (VD chữ "at") trong `DateTimeFormatter` pattern?

<details><summary>Đáp án</summary>

Bọc trong cặp dấu nháy đơn: `'at'`. Muốn in chính dấu nháy đơn, dùng `''`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
