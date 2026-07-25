# 11.7. Resource Bundle & Properties

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Localization · ⏱ ~35 phút

## Lý thuyết

Resource bundle chứa cặp key/value theo từng locale, thường lưu trong file `.properties`.

```
Zoo_en.properties       Zoo_fr.properties
hello=Hello              hello=Bonjour
open=The zoo is open      open=Le zoo est ouvert
```

```java
ResourceBundle rb = ResourceBundle.getBundle("Zoo", locale);
rb.getString("hello");
rb.keySet();   // duyệt hết key
```

### 2 factory method

```java
ResourceBundle.getBundle("name");           // dùng default locale
ResourceBundle.getBundle("name", locale);    // chỉ định locale
```

### Thứ tự Java tìm file bundle — BẢNG BẮT BUỘC THUỘC (6 bước)

Với request locale `fr_FR`, default locale `en_US`:

| Bước | File tìm | Lý do |
|---|---|---|
| 1 | `Zoo_fr_FR.properties` | Locale yêu cầu, đủ ngôn ngữ+quốc gia |
| 2 | `Zoo_fr.properties` | Locale yêu cầu, chỉ ngôn ngữ |
| 3 | `Zoo_en_US.properties` | Default locale, đủ |
| 4 | `Zoo_en.properties` | Default locale, chỉ ngôn ngữ |
| 5 | `Zoo.properties` | Bundle mặc định, không locale |
| 6 | Ném `MissingResourceException` | Không tìm thấy gì |

**Ghi nhớ ngắn gọn**: locale yêu cầu (đủ→ngôn ngữ) → default locale (đủ→ngôn ngữ) → bundle gốc.

### QUAN TRỌNG: một khi đã chọn được bundle "gốc" (match nhất), CHỈ tìm key theo nhánh đó lên tới `Zoo.properties`, KHÔNG quay lại nhánh default locale khác

```
Zoo.properties:        name=Vancouver Zoo
Zoo_en.properties:      hello=Hello, open=is open
Zoo_en_US.properties:    name=The Zoo
Zoo_en_CA.properties:     visitors=Canada visitors
```
Request `en_CA`, default `en_US`:
```java
ResourceBundle rb = ResourceBundle.getBundle("Zoo", new Locale("en", "CA"));
rb.getString("hello");     // "Hello" - lấy từ Zoo_en.properties (Zoo_en_CA không có key này)
rb.getString("name");       // "Vancouver Zoo" - PHẢI đi tới tận Zoo.properties
                              // KHÔNG dùng Zoo_en_US.properties dù đó là default locale!
rb.getString("visitors");    // "Canada visitors" - có sẵn ở Zoo_en_CA.properties
```
Vì bundle "gốc" đã chốt là nhánh `en_CA → en → (default)`, nên `Zoo_en_US.properties` **không
bao giờ** được dùng ở đây — `en_US` chỉ được xét ở bước tìm bundle gốc ban đầu, không phải khi
tìm key.

### `MessageFormat` — chèn tham số vào chuỗi resource bundle

```
helloByName=Hello, {0} and {1}
```
```java
String format = rb.getString("helloByName");
MessageFormat.format(format, "Tammy", "Henry");   // "Hello, Tammy and Henry"
```

### `Properties` class — giống `HashMap<String,String>`, có default value tiện lợi

```java
var props = new Properties();
props.setProperty("name", "Our zoo");
props.getProperty("missing");           // null
props.getProperty("missing", "N/A");     // "N/A" - có default
props.get("open", "fallback");             // DOES NOT COMPILE - get() không có overload 2 tham số, chỉ getProperty() mới có
```

## Bài tập

1. Với default locale `hi`, request locale `en` — Java tìm tối đa mấy file? Liệt kê theo thứ tự.
2. Viết `Zoo_vi.properties` và `Zoo.properties`, chương trình đọc key không có ở `Zoo_vi` nhưng có
   ở `Zoo` — dự đoán kết quả.
3. Giải thích vì sao `Zoo_en_US.properties` không được dùng trong ví dụ `en_CA` ở phần lý thuyết.
4. Viết message có 2 tham số bằng `MessageFormat`, test với 2 giá trị bất kỳ.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class ResourceBundleDemo {
    public static void main(String[] args) {
        var us = new Locale("en", "US");
        ResourceBundle rb = ResourceBundle.getBundle("Zoo", us);
        System.out.println(rb.getString("hello") + ", " + rb.getString("open"));

        rb.keySet().forEach(k -> System.out.println(k + ": " + rb.getString(k)));
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Key không tồn tại trong bất kỳ file bundle nào (kể cả bundle mặc định) — điều gì xảy ra?

<details><summary>Đáp án</summary>

Ném `MissingResourceException` lúc runtime.
</details>

**Q2.** Khi đã xác định bundle "gốc" khớp nhất, việc tìm key tiếp theo có quay về nhánh default
locale khác không?

<details><summary>Đáp án</summary>

**Không.** Chỉ đi lên theo đúng nhánh của bundle gốc đã chọn (bớt dần quốc gia → ngôn ngữ → bundle
không locale), không bao giờ nhảy sang nhánh default locale khác giữa chừng.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
