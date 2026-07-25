# 3.4. Vòng lặp for & for-each

> 🥈 Silver — Chương 3: Making Decisions · Domain thi: Using Loop Constructs · ⏱ ~30 phút

## Lý thuyết

### Cấu trúc for cơ bản

```java
for (initialization; booleanExpression; updateStatement) {
    // Body
}
```

Thứ tự chạy: **init → check điều kiện → body → update → quay lại check** — lặp cho đến khi điều
kiện sai.

Biến khai báo trong khối init **chỉ scope trong vòng lặp**:
```java
for (int i = 0; i < 10; i++) { }
System.out.println(i);  // DOES NOT COMPILE - i hết scope
```
Muốn dùng biến sau vòng lặp, khai báo **trước** `for` rồi chỉ gán trong init:
```java
int i;
for (i = 0; i < 10; i++) { }
System.out.println(i);  // OK - i = 10
```

### 5 biến thể/bẫy hay ra thi

```java
// 1) Vòng lặp vô hạn hợp lệ - 3 phần for đều optional, chỉ 2 dấu ; là bắt buộc
for ( ; ; ) System.out.println("Hello");

// 2) Nhiều biến trong init/update, phân tách bởi dấu phẩy
int x = 0;
for (long y = 0, z = 4; x < 5 && y < 10; x++, y++) {
    System.out.print(y + " ");
}

// 3) Khai báo lại biến đã có trước for -> lỗi trùng khai báo
int x2 = 0;
for (int x2 = 4; x2 < 5; x2++)   // DOES NOT COMPILE

// 4) Các biến trong init phải CÙNG kiểu
for (long y = 0, int z = 4; ...)  // DOES NOT COMPILE

// 5) Dùng biến loop bên ngoài vòng lặp
for (long y = 0, x3 = 4; x3 < 5; x3++, y++) { }
System.out.print(x3);   // DOES NOT COMPILE
```

### for-each — duyệt mảng hoặc `Iterable`

```java
for (datatype instance : collection) {
    // Body
}
```

Vế phải phải là **mảng Java** hoặc kiểu **implements `java.lang.Iterable`** (`List`, `Set`...).
**`Map` không hỗ trợ trực tiếp** (phải qua `entrySet()`/`keySet()`/`values()`).

```java
String[] names = {"A", "B"};
for (var name : names) System.out.println(name);   // OK

String birds = "Jay";
for (String bird : birds) { }   // DOES NOT COMPILE - String không phải mảng/Iterable

String[] sloths = new String[3];
for (int sloth : sloths) { }    // DOES NOT COMPILE - kiểu biến trái (int) không khớp phần tử (String)
```

## Bài tập

1. Viết `for` in số từ 10 xuống 0 (giảm dần), lưu ý dùng đúng điều kiện dừng.
2. Đoạn sau compile được không? Nếu không, sửa lại:
   ```java
   int total = 0;
   for (int i = 0; i < 5; i++)
       total += i;
   System.out.println(total + " " + i);
   ```
3. Viết `for-each` duyệt `int[] arr = {1,2,3}` và tính tổng.
4. Giải thích vì sao `for (long y = 0, int z = 4; y < 10; y++)` không compile, và sửa lại đúng.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ForDemo {
    public static void main(String[] args) {
        for (var counter = 4; counter >= 0; counter--) {
            System.out.print(counter + " ");
        }
        System.out.println(); // 4 3 2 1 0

        int[] numbers = {10, 20, 30};
        int sum = 0;
        for (int n : numbers) sum += n;
        System.out.println(sum); // 60
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
for (int i = 0; i < 3; i++) {
    for (int i = 0; i < 2; i++) { } // ?
}
```
Compile được không?

<details><summary>Đáp án</summary>

**Không.** Vòng `for` bên trong khai báo lại `int i` trong khi `i` của vòng ngoài vẫn còn scope —
trùng tên biến trong cùng phạm vi lồng nhau là lỗi biên dịch (khác với 2 vòng `for` độc lập, mỗi
vòng có scope riêng thì dùng `i` thoải mái ở cả 2).
</details>

**Q2.** `for-each` có duyệt được `Map<String,Integer>` trực tiếp không?

<details><summary>Đáp án</summary>

Không trực tiếp — `Map` không implement `Iterable`. Phải duyệt qua `map.entrySet()`,
`map.keySet()`, hoặc `map.values()` (các collection đó thì implement `Iterable`).
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
