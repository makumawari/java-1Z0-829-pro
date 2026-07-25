# 7.3. Sealed Class (Java 17)

> 🥇 Gold — Chương 7: Beyond Classes · Domain thi: Advanced Class Design · ⏱ ~30 phút

## Lý thuyết

```java
public sealed class Bear permits Kodiak, Panda {}
public final class Kodiak extends Bear {}
public non-sealed class Panda extends Bear {}
```

3 từ khoá mới:

| Từ khoá | Ý nghĩa |
|---|---|
| `sealed` | Class/interface chỉ được extend/implement bởi danh sách named class/interface |
| `permits` | Liệt kê class được phép, đi kèm `sealed` |
| `non-sealed` | Áp cho subclass trực tiếp của sealed class, "mở khoá" lại cho phép subclass tự do bên dưới |

### Mỗi subclass trực tiếp BẮT BUỘC chọn đúng 1 trong 3 modifier

```java
public sealed class Mammal permits Equine {}
public sealed class Equine extends Mammal permits Zebra {}   // sealed - tiếp tục giới hạn
public final class Zebra extends Equine {}                     // final - chặn hẳn

public sealed class Wolf permits Timber {}
public non-sealed class Timber extends Wolf {}                 // non-sealed - mở lại
public class MyWolf extends Timber {}                           // được extend tự do vì Timber non-sealed
```
Thiếu 1 trong 3 modifier ở subclass trực tiếp → **lỗi biên dịch**.

### Ràng buộc package

sealed class **phải cùng package** (hoặc cùng named module — Gold Chương 12) với **mọi** subclass
trực tiếp. Subclass cũng phải thật sự `extends` class sealed đó, không chỉ đứng cùng file.

### `permits` có thể bỏ qua khi nào

| Vị trí subclass | `permits` |
|---|---|
| Khác file | **Bắt buộc** |
| Cùng file với sealed class | Tùy chọn (compiler tự suy ra) |
| Nested bên trong sealed class | Tùy chọn |

### Sealed interface

Áp dụng tương tự, nhưng danh sách `permits` có thể gồm cả **class implements** lẫn **interface
extends**:
```java
public sealed interface Swims permits Duck, Swan, Floats {}
public final class Duck implements Swims {}
public non-sealed interface Floats extends Swims {}   // interface chỉ được sealed hoặc non-sealed (KHÔNG final)
```

## Bài tập

1. Sửa lỗi:
   ```java
   public sealed class Frog permits GlassFrog {}
   public class GlassFrog extends Frog {}
   ```
2. Với `sealed class Shape permits Circle, Square {}`, viết `Circle` và `Square` với modifier
   hợp lệ (một final, một non-sealed rồi thêm subclass tự do cho non-sealed).
3. Vì sao interface extend sealed interface không được đánh dấu `final`?
4. Class `permits` liệt kê 1 class ở package khác — cần thêm gì để compile được (gợi ý: liên quan
   Chapter 12 Modules)?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public sealed class Shape permits Circle, Square {}
public final class Circle extends Shape {}
public non-sealed class Square extends Shape {}
public class MyCustomSquare extends Square {} // OK vì Square non-sealed
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Subclass trực tiếp của sealed class thiếu cả 3 modifier `final`/`sealed`/`non-sealed`?

<details><summary>Đáp án</summary>

**Lỗi biên dịch.** Bắt buộc chọn đúng 1 trong 3, không có mặc định ngầm định nào.
</details>

**Q2.** sealed class và subclass của nó có bắt buộc cùng file không?

<details><summary>Đáp án</summary>

Không bắt buộc cùng file, nhưng **bắt buộc cùng package** (hoặc cùng module). `permits` chỉ được
lược bỏ khi cùng file hoặc subclass nested — không liên quan gì tới rule cùng package.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
