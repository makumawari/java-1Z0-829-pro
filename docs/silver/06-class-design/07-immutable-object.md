# 6.7. Tạo đối tượng Immutable

> 🥈 Silver — Chương 6: Class Design · Domain thi: Working with Inheritance · ⏱ ~25 phút

## Lý thuyết

5 bước tạo 1 class thật sự immutable (bất biến):

1. Đánh dấu class `final` (hoặc mọi constructor `private`) — chặn subclass phá vỡ bất biến.
2. Mọi field `private` và `final`.
3. **Không** viết setter method.
4. **Không cho phép** object mutable bên trong bị sửa từ bên ngoài (điểm dễ bị bỏ sót nhất).
5. Dùng constructor gán hết giá trị, **copy phòng thủ (defensive copy)** nếu cần.

### Bẫy lớn nhất: trả field mutable trực tiếp qua getter

```java
public final class Animal {
    private final ArrayList<String> favoriteFoods;
    public Animal() {
        this.favoriteFoods = new ArrayList<>();
        this.favoriteFoods.add("Apples");
    }
    public List<String> getFavoriteFoods() { return favoriteFoods; }  // BẪY!
}

var zebra = new Animal();
zebra.getFavoriteFoods().clear();               // sửa được từ BÊN NGOÀI!
zebra.getFavoriteFoods().add("Cookies");         // Animal KHÔNG còn immutable thật sự
```

**2 cách khắc phục**:

- **Delegate method** — chỉ lộ ra hành vi đọc cần thiết, không lộ cả object mutable:
  ```java
  public int getFavoriteFoodsCount() { return favoriteFoods.size(); }
  public String getFavoriteFoodsItem(int index) { return favoriteFoods.get(index); }
  ```
- **Copy khi đọc (copy-on-read)** — trả bản sao, sửa bản sao không ảnh hưởng bản gốc:
  ```java
  public List<String> getFavoriteFoods() { return new ArrayList<>(this.favoriteFoods); }
  ```

### Copy phòng thủ khi NHẬN dữ liệu từ constructor

```java
public Animal(ArrayList<String> favoriteFoods) {
    if (favoriteFoods == null || favoriteFoods.isEmpty())
        throw new RuntimeException("favoriteFoods is required");
    this.favoriteFoods = favoriteFoods;   // BẪY! Caller vẫn giữ reference gốc
}

var favorites = new ArrayList<String>();
favorites.add("Apples");
var zebra = new Animal(favorites);   // Animal nhận CÙNG reference với favorites
favorites.clear();
favorites.add("Cookies");             // sửa favorites bên ngoài -> ảnh hưởng luôn zebra!
```

Sửa: **copy** khi nhận vào constructor, không giữ nguyên reference caller đưa vào:
```java
public Animal(List<String> favoriteFoods) {
    if (favoriteFoods == null || favoriteFoods.isEmpty())
        throw new RuntimeException("favoriteFoods is required");
    this.favoriteFoods = new ArrayList<>(favoriteFoods);   // ĐÚNG - copy độc lập
}
```

### Vì sao cần immutable

- **An toàn**: không lo giá trị bị đổi sau khi đã kiểm tra hợp lệ (giống lý do `String` immutable).
- **Thread-safe** tự nhiên: nhiều thread đọc chung mà không cần đồng bộ hoá (quan trọng ở Gold
  Chương Concurrency).

## Bài tập

1. Chỉ ra điểm chưa immutable trong class sau và sửa lại:
   ```java
   public class Point {
       private int x, y;
       public Point(int x, int y) { this.x = x; this.y = y; }
       public void setX(int x) { this.x = x; }
       public int getX() { return x; }
   }
   ```
2. Viết class `Team` chứa `List<String> members`, đảm bảo cả 2 chiều (nhận vào constructor và
   trả ra qua getter) đều có defensive copy.
3. Vì sao đánh dấu `final` cho class chưa đủ để đảm bảo immutable, nếu field bên trong vẫn là
   `ArrayList` public?
4. `getFavoriteFoodsItem(int index)` (delegate method) có an toàn hơn trả thẳng `List` không? Vì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public final class ImmutablePoint3D {
    private final int x, y, z;
    private final List<String> tags;

    public ImmutablePoint3D(int x, int y, int z, List<String> tags) {
        this.x = x; this.y = y; this.z = z;
        this.tags = new ArrayList<>(tags); // defensive copy khi NHẬN
    }

    public int getX() { return x; }
    public int getY() { return y; }
    public int getZ() { return z; }
    public List<String> getTags() { return new ArrayList<>(tags); } // defensive copy khi TRẢ
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Class có field `private final List<String> items;` nhưng có method `public List<String>
getItems() { return items; }` — class này có thật sự immutable không?

<details><summary>Đáp án</summary>

**Không.** Dù field `final` (khoá reference), getter vẫn trả **trực tiếp** object `List` mutable
— caller bên ngoài có thể `.add()`/`.clear()` để sửa nội dung, phá vỡ tính bất biến.
</details>

**Q2.** "Defensive copy" nên thực hiện ở đâu để class thật sự immutable?

<details><summary>Đáp án</summary>

Cả 2 nơi: khi **nhận** dữ liệu mutable vào constructor (copy trước khi gán field), và khi **trả**
dữ liệu mutable ra qua getter (copy trước khi return, hoặc dùng delegate method thay vì trả thẳng
object).
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
