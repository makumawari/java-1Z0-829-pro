# 11.2. Các lớp Exception thường gặp

> 🥇 Gold — Chương 11: Exceptions & Localization · Domain thi: Exception Handling · ⏱ ~25 phút

## Lý thuyết

### Unchecked (RuntimeException) — bảng bắt buộc thuộc

| Exception | Khi nào ném |
|---|---|
| `ArithmeticException` | Chia nguyên cho 0 (`11/0`) |
| `ArrayIndexOutOfBoundsException` | Index mảng không hợp lệ |
| `ClassCastException` | Cast object sai kiểu lúc runtime |
| `NullPointerException` | Gọi method/field trên reference `null` |
| `IllegalArgumentException` | Tự ném khi tham số không hợp lệ |
| `NumberFormatException` | `Integer.parseInt("abc")` — **subclass của `IllegalArgumentException`** |

```java
int answer = 11 / 0;   // ArithmeticException: / by zero
Integer number = (Integer)(Object)"moose";   // ClassCastException lúc runtime (compile OK vì Object)
```

**Helpful NullPointerException** (Java 14+, mặc định bật từ Java 15): thông báo lỗi nêu rõ chính
xác biến/tham số nào là `null`:
```
NullPointerException: Cannot invoke "String.toLowerCase()" because "<parameter1>" is null
```

### Checked exception thường gặp

| Exception | Ghi chú |
|---|---|
| `IOException` | Lỗi đọc/ghi file |
| `FileNotFoundException` | **Subclass của `IOException`** |
| `NotSerializableException` | **Subclass của `IOException`** |
| `ParseException` | Lỗi parse dữ liệu |
| `SQLException` | Lỗi truy cập database |

### Error thường gặp (không cố catch)

| Error | Ghi chú |
|---|---|
| `ExceptionInInitializerError` | static initializer ném exception không xử lý |
| `StackOverflowError` | Đệ quy vô hạn |
| `NoClassDefFoundError` | Class có lúc compile nhưng thiếu lúc runtime |

### Quan hệ kế thừa hay bị hỏi (ảnh hưởng tới thứ tự `catch`)

```
IllegalArgumentException  ←  NumberFormatException
IOException                ←  FileNotFoundException, NotSerializableException
```

## Bài tập

1. `Integer.parseInt("12a")` ném exception gì? Nó có phải subclass của `IllegalArgumentException`
   không?
2. Viết đoạn cast sai kiểu qua `Object` để tự tạo `ClassCastException` lúc runtime (không phải
   lỗi biên dịch).
3. Phân biệt `FileNotFoundException` và `IOException` — cái nào là cha, cái nào là con?
4. Method đệ quy gọi chính nó không có điều kiện dừng — ném gì?

<details>
<summary>💡 Xem code mẫu</summary>

```java
public class ExceptionTypesDemo {
    public static void main(String[] args) {
        try {
            Integer.parseInt("abc");
        } catch (NumberFormatException e) {
            System.out.println("NumberFormatException là subclass của IllegalArgumentException");
        }

        try {
            Object obj = "moose";
            Integer number = (Integer) obj;
        } catch (ClassCastException e) {
            System.out.println("ClassCastException lúc runtime");
        }
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `NumberFormatException` là subclass của exception nào?

<details><summary>Đáp án</summary>

`IllegalArgumentException`.
</details>

**Q2.** `FileNotFoundException` là subclass của exception nào?

<details><summary>Đáp án</summary>

`IOException`.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
