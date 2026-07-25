# 9.3. Set Interface (HashSet, TreeSet)

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~20 phút

## Lý thuyết

| | HashSet | TreeSet |
|---|---|---|
| Lưu trữ | Hash table (dựa `hashCode()`) | Cây nhị phân có thứ tự (dựa `compareTo()`/`Comparator`) |
| Thứ tự duyệt | **Không xác định** (không phải thứ tự thêm vào) | **Luôn sorted** |
| Tốc độ add/check | Constant time | Chậm hơn khi cây lớn |
| Cho phép `null`? | 1 phần tử `null` được | **Không** (ném `NullPointerException` khi so sánh) |

```java
Set<Integer> hs = new HashSet<>();
hs.add(66); hs.add(10); hs.add(66); hs.add(8);   // add thứ 3 trả false (trùng)
hs.forEach(System.out::println);   // thứ tự KHÔNG đoán trước, VD: 66 8 10

Set<Integer> ts = new TreeSet<>();
ts.add(66); ts.add(10); ts.add(8);
ts.forEach(System.out::println);   // LUÔN: 8 10 66 (sorted)
```

`add()` dùng `equals()` để xác định trùng lặp; `hashCode()` chỉ dùng để tìm nhanh "bucket" nào
cần kiểm tra `equals()` — hash trùng nhau (collision) vẫn xử lý đúng, chỉ chậm hơn.

### Factory method

```java
Set<Character> letters = Set.of('z', 'o', 'o');   // lỗi runtime thật ra! Set.of không cho trùng
Set<Character> copy = Set.copyOf(letters);
```
> ⚠️ `Set.of()` với phần tử trùng lặp ném `IllegalArgumentException` lúc runtime — khác `List.of()`
> vốn chấp nhận trùng bình thường.

## Bài tập

1. `Set.of("a", "a")` — chạy có lỗi không, lỗi gì?
2. Thêm `null` vào `HashSet` — có được không? Còn `TreeSet`?
3. Viết đoạn tạo `TreeSet<String>` từ danh sách tên, in ra để xác nhận thứ tự alphabet.
4. Giải thích tại sao 2 `HashSet` cùng nội dung nhưng in `forEach` ra thứ tự khác nhau vẫn được
   coi là hợp lệ/bằng nhau (`equals()`).

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class SetDemo {
    public static void main(String[] args) {
        Set<Integer> hashSet = new HashSet<>(List.of(66, 10, 66, 8));
        System.out.println(hashSet.size()); // 3 - trùng bị loại

        Set<Integer> treeSet = new TreeSet<>(hashSet);
        System.out.println(treeSet); // [8, 10, 66] - luôn sorted
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `TreeSet` có cho phép `null` không?

<details><summary>Đáp án</summary>

Không. `TreeSet` cần so sánh (`compareTo()`) để sắp xếp — so sánh với `null` ném
`NullPointerException`.
</details>

**Q2.** `add()` dùng method nào của object để xác định "đã tồn tại"?

<details><summary>Đáp án</summary>

`equals()` (kết hợp `hashCode()` để tìm nhanh khu vực cần kiểm tra trong `HashSet`) — không phải
`==`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
