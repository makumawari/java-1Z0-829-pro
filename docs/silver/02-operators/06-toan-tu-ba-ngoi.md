# 2.6. Toán tử ba ngôi (Ternary Operator)

> 🥈 Silver — Chương 2: Operators · Domain thi: Using Operators and Decision Constructs · ⏱ ~15 phút

## Lý thuyết

Cú pháp: `booleanExpression ? expression1 : expression2` — toán tử duy nhất nhận **3 toán hạng**.
Tương đương `if/else` nhưng **trả về giá trị**:

```java
int owl = 5;
int food = owl < 2 ? 3 : 4;   // tương đương if(owl<2) food=3; else food=4;
```

Ternary lồng nhau nên **thêm ngoặc** cho dễ đọc, dù không bắt buộc:
```java
int food1 = owl < 4 ? owl > 2 ? 3 : 4 : 5;
int food2 = (owl < 4 ? ((owl > 2) ? 3 : 4) : 5);  // tương đương, dễ đọc hơn
```

`expression1` và `expression2` **không bắt buộc cùng kiểu dữ liệu** — nhưng nếu kết quả được
**gán cho 1 biến có kiểu cụ thể**, cả 2 nhánh phải tương thích với kiểu đó:
```java
System.out.print((stripes > 5) ? 21 : "Zebra");     // OK - print() nhận Object, tự toString()
int animal = (stripes < 9) ? 3 : "Horse";            // DOES NOT COMPILE - không gán String cho int
```

**Unperformed side effect** cũng áp dụng cho ternary — chỉ 1 trong 2 nhánh chạy:
```java
int sheep = 1, zzz = 1;
int sleep = zzz < 10 ? sheep++ : zzz++;
System.out.print(sheep + "," + zzz); // 2,1 - chỉ sheep++ chạy, zzz++ không hề chạy
```

## Bài tập

1. Viết lại đoạn `if/else` sau bằng ternary:
   ```java
   String result;
   if (score >= 50) result = "Pass"; else result = "Fail";
   ```
2. Dự đoán output:
   ```java
   int a = 5, b = 10;
   int max = a > b ? a : b;
   System.out.println(max);
   ```
3. Vì sao dòng sau không compile? Sửa lại cho hợp lệ.
   ```java
   int value = true ? 1 : "one";
   ```
4. Cho `int x = 1;`, dự đoán giá trị `x` sau khi chạy `int y = (x > 0) ? x++ : --x;` — `x` và `y`
   bằng bao nhiêu?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class TernaryDemo {
    public static void main(String[] args) {
        int owl = 5;
        int food = owl < 2 ? 3 : 4;
        System.out.println(food); // 4

        int sheep = 1, zzz = 1;
        int sleep = zzz < 10 ? sheep++ : zzz++;
        System.out.println(sheep + "," + zzz); // 2,1
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
int a = 10;
String s = (a > 5) ? "big" : 100 + "";
```
Compile được không?

<details><summary>Đáp án</summary>

Được. Cả 2 nhánh đều là `String` (`"big"` và kết quả `100 + ""` cũng là `String` nhờ nối chuỗi),
tương thích với kiểu biến `s`.
</details>

**Q2.**
```java
int x = 1;
int y = (x == 1) ? x++ : ++x;
System.out.println(x + " " + y);
```

<details><summary>Đáp án</summary>

`2 1`. Điều kiện đúng nên chạy nhánh `x++` (post-increment): trả về giá trị cũ `1` cho `y`, rồi
`x` mới tăng lên `2`. Nhánh `++x` hoàn toàn không được evaluate.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
