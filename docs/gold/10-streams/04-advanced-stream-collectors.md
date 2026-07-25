# 10.4. Advanced Stream: Optional Chaining, Collectors nâng cao

> 🥇 Gold — Chương 10: Streams · Domain thi: Functional Programming (Stream) · ⏱ ~50 phút

## Lý thuyết

### Chaining Optional — dùng `map`/`filter`/`ifPresent` thay vì lồng `if`

```java
optional.map(n -> "" + n)
        .filter(s -> s.length() == 3)
        .ifPresent(System.out::println);
```
Nếu `map()` trả về **chính nó cũng là Optional** → bị lồng 2 lớp `Optional<Optional<T>>`, phải
dùng **`flatMap()`** để "làm phẳng":
```java
Optional<Integer> result = optional.map(Helper::calculator);      // DOES NOT COMPILE nếu calculator() trả Optional<Integer>
Optional<Integer> result2 = optional.flatMap(Helper::calculator); // OK
```

### Collectors cơ bản (không cần nhóm)

```java
Stream.of("lions","tigers","bears").collect(Collectors.joining(", "));   // "lions, tigers, bears"
Stream.of("lions","tigers","bears").collect(Collectors.averagingInt(String::length));  // Double
Stream.of("lions","tigers","bears").collect(Collectors.toSet());          // Set (implementation không đảm bảo)
Stream.of("lions","tigers","bears").collect(Collectors.toCollection(TreeSet::new));  // ép kiểu cụ thể
```

### `Collectors.toMap()` — key trùng ném exception nếu không xử lý

```java
Stream.of("lions","tigers","bears")
    .collect(Collectors.toMap(String::length, k -> k));
// IllegalStateException: Duplicate key 5 (lions, bears cùng độ dài 5)
```
Thêm tham số thứ 3 — merge function — để xử lý key trùng:
```java
Collectors.toMap(String::length, k -> k, (s1, s2) -> s1 + "," + s2);            // gộp value
Collectors.toMap(String::length, k -> k, (s1, s2) -> s1 + "," + s2, TreeMap::new); // + chỉ định loại Map
```

### `groupingBy()` — nhóm theo key, mặc định value là `List`

```java
Stream.of("lions","tigers","bears").collect(Collectors.groupingBy(String::length));
// {5=[lions, bears], 6=[tigers]}   -> Map<Integer, List<String>>

Collectors.groupingBy(String::length, Collectors.toSet());               // đổi value thành Set
Collectors.groupingBy(String::length, TreeMap::new, Collectors.toSet());  // + đổi loại Map thành TreeMap
Collectors.groupingBy(String::length, Collectors.counting());             // đếm số phần tử mỗi nhóm
```
> ⚠️ Function truyền cho `groupingBy()` **không được trả `null`** (Map không chấp nhận null key).

### `partitioningBy()` — TRƯỜNG HỢP ĐẶC BIỆT của grouping, key CHỈ có `true`/`false`

```java
Stream.of("lions","tigers","bears").collect(Collectors.partitioningBy(s -> s.length() <= 5));
// {false=[tigers], true=[lions, bears]}
```
Luôn có **đúng 2 key** (`true`, `false`) dù 1 bên rỗng — khác `groupingBy` số key linh hoạt theo
dữ liệu thật. **Không đổi được loại Map** của `partitioningBy` (luôn có sẵn cấu trúc riêng), chỉ
đổi được downstream collector cho value.

### `mapping()` — thêm 1 tầng biến đổi bên trong `groupingBy`

```java
Stream.of("lions","tigers","bears").collect(
    Collectors.groupingBy(String::length,
        Collectors.mapping(s -> s.charAt(0), Collectors.minBy((a,b) -> a - b))));
// {5=Optional[b], 6=Optional[t]}
```

### `teeing()` — chạy 2 Collector song song rồi gộp kết quả (Java 12+)

```java
record Separations(String spaceSeparated, String commaSeparated) {}
List.of("x","y","z").stream().collect(Collectors.teeing(
    Collectors.joining(" "),
    Collectors.joining(","),
    (s, c) -> new Separations(s, c)));
// Separations[spaceSeparated=x y z, commaSeparated=x,y,z]
```

## Bài tập

1. Viết đoạn nhóm `List<String>` theo độ dài, đếm số lượng mỗi nhóm (dùng `groupingBy` +
   `counting`).
2. `partitioningBy` với tất cả phần tử đều thỏa điều kiện — Map kết quả có bao nhiêu key?
3. Vì sao cần `flatMap` thay vì `map` khi hàm truyền vào trả về chính kiểu `Optional`?
4. Viết `Collectors.toMap` xử lý key trùng bằng cách **giữ giá trị lớn hơn**.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;
import java.util.stream.*;

public class AdvancedCollectorDemo {
    public static void main(String[] args) {
        var animals = Stream.of("lions", "tigers", "bears", "cats");
        Map<Integer, Long> countByLength = animals.collect(
            Collectors.groupingBy(String::length, Collectors.counting()));
        System.out.println(countByLength); // {4=1, 5=2, 6=1}

        Map<Boolean, List<String>> partitioned = Stream.of("lions", "tigers", "bears")
            .collect(Collectors.partitioningBy(s -> s.length() <= 5));
        System.out.println(partitioned); // {false=[tigers], true=[lions, bears]}
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `Collectors.toMap()` gặp key trùng mà không truyền merge function — điều gì xảy ra?

<details><summary>Đáp án</summary>

Ném `IllegalStateException: Duplicate key` lúc runtime.
</details>

**Q2.** `partitioningBy()` luôn trả Map có bao nhiêu key?

<details><summary>Đáp án</summary>

**Luôn đúng 2 key** — `true` và `false` — kể cả khi 1 trong 2 nhóm rỗng, khác với `groupingBy()`
có số key phụ thuộc dữ liệu thực tế.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
