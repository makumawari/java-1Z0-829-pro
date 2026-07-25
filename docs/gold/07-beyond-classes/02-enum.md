# 7.2. Enum

> 🥇 Gold — Chương 7: Beyond Classes · Domain thi: Advanced Class Design · ⏱ ~30 phút

## Lý thuyết

### Enum đơn giản

```java
public enum Season { WINTER, SPRING, SUMMER, FALL; }  // ; cuối là tùy chọn nếu chỉ có list giá trị
```
So sánh bằng `==` hoặc `.equals()` đều an toàn (mỗi giá trị chỉ khởi tạo **1 lần duy nhất** trong
JVM). **Không extends được enum**.

### values(), name(), ordinal(), valueOf()

```java
for (var s : Season.values()) System.out.println(s.name() + " " + s.ordinal());
// WINTER 0 / SPRING 1 / SUMMER 2 / FALL 3

Season s = Season.valueOf("SUMMER");   // OK
Season t = Season.valueOf("summer");   // IllegalArgumentException - phân biệt hoa/thường
```
`enum` là kiểu riêng, **không so sánh trực tiếp với `int`**:
```java
if (Season.SUMMER == 2) {}   // DOES NOT COMPILE
```

### switch với enum — chỉ ghi TÊN giá trị, không ghi `Season.WINTER`

```java
switch (summer) {
    case WINTER -> ...;          // ĐÚNG
    case Season.WINTER -> ...;   // DOES NOT COMPILE trong switch expression
}
```

### Enum phức tạp: constructor, field, method

```java
public enum Season {
    WINTER("Low"), SPRING("Medium"), SUMMER("High"), FALL("Medium");  // ; BẮT BUỘC khi có thêm gì
    private final String expectedVisitors;
    private Season(String v) { this.expectedVisitors = v; }   // constructor NGẦM private
    public void print() { System.out.println(expectedVisitors); }
}
```
- Constructor enum **ngầm định `private`**, viết `public`/`protected` → **lỗi biên dịch**.
- Mỗi giá trị enum chỉ construct **đúng 1 lần**, ngay khi enum được load lần đầu.

### Method riêng cho từng giá trị (constant-specific method body)

```java
public enum Season {
    WINTER { public String getHours() { return "10am-3pm"; } },
    SPRING { public String getHours() { return "9am-5pm"; } },
    SUMMER, FALL;                                    // dùng bản mặc định bên dưới
    public String getHours() { return "9am-5pm"; }    // bắt buộc nếu KHÔNG dùng abstract
}
```
Nếu khai báo `public abstract String getHours();` ở cuối → **mọi** giá trị enum phải override,
thiếu 1 giá trị là lỗi biên dịch. Enum cũng `implements` được interface (phải override đủ abstract
method).

## Bài tập

1. Viết enum `Direction { NORTH, SOUTH, EAST, WEST }`, in tên và ordinal của từng giá trị bằng
   vòng lặp.
2. `Direction.valueOf("north")` — chạy có lỗi không, lỗi gì?
3. Viết enum `Level` với field `int score` gán qua constructor, method `isPass()` trả `score >= 50`.
4. Enum có `abstract` method nhưng 1 giá trị quên override — lỗi gì, ở đâu?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public enum Level {
    LOW(1), MEDIUM(2), HIGH(3);
    private final int score;
    Level(int score) { this.score = score; }   // constructor ngầm private
    public int getScore() { return score; }
}

public class EnumDemo {
    public static void main(String[] args) {
        for (Level l : Level.values())
            System.out.println(l.name() + "=" + l.getScore() + " ordinal=" + l.ordinal());
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Constructor của enum có được khai báo `public` không?

<details><summary>Đáp án</summary>

Không. Constructor enum ngầm định `private` — viết `public`/`protected` gây lỗi biên dịch vì
enum không thể bị `new` hay `extends` từ bên ngoài.
</details>

**Q2.** `Season.SUMMER.ordinal()` phụ thuộc vào điều gì?

<details><summary>Đáp án</summary>

**Thứ tự khai báo** trong enum (đếm từ 0), không liên quan tên hay giá trị field bên trong.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
