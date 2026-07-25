# 4.4. Mảng (Arrays)

> 🥈 Silver — Chương 4: Core APIs · Domain thi: Creating and Using Arrays · ⏱ ~35 phút

## Lý thuyết

### Khai báo & khởi tạo

```java
int[] numbers = new int[3];                 // {0, 0, 0} - default value
int[] moreNumbers = new int[] {42, 55, 99};
int[] moreNumbers2 = {42, 55, 99};           // "anonymous array" - gọn nhất
```

`[]` có thể đặt trước/sau tên biến, có/không khoảng trắng — 5 cách viết dưới đây **tương đương**:
```java
int[] a; int [] a2; int []a3; int a4[]; int a5[];
```

Bẫy vị trí `[]` khi khai báo nhiều biến trên 1 dòng:
```java
int[] ids, types;      // CẢ 2 đều là int[]
int ids2[], types2;    // ids2 là int[], types2 chỉ là int thường!
```

### Array là object

```java
String[] bugs = {"cricket", "beetle"};
String[] alias = bugs;
bugs.equals(alias);   // true - equals() mặc định của array = so sánh reference (== )
bugs.length;           // KHÔNG có (), length là field chứ không phải method!
bugs.length();          // DOES NOT COMPILE
```

Cast array giống cast object — widen tự do, narrow cần cast tường minh, và có thể vỡ lúc runtime:
```java
String[] strings = {"stringValue"};
Object[] objects = strings;             // OK - widen
String[] again = (String[]) objects;    // OK - narrow, cần cast
objects[0] = new StringBuilder();       // Compiler OK (Object[] chấp nhận), nhưng RUNTIME:
                                         // ArrayStoreException (mảng thật sự là String[])
```

### Truy cập & lỗi index

```java
int[] numbers = new int[10];   // index hợp lệ: 0..9
numbers[10] = 3;                        // ArrayIndexOutOfBoundsException
numbers[numbers.length] = 5;            // cũng lỗi - length luôn = max_index + 1
for (int i = 0; i <= numbers.length; i++) numbers[i] = i;  // <= là bẫy, phải dùng <
```

### Sắp xếp & tìm kiếm — `java.util.Arrays`

```java
int[] nums = {6, 9, 1};
Arrays.sort(nums);                       // [1, 6, 9]
Arrays.binarySearch(nums, 6);            // chỉ chạy ĐÚNG khi mảng ĐÃ sort!
```

| Kết quả `binarySearch` | Ý nghĩa |
|---|---|
| Số không âm | Index tìm thấy |
| Số âm | `-(vị trí nên chèn) - 1` |
| Mảng chưa sort | **Không xác định** (undefined) |

`String[]` sort theo thứ tự **alphabet** (số < chữ hoa < chữ thường): `{"10","9","100"}` sort
thành `{"10","100","9"}`.

### So sánh mảng — `compare()` và `mismatch()`

| Method | Bằng nhau | Khác nhau |
|---|---|---|
| `Arrays.equals()` | `true` | `false` |
| `Arrays.compare()` | `0` | âm hoặc dương (âm = mảng 1 "nhỏ hơn") |
| `Arrays.mismatch()` | `-1` | index đầu tiên khác nhau |

Quy tắc "nhỏ hơn": `null` < mọi giá trị; số theo thứ tự thường; chuỗi ngắn hơn (là tiền tố của
chuỗi kia) thì nhỏ hơn; chữ hoa < chữ thường.

### Mảng nhiều chiều

```java
int[][] vars1;                 // 2D
int[] vars4[], space[][];      // vars4 là 2D, space là 3D (trên CÙNG 1 dòng!)

String[][] rect = new String[3][2];   // 3 mảng con, mỗi mảng 2 phần tử
int[][] jagged = {{1, 4}, {3}, {9, 8, 7}};  // mỗi hàng độ dài khác nhau - hợp lệ

int[][] args = new int[4][];   // chỉ khởi tạo chiều ngoài
args[0] = new int[5];           // rồi tự cấp phát từng hàng
```

## Bài tập

1. `int[] a = new int[5]; System.out.println(a[5]);` — lỗi gì, khi nào phát hiện (compile hay
   runtime)?
2. `String[] s = {"b", "a", "10", "2"};` sau `Arrays.sort(s)` thì thứ tự là gì?
3. Giải thích vì sao đoạn sau compile được nhưng ném exception lúc chạy:
   ```java
   Object[] objs = new String[2];
   objs[0] = 100;
   ```
4. Viết mảng 2 chiều "răng cưa" (jagged) 3 hàng có độ dài lần lượt 1, 2, 3.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.Arrays;

public class ArrayDemo {
    public static void main(String[] args) {
        int[] numbers = {2, 4, 6, 8};
        System.out.println(Arrays.binarySearch(numbers, 4));  // 1
        System.out.println(Arrays.binarySearch(numbers, 3));  // -2

        int[][] jagged = {{1, 4}, {3}, {9, 8, 7}};
        for (int[] row : jagged) {
            System.out.println(Arrays.toString(row));
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Arrays.binarySearch()` trên mảng **chưa sort** trả về gì?

<details><summary>Đáp án</summary>

Kết quả **không xác định** (undefined behavior) — không có công thức cố định, đề thi chỉ cần bạn
nhận ra "kết quả không đoán trước được" là đáp án đúng.
</details>

**Q2.**
```java
String[] arr = new String[3];
System.out.println(arr.length);
```

<details><summary>Đáp án</summary>

`3`. `length` đếm **số ô đã cấp phát**, không quan tâm nội dung — cả 3 phần tử đều đang là `null`
nhưng vẫn tính đủ 3 slot.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
