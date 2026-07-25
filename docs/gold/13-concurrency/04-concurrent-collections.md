# 13.4. Concurrent Collections

> 🥇 Gold — Chương 13: Concurrency · Domain thi: Concurrency · ⏱ ~30 phút

## Lý thuyết

Collection thường (`ArrayList`, `HashMap`...) **không an toàn** khi nhiều thread cùng sửa —
có thể ném `ConcurrentModificationException`, kể cả trên **1 thread** nếu sửa collection trong
lúc đang duyệt:

```java
var map = new HashMap<String, Integer>();
map.put("a", 1); map.put("b", 2);
for (String key : map.keySet()) map.remove(key);   // ConcurrentModificationException ở lần lặp thứ 2
```
Đổi sang `ConcurrentHashMap` giải quyết được vấn đề này.

### Bảng class concurrent — bắt buộc thuộc

| Class | Implements | Sorted? | Blocking? |
|---|---|---|---|
| `ConcurrentHashMap` | `Map` | Không | Không |
| `ConcurrentLinkedQueue` | `Queue` | Không | Không |
| `ConcurrentSkipListMap` | `Map`, `SortedMap`, `NavigableMap` | **Có** | Không |
| `ConcurrentSkipListSet` | `Set`, `SortedSet`, `NavigableSet` | **Có** | Không |
| `CopyOnWriteArrayList` | `List` | Không | Không |
| `CopyOnWriteArraySet` | `Set` | Không | Không |
| `LinkedBlockingQueue` | `Queue`, `BlockingQueue` | Không | **Có** |

Mẹo nhớ: thấy **"Skip"** → nghĩ "sorted concurrent"; thấy **"CopyOnWrite"** → copy nguyên
collection mỗi lần sửa (tốn bộ nhớ, phù hợp khi đọc nhiều-ghi ít).

### `CopyOnWrite*` — Iterator KHÔNG bị ảnh hưởng bởi thay đổi trong lúc duyệt

```java
List<Integer> list = new CopyOnWriteArrayList<>(List.of(4, 3, 42));
for (var n : list) {
    System.out.print(n + " ");   // 4 3 42 - chỉ đúng 3 lần dù list bị add thêm bên trong vòng lặp
    list.add(n + 1);
}
System.out.println(list.size());  // 6
```
Nếu dùng `ArrayList` thường thay `CopyOnWriteArrayList` → ném `ConcurrentModificationException`.

### `Collections.synchronizedXxx()` — bọc collection THƯỜNG thành bản đồng bộ hoá

```java
Map<String,Integer> map = Collections.synchronizedMap(new HashMap<>());
```
Dùng khi **được truyền vào** 1 collection không concurrent nhưng cần đồng bộ — khác với tạo mới
1 concurrent collection ngay từ đầu (`ConcurrentHashMap`).

## Bài tập

1. Viết đoạn dùng `HashMap` bình thường xoá phần tử trong lúc duyệt `keySet()` — quan sát lỗi.
2. Sửa lại bằng `ConcurrentHashMap`, xác nhận không lỗi.
3. `CopyOnWriteArrayList` phù hợp trường hợp nào (đọc nhiều/ghi nhiều)? Giải thích lý do.
4. `Collections.synchronizedList()` khác `CopyOnWriteArrayList` ở điểm nào?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.concurrent.*;

public class ConcurrentCollectionDemo {
    public static void main(String[] args) {
        var map = new ConcurrentHashMap<String, Integer>();
        map.put("penguin", 1);
        map.put("flamingo", 2);
        for (String key : map.keySet()) {
            map.remove(key);   // KHÔNG ném ConcurrentModificationException
        }
        System.out.println(map.size()); // 0
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Collection nào tên có "Skip" nghĩa là gì?

<details><summary>Đáp án</summary>

"Skip list" — biến thể **sorted** của concurrent collection (VD `ConcurrentSkipListMap`,
`ConcurrentSkipListSet`).
</details>

**Q2.** `CopyOnWrite*` phù hợp khi nào?

<details><summary>Đáp án</summary>

Khi **đọc nhiều, ghi ít** — mỗi lần ghi phải copy toàn bộ collection nên tốn chi phí nếu ghi
thường xuyên.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
