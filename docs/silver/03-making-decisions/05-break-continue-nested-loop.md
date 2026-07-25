# 3.5. Nested Loop, Label, break/continue/return

> 🥈 Silver — Chương 3: Making Decisions · Domain thi: Using Loop Constructs · ⏱ ~30 phút

## Lý thuyết

### Label

Label là 1 identifier + dấu `:` đặt trước vòng lặp, cho phép `break`/`continue` nhắm chính xác
tới vòng lặp nào trong cấu trúc lồng nhau:

```java
OUTER_LOOP: for (int[] row : matrix) {
    INNER_LOOP: for (int i = 0; i < row.length; i++) {
        // ...
    }
}
```

### break (có/không label)

- `break;` (không label) → thoát **vòng lặp trong cùng** đang chạy.
- `break LABEL;` → thoát **hẳn** vòng lặp mang tên `LABEL` (kể cả các vòng lồng bên trong nó).

So sánh 3 cách viết cùng bài toán "tìm vị trí đầu tiên":

| Cách viết | Kết quả |
|---|---|
| `break PARENT_LOOP;` | Dừng ngay khi tìm thấy **giá trị khớp đầu tiên** toàn cục |
| `break;` (không label) | Chỉ thoát vòng trong; tìm được giá trị khớp **cuối cùng của vòng trong đầu tiên có khớp** |
| Không có `break` nào | Duyệt hết toàn bộ, kết quả là **giá trị khớp cuối cùng** trong toàn ma trận |

### continue (có/không label)

Khác `break` (thoát hẳn), `continue` chỉ **bỏ qua phần còn lại của lượt lặp hiện tại**, quay về
kiểm tra điều kiện tiếp tục:

```java
CLEANING: for (char stables = 'a'; stables <= 'd'; stables++) {
    for (int leopard = 1; leopard < 4; leopard++) {
        if (stables == 'b' || leopard == 2) {
            continue CLEANING;   // bỏ qua HẾT phần còn lại của vòng NGOÀI hiện tại
        }
        System.out.println("Cleaning: " + stables + "," + leopard);
    }
}
// In: a,1 / c,1 / d,1  (bỏ hẳn stable b, và dừng ngay khi leopard=2)
```

Nếu đổi `continue CLEANING;` thành `continue;` (không label) → chỉ bỏ qua lượt hiện tại của
**vòng trong**, vòng ngoài không bị ảnh hưởng:
```
a,1 / a,3 / c,1 / c,3 / d,1 / d,3
```

### return thay cho break + label

Tách logic tìm kiếm ra method riêng, dùng `return` để thoát toàn bộ nested loop — thường **dễ
đọc hơn** dùng label:

```java
private static int[] search(int[][] list, int v) {
    for (int i = 0; i < list.length; i++)
        for (int j = 0; j < list[i].length; j++)
            if (list[i][j] == v) return new int[]{i, j};
    return null;
}
```

### Unreachable code

Code đặt **ngay sau** `break`/`continue`/`return` trong cùng block **luôn là lỗi biên dịch**, kể
cả khi logic không bao giờ chạy tới dòng đó lúc runtime:
```java
if (checkDate > 100) {
    break;
    checkDate++;   // DOES NOT COMPILE - unreachable, dù if có thể không bao giờ true
}
```

### Bảng hỗ trợ label/break/continue/yield

| | label | break | continue | yield |
|---|---|---|---|---|
| while | ✅ | ✅ | ✅ | ❌ |
| do/while | ✅ | ✅ | ✅ | ❌ |
| for | ✅ | ✅ | ✅ | ❌ |
| switch | ✅ | ✅ | ❌ | ✅ |

## Bài tập

1. Với ma trận `{{1,13},{5,2},{2,2}}`, tìm `2` bằng `break PARENT_LOOP`, bằng `break` không
   label, và không dùng `break` nào — dự đoán 3 kết quả khác nhau.
2. Viết vòng lặp lồng nhau in bảng cửu chương 1-5 nhưng **bỏ qua** dòng số 3 (dùng `continue`
   với label).
3. Giải thích vì sao đoạn sau không compile:
   ```java
   for (int i = 0; i < 3; i++) {
       if (i == 1) { continue; System.out.println(i); }
   }
   ```
4. Viết lại bài toán tìm kiếm trong ma trận bằng `return` thay vì `break` + label.

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class NestedLoopDemo {
    public static void main(String[] args) {
        int[][] list = {{1, 13}, {5, 2}, {2, 2}};
        int searchValue = 2;
        int posX = -1, posY = -1;

        PARENT_LOOP:
        for (int i = 0; i < list.length; i++) {
            for (int j = 0; j < list[i].length; j++) {
                if (list[i][j] == searchValue) {
                    posX = i; posY = j;
                    break PARENT_LOOP; // thoát hẳn cả 2 vòng
                }
            }
        }
        System.out.println("Found at (" + posX + "," + posY + ")"); // (1,1)
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `break` không label trong vòng lặp lồng nhau thoát ra vòng nào?

<details><summary>Đáp án</summary>

Chỉ thoát **vòng lặp trong cùng** (gần nhất chứa nó), vòng ngoài vẫn tiếp tục chạy bình thường.
</details>

**Q2.**
```java
switch (x) {
    case 1: continue;   // ?
}
```

<details><summary>Đáp án</summary>

**Không compile.** `switch` không hỗ trợ `continue` (chỉ hỗ trợ `break`, và `yield` trong switch
expression) — `continue` chỉ dùng được cho `while`/`do-while`/`for`.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
