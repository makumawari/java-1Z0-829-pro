# 4.2. Lớp StringBuilder

> 🥈 Silver — Chương 4: Core APIs · Domain thi: Working With Java Data Types · ⏱ ~25 phút

## Lý thuyết

`StringBuilder` **mutable** — khác hẳn `String`. Nối chuỗi bằng `+=` trong vòng lặp tạo rất nhiều
object rác (`String` immutable), dùng `StringBuilder.append()` để tránh lãng phí:

```java
StringBuilder alpha = new StringBuilder();
for (char c = 'a'; c <= 'z'; c++) alpha.append(c);
```

### Chaining khác hẳn String — sửa trên CHÍNH object, trả về `this`

```java
StringBuilder a = new StringBuilder("abc");
StringBuilder b = a.append("de");     // a và b CÙNG trỏ 1 object, giờ = "abcde"
b = b.append("f").append("g");        // vẫn cùng object, giờ = "abcdefg"
System.out.println(a);                // abcdefg (a cũng đổi theo!)
```
Khác biệt cốt lõi so với String: String chaining tạo object mới mỗi bước, StringBuilder chaining
**sửa trực tiếp trên cùng 1 object**.

### 3 cách khởi tạo

```java
new StringBuilder();        // rỗng
new StringBuilder("abc");   // có sẵn nội dung
new StringBuilder(10);      // rỗng, dự trù capacity 10 (không phải length!)
```

### Method quan trọng

| Method | Ghi chú |
|---|---|
| `append(...)` | Rất nhiều overload (int, char, boolean, String...) |
| `insert(offset, value)` | Chèn tại vị trí `offset` — chèn nhiều lần làm index dịch chuyển, dễ nhầm |
| `delete(start, end)` | `end` vượt quá length → Java tự cắt đến hết, **không** lỗi |
| `deleteCharAt(index)` | index vượt quá → **exception** |
| `replace(start, end, str)` | Xoá đoạn `[start,end)` rồi chèn `str` vào |
| `reverse()` | Đảo ngược |
| `length()`, `charAt()`, `indexOf()`, `substring()` | Hoạt động giống hệt `String`, nhưng `substring()` trả về `String` (không phải `StringBuilder`) nên **không** làm thay đổi object gốc |

```java
var sb = new StringBuilder("abcdef");
sb.delete(1, 100);      // "a" - end vượt quá length vẫn OK, cắt tới hết
sb.deleteCharAt(5);     // exception nếu index vượt length hiện tại

var b2 = new StringBuilder("pigeon dirty");
b2.replace(3, 6, "sty"); // "pigsty dirty"
```

## Bài tập

1. Dự đoán output:
   ```java
   var sb = new StringBuilder("animals");
   String sub = sb.substring(sb.indexOf("a"), sb.indexOf("al"));
   System.out.println(sub + " " + sb);
   ```
2. Viết đoạn dùng `StringBuilder` nối 100 số nguyên `0..99` thành 1 chuỗi cách nhau dấu phẩy.
3. `sb.delete(1, 100)` trên chuỗi dài 6 ký tự có lỗi không? Còn `sb.deleteCharAt(100)`?
4. Giải thích tại sao đoạn sau in ra `"abcdefg"` cho **cả 2** biến `a` và `b`:
   ```java
   StringBuilder a = new StringBuilder("abc");
   StringBuilder b = a.append("defg");
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class StringBuilderDemo {
    public static void main(String[] args) {
        var sb = new StringBuilder("animals");
        sb.insert(7, "-").insert(0, "-").insert(4, "-");
        System.out.println(sb); // -ani-mals-

        var builder = new StringBuilder("pigeon dirty");
        builder.replace(3, 6, "sty");
        System.out.println(builder); // pigsty dirty

        System.out.println(new StringBuilder("ABC").reverse()); // CBA
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `StringBuilder` có phải immutable như `String` không?

<details><summary>Đáp án</summary>

Không. `StringBuilder` mutable — mọi method thay đổi (`append`, `insert`, `delete`, `replace`,
`reverse`) đều sửa trực tiếp trên object hiện có và trả về reference tới chính nó (`this`).
</details>

**Q2.**
```java
var sb = new StringBuilder("abc");
String s = sb.append("d").toString();
sb.append("e");
System.out.println(s);
```

<details><summary>Đáp án</summary>

`"abcd"`. `toString()` chụp lại nội dung tại thời điểm gọi thành 1 `String` **độc lập, bất biến**
— các thay đổi sau đó lên `sb` (`append("e")`) không ảnh hưởng tới `s`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
