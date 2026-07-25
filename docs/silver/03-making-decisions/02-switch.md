# 3.2. switch Statement & switch Expression

> 🥈 Silver — Chương 3: Making Decisions · Domain thi: Using Operators and Decision Constructs · ⏱ ~35 phút

## Lý thuyết

### switch statement truyền thống

```java
switch (day) {
    case 0: System.out.print("Sunday"); break;
    case 1: System.out.print("Monday"); break;
    default: System.out.print("Invalid"); break;
}
```

**`break` là tùy chọn**, nhưng thiếu nó code sẽ **rơi tự do (fall-through)** qua các case tiếp
theo — kể cả `default` nếu nó không nằm cuối:

```java
switch(month) {           // gọi với month = 2
    case 1, 2, 3: System.out.print("Winter");
    case 4, 5, 6: System.out.print("Spring");
    default: System.out.print("Unknown");
    case 7, 8, 9: System.out.print("Summer");
    case 10, 11, 12: System.out.print("Fall");
}
// In ra: WinterSpringUnknownSummerFall (chạy tuốt mọi nhánh sau khi khớp!)
```

Từ Java 14, gộp nhiều giá trị bằng dấu phẩy: `case 1, 2, 3:`.

### Kiểu dữ liệu hợp lệ cho switch

`int`/`Integer`, `byte`/`Byte`, `short`/`Short`, `char`/`Character`, `String`, `enum`, `var` (nếu
suy ra 1 trong các kiểu trên). **KHÔNG** hỗ trợ `boolean`, `long`, `float`, `double` (và wrapper
tương ứng).

### Giá trị case hợp lệ

Phải là **hằng số biết trước lúc compile**: literal, hằng `enum`, hoặc biến `final` được gán
literal ngay lúc khai báo. **Không** được dùng biến thường hay lời gọi method:

```java
final int getCookies() { return 4; }
final int bananas = 1;    // OK dùng làm case
int apples = 2;            // KHÔNG final -> case apples: DOES NOT COMPILE
final int cookies = getCookies();  // final nhưng gán từ method -> case cookies: DOES NOT COMPILE
case 3 * 5:                // OK - biểu thức hằng, compiler tính được lúc compile
```

### switch expression (Java 14+) — gọn hơn, trả về giá trị

```java
var result = switch (day) {
    case 0 -> "Sunday";
    case 1 -> "Monday";
    default -> "Invalid";
};
```

3 quy tắc bắt buộc:

1. Mọi nhánh (không ném exception) phải trả về **kiểu tương thích nhau**.
2. Nếu switch expression trả giá trị, nhánh dạng block `{}` phải dùng `yield` (giống `return`).
3. **Bắt buộc có `default`**, trừ khi: (a) switch không trả giá trị, hoặc (b) dùng `enum` và đã
   liệt kê **đủ tất cả** giá trị enum.

```java
int size = switch (measurement) {
    case 5 -> 1;
    case 10 -> (short) 2;   // OK - short tự widen lên int
    default -> 5;
    case 20 -> "3";          // DOES NOT COMPILE - String không gán được cho int
};
```

Case dạng **block** cần `yield`; case dạng **expression** thì không, và **dấu `;` đặt sai chỗ**
là bẫy hay gặp:
```java
var name = switch (fish) {
    case 1 -> "Goldfish";              // expression: có ; cuối dòng
    case 2 -> { yield "Trout"; }       // block: yield có ;, nhưng SAU dấu } không có ;
    default -> "Swordfish";
};   // ; bắt buộc cuối switch expression khi gán cho biến
```

Với `enum` liệt kê đủ giá trị thì không bắt buộc `default` — nhưng **nên thêm** để tránh vỡ code
khi enum có thêm giá trị mới sau này.

## Bài tập

1. Viết `switch` expression trả về tên mùa (`"Winter"/"Spring"/"Summer"/"Fall"`) từ tháng `1-12`.
2. Cho đoạn switch statement thiếu `break` sau, dự đoán output khi gọi với `x = 1`:
   ```java
   switch (x) {
       case 1: System.out.print("A");
       case 2: System.out.print("B"); break;
       case 3: System.out.print("C");
   }
   ```
3. Dòng nào trong case values sau **không compile**? Vì sao?
   ```java
   int a = 5;
   final int b = 5;
   switch (a) {
       case b: break;
       case a: break;
       case 2 + 3: break;
   }
   ```
4. Giải thích vì sao switch expression trả giá trị nhưng dựa trên biến `int` **bắt buộc** phải có
   nhánh `default`, còn dựa trên `enum` (liệt kê đủ) thì không.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class SwitchDemo {
    enum Season { WINTER, SPRING, SUMMER, FALL }

    static String getWeather(Season value) {
        return switch (value) {
            case WINTER -> "Cold";
            case SPRING -> "Rainy";
            case SUMMER -> "Hot";
            case FALL -> "Warm";
            // không cần default vì đã liệt kê đủ 4 giá trị enum
        };
    }

    public static void main(String[] args) {
        System.out.println(getWeather(Season.SUMMER)); // Hot

        int fish = 3, length = 12;
        var name = switch (fish) {
            case 1 -> "Goldfish";
            case 2 -> { yield "Trout"; }
            case 3 -> {
                if (length > 10) yield "Blobfish";
                else yield "Green";
            }
            default -> "Swordfish";
        };
        System.out.println(name); // Blobfish
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
int x = 2;
switch (x) {
    case 1: System.out.print("A");
    case 2: System.out.print("B");
    case 3: System.out.print("C"); break;
    case 4: System.out.print("D");
}
```
In ra gì?

<details><summary>Đáp án</summary>

`BC`. Khớp `case 2`, chạy tiếp `case 3` (fall-through) rồi gặp `break` dừng lại — `case 1` và
`case 4` không chạy vì không khớp và không nằm trên đường fall-through.
</details>

**Q2.**
```java
String s = switch (1) {
    case 1 -> "one";
    case 2 -> "two";
};
```
Compile được không?

<details><summary>Đáp án</summary>

Được. Switch expression dựa trên `int` literal `1` **không bắt buộc default** khi tất cả nhánh
khác không quan trọng ở đây — nhưng thực ra để chắc chắn: nếu biến switch là `int` **biến số**
(không phải hằng cố định), thiếu case cho toàn bộ giá trị `int` khả dĩ **luôn cần default**. Ở
đây vì input `switch(1)` là literal, nhiều tài liệu vẫn coi cần `default` cho đúng luật (mọi giá
trị `int` phải được cover) — thực tế: **đoạn này KHÔNG compile** vì thiếu `default`, `int` có
hàng tỷ giá trị khả dĩ khác 1 và 2. Đây chính là bẫy: đừng nhầm "trông có vẻ đủ" với "được compiler
chấp nhận".
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
