# 1.10. Hủy đối tượng (Garbage Collection)

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Java Basics · ⏱ ~20 phút

## Lý thuyết

**Garbage collection (GC)** tự động giải phóng bộ nhớ heap bằng cách xoá các object **không còn
reachable** (không còn cách nào truy cập được từ code đang chạy).

Một object **đủ điều kiện GC** khi:
- Không còn reference nào trỏ tới nó, **hoặc**
- Tất cả reference trỏ tới nó đã ra khỏi scope.

> Đủ điều kiện GC **không** có nghĩa bị dọn ngay lập tức — thời điểm dọn thật sự nằm ngoài tầm
> kiểm soát của lập trình viên. `System.gc()` chỉ là một **gợi ý**, JVM có quyền bỏ qua.

### Reference vs Object

- **Reference** là biến có tên, trỏ tới object, có thể gán cho biến khác, truyền/return qua
  method. Mọi reference có cùng kích thước bất kể kiểu.
- **Object** nằm trên heap, không có tên, chỉ truy cập được qua reference. Object bị GC, không
  phải reference.

### Truy vết thời điểm đủ điều kiện GC — kỹ năng hay ra thi

```java
1:  public class Scope {
2:      public static void main(String[] args) {
3:          String one, two;
4:          one = new String("a");   // object "a" tạo ra, one trỏ tới
5:          two = new String("b");   // object "b" tạo ra, two trỏ tới
6:          one = two;                // one đổi sang trỏ "b" → "a" MẤT reference cuối cùng
7:          String three = one;       // three cũng trỏ "b"
8:          one = null;               // one thôi trỏ "b", nhưng two, three vẫn trỏ "b"
9:      }
10: }
```

- `"a"` đủ điều kiện GC **ngay tại dòng 6** (mất reference cuối cùng).
- `"b"` vẫn còn `two` và `three` trỏ tới, chỉ đủ điều kiện GC khi method kết thúc (dòng 9, tất cả
  reference ra khỏi scope).

**Mẹo làm bài**: vẽ ô cho từng object, mũi tên cho từng reference, cập nhật từng dòng — đừng cố
nhớ trong đầu.

## Bài tập

1. Với đoạn code sau, object nào đủ điều kiện GC ở dòng nào?
   ```java
   1: String x = new String("x");
   2: String y = new String("y");
   3: x = y;
   4: y = null;
   5: x = null;
   ```
2. Giải thích tại sao gọi `System.gc()` không đảm bảo bộ nhớ được giải phóng ngay.
3. Cho method sau, biến `local` đủ điều kiện GC khi nào?
   ```java
   public void test() {
       Object local = new Object();
       doSomething(local);
   } // biến local ra khỏi scope ở đây
   ```

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class GcTraceDemo {
    public static void main(String[] args) {
        String one, two;
        one = new String("a");
        two = new String("b");
        one = two;      // "a" đủ điều kiện GC từ đây
        String three = one;
        one = null;
        // "b" vẫn còn two, three trỏ tới -> chưa đủ điều kiện GC
        System.gc();    // chỉ là gợi ý, JVM có thể bỏ qua
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `System.gc()` đảm bảo GC chạy ngay lập tức?

<details><summary>Đáp án</summary>

Không. Đây chỉ là gợi ý cho JVM, JVM hoàn toàn có quyền bỏ qua.
</details>

**Q2.**
```java
Object a = new Object();
Object b = a;
a = null;
```
Object ban đầu do `a` trỏ tới có đủ điều kiện GC ngay sau dòng `a = null;` không?

<details><summary>Đáp án</summary>

Không. `b` vẫn đang trỏ tới cùng object đó, nên nó chưa mất hết reference — chưa đủ điều kiện GC.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
