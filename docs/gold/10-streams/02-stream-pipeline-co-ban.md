# 10.2. Stream Pipeline: Source, Intermediate, Terminal

> 🥇 Gold — Chương 10: Streams · Domain thi: Functional Programming (Stream) · ⏱ ~50 phút

## Lý thuyết

3 phần của pipeline: **Source** (nguồn) → **Intermediate operations** (0 hoặc nhiều, trả về
stream) → **Terminal operation** (đúng 1, trả kết quả và "dùng hết" stream).

| So sánh | Intermediate | Terminal |
|---|---|---|
| Bắt buộc? | Không | Có |
| Số lần trong pipeline | 0 hoặc nhiều | Đúng 1 |
| Trả về stream? | Có | Không |
| Chạy ngay khi gọi? | **Không** (lazy) | **Có** (kích hoạt cả pipeline) |
| Stream còn dùng được sau đó? | Có | **Không** |

**Lazy evaluation**: intermediate operation chỉ thật sự chạy khi có terminal operation kích hoạt.

### Tạo Stream

```java
Stream.empty();                     // 0 phần tử
Stream.of(1, 2, 3);                  // từ varargs
list.stream();                        // từ Collection
list.parallelStream();                 // chạy song song

Stream.generate(Math::random);          // vô hạn, dùng Supplier
Stream.iterate(1, n -> n + 2);           // vô hạn, seed + UnaryOperator
Stream.iterate(1, n -> n < 100, n -> n + 2);  // CÓ ĐIỀU KIỆN DỪNG (Predicate) - hữu hạn
```
`Stream.iterate` 3 tham số dùng dấu **phẩy**, không phải `;` như vòng `for` — bẫy hay gặp.

### Terminal operation — bảng bắt buộc thuộc

| Method | Với stream vô hạn | Trả về | Là reduction? |
|---|---|---|---|
| `count()` | Không dừng | `long` | Có |
| `min()`/`max()` | Không dừng | `Optional<T>` | Có |
| `findAny()`/`findFirst()` | **Dừng được** | `Optional<T>` | Không |
| `allMatch()`/`anyMatch()`/`noneMatch()` | Tùy dữ liệu | `boolean` | Không |
| `forEach()` | Không dừng | `void` | Không |
| `reduce()` | Không dừng | tùy | Có |
| `collect()` | Không dừng | tùy | Có |

```java
Stream<String> s = Stream.of("monkey", "gorilla", "bonobo");
s.count();   // 3

Stream.of("monkey", "ape", "bonobo").min((a,b) -> a.length() - b.length())
    .ifPresent(System.out::println);   // ape

Stream.generate(() -> "chimp").findAny();   // TERMINATES dù stream vô hạn - chỉ cần 1 phần tử
```

**Không dùng for-each trên Stream** — `Stream` không implement `Iterable`:
```java
for (Integer i : Stream.of(1)) {}   // DOES NOT COMPILE
```

### `reduce()` — 3 overload

```java
T reduce(T identity, BinaryOperator<T> accumulator)
Optional<T> reduce(BinaryOperator<T> accumulator)
<U> U reduce(U identity, BiFunction<U,T,U> accumulator, BinaryOperator<U> combiner)
```

```java
Stream.of("w","o","l","f").reduce("", (s, c) -> s + c);   // "wolf"
Stream.<Integer>of(3, 5, 6).reduce((a, b) -> a * b);        // Optional[90] - không identity -> trả Optional
```
Không có `identity`: stream rỗng → `Optional.empty()`; 1 phần tử → trả luôn phần tử đó (không
gọi accumulator); nhiều phần tử → áp accumulator tuần tự.

### `collect()` — mutable reduction

```java
StringBuilder word = stream.collect(StringBuilder::new, StringBuilder::append, StringBuilder::append);
// supplier, accumulator, combiner
```
Thường dùng `Collectors` có sẵn (`toList()`, `toSet()`, `joining()`...) thay vì tự viết 3 tham số.

## Intermediate operation

