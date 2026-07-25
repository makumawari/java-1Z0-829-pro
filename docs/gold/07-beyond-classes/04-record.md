# 7.4. Record

> 🥇 Gold — Chương 7: Beyond Classes · Domain thi: Advanced Class Design · ⏱ ~35 phút

## Lý thuyết

```java
public record Crane(int numberEggs, String name) {}
```
1 dòng thay thế cả POJO immutable ~15 dòng. Compiler tự sinh:

| Thành phần | Tự sinh |
|---|---|
| Constructor | Tham số đúng thứ tự khai báo |
| Accessor | Trùng tên field, **không** có tiền tố `get`/`is` — `numberEggs()`, `name()` |
| `equals()` | So sánh theo **từng field** |
| `hashCode()` | Nhất quán với `equals()` |
| `toString()` | Dạng `Crane[numberEggs=4, name=Cammy]` |

```java
var mommy = new Crane(4, "Cammy");
mommy.numberEggs();     // 4 - KHÔNG phải getNumberEggs()
new Crane("Cammy", 4);   // DOES NOT COMPILE - sai thứ tự tham số
```

### Record ngầm định `final`, không extends được, nhưng implements interface được

```java
public final record Crane(int numberEggs, String name) {}   // final là ngầm định, viết thêm cũng OK
public record BlueCrane() extends Crane {}   // DOES NOT COMPILE - record không kế thừa record khác
public record Crane(int e, String n) implements Bird {}   // OK nếu implement đủ abstract method
```

### Compact constructor — cú pháp đặc biệt để thêm validate/transform

```java
public record Crane(int numberEggs, String name) {
    public Crane {                              // KHÔNG có dấu ngoặc ()
        if (numberEggs < 0) throw new IllegalArgumentException();
        name = name.toUpperCase();               // sửa THAM SỐ, không phải field
    }
    // Java tự chạy phần gán field sau compact constructor
}
```
Trong compact constructor **không được** dùng `this.field = ...` — chỉ sửa được biến tham số
(cùng tên field), Java tự gán vào field sau khi compact constructor chạy xong:
```java
public Crane {
    this.numberEggs = 10;   // DOES NOT COMPILE trong compact constructor
}
```

### Long constructor — viết đầy đủ, PHẢI gán hết mọi field

```java
public record Crane(int numberEggs, String name) {
    public Crane(int numberEggs, String name) {   // trùng chính xác tham số -> long constructor
        if (numberEggs < 0) throw new IllegalArgumentException();
        this.numberEggs = numberEggs;
        this.name = name;                            // BẮT BUỘC gán đủ field, khác compact constructor
    }
}
```

### Overloaded constructor — dòng đầu bắt buộc gọi this(...)

```java
public record Crane(int numberEggs, String name) {
    public Crane(String firstName, String lastName) {
        this(0, firstName + " " + lastName);   // BẮT BUỘC this(...) đầu tiên
    }
}
```
Cấm cycle giữa các constructor (giống class thường).

### Giới hạn: KHÔNG thêm được instance field ngoài danh sách khai báo

```java
public record Crane(int numberEggs, String name) {
    private static int type = 10;   // OK - static field vẫn được
    public int size;                 // DOES NOT COMPILE - instance field thêm ngoài
}
```
Record cũng **không có instance initializer** — mọi khởi tạo phải nằm trong constructor.

## Bài tập

1. Viết record `Point(int x, int y)` với compact constructor kiểm tra `x >= 0 && y >= 0`.
2. Vì sao dòng sau không compile?
   ```java
   public record Crane(int numberEggs, String name) {
       public Crane { this.numberEggs = 10; }
   }
   ```
3. Viết overloaded constructor cho `record Money(int amount, String currency)` nhận `int amount`
   duy nhất, mặc định `currency = "JPY"`.
4. `record Empty() {}` có hợp lệ không? Gọi `new Empty()` được không?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public record Point(int x, int y) {
    public Point {
        if (x < 0 || y < 0) throw new IllegalArgumentException("Toạ độ phải không âm");
    }
    public double distanceFromOrigin() {
        return Math.sqrt(x * x + y * y);
    }
}
// var p = new Point(3, 4);
// p.distanceFromOrigin() -> 5.0
// p.toString() -> "Point[x=3, y=4]"
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Accessor method của record `Crane(int numberEggs, String name)` cho field `name` tên là gì?

<details><summary>Đáp án</summary>

`name()` — không có tiền tố `get`, khác hẳn convention JavaBean truyền thống.
</details>

**Q2.** Compact constructor có được dùng `this.field = value` không?

<details><summary>Đáp án</summary>

Không. Compact constructor chỉ sửa được **biến tham số** (trùng tên field); phần gán field thật
sự diễn ra tự động ngay sau khi compact constructor chạy xong.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
