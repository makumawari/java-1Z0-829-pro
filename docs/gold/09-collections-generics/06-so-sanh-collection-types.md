# 9.6. So sánh các loại Collection

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~20 phút

## Lý thuyết

### Bảng đặc điểm 4 nhóm — HỌC THUỘC LÒNG, hay ra dạng "chọn đúng collection cho tình huống"

| Type | Cho phép trùng? | Luôn có thứ tự? | Có key/value? | Add/remove theo thứ tự bắt buộc? |
|---|---|---|---|---|
| `List` | ✅ | ✅ (theo index) | ❌ | ❌ |
| `Map` | ✅ (value) | ❌ | ✅ | ❌ |
| `Queue` | ✅ | ✅ (theo thứ tự lấy ra) | ❌ | ✅ |
| `Set` | ❌ | ❌ | ❌ | ❌ |

### Bảng implementation cụ thể — HỌC THUỘC

| Class | Interface | Sorted? | Dùng `hashCode()`? | Dùng `compareTo()`? |
|---|---|---|---|---|
| `ArrayDeque` | `Deque` | Không | Không | Không |
| `ArrayList` | `List` | Không | Không | Không |
| `HashMap` | `Map` | Không | Có | Không |
| `HashSet` | `Set` | Không | Có | Không |
| `LinkedList` | `List`, `Deque` | Không | Không | Không |
| `TreeMap` | `Map` | Có | Không | Có |
| `TreeSet` | `Set` | Có | Không | Có |

### null value

Collection **có sort** (`TreeSet`, `TreeMap`) **không cho phép `null`** (cần so sánh để định vị
trong cây). Các collection còn lại thường cho phép `null` (trừ 1 số giới hạn nhỏ như key của
`HashMap` chỉ 1 `null` duy nhất).

### Cách chọn collection khi đọc đề thi

1. Xác định cần **List / Map / Queue / Set** dựa trên yêu cầu (trùng lặp? thứ tự? key-value?).
2. Trong nhóm đó, cần **sorted** → chọn `Tree...`; cần **nhanh, không quan tâm thứ tự** → chọn
   `Hash...`; cần thao tác 2 đầu → `Deque`/`ArrayDeque`.

### Collection cũ (không còn trong đề thi nhưng có thể gặp trong code cũ)

`Vector` (List), `Hashtable` (Map), `Stack` (Queue) — đều là bản cũ hỗ trợ thread, đã có thay thế
tốt hơn ở Gold Chương Concurrency.

## Bài tập

1. Cần lưu danh sách tên (cho phép trùng, giữ thứ tự nhập) — chọn class nào?
2. Cần lưu tập user ID duy nhất, luôn sorted để hiển thị — chọn class nào?
3. Cần hàng đợi xử lý task theo FIFO — chọn class nào?
4. Cần tra cứu nhanh giá trị theo key, không quan tâm thứ tự — chọn class nào?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class ChooseCollectionDemo {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();          // giữ thứ tự, cho trùng
        Set<Integer> uniqueIds = new TreeSet<>();          // duy nhất, sorted
        Queue<String> tasks = new ArrayDeque<>();            // FIFO
        Map<String, Integer> lookup = new HashMap<>();       // tra cứu nhanh
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Collection nào trong bảng dùng `compareTo()` để sắp xếp?

<details><summary>Đáp án</summary>

`TreeMap` và `TreeSet` — cả 2 đều cần thứ tự (`Comparable`/`Comparator`), không dùng `hashCode()`.
</details>

**Q2.** `TreeSet<String>` chứa `null` được không?

<details><summary>Đáp án</summary>

Không. Bất kỳ collection nào cần **sort** đều không chấp nhận `null` vì không so sánh được —
ném `NullPointerException`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