| Method | Ý nghĩa |
|---|---|
| `filter(Predicate)` | Lọc |
| `distinct()` | Loại trùng (dùng `equals()`) |
| `limit(n)` / `skip(n)` | Giới hạn / bỏ qua |
| `map(Function)` | Biến đổi 1-1 |
| `flatMap(Function)` | "Làm phẳng" stream lồng nhau thành 1 tầng |
| `sorted()` / `sorted(Comparator)` | Sắp xếp |
| `peek(Consumer)` | Debug, không đổi stream (tránh dùng để sửa state!) |

```java
Stream.of(zero, one, two).flatMap(List::stream).forEach(System.out::println);   // gộp các List thành 1 stream phẳng

Stream.of("brown", "bear").sorted(Comparator::reverseOrder);   // DOES NOT COMPILE
// Comparator::reverseOrder là Supplier<Comparator>, không phải Comparator - sai kiểu tham số
```

### Thứ tự intermediate quyết định pipeline có "treo" hay không

```java
// TREO VĨNH VIỄN - sorted() chờ TOÀN BỘ dữ liệu nhưng stream vô hạn
Stream.generate(() -> "Elsa").filter(n -> n.length() == 4).sorted().limit(2).forEach(System.out::println);

// CHẠY BÌNH THƯỜNG - limit() giới hạn TRƯỚC khi sorted() chạy
Stream.generate(() -> "Elsa").filter(n -> n.length() == 4).limit(2).sorted().forEach(System.out::println);
```
**Nguyên tắc**: `sorted()`, `distinct()` (khi cần xét toàn bộ), `count()`, `min/max` **cần dữ liệu
đầy đủ** — đặt `limit()` **trước** các operation này khi làm việc với stream vô hạn.

### Stream gắn với dữ liệu nguồn TẠI THỜI ĐIỂM chạy terminal operation (không phải lúc khai báo)

```java
var cats = new ArrayList<String>();
cats.add("Annie"); cats.add("Ripley");
var stream = cats.stream();   // CHƯA đọc dữ liệu, chỉ "biết chỗ tìm"
cats.add("KC");
System.out.println(stream.count());   // 3 - đọc dữ liệu THẬT SỰ lúc count() chạy, đã có 3 phần tử
```

## Bài tập

1. Viết pipeline: lọc số chẵn từ `List<Integer>`, nhân đôi, sắp xếp giảm dần, in ra.
2. Giải thích vì sao đoạn sau treo mãi: `Stream.iterate(1, n -> n+1).filter(n -> n > 1000000000).findFirst()` — treo hay không? (gợi ý: so sánh với sorted()).
3. Viết `reduce()` tính tích các số trong `List<Integer>`, có identity = 1.
4. `Stream.of(1,2,3).map(x -> x * 2).filter(x -> x > 2).count();` — kết quả là gì? Có bao nhiêu
   intermediate operation, bao nhiêu terminal?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;
import java.util.stream.*;

public class StreamPipelineDemo {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3, 4, 5, 6);
        nums.stream()
            .filter(n -> n % 2 == 0)
            .map(n -> n * 2)
            .sorted(Comparator.reverseOrder())
            .forEach(System.out::println); // 12, 8, 4

        int product = Stream.of(1, 2, 3, 4).reduce(1, (a, b) -> a * b);
        System.out.println(product); // 24
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `findFirst()` có "treo" trên stream vô hạn không?

<details><summary>Đáp án</summary>

Không. `findFirst()`/`findAny()` chỉ cần **1 phần tử** để trả kết quả nên dừng ngay, khác
`count()`/`min()`/`max()`/`sorted()` cần duyệt hết dữ liệu.
</details>

**Q2.** Đặt `limit()` trước hay sau `sorted()` khi làm việc với stream vô hạn để tránh treo?

<details><summary>Đáp án</summary>

**Trước.** `limit()` phải đứng trước `sorted()` để giới hạn số phần tử thành hữu hạn trước khi
`sorted()` (vốn cần toàn bộ dữ liệu) chạy.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
