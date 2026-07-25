# 11.6. Internationalization & Locale

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Localization · ⏱ ~35 phút

## Lý thuyết

- **Internationalization (i18n)**: thiết kế chương trình để dễ thích ứng đa ngôn ngữ/vùng miền
  (đưa text ra file properties, dùng formatter chuẩn).
- **Localization (l10n)**: thật sự hỗ trợ 1 locale cụ thể (dịch text, định dạng số/ngày đúng
  chuẩn vùng đó).

### Định dạng Locale

```java
Locale.getDefault();   // VD: en_US
```
Format: `ngôn ngữ` (bắt buộc, viết thường) + `_` + `QUỐC GIA` (tùy chọn, viết HOA).

```java
US       // SAI - thiếu ngôn ngữ
enUS     // SAI - thiếu dấu _
US_en    // SAI - đảo ngược thứ tự
EN       // SAI - ngôn ngữ phải viết thường
en       // ĐÚNG
en_US    // ĐÚNG
```

### 3 cách tạo Locale

```java
Locale.GERMAN;          // "de" - chỉ ngôn ngữ
Locale.GERMANY;          // "de_DE" - ngôn ngữ + quốc gia

new Locale("fr");           // "fr"
new Locale("hi", "IN");     // "hi_IN"

new Locale.Builder().setLanguage("en").setRegion("US").build();  // Builder pattern - thứ tự gọi tự do
```

### Đổi default locale (chỉ ảnh hưởng trong chương trình đang chạy)

```java
Locale.setDefault(new Locale("fr"));
```

### Định dạng số theo Locale

```java
NumberFormat.getInstance(Locale.US).format(266666);        // "266,666"
NumberFormat.getInstance(Locale.GERMANY).format(266666);    // "266.666"
NumberFormat.getCurrencyInstance().format(48);                // "$48.00" (en_US) hoặc "£48.00" (en_GB)
NumberFormat.getPercentInstance(Locale.US).format(0.802);      // "80%"
```

### `parse()` — chuyển String → Number, ném checked `ParseException`

```java
NumberFormat.getInstance(Locale.US).parse("40.45");      // 40.45 - dấu . là phần thập phân
NumberFormat.getInstance(Locale.FRANCE).parse("40.45");   // 40 - dấu . KHÔNG phải thập phân ở Pháp, dừng đọc sớm
```
`parse()` trả về `Number` (cần cast về `Double`/`Long` tùy trường hợp).

### `CompactNumberFormat` (mới ở kỳ thi SE17) — rút gọn số lớn

```java
NumberFormat.getCompactNumberInstance().format(7_123_456);          // "7M" (SHORT, mặc định)
NumberFormat.getCompactNumberInstance(Locale.getDefault(), Style.LONG).format(7_123_456);  // "7 million"
```
Quy tắc: xác định range (K/M/B/T) → lấy tối đa 3 chữ số đầu, làm tròn → thêm ký hiệu (SHORT: chữ
viết tắt; LONG: chữ đầy đủ).

### Định dạng ngày theo Locale

```java
DateTimeFormatter.ofLocalizedDate(FormatStyle.SHORT).withLocale(italy).format(dt);
// "20/10/22" - Ý dùng ngày/tháng/năm, khác Mỹ tháng/ngày/năm
```
4 `FormatStyle`: `SHORT`, `MEDIUM`, `LONG`, `FULL` — không cần nhớ chi tiết định dạng từng loại,
chỉ cần biết có 4 mức.

### `Locale.Category` — tách riêng DISPLAY và FORMAT

```java
Locale.setDefault(Category.DISPLAY, spain);   // chỉ đổi cách hiển thị TÊN locale
Locale.setDefault(Category.FORMAT, spain);     // chỉ đổi cách format SỐ/NGÀY
Locale.setDefault(spain);                       // đổi CẢ HAI cùng lúc
```

## Bài tập

1. Xác định locale hợp lệ/không hợp lệ: `vi`, `VI_vn`, `vi_VN`, `viVN`.
2. Viết đoạn in số `1234567` theo định dạng Mỹ và Đức, so sánh dấu phân cách.
3. `NumberFormat.getInstance(Locale.FRANCE).parse("1,234")` — kết quả gì? (gợi ý: Pháp dùng dấu
   phẩy khác Mỹ)
4. Format `9_800_000` bằng `CompactNumberFormat` kiểu `SHORT` — kết quả gần đúng là gì?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.text.NumberFormat;
import java.util.Locale;

public class LocaleDemo {
    public static void main(String[] args) {
        int amount = 3_200_000 / 12;
        System.out.println(NumberFormat.getInstance(Locale.US).format(amount));       // 266,666
        System.out.println(NumberFormat.getInstance(Locale.GERMANY).format(amount));   // 266.666
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Locale` hợp lệ cần định dạng như thế nào?

<details><summary>Đáp án</summary>

Ngôn ngữ **viết thường** (bắt buộc) + tùy chọn `_` + quốc gia **viết HOA** — ví dụ `en`, `en_US`.
</details>

**Q2.** `NumberFormat.parse()` khai báo checked exception nào?

<details><summary>Đáp án</summary>

`ParseException` — bắt buộc handle hoặc declare khi gọi.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
