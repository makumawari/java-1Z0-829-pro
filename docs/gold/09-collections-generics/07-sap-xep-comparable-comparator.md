# 9.7. Sắp xếp: Comparable & Comparator

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~40 phút

## Lý thuyết

### Comparable — định nghĩa "thứ tự tự nhiên" NGAY TRONG class

```java
public interface Comparable<T> { int compareTo(T o); }

public class Duck implements Comparable<Duck> {
    private String name;
    public int compareTo(Duck d) { return name.compareTo(d.name); }
}
```
Quy tắc trả về của `compareTo()`:
- `0` → 2 object bằng nhau.
- **âm** → object hiện tại **nhỏ hơn** tham số.
- **dương** → object hiện tại **lớn hơn** tham số.

```java
return id - a.id;   // ascending theo id
return a.id - id;   // descending theo id
```

### Comparator — định nghĩa thứ tự BÊN NGOÀI object, không cần sửa class gốc

```java
public interface Comparator<T> { int compare(T o1, T o2); }

Comparator<Duck> byWeight = (d1, d2) -> d1.getWeight() - d2.getWeight();
Comparator<Duck> byWeight2 = Comparator.comparing(Duck::getWeight);
```

### Bảng so sánh — BẪY KINH ĐIỂN NHẤT CHƯƠNG, học thuộc lòng

| | Comparable | Comparator |
|---|---|---|
| Package | `java.lang` (không cần import) | `java.util` (cần import) |
| Class object cần implement? | **Có** | **Không** (viết riêng, độc lập) |
| Tên method | `compareTo()` | `compare()` |
| Số tham số | 1 | 2 |
| Thường viết bằng lambda? | Hiếm | Phổ biến |

```java
var wrong = new Comparator<Duck>() {
    public int compareTo(Duck d1, Duck d2) { ... }   // DOES NOT COMPILE - sai tên method!
};
```

### Static/default helper method của Comparator — dùng method reference cực gọn

| Method | Ý nghĩa |
|---|---|
| `Comparator.comparing(fn)` | Sort theo kết quả `fn` |
| `Comparator.comparingInt/Double/Long(fn)` | Tránh autobox, hiệu năng tốt hơn |
| `Comparator.naturalOrder()` | Dùng `compareTo()` sẵn có |
| `Comparator.reverseOrder()` | Đảo ngược `compareTo()` sẵn có |
| `.reversed()` | Đảo ngược Comparator hiện tại |
| `.thenComparing(fn)` | Tiêu chí phụ khi tiêu chí chính bằng nhau |

```java
Comparator<Squirrel> c = Comparator.comparing(Squirrel::getSpecies)
    .thenComparingInt(Squirrel::getWeight);   // trùng species -> so tiếp theo weight

var desc = Comparator.comparing(Squirrel::getSpecies).reversed();
```

### Sort & tìm kiếm

```java
Collections.sort(list);            // cần list chứa phần tử Comparable, không thì DOES NOT COMPILE
Collections.sort(list, comparator); // dùng Comparator, KHÔNG cần Comparable
list.sort(comparator);              // gọi trực tiếp trên list
Collections.binarySearch(list, key); // list PHẢI đã sort trước, không thì kết quả không xác định
```

```java
record Rabbit(int id) {}
List<Rabbit> rabbits = new ArrayList<>();
Collections.sort(rabbits);   // DOES NOT COMPILE - Rabbit không implement Comparable
Collections.sort(rabbits, (r1, r2) -> r1.id() - r2.id());   // OK dùng Comparator
```

### `TreeSet`/`TreeMap` yêu cầu Comparable HOẶC Comparator — kiểm tra lúc RUNTIME, không phải compile

```java
Set<Rabbit> rabbits = new TreeSet<>();
rabbits.add(new Rabbit(1));   // COMPILE OK, nhưng RUNTIME: ClassCastException (Rabbit không Comparable)

Set<Rabbit> ok = new TreeSet<>((r1, r2) -> r1.id() - r2.id());   // truyền Comparator -> an toàn
```

### `compareTo()` nên nhất quán với `equals()`

Nguyên tắc: nếu `x.compareTo(y) == 0` thì `x.equals(y)` cũng nên `true` — không bắt buộc về compile
nhưng vi phạm dễ gây hành vi lạ trong `TreeSet`/`TreeMap` (VD 2 object "coi như trùng" theo sort
nhưng theo `equals()` lại khác nhau, dẫn tới mất phần tử khi add vào TreeSet).

## Bài tập

1. Viết class `Book implements Comparable<Book>` sort theo `title` tăng dần.
2. Viết `Comparator<Book>` sort theo `year` giảm dần, nếu bằng thì theo `title` tăng dần
   (`thenComparing`).
3. Giải thích tại sao đoạn sau không compile:
   ```java
   Comparator<Book> c = new Comparator<Book>() {
       public int compareTo(Book b1, Book b2) { return 0; }
   };
   ```
4. `TreeSet<Book>` không truyền Comparator, `Book` không implement `Comparable` — lỗi gì, khi nào
   phát hiện (compile hay runtime)?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class SortDemo {
    record Book(String title, int year) {}

    public static void main(String[] args) {
        List<Book> books = new ArrayList<>(List.of(
            new Book("Java", 2021), new Book("Kotlin", 2019), new Book("Java", 2019)
        ));
        Comparator<Book> c = Comparator.comparing(Book::title)
            .thenComparingInt(Book::year);
        books.sort(c);
        books.forEach(System.out::println);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Comparable` và `Comparator`, cái nào cần class object tự implement?

<details><summary>Đáp án</summary>

`Comparable` — bắt buộc chính class đó `implements Comparable<T>`. `Comparator` viết hoàn toàn
độc lập, không đụng vào class gốc.
</details>

**Q2.** `new TreeSet<Rabbit>()` với `Rabbit` không `Comparable` — lỗi xuất hiện khi nào?

<details><summary>Đáp án</summary>

**Runtime**, cụ thể là khi gọi `add()` phần tử đầu tiên — ném `ClassCastException`. Việc thiếu
`Comparable` **không** bị bắt lúc biên dịch.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
