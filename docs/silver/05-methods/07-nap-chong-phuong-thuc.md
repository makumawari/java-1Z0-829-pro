# 5.7. Nạp chồng phương thức (Method Overloading)

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~30 phút

## Lý thuyết

Overload = cùng tên, **khác parameter list** (kiểu và/hoặc số lượng và/hoặc thứ tự). Return type,
access modifier, exception list **không ảnh hưởng** tới việc có phải overload hợp lệ hay không —
và **không đủ** để phân biệt 2 method nếu parameter list giống hệt nhau:

```java
public void fly(int numMiles) {}
public int fly(int numMiles) { return 1; }   // DOES NOT COMPILE - chỉ khác return type
public static void fly(int numMiles) {}       // DOES NOT COMPILE - chỉ khác static, vẫn trùng signature
```

### Thứ tự Java chọn overload phù hợp nhất — bảng bắt buộc thuộc

| Thứ tự ưu tiên | Mô tả |
|---|---|
| 1. Exact match | Khớp kiểu chính xác (kể cả reference type cụ thể nhất) |
| 2. Widening | Primitive tự nới rộng kiểu (`int→long`) |
| 3. Autoboxing | Primitive tự đóng hộp (`int→Integer`) |
| 4. Varargs | Chỉ dùng khi 3 cách trên đều không khớp |

```java
void fly(int i) { print("int"); }
void fly(long l) { print("long"); }
fly(123);    // "int" - exact match thắng
fly(123L);    // "long" - exact match

// Nếu bỏ fly(int i):
fly(123);   // "long" - widening được dùng khi không còn exact match
```

### Reference type — chọn kiểu **cụ thể nhất** trước, `Object` là lựa chọn cuối cùng

```java
void fly(String s) { print("string"); }
void fly(Object o) { print("object"); }
fly("test");   // "string" - String cụ thể hơn Object
fly(56);        // "object" - 56 autobox Integer, không khớp String, cũng không có overload Integer -> dùng Object
```

### Autoboxing chỉ dùng khi bắt buộc

```java
void fly(int numMiles) {}
void fly(Integer numMiles) {}
fly(3);   // gọi fly(int) - có sẵn primitive khớp, không cần autobox
```

### Mảng KHÔNG tự autobox thành nhau

```java
void walk(int[] ints) {}
void walk(Integer[] integers) {}   // 2 overload hợp lệ, KHÔNG trộn lẫn được — phải truyền đúng loại mảng
```

### Varargs bị coi là mảng khi xét signature — không được overload trùng bản chất

```java
void fly(int[] lengths) {}
void fly(int... lengths) {}   // DOES NOT COMPILE - cùng signature bản chất là int[]
```
Nhưng cách **gọi** thì khác: mảng gọi được cả 2 kiểu khai báo, còn liệt kê rời từng giá trị
(`fly(1,2,3)`) **chỉ gọi được bản khai báo varargs**.

### Ví dụ tổng hợp

```java
static String glide(String s) { return "1"; }
static String glide(String... s) { return "2"; }
static String glide(Object o) { return "3"; }
static String glide(String s, String t) { return "4"; }

glide("a");            // "1" - exact match, tham số đơn cụ thể nhất
glide("a", "b");       // "4" - exact match 2 tham số String
glide("a", "b", "c");  // "2" - không còn overload nào khớp ngoài varargs
```

## Bài tập

1. Với `fly(int)`, `fly(long)`, `fly(Integer)`, `fly(Object)`, gọi `fly((short) 1)` sẽ dùng
   overload nào? Giải thích theo đúng thứ tự ưu tiên.
2. Vì sao 2 khai báo sau không được phép cùng tồn tại trong 1 class?
   ```java
   void run(int[] a) {}
   void run(int... a) {}
   ```
3. Với `print(List<Integer>)`, `print(CharSequence)`, `print(Object)` — `print("abc")` gọi
   overload nào? Vì sao?
4. Viết 3 overload `area(int side)`, `area(int w, int h)`, `area(double r)` — method nào được gọi
   với `area(5)`, `area(5.0)`, `area(3, 4)`?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class OverloadDemo {
    static void fly(int i) { System.out.print("int"); }
    static void fly(long l) { System.out.print("long"); }
    static void fly(Integer i) { System.out.print("Integer"); }
    static void fly(Object o) { System.out.print("Object"); }

    public static void main(String[] args) {
        fly(1);          // int (exact match)
        fly(1L);          // long (exact match)
        fly((Integer) 1); // Integer (exact match theo reference type)
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Thứ tự ưu tiên chọn overload là gì (từ cao xuống thấp)?

<details><summary>Đáp án</summary>

Exact match → Widening primitive → Autoboxing → Varargs.
</details>

**Q2.**
```java
void fly(int i) {}
void fly(Integer i) {}
```
Gọi `fly(5)` (literal `int`) chọn overload nào?

<details><summary>Đáp án</summary>

`fly(int i)` — exact match với primitive luôn thắng autoboxing, kể cả khi có overload nhận
`Integer` cũng hợp lệ về mặt kiểu.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
