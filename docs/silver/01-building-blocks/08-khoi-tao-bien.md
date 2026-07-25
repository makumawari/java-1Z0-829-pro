# 1.8. Khởi tạo biến (var, local/instance/class variable)

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Working With Java Data Types · ⏱ ~30 phút

## Lý thuyết

### Local variable phải khởi tạo trước khi dùng

Khác với field, **local variable không có default value**. Compiler kiểm tra chắc chắn biến đã
được gán giá trị trước khi đọc (definite assignment) — kể cả qua các nhánh `if/else`:

```java
public void findAnswer(boolean check) {
    int answer;
    int onlyOneBranch;
    if (check) {
        onlyOneBranch = 1;
        answer = 1;
    } else {
        answer = 2;
    }
    System.out.println(answer);          // OK - cả 2 nhánh đều gán answer
    System.out.println(onlyOneBranch);   // DOES NOT COMPILE - chỉ 1 nhánh gán
}
```

`final` áp cho local variable = không được gán lại. Với biến tham chiếu (mảng, object),
`final` chỉ khoá **tham chiếu**, không khoá **nội dung** object:
```java
final int[] nums = new int[10];
nums[0] = 10;      // OK - sửa nội dung mảng
nums = null;        // DOES NOT COMPILE - đổi tham chiếu
```

### Instance/class variable luôn có default

`null` cho object, `0`/`0.0` cho số, `false` cho boolean — **không bắt buộc khởi tạo**.

### `var` — Local Variable Type Inference

- Chỉ dùng cho **local variable** — dùng cho field, tham số method/constructor đều
  **không compile**:
  ```java
  public class VarKeyword {
      var tricky = "Hello";        // DOES NOT COMPILE (field)
  }
  public int add(var a, var b) {}   // DOES NOT COMPILE (tham số)
  ```
- Compiler suy luận kiểu **chỉ từ dòng khai báo** — phải khởi tạo ngay, không thể khai báo rồi
  gán sau:
  ```java
  var question;        // DOES NOT COMPILE - chưa gán giá trị ngay
  question = 1;
  ```
- `var x = null;` **không compile** — compiler không biết suy ra kiểu tham chiếu nào.
- Sau khi đã suy luận kiểu, biến hoạt động như kiểu đó bình thường (không đổi kiểu runtime như
  JS `var`):
  ```java
  var number = 7;        // suy ra int
  number = "five";       // DOES NOT COMPILE - number là int, không phải String
  ```
- `var` **không phải reserved word**, chỉ là "reserved type name" — vẫn dùng làm tên biến/method
  được, nhưng không dùng để đặt tên class/interface/enum.

## Bài tập

1. Đoạn code sau compile được không? Vì sao?
   ```java
   public void test(boolean check) {
       var answer;
       if (check) { answer = 1; } else { answer = 2; }
       System.out.println(answer);
   }
   ```
2. Viết lại đoạn ở bài 1 để nó compile được, giữ nguyên ý tưởng dùng `var`.
3. Dòng nào compile? Giải thích từng dòng:
   ```java
   a) var x = 5;
   b) var y;
   c) var z = null;
   d) final var w = 10;
   ```
4. `final int[] arr = {1,2,3}; arr[0] = 99;` — có compile không? Còn `arr = new int[5];` thì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class VarDemo {
    public static void main(String[] args) {
        var name = "Duke";          // suy ra String
        var count = 10;             // suy ra int
        final var max = 100;        // final + var vẫn hợp lệ, chỉ không gán lại được
        System.out.println(name + " " + count + " " + max);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `var` có dùng được cho field (instance variable) không?

<details><summary>Đáp án</summary>

Không. `var` chỉ áp dụng cho **local variable** — biến khai báo trong method/constructor/block.
</details>

**Q2.**
```java
public void run() {
    var list;
    list = new java.util.ArrayList<String>();
}
```
Compile được không?

<details><summary>Đáp án</summary>

Không. `var` bắt buộc phải khởi tạo **ngay trên cùng dòng khai báo** để compiler suy luận kiểu;
tách khai báo và gán giá trị ra 2 dòng như trên là không hợp lệ.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
