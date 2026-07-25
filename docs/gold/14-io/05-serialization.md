# 14.5. Serialization

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~40 phút

## Lý thuyết

**Serialization** = chuyển object trong bộ nhớ thành byte stream (để lưu file/truyền mạng).
**Deserialization** = chiều ngược lại.

### `Serializable` — marker interface (KHÔNG có method nào)

```java
public class Gorilla implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private int age;
    private transient String favoriteFood;   // KHÔNG serialize field này
}
```

### Điều kiện để class thật sự serialize được

1. Class đánh dấu `implements Serializable`.
2. **Mọi** field instance phải: cũng serializable, HOẶC đánh dấu `transient`, HOẶC là `null` lúc
   serialize.

Quy tắc 2 áp dụng **đệ quy** — 1 object chứa object khác không serializable thì cũng lỗi:
```java
class Cat implements Serializable { private Tail tail = new Tail(); }
class Tail implements Serializable { private Fur fur = new Fur(); }
class Fur {}   // KHÔNG implements Serializable -> Cat KHÔNG THẬT SỰ serialize được (lỗi ở field fur)
```
Sửa: đánh dấu `fur` là `transient`, hoặc cho `Fur implements Serializable`.

Vi phạm quy tắc → ném `NotSerializableException` lúc **runtime** (không phát hiện lúc compile).

### `transient` — field bị BỎ QUA khi serialize, phục hồi = default value lúc deserialize

```java
private transient String favoriteFood;   // sau deserialize: null (default của String)
```
`static` field **không** bị serialize (dù không đánh dấu `transient`) vì nó thuộc về class, không
thuộc instance.

### `ObjectOutputStream`/`ObjectInputStream`

```java
try (var out = new ObjectOutputStream(new BufferedOutputStream(new FileOutputStream(file)))) {
    out.writeObject(gorilla);
}
try (var in = new ObjectInputStream(new BufferedInputStream(new FileInputStream(file)))) {
    while (true) {
        Object obj = in.readObject();     // ném ClassNotFoundException (checked)
        if (obj instanceof Gorilla g) list.add(g);
    }
} catch (EOFException e) { }   // dùng để phát hiện HẾT stream khi đọc nhiều object liên tiếp
```
`readObject()` khai báo **2** checked exception: `IOException` và `ClassNotFoundException`.

### Quá trình tạo object khi deserialize — BẪY LỚN NHẤT của chương

**Constructor và instance initializer của class serializable KHÔNG được gọi lại** khi
deserialize! Java chỉ gọi constructor **không tham số của class cha KHÔNG serializable đầu
tiên** tìm thấy trong cây kế thừa (thường chỉ là `Object`).

```java
public class Chimpanzee implements Serializable {
    private transient String name;      // transient -> null sau deserialize
    private transient int age = 10;      // transient -> 0 sau deserialize (default value, KHÔNG phải 10!)
    private static char type = 'C';       // static -> KHÔNG serialize, giữ giá trị hiện tại của class
    { this.age = 14; }                    // instance initializer -> KHÔNG chạy khi deserialize
    public Chimpanzee() { this.name = "Unknown"; this.age = 12; }  // constructor -> KHÔNG chạy khi deserialize
}
```
Sau deserialize: `name = null`, `age = 0` (default `int`, bất chấp mọi logic gán 10/12/14 trong
code) — vì cả field đều `transient`, còn constructor/initializer hoàn toàn bị bỏ qua.

### Record

```java
record Data(String name) {}                       // KHÔNG serializable (thiếu implements)
record Data(String name) implements Serializable {} // ĐÚNG - phải khai báo tường minh như class thường
```

## Bài tập

1. Viết class `Employee implements Serializable` có field `transient` cho `password`.
2. Giải thích tại sao class chứa field kiểu class KHÔNG serializable sẽ tự động "hỏng" theo (trừ
   khi đánh dấu `transient`).
3. `writeObject()`/`readObject()` khai báo những checked exception nào?
4. Sau khi deserialize, field `transient int count = 5;` có giá trị bao nhiêu? Vì sao không phải 5?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.io.*;

public class SerializationDemo {
    record Point(int x, int y) implements Serializable {}

    public static void main(String[] args) throws Exception {
        var p = new Point(3, 4);
        try (var out = new ObjectOutputStream(new FileOutputStream("point.data"))) {
            out.writeObject(p);
        }
        try (var in = new ObjectInputStream(new FileInputStream("point.data"))) {
            Point loaded = (Point) in.readObject();
            System.out.println(loaded); // Point[x=3, y=4]
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Field `transient` sau khi deserialize có giá trị gì?

<details><summary>Đáp án</summary>

Giá trị **default** theo kiểu dữ liệu (`null` cho object, `0`/`0.0`/`false` cho primitive) — bất
kể logic gán giá trị nào trong constructor hay khai báo field.
</details>

**Q2.** Constructor của class serializable có được gọi khi deserialize không?

<details><summary>Đáp án</summary>

**Không.** Chỉ constructor không-tham-số của class cha **không serializable** gần nhất (thường
là `Object`) được gọi — mọi constructor/instance initializer của chính class đó bị bỏ qua hoàn
toàn.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
