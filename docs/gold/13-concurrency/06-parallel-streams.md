# 13.6. Parallel Stream

> 🥇 Gold — Chương 13: Concurrency · Domain thi: Concurrency · ⏱ ~35 phút

## Lý thuyết

```java
collection.stream().parallel();   // từ stream tuần tự
collection.parallelStream();       // trực tiếp từ Collection
```
Parallel stream chia nhỏ dữ liệu, xử lý trên **nhiều thread cùng lúc** → nhanh hơn nhưng **mất
thứ tự đảm bảo**.

### `forEach()` vs `forEachOrdered()`

```java
list.parallelStream().forEach(...)          // thứ tự KHÔNG đoán trước
list.parallelStream().forEachOrdered(...)     // giữ đúng thứ tự, NHƯNG mất bớt lợi ích song song
```

### `findAny()` trên parallel — càng "random" hơn cả serial

`findFirst()`, `limit()`, `skip()` vẫn **giữ đúng thứ tự** trên parallel stream, nhưng **hiệu
năng có thể kém hơn** vì cần đồng bộ giữa các thread.

### `reduce()` trên parallel — accumulator/combiner PHẢI độc lập thứ tự (associative)

```java
List.of(1,2,3,4,5,6).parallelStream().reduce(0, (a,b) -> a - b);   // KHÔNG ổn định - phép trừ không associative
List.of("w","o","l","f").parallelStream().reduce("X", String::concat);  // "XwXoXlXf" thay vì "Xwolf"
// identity bị áp dụng NHIỀU LẦN trên các phần dữ liệu con khác nhau, không chỉ 1 lần như serial
```
**Khuyến nghị**: dùng bản `reduce()` **3 tham số** (identity, accumulator, combiner) khi làm việc
với parallel stream để JVM chia việc hiệu quả và đúng đắn hơn.

### `collect()` — cần Collector có tính CONCURRENT + UNORDERED để thật sự chạy song song

```java
parallelStream.collect(Collectors.toSet());   // KHÔNG phải parallel reduction thật (toSet thiếu CONCURRENT)
parallelStream.collect(Collectors.toConcurrentMap(...));    // CÓ - CONCURRENT + UNORDERED
parallelStream.collect(Collectors.groupingByConcurrent(...)); // CÓ
```
`toConcurrentMap()`/`groupingByConcurrent()` trả về `ConcurrentMap` (thường là
`ConcurrentHashMap`) thay vì `Map`/`HashMap` thường.

### Tránh lambda "stateful" trong parallel stream

```java
var data = Collections.synchronizedList(new ArrayList<Integer>());
source.filter(...).forEach(i -> data.add(i));   // TỆ - sửa state bên ngoài, kết quả có thể sai thứ tự
// Nên dùng:
source.filter(...).collect(Collectors.toList());   // stateless, an toàn với parallel
```

## Bài tập

1. So sánh thời gian chạy (khái niệm) giữa `stream()` và `parallelStream()` cho tác vụ "nặng"
   lặp 1 triệu lần đơn giản (không I/O) — có chắc parallel luôn nhanh hơn không?
2. Viết `reduce()` 3 tham số tính tổng độ dài các String trong `List<String>` bằng parallel
   stream.
3. Giải thích vì sao `Collectors.toSet()` không tận dụng được parallel reduction thật sự.
4. Sửa 1 đoạn code có lambda "stateful" (ghi vào list bên ngoài) thành phiên bản stateless dùng
   `collect()`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;
import java.util.stream.*;

public class ParallelStreamDemo {
    public static void main(String[] args) {
        int sum = List.of(1, 2, 3, 4, 5).parallelStream()
            .reduce(0, Integer::sum, Integer::sum);
        System.out.println(sum); // 15

        Map<Integer, List<String>> grouped = Stream.of("lions", "tigers", "bears")
            .parallel()
            .collect(Collectors.groupingByConcurrent(String::length));
        System.out.println(grouped);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `parallelStream().findFirst()` có giữ đúng thứ tự phần tử đầu tiên không?

<details><summary>Đáp án</summary>

Có. `findFirst()` (khác `findAny()`) vẫn tôn trọng thứ tự dù chạy song song, chỉ đánh đổi bằng
hiệu năng thấp hơn do cần đồng bộ giữa các thread.
</details>

**Q2.** Vì sao không nên dùng `reduce()` với accumulator không associative (VD phép trừ) trên
parallel stream?

<details><summary>Đáp án</summary>

Vì parallel stream chia dữ liệu thành nhiều phần xử lý độc lập rồi gộp lại — nếu phép toán phụ
thuộc thứ tự (không associative), kết quả cuối cùng sẽ **không xác định/không nhất quán** giữa
các lần chạy.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
