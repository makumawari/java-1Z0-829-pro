# 9.1. Collection API chung (add, remove, forEach, removeIf...)

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~35 phút

## Lý thuyết

4 interface chính trong Java Collections Framework:

| Interface | Đặc điểm |
|---|---|
| `List` | Có thứ tự, cho phép trùng, truy cập theo index |
| `Set` | Không cho phép trùng |
| `Queue`/`Deque` | Xử lý theo thứ tự nhất định (FIFO/LIFO) |
| `Map` | Key-value, key không trùng — **không** implement `Collection` |

### Diamond operator `<>`

```java
List<Integer> list = new ArrayList<>();     // OK - suy luận từ vế trái
List<> list2 = new ArrayList<Integer>();     // DOES NOT COMPILE - <> chỉ dùng bên PHẢI dấu =
```

### Method chung — bảng tóm tắt

| Method | Ý nghĩa |
|---|---|
| `add(E)` | Thêm phần tử, trả `boolean` (List luôn `true`, Set `false` nếu đã tồn tại) |
| `remove(Object)` | Xoá phần tử khớp đầu tiên, trả `boolean` |
| `isEmpty()` / `size()` | Kiểm tra rỗng / đếm số phần tử |
| `clear()` | Xoá sạch |
| `contains(Object)` | Kiểm tra tồn tại (dùng `equals()`) |
| `removeIf(Predicate)` | Xoá theo điều kiện |
| `forEach(Consumer)` | Duyệt (thay cho vòng lặp) |
| `equals(Object)` | So sánh nội dung — `List` **quan tâm thứ tự**, `Set` **không** |

```java
Collection<String> list = new ArrayList<>();
list.add("Sparrow"); list.add("Sparrow");    // true, true - List cho phép trùng

Collection<String> set = new HashSet<>();
set.add("Sparrow"); set.add("Sparrow");       // true, false - Set từ chối trùng

list.removeIf(s -> s.startsWith("S"));         // Predicate
set.removeIf(String::isEmpty);                  // method reference

var list1 = List.of(1, 2); var list2 = List.of(2, 1);
list1.equals(list2);   // false - List quan tâm thứ tự
var set1 = Set.of(1, 2); var set2 = Set.of(2, 1);
set1.equals(set2);      // true - Set không quan tâm thứ tự
```

### Bẫy unboxing null

```java
var heights = new ArrayList<Integer>();
heights.add(null);          // hợp lệ - null gán được cho reference type
int h = heights.get(0);     // NullPointerException - unbox null thành int
```

### Iterator — cách duyệt cũ hơn for-each

```java
Iterator<String> iter = coll.iterator();
while (iter.hasNext()) {
    String s = iter.next();   // next() mới thật sự DI CHUYỂN con trỏ
}
```
`hasNext()` chỉ **kiểm tra**, không di chuyển; `next()` mới lấy phần tử **và** di chuyển tiếp.

## Bài tập

1. `Collection<String> c = new ArrayList<>(); c.add(null); c.contains(null);` — kết quả gì?
2. Viết đoạn dùng `removeIf` xoá mọi số âm khỏi `List<Integer>`.
3. So sánh `list1.equals(list2)` khi `list1 = List.of(1,2,3)` và `list2 = new
   LinkedList<>(List.of(1,2,3))` — cùng nội dung khác implementation có bằng nhau không?
4. Vòng lặp `while (iter.hasNext()) { coll.remove(iter.next()); }` có an toàn không? (gợi ý: tìm
   hiểu `ConcurrentModificationException` — chỉ cần nêu vấn đề, không cần code sửa)

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class CollectionApiDemo {
    public static void main(String[] args) {
        Collection<String> list = new ArrayList<>();
        list.add("Magician");
        list.add("Assistant");
        list.removeIf(s -> s.startsWith("A"));
        System.out.println(list); // [Magician]

        Collection<String> cats = List.of("Annie", "Ripley");
        cats.forEach(System.out::println);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `list1.equals(list2)` khi cùng phần tử nhưng khác thứ tự — với `List` thì sao, với `Set`
thì sao?

<details><summary>Đáp án</summary>

`List`: `false` (quan tâm thứ tự). `Set`: `true` (không quan tâm thứ tự, chỉ quan tâm tập hợp
phần tử).
</details>

**Q2.** `iterator.hasNext()` có làm con trỏ duyệt di chuyển không?

<details><summary>Đáp án</summary>

Không. Chỉ **kiểm tra** còn phần tử tiếp theo hay không; chỉ `next()` mới thực sự lấy phần tử và
di chuyển con trỏ.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
