# 5.3. Varargs

> 🥈 Silver — Chương 5: Methods · Domain thi: Working with Methods and Encapsulation · ⏱ ~15 phút

## Lý thuyết

### 2 quy tắc khai báo

1. Tối đa **1 tham số varargs** trong 1 method.
2. Varargs phải là **tham số cuối cùng**.

```java
public void walk1(int... steps) {}                    // OK
public void walk2(int start, int... steps) {}          // OK
public void walk3(int... steps, int start) {}          // DOES NOT COMPILE - không phải cuối
public void walk4(int... start, int... steps) {}       // DOES NOT COMPILE - 2 varargs
```

### Gọi method — 2 cách, Java luôn nhận vào dưới dạng mảng

```java
walk1(new int[]{1, 2, 3});   // truyền mảng trực tiếp
walk1(1, 2, 3);               // truyền danh sách rời, Java tự gói thành mảng
walk1();                       // không truyền gì -> mảng rỗng length 0
```

Truy cập varargs y hệt truy cập mảng: `steps[1]`.

### Kết hợp với tham số khác

```java
walkDog(1);              // steps.length = 0
walkDog(1, 2);            // steps.length = 1
walkDog(1, 2, 3);         // steps.length = 2
walkDog(1, new int[]{4,5}); // steps.length = 2 (truyền thẳng mảng)
walkDog(1, null);          // compile OK! null coi là mảng null -> NullPointerException lúc dùng steps.length
```

## Bài tập

1. Viết method `sum(int... nums)` trả về tổng các số truyền vào (0 tham số → trả 0).
2. Dòng nào không compile?
   ```java
   a) void m1(int a, int... b) {}
   b) void m2(int... a, int b) {}
   c) void m3(int... a, boolean... b) {}
   ```
3. `walkDog(1, null);` compile được nhưng ném lỗi gì lúc chạy, tại sao?
4. Gọi method `void log(String... msgs)` theo cả 2 cách (mảng và danh sách rời) cho cùng 1 kết quả.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class VarargsDemo {
    static int sum(int... nums) {
        int total = 0;
        for (int n : nums) total += n;
        return total;
    }

    public static void main(String[] args) {
        System.out.println(sum());           // 0
        System.out.println(sum(1, 2, 3));    // 6
        System.out.println(sum(new int[]{4, 5})); // 9
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `void m(int... a, String b) {}` compile được không?

<details><summary>Đáp án</summary>

**Không.** Varargs bắt buộc phải là tham số **cuối cùng**.
</details>

**Q2.** `run(11, 77)` với `static void run(int... steps) { print(steps[1]); }` in ra gì?

<details><summary>Đáp án</summary>

`77`. `steps` trở thành mảng `{11, 77}`, `steps[1]` là phần tử index 1 (đếm từ 0) = `77`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
