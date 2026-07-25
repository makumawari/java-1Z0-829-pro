# 1.7. Khai báo biến (Identifiers)

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Working With Java Data Types · ⏱ ~15 phút

## Lý thuyết

### 4 quy tắc identifier hợp lệ

1. Bắt đầu bằng chữ cái, ký hiệu tiền tệ (`$`, `¥`, `€`...), hoặc `_`.
2. Có thể chứa số nhưng **không được bắt đầu** bằng số.
3. Dấu gạch dưới đơn `_` **một mình** không phải identifier hợp lệ.
4. Không được trùng **reserved word** (`class`, `for`, `public`...) — Java phân biệt hoa/thường
   nên `Class` vẫn hợp lệ (nhưng đừng làm vậy).

```java
long okidentifier;
float $OK2Identifier;
boolean _alsoOK1d3ntifi3r;
char __SStillOkbutKnotsonice$;

int 3DPointClass;       // SAI - bắt đầu bằng số
byte hollywood@vine;    // SAI - @ không hợp lệ
double public;          // SAI - reserved word
short _;                // SAI - underscore đơn
```

`true`, `false`, `null` là literal, cũng **không** dùng làm tên biến được dù không nằm trong
bảng reserved word.

### Khai báo nhiều biến trên 1 dòng

```java
String s1, s2;              // 2 biến, chưa khởi tạo
String s3 = "yes", s4 = "no"; // 2 biến, đã khởi tạo
int i1, i2, i3 = 0;          // chỉ i3 được khởi tạo! i1, i2 chưa có giá trị
```

Bẫy hay gặp: **mỗi phần tách bởi dấu phẩy là một khai báo riêng** — khởi tạo chỉ áp dụng cho
đúng biến đứng ngay trước dấu `=`.

```java
int num, String value;   // DOES NOT COMPILE - phải cùng 1 kiểu
double d1, double d2;     // DOES NOT COMPILE - không lặp lại từ khoá kiểu
int i1; int i2;           // OK - đây là 2 câu lệnh riêng trên cùng 1 dòng
int i3; i4;                // DOES NOT COMPILE - i4 thiếu khai báo kiểu
```

## Bài tập

1. Xác định identifier nào **hợp lệ**:
   ```java
   a) int 2ndPlace;
   b) int _2ndPlace;
   c) int second_place;
   d) int class;
   e) int Class;
   ```
2. Dòng `int a, b = 5, c;` khai báo bao nhiêu biến? Biến nào được khởi tạo?
3. Giải thích vì sao dòng sau không compile: `float f1, double d1;`
4. Viết lại các "khai báo lỗi" ở phần Lý thuyết thành các câu lệnh hợp lệ tương đương.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class IdentifierDemo {
    public static void main(String[] args) {
        int a, b = 5, c;   // a, c chưa khởi tạo; b = 5
        a = 1;
        c = 2;
        System.out.println(a + " " + b + " " + c);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Bao nhiêu biến được **khởi tạo** trong dòng `int x, y = 1, z;`?

<details><summary>Đáp án</summary>

Chỉ **1** (`y`). `x` và `z` được khai báo nhưng chưa có giá trị.
</details>

**Q2.** `int _ = 5;` có compile không?

<details><summary>Đáp án</summary>

Không. Dấu gạch dưới đơn `_` một mình không được phép làm identifier (từ Java 9 trở đi, trước đó
chỉ là cảnh báo).
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
