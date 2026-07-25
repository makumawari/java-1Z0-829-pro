# 9.8. Generics: Class, Type Erasure, Bounded Wildcard

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~50 phút

## Lý thuyết

### Vì sao cần Generics

Không có generics, `List` chứa `Object`, phải tự cast → dễ `ClassCastException` lúc runtime.
Generics đẩy lỗi này lên **compile-time**.

### Tạo generic class

```java
public class Crate<T> {
    private T contents;
    public T lookInCrate() { return contents; }
    public void packCrate(T contents) { this.contents = contents; }
}
```
Quy ước đặt tên: `E` (element), `K`/`V` (map key/value), `N` (number), `T` (type), `S,U,V...`
(nhiều generic).

### Type erasure — bản chất runtime KHÔNG còn generic

Compiler thay `T` bằng `Object` (hoặc bound cụ thể) sau khi biên dịch, tự chèn cast hộ. Hệ quả:

```java
// KHÔNG overload được (cùng erasure -> cùng signature List)
protected void chew(List<Object> input) {}
protected void chew(List<Double> input) {}   // DOES NOT COMPILE

// Override generic method: generic type PHẢI khớp CHÍNH XÁC, không chỉ covariant
public List<CharSequence> play() { ... }      // ở lớp cha
public List<String> play() { ... }             // DOES NOT COMPILE - String khác CharSequence dù là subtype
public ArrayList<CharSequence> play() { ... }   // OK - ArrayList là subtype của List, generic type GIỮ NGUYÊN
```

Không làm được với generic type (do type erasure): `new T()`, tạo mảng generic `new T[]`, dùng
`instanceof` với generic cụ thể, dùng primitive làm generic type, dùng generic type cho biến
`static`.

### Generic interface — 3 cách implement

```java
public interface Shippable<T> { void ship(T t); }

class ShippableRobotCrate implements Shippable<Robot> { public void ship(Robot t) {} }     // cụ thể hoá
class ShippableAbstractCrate<U> implements Shippable<U> { public void ship(U t) {} }          // generic tiếp tục
class ShippableCrate implements Shippable { public void ship(Object t) {} }                      // raw type (cảnh báo, vẫn compile)
```

### Generic method — khai báo type parameter TRƯỚC return type

```java
public static <T> void prepare(T t) { }
public static <T> T identity(T t) { return t; }
public static T noGood(T t) { return t; }   // DOES NOT COMPILE - thiếu <T> khai báo trước return type
```
Generic type ở method **độc lập** với generic type ở class, kể cả trùng tên `T`:
```java
public class TrickyCrate<T> {
    public <T> T tricky(T t) { return t; }   // T ở đây KHÁC T của class, dù trùng chữ
}
```

### Bounded wildcard — 3 loại

| Loại | Cú pháp | Ý nghĩa |
|---|---|---|
| Unbounded | `List<?>` | Kiểu bất kỳ, chỉ đọc kiểu `Object` |
| Upper-bounded | `List<? extends Number>` | Kiểu **là hoặc kế thừa** `Number` |
| Lower-bounded | `List<? super Integer>` | Kiểu **là hoặc là cha** của `Integer` |

`List<String>` **không gán được** cho `List<Object>` (dù `String` là subtype `Object`) — generic
**không covariant** như mảng. Đây là lý do cần wildcard:
```java
List<String> strings = new ArrayList<>();
List<Object> objects = strings;   // DOES NOT COMPILE
List<?> anything = strings;        // OK - unbounded wildcard chấp nhận
```

### Upper-bounded (`? extends`) — chỉ ĐỌC được, KHÔNG THÊM được (trừ null)

```java
List<? extends Bird> birds = new ArrayList<Bird>();
birds.add(new Sparrow());   // DOES NOT COMPILE - Java không biết chắc list thật sự chứa kiểu gì
birds.add(new Bird());       // DOES NOT COMPILE
```
Lý do: compiler không biết list thật sự là `List<Bird>` hay `List<Sparrow>` hay kiểu con khác —
thêm bất kỳ gì đều có thể vi phạm kiểu thật.

### Lower-bounded (`? super`) — THÊM được, đọc ra chỉ chắc chắn là `Object`

```java
public static void addSound(List<? super String> list) {
    list.add("quack");   // OK - chắc chắn an toàn vì list chứa String hoặc kiểu cha của String
}
addSound(new ArrayList<String>());   // OK
addSound(new ArrayList<Object>());    // OK
addSound(new ArrayList<Integer>());    // DOES NOT COMPILE - Integer không phải String hay cha của String
```

### Bảng quyết định nhanh (khi viết method nhận List)

| Muốn | Dùng |
|---|---|
| Chỉ đọc, chấp nhận mọi kiểu con | `List<? extends T>` |
| Chỉ ghi, chấp nhận mọi kiểu cha | `List<? super T>` |
| Không quan tâm, chỉ đọc như Object | `List<?>` |
| Đọc VÀ ghi đúng 1 kiểu cụ thể | `List<T>` |

## Bài tập

1. Viết generic class `Box<T>` với `set(T)`/`get()`.
2. Giải thích vì sao `List<Integer> li = new ArrayList<>(); List<Object> lo = li;` không compile.
3. Viết method `sum(List<? extends Number> list)` tính tổng — giải thích vì sao dùng `? extends`
   thay vì `List<Number>` trực tiếp.
4. Viết method `addDefaults(List<? super Integer> list)` thêm số `0` vào list — test với
   `List<Integer>` và `List<Number>`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class GenericsDemo {
    static class Box<T> {
        private T content;
        void set(T content) { this.content = content; }
        T get() { return content; }
    }

    static double sum(List<? extends Number> list) {
        double total = 0;
        for (Number n : list) total += n.doubleValue();
        return total;
    }

    public static void main(String[] args) {
        Box<String> box = new Box<>();
        box.set("hello");
        System.out.println(box.get());

        System.out.println(sum(List.of(1, 2, 3)));      // 6.0
        System.out.println(sum(List.of(1.5, 2.5)));      // 4.0
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `List<? extends Number> list` có `.add(5)` được không?

<details><summary>Đáp án</summary>

Không (trừ `null`). Upper-bounded wildcard chỉ an toàn để **đọc**, không an toàn để **ghi** vì
compiler không biết kiểu cụ thể thật sự của list.
</details>

**Q2.** Vì sao 2 method `chew(List<Object>)` và `chew(List<Double>)` không overload được trong
cùng class?

<details><summary>Đáp án</summary>

Do **type erasure** — sau biên dịch cả 2 đều thành `chew(List)`, trùng signature, compiler báo
lỗi khai báo trùng lặp method.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
