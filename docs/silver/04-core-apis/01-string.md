# 4.1. Lớp String

> 🥈 Silver — Chương 4: Core APIs · Domain thi: Java Basics / Working With Java Data Types · ⏱ ~35 phút

## Lý thuyết

`String` là **immutable**, tạo được không cần `new`:
```java
String name = "Fluffy";               // literal, vào String Pool
String name2 = new String("Fluffy");  // luôn tạo object mới
```

### Nối chuỗi `+` — 3 quy tắc bắt buộc nhớ

1. Cả 2 toán hạng là số → `+` là **cộng số học**.
2. Có ít nhất 1 bên là `String` → `+` là **nối chuỗi**.
3. Evaluate **trái sang phải**.

```java
System.out.println(1 + 2 + "c");     // "3c"  (1+2 số học trước, rồi nối)
System.out.println("c" + 1 + 2);     // "c12" (nối trước, nên "1" "2" nối tiếp nhau dạng chuỗi)
System.out.println("c" + null);      // "cnull"
```

`+=` với `String` tương đương gọi lại `s = s + ...`.

### Index — đếm từ 0, nhưng length() đếm bình thường

| Method | Ý nghĩa | Ví dụ (`"animals"`) |
|---|---|---|
| `length()` | Số ký tự | `7` |
| `charAt(int)` | Ký tự tại index | `charAt(0)='a'`; `charAt(7)` → **exception** |
| `indexOf(...)` | Vị trí khớp đầu tiên, **không thấy trả -1** (không ném exception) | `indexOf("al")=4` |
| `substring(begin[, end])` | Cắt chuỗi, `end` là "dừng trước", không "bao gồm" | `substring(3)="mals"`, `substring(3,3)=""`, `substring(3,2)` → exception |
| `toUpperCase()`/`toLowerCase()` | Đổi hoa/thường | |
| `equals()` / `equalsIgnoreCase()` | So sánh **nội dung** | `"abc".equals("ABC")` → `false` |
| `startsWith`/`endsWith`/`contains` | Tìm chuỗi con | case-sensitive |
| `replace(old, new)` | Thay thế toàn bộ | trả `String` mới |
| `strip()`/`trim()` | Bỏ khoảng trắng 2 đầu | `strip()` hỗ trợ Unicode, `trim()` thì không |
| `isEmpty()` / `isBlank()` | Rỗng / rỗng hoặc toàn whitespace | `" ".isEmpty()=false`, `" ".isBlank()=true` |

### `substring` — method dễ sai nhất, nhớ mẹo: index nằm **giữa** các ký tự

```
 * a  n  i  m  a  l  s
0  1  2  3  4  5  6  7
```
`substring(begin, end)`: lấy ký tự từ mốc `begin` đến **ngay trước** mốc `end`.

### Format

```java
String.format("Hello %s, order %d", name, orderId);
"Hello %s, order %d".formatted(name, orderId);
```
Symbol hay dùng: `%s` (bất kỳ), `%d` (số nguyên), `%f` (số thực), `%n` (xuống dòng). Truyền sai
kiểu (`%d` cho `double`) → `IllegalFormatConversionException` lúc runtime, **không** phải lỗi
compile.

### Method chaining

`String` là immutable nên mỗi lần gọi method trả về **object mới**, biến gốc **không đổi**:
```java
String a = "abc";
String b = a.toUpperCase();          // b = "ABC", a vẫn "abc"
b = b.replace("B", "2").replace('C', '3');  // b = "A23"
```

## Bài tập

1. Tính output: `System.out.println(1 + 2 + "c" + 1 + 2);`
2. `"animals".substring(3, 8)` — compile được không, chạy có lỗi không? Giải thích.
3. Viết đoạn dùng method chaining biến `"  Hello World  "` thành `"hello_world"` (strip, lowercase,
   replace space bằng `_`).
4. `String s = "abc"; String t = s.concat("d");` — `s` có đổi giá trị không?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class StringDemo {
    public static void main(String[] args) {
        String name = "animals";
        System.out.println(name.substring(name.indexOf('m'))); // mals
        System.out.println(name.replace('a', 'A'));            // Animals
        System.out.println("  Hi  ".strip().toLowerCase());    // hi

        var result = "AniMaL   ".trim().toLowerCase().replace('a', 'A');
        System.out.println(result); // AnimAl
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `"animals".charAt(7)` — điều gì xảy ra?

<details><summary>Đáp án</summary>

Ném `StringIndexOutOfBoundsException` lúc runtime — `"animals"` chỉ có index 0-6 (7 ký tự).
</details>

**Q2.**
```java
int three = 3;
String four = "4";
System.out.println(1 + 2 + three + four);
```

<details><summary>Đáp án</summary>

`"64"`. Trái→phải: `1+2=3` (số), `3+three=6` (số), `6+four` → gặp `String` nên chuyển hẳn sang
nối chuỗi: `"6"+"4"="64"`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
