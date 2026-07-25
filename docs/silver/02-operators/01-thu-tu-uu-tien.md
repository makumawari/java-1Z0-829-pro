# 2.1. Toán tử & thứ tự ưu tiên (Operator Precedence)

> 🥈 Silver — Chương 2: Operators · Domain thi: Using Operators and Decision Constructs · ⏱ ~20 phút

## Lý thuyết

Toán tử (operator) là ký hiệu áp lên **toán hạng** (operand) để trả về kết quả. Java có 3 loại:
**unary** (1 toán hạng), **binary** (2), **ternary** (3).

Toán tử **không** luôn evaluate trái→phải — phụ thuộc độ ưu tiên (precedence):

```java
int cookies = 4;
double reward = 3 + 2 * --cookies;
// --cookies: 4->3, rồi 2*3=6, rồi 3+6=9, cuối cùng "widen" 9 -> 9.0
System.out.print(reward); // 9.0
```

### Bảng thứ tự ưu tiên (từ cao → thấp) — **học thuộc cho kỳ thi**

| Nhóm | Ký hiệu | Chiều evaluate |
|---|---|---|
| Post-unary | `expr++`, `expr--` | trái→phải |
| Pre-unary | `++expr`, `--expr` | trái→phải |
| Unary khác | `-`, `!`, `~`, `+`, `(type)` | **phải→trái** |
| Nhân/chia/dư | `*`, `/`, `%` | trái→phải |
| Cộng/trừ | `+`, `-` | trái→phải |
| Quan hệ | `<`, `>`, `<=`, `>=`, `instanceof` | trái→phải |
| Bằng/khác | `==`, `!=` | trái→phải |
| Logic AND/XOR/OR | `&`, `^`, `\|` | trái→phải |
| Conditional AND/OR | `&&`, `\|\|` | trái→phải |
| Ternary | `? :` | **phải→trái** |
| Gán | `=`, `+=`, `-=`, ... | **phải→trái** |

`*`, `/`, `%` ưu tiên cao hơn `+`, `-`; toán tử gán `=` **luôn ưu tiên thấp nhất** (evaluate biểu
thức bên phải xong mới gán).

## Bài tập

1. Tính tay giá trị của `var result = 10 - 4 * 2 + 3;` theo đúng thứ tự ưu tiên.
2. Dùng bảng ưu tiên, dự đoán kết quả `boolean b = 5 > 3 && 2 < 1 || true;`
3. Thêm dấu ngoặc `()` tường minh vào biểu thức `2 * height + 2 * length` để thể hiện đúng thứ
   tự evaluate thật sự của compiler.
4. Vì sao toán tử gán `=` luôn được xử lý **sau cùng** trong một statement?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class PrecedenceDemo {
    public static void main(String[] args) {
        int cookies = 4;
        double reward = 3 + 2 * --cookies; // --cookies trước, rồi *, rồi +
        System.out.println(reward); // 9.0
        System.out.println(cookies); // 3
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `int result = 2 + 3 * 4;` → kết quả?

<details><summary>Đáp án</summary>

`14`. `*` ưu tiên cao hơn `+`: `3*4=12`, rồi `2+12=14`.
</details>

**Q2.** Toán tử nào trong bảng ưu tiên evaluate theo chiều **phải→trái**?

<details><summary>Đáp án</summary>

Unary (trừ post-unary), cast, ternary (`?:`), và mọi toán tử gán (`=`, `+=`,...).
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
