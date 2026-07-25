# 9.5. Map Interface (HashMap, TreeMap)

> 🥇 Gold — Chương 9: Collections & Generics · Domain thi: Generics and Collections · ⏱ ~40 phút

## Lý thuyết

`Map` **không** implement `Collection` (vì key-value pair khác object đơn lẻ), nhưng vẫn thuộc
Collections Framework.

| | HashMap | TreeMap |
|---|---|---|
| Thứ tự | Không xác định | Sorted theo key |
| Tốc độ | Constant time | Chậm hơn khi cây lớn |

### Factory method

```java
Map.of("key1", "value1", "key2", "value2");        // dễ nhầm thứ tự key/value
Map.ofEntries(
    Map.entry("key1", "value1"),
    Map.entry("key2", "value2"));                     // rõ ràng hơn, khuyến khích dùng
Map.copyOf(existingMap);
```

### Method quan trọng — bảng bắt buộc thuộc

| Method | Ý nghĩa |
|---|---|
| `put(K,V)` | Thêm/ghi đè, trả giá trị **cũ** (hoặc `null`) |
| `get(K)` | Trả giá trị hoặc `null` nếu không có key |
| `getOrDefault(K, default)` | Trả `default` thay vì `null` |
| `containsKey(K)` / `containsValue(V)` | Kiểm tra tồn tại |
| `remove(K)` | Xoá theo key, trả giá trị cũ |
| `keySet()` / `values()` / `entrySet()` | Lấy tập key / collection value / set cặp key-value |
| `putIfAbsent(K,V)` | Chỉ set nếu key **chưa có hoặc đang null** |
| `replace(K,V)` | Chỉ thay nếu key **đã tồn tại** |
| `replaceAll(BiFunction)` | Biến đổi mọi value |
| `merge(K,V,BiFunction)` | Gộp giá trị mới với giá trị cũ theo hàm |
| `forEach(BiConsumer)` | Duyệt (key, value) |

```java
Map<String,String> map = new HashMap<>();
map.put("koala", "bamboo");   // null - chưa có key này trước đó
map.put("koala", "leaves");   // "bamboo" - trả giá trị CŨ

map.contains("koala");   // DOES NOT COMPILE - contains() không có trên Map, chỉ có trên Collection!
map.containsKey("koala"); // true
```

### `putIfAbsent` — coi `null` cũng là "chưa có"

```java
favorites.put("Jenny", "Bus Tour");
favorites.put("Tom", null);
favorites.putIfAbsent("Jenny", "Tram");  // KHÔNG đổi - Jenny đã có giá trị thật
favorites.putIfAbsent("Tom", "Tram");     // ĐỔI - Tom đang null, coi như "chưa có"
favorites.putIfAbsent("Sam", "Tram");     // THÊM MỚI - Sam chưa từng có key
```

### `merge()` — logic phức tạp nhất, BẮT BUỘC nhớ bảng sau

| Key hiện có | Kết quả mapping function | Hành động |
|---|---|---|
| Value là `null` | Không gọi function | Set trực tiếp value mới |
| Value khác `null` | Trả `null` | **Xoá** key khỏi map |
| Value khác `null` | Trả khác `null` | Set = kết quả function |
| Key chưa tồn tại | Không gọi function | Thêm key với value mới |

```java
BiFunction<String,String,String> longer = (v1, v2) -> v1.length() > v2.length() ? v1 : v2;
favorites.put("Jenny", "Bus Tour");
favorites.merge("Jenny", "Skyride", longer);   // "Bus Tour" dài hơn -> giữ nguyên "Bus Tour"

BiFunction<String,String,String> alwaysNull = (v1, v2) -> null;
favorites.merge("Jenny", "Skyride", alwaysNull);  // function trả null -> XOÁ key "Jenny"
```

### Duyệt Map

```java
map.forEach((k, v) -> System.out.println(k + "=" + v));
map.entrySet().forEach(e -> System.out.println(e.getKey() + " " + e.getValue()));
for (String key : map.keySet()) { }   // chỉ cần key
```

## Bài tập

1. `map.put("a", 1); map.put("a", 2);` — `put()` lần 2 trả về gì?
2. Viết đoạn dùng `merge()` đếm số lần xuất hiện của từng từ trong `List<String>` (dùng
   `Map<String,Integer>`).
3. `favorites.putIfAbsent("x", null)` khi `"x"` chưa tồn tại — key `"x"` có được thêm vào map
   không, giá trị là gì?
4. Giải thích tại sao `map.contains(key)` không compile, phải dùng method nào thay thế.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.util.*;

public class MapDemo {
    public static void main(String[] args) {
        Map<String, Integer> wordCount = new HashMap<>();
        List<String> words = List.of("a", "b", "a", "c", "b", "a");
        for (String w : words) {
            wordCount.merge(w, 1, Integer::sum);
        }
        System.out.println(wordCount); // {a=3, b=2, c=1} (thứ tự HashMap không đảm bảo)
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `merge()` khi mapping function trả về `null` cho key đã tồn tại — điều gì xảy ra?

<details><summary>Đáp án</summary>

Key đó bị **xoá** khỏi map.
</details>

**Q2.** `getOrDefault("missing", "N/A")` với key không tồn tại — trả gì?

<details><summary>Đáp án</summary>

`"N/A"` — khác `get("missing")` sẽ trả `null`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
