# 5.6. Truyền dữ liệu giữa các Method (Pass-by-value, Autoboxing)

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~25 phút

## Lý thuyết

### Java luôn pass-by-value

Method nhận **bản sao** của giá trị (với object, bản sao của **reference**, không phải bản sao
object). **Gán lại** tham số bên trong method **không ảnh hưởng** biến gốc:

```java
static void newNumber(int num) { num = 8; }
int num = 4;
newNumber(num);
System.out.print(num);   // 4 - không đổi

static void speak(String name) { name = "Georgette"; }
String name = "Webby";
speak(name);
System.out.print(name);  // Webby - không đổi (gán lại reference, không ảnh hưởng caller)
```

Nhưng **gọi method làm thay đổi nội dung object** (không gán lại reference) thì caller **thấy
được** thay đổi, vì cả 2 biến cùng trỏ 1 object:
```java
static void speak(StringBuilder s) { s.append("Georgette"); }
var name = new StringBuilder("Webby");
speak(name);
System.out.print(name);  // WebbyGeorgette - đổi được vì cùng trỏ 1 object
```

### Giá trị trả về bị bỏ qua nếu không gán lại — bẫy hay gặp

```java
static int addTickets(int tickets) { tickets++; return tickets; }
int tickets = 2;
addTickets(tickets);              // return value bị BỎ QUA
System.out.println(tickets);      // vẫn 2, KHÔNG phải 3
```

### Autoboxing / Unboxing

```java
int quack = 5;
Integer quackquack = quack;         // autobox: int -> Integer
int quackquackquack = quackquack;   // unbox: Integer -> int
```

**Không kết hợp autobox + widen cùng lúc** — chỉ được chọn 1 trong 2:
```java
Long badGorilla = 8;   // DOES NOT COMPILE
// 8 là int; Java có thể widen int->long HOẶC autobox int->Integer, nhưng KHÔNG làm cả 2
// (int->long rồi autobox thành Long) trong 1 bước gán
```

**Unbox `null`** → `NullPointerException` lúc runtime (không phải lỗi compile):
```java
Character elephant = null;
char badElephant = elephant;   // biên dịch OK, chạy NullPointerException
```

Áp dụng vào việc chọn overload method: Java **ưu tiên exact match / widening trước autoboxing**:
```java
void climb(long t) {}
void swing(Integer u) {}
void jump(int v) {}

c.climb(123);    // OK - int widen thành long
c.swing(123);    // OK - int autobox thành Integer
c.jump(123L);    // DOES NOT COMPILE - long không tự narrow về int
```

## Bài tập

1. Dự đoán output:
   ```java
   static void addOne(StringBuilder sb) { sb.append("1"); }
   static void reset(StringBuilder sb) { sb = new StringBuilder("reset"); }
   var sb = new StringBuilder("start");
   addOne(sb);
   reset(sb);
   System.out.println(sb);
   ```
2. Vì sao `Long x = 5;` không compile? Sửa lại 2 cách khác nhau.
3. `Integer i = null; int j = i;` — điều gì xảy ra lúc runtime?
4. Viết method `increment(int[] arr, int index)` tăng phần tử tại `index` lên 1, giải thích vì sao
   cách này **hoạt động được** dù Java pass-by-value (gợi ý: mảng là object).

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class PassByValueDemo {
    static void modify(int x, StringBuilder sb) {
        x = 100;
        sb.append("!");
    }
    public static void main(String[] args) {
        int x = 1;
        var sb = new StringBuilder("hi");
        modify(x, sb);
        System.out.println(x + " " + sb); // 1 hi!
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
static int add(int a) { a += 1; return a; }
int x = 5;
add(x);
System.out.println(x);
```

<details><summary>Đáp án</summary>

`5`. Kết quả `add(x)` bị bỏ qua vì không gán lại; `x` truyền vào chỉ là bản sao giá trị.
</details>

**Q2.** `Character c = null; char ch = c;` compile được không, chạy có lỗi không?

<details><summary>Đáp án</summary>

**Compile được** (gán `null` cho reference type luôn hợp lệ). **Chạy lỗi** `NullPointerException`
khi cố unbox `null` thành `char` nguyên thủy.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
