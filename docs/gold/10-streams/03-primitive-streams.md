# 10.3. Primitive Stream (IntStream, LongStream, DoubleStream)

> 🥇 Gold — Chương 10: Streams · Domain thi: Functional Programming (Stream) · ⏱ ~35 phút

## Lý thuyết

3 primitive stream: `IntStream` (int/short/byte/char), `LongStream` (long), `DoubleStream`
(double/float) — tránh chi phí autobox khi xử lý số lượng lớn.

### Tạo primitive stream

```java
IntStream.of(1, 2, 3);
IntStream.range(1, 6);          // 1..5 (kết thúc EXCLUSIVE)
IntStream.rangeClosed(1, 5);    // 1..5 (kết thúc INCLUSIVE)
IntStream.iterate(1, n -> n + 1).limit(5);
```

### Method riêng chỉ có ở primitive stream

| Method | Trả về |
|---|---|
| `sum()` | `int`/`long`/`double` — **không** cần Optional (stream rỗng → trả `0`) |
| `average()` | `OptionalDouble` — luôn `OptionalDouble` dù stream loại nào |
| `max()`/`min()` | `OptionalInt`/`OptionalLong`/`OptionalDouble` |
| `summaryStatistics()` | `IntSummaryStatistics`/... — gồm `getCount/getSum/getMin/getMax/getAverage` |
| `boxed()` | Chuyển về `Stream<Wrapper>` |

```java
IntStream.rangeClosed(1, 10).average().getAsDouble();   // 5.5 - getAsDouble(), KHÔNG phải get()

IntSummaryStatistics stats = IntStream.of(3, 1, 4).summaryStatistics();
stats.getMax() - stats.getMin();   // tính range chỉ với 1 lần duyệt (2 terminal op riêng sẽ lỗi vì stream chỉ dùng 1 lần)
```

### Optional cho primitive — 3 loại riêng, KHÔNG dùng `Optional<Double>`

| | `OptionalDouble` | `OptionalInt` | `OptionalLong` |
|---|---|---|---|
| Lấy giá trị | `getAsDouble()` | `getAsInt()` | `getAsLong()` |
| `orElseGet()` nhận | `DoubleSupplier` | `IntSupplier` | `LongSupplier` |

### Mapping giữa các loại stream — 2 bảng bắt buộc thuộc

**Bảng 1 — tên method** (từ loại nguồn → loại đích):

| Nguồn \ Đích | `Stream<T>` | `DoubleStream` | `IntStream` | `LongStream` |
|---|---|---|---|---|
| `Stream<T>` | `map()` | `mapToDouble()` | `mapToInt()` | `mapToLong()` |
| `DoubleStream` | `mapToObj()` | `map()` | `mapToInt()` | `mapToLong()` |
| `IntStream` | `mapToObj()` | `mapToDouble()` | `map()` | `mapToLong()` |
| `LongStream` | `mapToObj()` | `mapToDouble()` | `mapToInt()` | `map()` |

**Quy tắc ghi nhớ**: cùng loại → `map()`; đích là object → `mapToObj()`; còn lại → `mapTo` +
tên kiểu đích.

```java
Stream<String> s = Stream.of("penguin", "fish");
IntStream lens = s.mapToInt(String::length);   // Stream<T> -> IntStream
lens.boxed();                                    // IntStream -> Stream<Integer> (autobox, không cần function)
```

`flatMap` cho primitive: `flatMapToInt()`, `flatMapToDouble()`, `flatMapToLong()`.

## Bài tập

1. Tính trung bình cộng của `int[] {2, 4, 6, 8}` bằng `IntStream`, chỉ 1 dòng.
2. `IntStream.range(1, 5)` và `IntStream.rangeClosed(1, 5)` khác nhau bao nhiêu phần tử?
3. Viết đoạn dùng `summaryStatistics()` lấy cả max, min, sum chỉ với 1 lần duyệt stream.
4. `Stream<Integer> s = Stream.of(1,2,3); IntStream i = s.mapToInt(x -> x);` — sau đó gọi
   `i.sum()` có ném exception khi stream rỗng không?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.stream.*;

public class PrimitiveStreamDemo {
    public static void main(String[] args) {
        var stats = IntStream.rangeClosed(1, 10).summaryStatistics();
        System.out.println(stats.getSum());     // 55
        System.out.println(stats.getAverage()); // 5.5
        System.out.println(stats.getMax());     // 10

        OptionalDouble avg = IntStream.of(2, 4, 6, 8).average();
        System.out.println(avg.getAsDouble());  // 5.0
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `IntStream.of().sum()` trên stream rỗng — kết quả gì?

<details><summary>Đáp án</summary>

`0`, không ném exception — khác `average()`/`max()`/`min()` sẽ trả `Optional` rỗng.
</details>

**Q2.** `average()` trên `IntStream` trả về kiểu gì?

<details><summary>Đáp án</summary>

`OptionalDouble` — luôn là `OptionalDouble` bất kể stream gốc là `IntStream`, `LongStream`, hay
`DoubleStream`, vì trung bình cộng có thể ra số thập phân.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
