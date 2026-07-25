# 2.2. Toán tử một ngôi (Unary Operators)

> 🥈 Silver — Chương 2: Operators · Domain thi: Using Operators and Decision Constructs · ⏱ ~20 phút

## Lý thuyết

| Toán tử | Ví dụ | Mô tả |
|---|---|---|
| Logical complement | `!a` | Đảo giá trị `boolean` |
| Bitwise complement | `~b` | Đảo hết bit 0↔1 (chỉ áp dụng kiểu nguyên) |
| Plus | `+c` | Số dương (Java mặc định số đã là dương) |
| Negation | `-d` | Đảo dấu |
| Increment | `++e`, `f++` | Tăng 1 |
| Decrement | `--f`, `h--` | Giảm 1 |
| Cast | `(String)i` | Ép kiểu (học kỹ ở bài "Gán giá trị") |

### `!` chỉ dùng cho `boolean`, KHÔNG trộn với số — bẫy kinh điển

```java
int pelican = !5;          // DOES NOT COMPILE
boolean penguin = -true;    // DOES NOT COMPILE
boolean peacock = !0;       // DOES NOT COMPILE
```
Khác nhiều ngôn ngữ khác, **Java: `1` và `true` không liên quan gì nhau**, `0` và `false` cũng vậy.

### Bitwise complement `~`

Mẹo tính nhanh không cần đổi nhị phân: **nhân -1 rồi trừ 1**.
```java
int value = 3;
int complement = ~value;        // -4
System.out.println(-1 * value - 1);       // -4 (đúng bằng complement)
```

### Pre vs Post increment/decrement — điểm hay ra thi nhất chương này

| Toán tử | Trả về |
|---|---|
| `++w` (pre) | Giá trị **mới** (sau khi tăng) |
| `w++` (post) | Giá trị **cũ** (trước khi tăng) |

```java
int parkAttendance = 0;
System.out.println(++parkAttendance);   // 1 (tăng trước, in giá trị mới)
System.out.println(parkAttendance--);   // 1 (in giá trị cũ, RỒI mới giảm)
System.out.println(parkAttendance);     // 0
```

Chú ý dấu ngoặc khi phủ định 2 lần: `-(-x)` khác hoàn toàn `--x` (decrement).

## Bài tập

1. Dự đoán output:
   ```java
   int a = 5;
   System.out.println(a++);
   System.out.println(a);
   System.out.println(++a);
   System.out.println(a);
   ```
2. Tính `~7` bằng công thức "nhân -1 trừ 1" (không tra bit).
3. Dòng nào sau đây **không compile**? Sửa lại cho đúng.
   ```java
   boolean x = !1;
   boolean y = !(1 == 1);
   int z = -true ? 1 : 0;
   ```
4. `double d = 5.0; d = -(-d);` — giá trị cuối của `d` là gì? Nếu viết `d = --d;` thì sao (giả
   sử `d` là `int`)?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class UnaryDemo {
    public static void main(String[] args) {
        int value = 3;
        System.out.println(~value); // -4

        int parkAttendance = 0;
        System.out.println(++parkAttendance); // 1
        System.out.println(parkAttendance--); // 1
        System.out.println(parkAttendance);   // 0
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
int x = 10;
int y = x++ + ++x;
```
`y` bằng bao nhiêu?

<details><summary>Đáp án</summary>

`22`. `x++` trả về `10` (x thành 11), `++x` trả về `12` (x thành 12) → `10 + 12 = 22`.
</details>

**Q2.** `boolean b = !0;` compile được không?

<details><summary>Đáp án</summary>

Không. `!` chỉ áp dụng cho `boolean`, `0` là `int` — không có liên hệ ngầm định như một số ngôn
ngữ khác.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
