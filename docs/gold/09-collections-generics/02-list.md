# 9.2. List Interface (ArrayList, LinkedList)

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~35 phút

## Lý thuyết

| | ArrayList | LinkedList |
|---|---|---|
| Bản chất | Mảng tự resize | Danh sách liên kết đôi, cũng implement `Deque` |
| Đọc theo index | Nhanh (constant time) | Chậm (linear time) |
| Thêm/xoá đầu-cuối | Chậm hơn LinkedList | Nhanh (constant time) |
| Khi nào dùng | Mặc định, đọc nhiều | Cần thao tác đầu/cuối nhiều (dùng như Deque) |

### 3 factory method tạo List nhanh — khác biệt mutability, bẫy hay ra thi

| Method | Thêm được? | Sửa (set) được? | Xoá được? | Đặc điểm |
|---|---|---|---|---|
| `Arrays.asList(...)` | ❌ | ✅ | ❌ | **Backed by array** — sửa list ↔ sửa mảng gốc 2 chiều |
| `List.of(...)` | ❌ | ❌ | ❌ | Immutable hoàn toàn |
| `List.copyOf(coll)` | ❌ | ❌ | ❌ | Immutable, copy độc lập |

```java
String[] arr = {"a", "b", "c"};
List<String> asList = Arrays.asList(arr);
arr[0] = "z";
System.out.println(asList);        // [z, b, c] - đổi mảng gốc ảnh hưởng asList!
asList.set(0, "x");
System.out.println(Arrays.toString(arr));  // [x, b, c] - đổi ngược lại cũng ảnh hưởng mảng!

List<String> of = List.of(arr);
of.add("y");   // UnsupportedOperationException
```

### `var` + diamond operator — bẫy suy luận kiểu `Object`

```java
var list = new ArrayList<>();     // kiểu suy ra: ArrayList<Object> (KHÔNG lỗi, chỉ "ngu")
list.add("a");                     // OK - String là Object
for (String s : list) {}           // DOES NOT COMPILE - list là ArrayList<Object>, không phải <String>
```

### Method đặc trưng của List

| Method | Ghi chú |
|---|---|
| `add(int index, E e)` | Chèn tại vị trí, đẩy phần tử sau ra |
| `get(int index)` | Lấy theo index |
| `remove(int index)` | Xoá theo **index** |
| `set(int index, E e)` | Thay thế, trả giá trị cũ, `IndexOutOfBoundsException` nếu sai index |
| `replaceAll(UnaryOperator<E>)` | Thay toàn bộ theo hàm biến đổi |
| `sort(Comparator)` | Sắp xếp tại chỗ |

### Bẫy `remove(int)` vs `remove(Object)` khi dùng `List<Integer>`

```java
var list = new LinkedList<Integer>();
list.add(3); list.add(2); list.add(1);   // [3, 2, 1]
list.remove(2);                            // int -> xoá theo INDEX 2 -> [3, 2]
list.remove(Integer.valueOf(2));            // Integer -> xoá theo GIÁ TRỊ 2 -> [3]
```

### Chuyển đổi List ↔ Array

```java
List<String> list = new ArrayList<>();
list.add("hawk"); list.add("robin");
Object[] objArr = list.toArray();            // mất kiểu cụ thể
String[] strArr = list.toArray(new String[0]); // ĐÚNG cách - giữ đúng kiểu, size 0 để Java tự cấp phát đủ
list.clear();     // KHÔNG ảnh hưởng strArr - đã copy độc lập
```

## Bài tập

1. `Arrays.asList(1, 2, 3)` — gọi `.add(4)` có compile không, chạy có lỗi không?
2. Với `list = [10, 20, 30]` (`List<Integer>`), `list.remove(1)` xoá phần tử nào? Còn
   `list.remove(Integer.valueOf(1))`?
3. Giải thích bẫy `var list = new ArrayList<>();` rồi dùng trong for-each kiểu cụ thể.
4. Viết đoạn dùng `replaceAll` nhân đôi mọi phần tử trong `List<Integer>`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class ListDemo {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>(List.of(1, 2, 3));
        nums.replaceAll(x -> x * 2);
        System.out.println(nums); // [2, 4, 6]

        var list = new LinkedList<Integer>();
        list.add(3); list.add(2); list.add(1);
        list.remove(2);                    // xoá index 2 -> [3, 2]
        list.remove(Integer.valueOf(2));   // xoá giá trị 2 -> [3]
        System.out.println(list);
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `List.of(1, 2, 3)` gọi `.set(0, 9)` có compile không? Chạy có lỗi không?

<details><summary>Đáp án</summary>

Compile được (method `set` tồn tại trên `List`), nhưng **runtime ném**
`UnsupportedOperationException` vì `List.of()` trả về list immutable hoàn toàn.
</details>

**Q2.** `Arrays.asList(array)` — sửa `list.set(0, "x")` có ảnh hưởng `array` gốc không?

<details><summary>Đáp án</summary>

**Có.** `Arrays.asList()` trả về list "backed by array" — 2 chiều đều ảnh hưởng lẫn nhau (đổi
mảng thấy ở list, đổi list thấy ở mảng), dù không thêm/xoá được phần tử.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
