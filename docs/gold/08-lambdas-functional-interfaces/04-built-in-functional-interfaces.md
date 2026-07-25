# 8.4. Functional Interface có sẵn (java.util.function)

> 🥇 Gold — Chương 8: Lambdas & Functional Interfaces · Domain thi: Functional Programming · ⏱ ~50 phút

## Lý thuyết

### 9 interface lõi — BẮT BUỘC THUỘC LÒNG, ra thi rất nhiều

| Interface | Return | Method | Số tham số |
|---|---|---|---|
| `Supplier<T>` | `T` | `get()` | 0 |
| `Consumer<T>` | `void` | `accept(T)` | 1 |
| `BiConsumer<T,U>` | `void` | `accept(T,U)` | 2 |
| `Predicate<T>` | `boolean` | `test(T)` | 1 |
| `BiPredicate<T,U>` | `boolean` | `test(T,U)` | 2 |
| `Function<T,R>` | `R` | `apply(T)` | 1 |
| `BiFunction<T,U,R>` | `R` | `apply(T,U)` | 2 |
| `UnaryOperator<T>` | `T` | `apply(T)` | 1 (input=output cùng kiểu) |
| `BinaryOperator<T>` | `T` | `apply(T,T)` | 2 (cùng kiểu) |

`UnaryOperator<T> extends Function<T,T>`, `BinaryOperator<T> extends BiFunction<T,T,T>` — chọn
kiểu càng cụ thể càng tốt khi có nhiều interface cùng khớp.

```java
Supplier<LocalDate> s = LocalDate::now;
Consumer<String> c = System.out::println;
BiConsumer<String, Integer> bc = map::put;
Predicate<String> p = String::isEmpty;
Function<String, Integer> f = String::length;
UnaryOperator<String> u = String::toUpperCase;
BinaryOperator<String> b = String::concat;
```

### Mẹo phân biệt nhanh khi đọc đề

- Trả `boolean`/`Boolean` → nghĩ ngay **Predicate**, trừ khi generic ghi rõ `Boolean` (khi đó
  mới là `Function<T, Boolean>`).
- 0 tham số, có trả về → **Supplier**.
- Có tham số, không trả gì (`void`) → **Consumer**.
- Input/output cùng kiểu → ưu tiên **UnaryOperator/BinaryOperator** hơn `Function`/`BiFunction`.

```java
Function<List<String>> ex1 = x -> x.get(0);   // DOES NOT COMPILE - Function cần 2 generic (input, output)
UnaryOperator<Long> ex2 = (Long l) -> 3.14;    // DOES NOT COMPILE - phải trả về Long, không phải double
```

### Convenience method — nối các functional interface lại

| Interface | Method | Ý nghĩa |
|---|---|---|
| `Consumer` | `andThen(Consumer)` | Chạy tuần tự, **cùng input** cho cả 2 |
| `Function` | `andThen(Function)` | Chạy `this` trước, rồi truyền kết quả cho tham số |
| `Function` | `compose(Function)` | Chạy tham số **trước**, rồi mới chạy `this` |
| `Predicate` | `and()`, `or()`, `negate()` | Kết hợp logic |

```java
Function<Integer,Integer> before = x -> x + 1;
Function<Integer,Integer> after = x -> x * 2;
after.compose(before).apply(3);   // before(3)=4, rồi after(4)=8 -> 8
after.andThen(before).apply(3);    // after(3)=6, rồi before(6)=7 -> 7

Predicate<String> egg = s -> s.contains("egg");
Predicate<String> brown = s -> s.contains("brown");
Predicate<String> brownEggs = egg.and(brown);
Predicate<String> otherEggs = egg.and(brown.negate());
```

### Functional interface cho primitive — tránh autobox tốn kém

Nhóm chính: `DoubleSupplier`, `IntSupplier`, `LongSupplier`, `DoubleConsumer`, `IntConsumer`,
`LongConsumer`, `DoublePredicate`, `IntPredicate`, `LongPredicate`, `DoubleFunction<R>`,
`IntFunction<R>`, `LongFunction<R>`, `DoubleUnaryOperator`, `IntUnaryOperator`,
`LongUnaryOperator`, `DoubleBinaryOperator`, `IntBinaryOperator`, `LongBinaryOperator`.

Nhóm chuyển đổi kiểu: `ToIntFunction<T>`, `ToDoubleFunction<T>`, `ToLongFunction<T>`,
`IntToDoubleFunction`, `DoubleToIntFunction`, v.v — tên interface tự mô tả input/output.

`BooleanSupplier` là trường hợp đặc biệt duy nhất cho `boolean` (không có Consumer/Predicate
riêng cho boolean).

## Bài tập

1. Chọn đúng functional interface cho mỗi mô tả:
   - Nhận `String`, trả `boolean`.
   - Không nhận gì, trả `int`.
   - Nhận `int`, trả `int`.
   - Nhận `String`, `String`, trả `void`.
2. `Function<Integer,Integer> a = x -> x + 1; Function<Integer,Integer> b = x -> x * 3;` —
   `a.andThen(b).apply(2)` và `a.compose(b).apply(2)` trả về gì?
3. Viết `Predicate<Integer> isEven` và `isPositive`, kết hợp bằng `.and()` thành
   `isPositiveEven`.
4. `DoubleToIntFunction` và `ToIntFunction<Double>` khác nhau gì về hiệu năng/bản chất?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.function.*;

public class BuiltInFunctionalDemo {
    public static void main(String[] args) {
        Predicate<Integer> isEven = x -> x % 2 == 0;
        Predicate<Integer> isPositive = x -> x > 0;
        Predicate<Integer> positiveEven = isEven.and(isPositive);
        System.out.println(positiveEven.test(4));  // true
        System.out.println(positiveEven.test(-4)); // false

        Function<Integer, Integer> plusOne = x -> x + 1;
        Function<Integer, Integer> timesThree = x -> x * 3;
        System.out.println(plusOne.andThen(timesThree).apply(2));  // (2+1)*3=9
        System.out.println(plusOne.compose(timesThree).apply(2));   // (2*3)+1=7
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Interface nào nhận 0 tham số và trả về `T`?

<details><summary>Đáp án</summary>

`Supplier<T>`, method `get()`.
</details>

**Q2.** `Function.compose()` và `Function.andThen()` khác nhau ở thứ tự chạy như thế nào?

<details><summary>Đáp án</summary>

`a.compose(b)`: chạy **`b` trước**, rồi lấy kết quả đưa vào `a`. `a.andThen(b)`: chạy **`a`
trước**, rồi lấy kết quả đưa vào `b` — ngược thứ tự nhau dù cùng "nối 2 function".
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
