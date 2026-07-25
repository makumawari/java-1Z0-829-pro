# 2.5. So sánh giá trị (Equality, Relational, instanceof, Logical)

> 🥈 Silver — Chương 2: Operators · Domain thi: Using Operators and Decision Constructs · ⏱ ~30 phút

## Lý thuyết

### Toán tử bằng/khác `==` `!=`

Không được trộn kiểu không tương thích:
```java
boolean monkey = true == 3;        // DOES NOT COMPILE
boolean gorilla = 10.2 == "Koko";  // DOES NOT COMPILE
```

Với **object**, `==` so sánh **reference** (cùng trỏ 1 object hay không), không so sánh nội dung:
```java
var monday = new File("schedule.txt");
var tuesday = new File("schedule.txt");
var wednesday = tuesday;
System.out.println(monday == tuesday);   // false - 2 object khác nhau
System.out.println(tuesday == wednesday); // true  - cùng 1 object
System.out.print(null == null);           // true
```

Bẫy `=` lẫn với `==` trong biểu thức (đã học ở bài Casting) rất hay bị đưa vào đề.

### Toán tử quan hệ (relational)

| Toán tử | Ý nghĩa |
|---|---|
| `<`, `>`, `<=`, `>=` | So sánh số |
| `instanceof` | Kiểm tra kiểu runtime |

### `instanceof`

```java
Integer zooTime = Integer.valueOf(9);
Number num = zooTime;      // cùng 1 object, nhiều kiểu reference
Object obj = zooTime;
// zooTime instanceof Integer/Number/Object đều true - chỉ 1 object thật sự
```

- Compiler từ chối `instanceof` nếu **chắc chắn không thể** cast được (kiểu không liên quan trong
  cây kế thừa):
  ```java
  public void openZoo(Number time) {
      if (time instanceof String) // DOES NOT COMPILE - Number không thể là String
  }
  ```
- `null instanceof BấtKỳKiểuNào` → luôn `false` (không lỗi), nhưng `null instanceof null` →
  **không compile**.

### Toán tử logic `&` `|` `^` (luôn evaluate cả 2 vế) vs Conditional `&&` `||` (short-circuit)

| | Evaluate vế phải khi nào |
|---|---|
| `&`, `\|`, `^` | **Luôn luôn** evaluate cả 2 vế |
| `&&` | Chỉ khi vế trái `true` |
| `\|\|` | Chỉ khi vế trái `false` |

Dùng `&&`/`||` để **tránh `NullPointerException`**:
```java
if (duck != null & duck.getAge() < 5) { }   // NGUY HIỂM: vẫn eval duck.getAge() dù duck null
if (duck != null && duck.getAge() < 5) { }  // AN TOÀN: short-circuit, không gọi getAge() nếu null
```

**Unperformed side effect** — bẫy hay ra thi: phần tử phía sau short-circuit **không được thực
thi**, kể cả khi nó có `++`/`--`:
```java
int rabbit = 6;
boolean bunny = (rabbit >= 6) || (++rabbit <= 7);
System.out.println(rabbit);  // 6, KHÔNG phải 7 - vế phải không hề chạy
```

## Bài tập

1. Với `Object o = null;`, `o instanceof String` trả về gì?
2. Giải thích tại sao `if (a != null & a.length() > 0)` nguy hiểm hơn `if (a != null && a.length() > 0)`.
3. Dự đoán output:
   ```java
   int x = 5;
   boolean result = (x < 5) && (++x > 5);
   System.out.println(x + " " + result);
   ```
4. Dòng nào không compile? Vì sao?
   ```java
   Number n = 5;
   boolean a = n instanceof Integer;
   boolean b = n instanceof String;
   boolean c = null instanceof null;
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ComparisonDemo {
    public static void main(String[] args) {
        String duck = null;
        // if (duck != null & duck.length() > 0) {} // sẽ ném NPE nếu chạy tới đây với duck=null... nhưng ở đây & vẫn eval cả 2 vế
        if (duck != null && duck.length() > 0) {
            System.out.println("has length");
        } else {
            System.out.println("null or empty, an toàn nhờ short-circuit");
        }

        int rabbit = 6;
        boolean bunny = (rabbit >= 6) || (++rabbit <= 7);
        System.out.println(rabbit); // 6
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.**
```java
Integer i = null;
System.out.println(i instanceof Integer);
```
In ra gì?

<details><summary>Đáp án</summary>

`false`. `instanceof` trên biến trỏ `null` luôn trả `false`, không ném `NullPointerException`.
</details>

**Q2.**
```java
int x = 3;
boolean b = (x == 3) | (++x == 5);
System.out.println(x);
```
`x` bằng bao nhiêu?

<details><summary>Đáp án</summary>

`4`. Toán tử `|` (không phải `||`) **luôn evaluate cả 2 vế** dù vế trái đã `true`, nên `++x` vẫn
chạy, `x` tăng từ 3 lên 4.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
