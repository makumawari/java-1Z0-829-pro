# 4.6. Date & Time API (java.time)

> 🥈 Silver — Chương 4: Core APIs · Domain thi: Working With Java Data Types · ⏱ ~40 phút

## Lý thuyết

4 lớp chính trong `java.time`:

| Lớp | Chứa gì | Ví dụ |
|---|---|---|
| `LocalDate` | Chỉ ngày | Sinh nhật |
| `LocalTime` | Chỉ giờ | Nửa đêm |
| `LocalDateTime` | Ngày + giờ | Giao thừa |
| `ZonedDateTime` | Ngày + giờ + múi giờ | Cuộc họp 9AM EST |

### Tạo instance — luôn qua static factory method, KHÔNG dùng `new`

```java
var date1 = LocalDate.of(2022, Month.JANUARY, 20);
var date2 = LocalDate.of(2022, 1, 20);       // tháng đếm từ 1, KHÔNG phải từ 0!
var time1 = LocalTime.of(6, 15);              // giờ, phút [, giây [, nano]]
var dateTime = LocalDateTime.of(date1, time1);

var zone = ZoneId.of("US/Eastern");
var zoned = ZonedDateTime.of(dateTime, zone);

var bad = new LocalDate();          // DOES NOT COMPILE - constructor là private
var invalid = LocalDate.of(2022, 1, 32);  // biên dịch OK, RUNTIME: DateTimeException
```

### Thêm/bớt — luôn immutable, phải gán lại

```java
var date = LocalDate.of(2022, 1, 20);
date.plusDays(2);              // KHÔNG đổi date! Kết quả bị bỏ (bẫy hay gặp nhất chương)
date = date.plusDays(2);       // ĐÚNG - phải gán lại
```

### Method nào dùng được cho type nào — bảng bắt buộc nhớ

| Method | LocalDate | LocalTime | LocalDateTime / ZonedDateTime |
|---|---|---|---|
| `plusYears/Months/Weeks/Days` | ✅ | ❌ | ✅ |
| `plusHours/Minutes/Seconds/Nanos` | ❌ | ✅ | ✅ |

```java
LocalDate d = LocalDate.of(2024, 1, 20);
d = d.plusMinutes(1);   // DOES NOT COMPILE - LocalDate không có time
```

### Period vs Duration

| | Dùng cho | Ví dụ tạo | Định dạng in |
|---|---|---|---|
| `Period` | Đơn vị ngày trở lên (năm/tháng/tuần/ngày) | `Period.ofDays(2)`, `Period.of(1,2,3)` | `P1Y2M3D` |
| `Duration` | Đơn vị giờ trở xuống (giờ/phút/giây/nano) | `Duration.ofHours(6)`, `Duration.of(1, ChronoUnit.DAYS)` | `PT6H` |

| Đối tượng | Dùng `Period`? | Dùng `Duration`? |
|---|---|---|
| `LocalDate` | ✅ | ❌ |
| `LocalTime` | ❌ | ✅ |
| `LocalDateTime` / `ZonedDateTime` | ✅ | ✅ |

**Không chain được các factory method của `Period`** — mỗi lời gọi `Period.ofX()` là 1 method
`static` **độc lập**, gọi sau sẽ **ghi đè hoàn toàn** kết quả trước, không cộng dồn:
```java
var wrong = Period.ofYears(1).ofWeeks(1);  // chỉ còn "mỗi tuần", KHÔNG phải "1 năm + 1 tuần"!
var right = Period.of(1, 0, 7);             // đúng ý: 1 năm và 7 ngày
```

### Instant — 1 thời điểm cụ thể theo GMT

```java
var now = Instant.now();
var duration = Duration.between(now, Instant.now());

var zonedDateTime = ZonedDateTime.of(date, time, zone);
var instant = zonedDateTime.toInstant();   // OK - có zone nên convert được
// LocalDateTime.toInstant() KHÔNG tồn tại - LocalDateTime không có time zone
```

### Daylight Saving Time (chỉ cần biết quy tắc Mỹ, đề thi Nhật vẫn theo chuẩn US)

- Tháng 3: đồng hồ **nhảy tới** — `1:59 AM → 3:00 AM` (không tồn tại `2:xx AM` hôm đó).
- Tháng 11: đồng hồ **lùi lại** — giờ `1:00-1:59 AM` xảy ra **2 lần**.

## Bài tập

1. `LocalDate d = LocalDate.of(2024, 2, 29); d = d.plusYears(1);` — kết quả là ngày nào? (2025
   không phải năm nhuận)
2. Giải thích tại sao đoạn sau không compile:
   ```java
   LocalTime t = LocalTime.of(10, 0);
   t = t.plusDays(1);
   ```
3. `Period.of(0, 3, 0)` in ra chuỗi gì khi `System.out.println`?
4. Viết đoạn code tính khoảng cách (bằng phút) giữa `LocalTime.of(9, 0)` và `LocalTime.of(17, 30)`
   bằng `ChronoUnit`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.time.*;
import java.time.temporal.ChronoUnit;

public class DateTimeDemo {
    public static void main(String[] args) {
        var date = LocalDate.of(2022, Month.JANUARY, 20);
        date = date.plusMonths(1).plusYears(5); // gán lại vì immutable
        System.out.println(date); // 2027-02-20

        var start = LocalTime.of(9, 0);
        var end = LocalTime.of(17, 30);
        System.out.println(ChronoUnit.MINUTES.between(start, end)); // 510

        var period = Period.of(1, 2, 3);
        System.out.println(period); // P1Y2M3D
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
LocalDate date = LocalDate.of(2024, 1, 20);
date.plusDays(10);
System.out.println(date);
```
In ra gì?

<details><summary>Đáp án</summary>

`2024-01-20` (không đổi!). Kết quả `plusDays(10)` bị bỏ qua vì không gán lại — `LocalDate` là
immutable, đây là bẫy phổ biến nhất của chương này.
</details>

**Q2.** `Period` dùng được với `LocalTime` không?

<details><summary>Đáp án</summary>

Không. `Period` chỉ dùng với đối tượng có thành phần **ngày** (`LocalDate`, `LocalDateTime`,
`ZonedDateTime`); `LocalTime` không có ngày nên phải dùng `Duration`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
