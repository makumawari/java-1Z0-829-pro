# 1.5. Tạo Object (Constructors, Instance Initializer)

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Java Basics · ⏱ ~25 phút

## Lý thuyết

### Constructor

```java
Park p = new Park();
```

- Tên constructor **trùng tên class**, **không có kiểu trả về** (kể cả `void`).
- Nếu có `void` trước tên → đó chỉ là **method thường trùng tên class**, không phải constructor,
  và **sẽ không được gọi** khi `new Chick()`:
  ```java
  public void Chick() { }   // KHÔNG PHẢI constructor
  ```
- Nếu class không khai báo constructor nào, compiler tự sinh **default constructor** rỗng.

### Đọc/ghi field trực tiếp

```java
public class Swan {
    int numberEggs;
    public static void main(String[] args) {
        Swan mother = new Swan();
        mother.numberEggs = 1;
        System.out.println(mother.numberEggs);
    }
}
```

Có thể đọc field đã khởi tạo ngay trong khai báo field khác cùng lúc:
```java
String first = "Theodore";
String last  = "Moose";
String full  = first + last;   // đọc first, last rồi ghi full
```

### Instance initializer block

Cặp `{}` nằm **ngoài method** trong class = instance initializer, chạy **mỗi lần tạo object**.
Cặp `{}` nằm **trong method** chỉ chạy khi method đó được gọi — không phải instance initializer.

### Thứ tự khởi tạo (Order of Initialization) — điểm hay ra thi nhất

1. Field và instance initializer chạy **theo đúng thứ tự xuất hiện trong file**.
2. Constructor chạy **sau cùng**, sau khi tất cả field/instance initializer đã chạy xong.

```java
public class Chick {
    private String name = "Fluffy";              // (1) chạy trước
    { System.out.println("setting field"); }      // (2) chạy sau (1)
    public Chick() {
        name = "Tiny";
        System.out.println("setting constructor"); // (3) chạy cuối cùng
    }
}
```
→ In ra: `setting field` → `setting constructor` → giá trị cuối `name = "Tiny"`.

Không được **đọc** biến trước khi nó được khai báo trong file (kể cả trong instance
initializer đứng trước):
```java
{ System.out.println(name); }      // DOES NOT COMPILE
private String name = "Fluffy";
```

## Bài tập

1. Viết class `Counter` có field `count = 0`, 1 instance initializer in `"init"`, và constructor
   gán `count = 10`, in `"constructed"`. Dự đoán output khi `new Counter()`.
2. Cho class dưới, output khi `new Egg()` và in `egg.number` là gì? Giải thích từng bước.
   ```java
   public class Egg {
       public Egg() { number = 5; }
       private int number = 3;
       { number = 4; }
   }
   ```
3. Vì sao đoạn code sau không phải là constructor hợp lệ, dù tên trùng class?
   ```java
   public class Duck { public int Duck() { return 1; } }
   ```
4. Đếm số code block (cặp `{}`) trong ví dụ `Bird` ở phần Lý thuyết gốc và xác định cái nào là
   instance initializer.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class Chick {
    private String name = "Fluffy";
    { System.out.println("setting field"); }

    public Chick() {
        name = "Tiny";
        System.out.println("setting constructor");
    }

    public static void main(String[] args) {
        Chick chick = new Chick();
        System.out.println(chick.name);
        // setting field
        // setting constructor
        // Tiny
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Field/instance-initializer chạy **trước hay sau** constructor?

<details><summary>Đáp án</summary>

**Trước.** Field và instance initializer chạy theo thứ tự xuất hiện trong file trước, constructor
luôn chạy sau cùng.
</details>

**Q2.**
```java
public class Egg {
    public Egg() { number = 5; }
    public static void main(String[] args) {
        Egg egg = new Egg();
        System.out.println(egg.number);
    }
    private int number = 3;
    { number = 4; }
}
```
In ra gì?

<details><summary>Đáp án</summary>

`5`. Thứ tự thực thi: `number = 3` (field) → `number = 4` (instance initializer) → `number = 5`
(constructor, chạy cuối). Vị trí constructor trong file không quan trọng — nó luôn chạy sau field
và instance initializer bất kể được viết ở đâu.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
