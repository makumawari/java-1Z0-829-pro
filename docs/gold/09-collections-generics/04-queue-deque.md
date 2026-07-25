# 9.4. Queue & Deque Interface

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~30 phút

## Lý thuyết

`Queue`: FIFO (vào trước ra trước). `Deque` (double-ended queue): thao tác được **cả 2 đầu**, kế
thừa từ `Queue`. `LinkedList` implement cả `List` lẫn `Deque`; `ArrayDeque` chỉ implement `Deque`
(hiệu năng tốt hơn khi chỉ cần dùng như queue/stack thuần).

### 6 method Queue cơ bản — cặp "ném exception" vs "trả null/false"

| Chức năng | Ném exception khi lỗi | Trả null/false khi lỗi |
|---|---|---|
| Thêm vào cuối | `add(e)` | `offer(e)` |
| Đọc đầu (không xoá) | `element()` | `peek()` |
| Lấy & xoá đầu | `remove()` | `poll()` |

```java
Queue<Integer> q = new LinkedList<>();
q.add(10); q.add(4);
q.remove();   // 10 - lấy & xoá phần tử đầu (chờ lâu nhất)
q.peek();     // 4  - chỉ xem, không xoá
```

### Deque — thao tác rõ ràng First/Last

| Chức năng | Method |
|---|---|
| Thêm đầu | `addFirst()` / `offerFirst()` |
| Thêm cuối | `addLast()` / `offerLast()` |
| Đọc đầu | `getFirst()` / `peekFirst()` |
| Đọc cuối | `getLast()` / `peekLast()` |
| Lấy & xoá đầu | `removeFirst()` / `pollFirst()` |
| Lấy & xoá cuối | `removeLast()` / `pollLast()` |

```java
Deque<Integer> deque = new LinkedList<>();
deque.offerFirst(10);   // (10)
deque.offerLast(4);      // (10)-(4)
deque.peekFirst();       // 10, không đổi deque
deque.pollFirst();        // 10, deque còn (4)
deque.pollLast();          // 4, deque rỗng
deque.pollFirst();          // null - rỗng, dùng bản "trả null" nên KHÔNG exception
```

### Dùng Deque làm Stack (LIFO)

| Chức năng | Method |
|---|---|
| Đẩy vào đỉnh | `push(e)` |
| Lấy ra khỏi đỉnh | `pop()` |
| Xem đỉnh | `peek()` |

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);   // (10)
stack.push(4);     // (4)-(10)  <- 4 là đỉnh
stack.peek();       // 4
stack.pop();          // 4, còn (10)
```

**Ghi nhớ mẹo**: FIFO = xếp hàng (vào cuối, ra đầu); LIFO/stack = chồng đĩa (vào/ra đều ở đỉnh).

## Bài tập

1. Dùng `ArrayDeque` mô phỏng 1 stack: push 1,2,3 rồi pop 2 lần, in kết quả còn lại.
2. `Queue<Integer> q = new LinkedList<>(); q.remove();` (queue rỗng) — lỗi gì? Đổi `poll()` thì
   sao?
3. Viết đoạn duyệt `Deque` từ cả 2 đầu đồng thời (giả lập bằng `pollFirst`/`pollLast` xen kẽ).
4. Giải thích khi nào nên chọn `ArrayDeque` thay vì `LinkedList` để implement Deque.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class QueueDequeDemo {
    public static void main(String[] args) {
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(1); stack.push(2); stack.push(3);
        System.out.println(stack.pop()); // 3
        System.out.println(stack.pop()); // 2
        System.out.println(stack.peek()); // 1

        Queue<Integer> fifo = new LinkedList<>();
        fifo.offer(1); fifo.offer(2); fifo.offer(3);
        System.out.println(fifo.poll()); // 1
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `deque.pollFirst()` trên deque rỗng — điều gì xảy ra?

<details><summary>Đáp án</summary>

Trả về `null`, **không** ném exception (khác `removeFirst()` sẽ ném
`NoSuchElementException`).
</details>

**Q2.** Dùng `Deque` làm stack, phần tử nào bị `pop()` đầu tiên?

<details><summary>Đáp án</summary>

Phần tử được `push()` **gần nhất** (LIFO) — giống lấy đĩa trên cùng của chồng đĩa.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
