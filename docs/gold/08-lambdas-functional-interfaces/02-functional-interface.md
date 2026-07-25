# 8.2. Functional Interface & Quy tắc SAM

> 🥇 Gold — Chương 8: Lambdas & Functional Interfaces · Domain thi: Functional Programming · ⏱ ~30 phút

## Lý thuyết

**Functional interface**: interface có **đúng 1 abstract method** (quy tắc SAM — Single Abstract
Method). Lambda chỉ gán được cho functional interface.

```java
@FunctionalInterface
public interface Sprint { void sprint(int speed); }
```
`@FunctionalInterface` là annotation **tùy chọn**, chỉ để compiler kiểm tra hộ — không có
annotation này interface vẫn có thể là functional interface, chỉ cần đúng 1 abstract method.

### Các case cần phân biệt

```java
interface Dash extends Sprint {}                 // Functional - kế thừa đúng 1 abstract method
interface Skip extends Sprint { void skip(); }     // KHÔNG - có 2 abstract method (sprint + skip)
interface Sleep {
    private void snore() {}
    default int getZzz() { return 1; }
}                                                    // KHÔNG - default/private không tính là abstract
interface Climb {
    void reach();
    default void fall() {}
    static int getBackUp() { return 100; }
}                                                    // Functional - chỉ reach() là abstract
```

### Ngoại lệ: method trùng chữ ký với `Object` KHÔNG tính vào SAM

```java
public interface Soar { abstract String toString(); }   // KHÔNG phải functional interface! (0 SAM thật sự)
public interface Dive {
    String toString();
    boolean equals(Object o);
    int hashCode();
    void dive();                                          // ĐÂY mới là SAM duy nhất -> Functional interface
}
```
Vì mọi class đều tự động có sẵn `toString()`/`equals(Object)`/`hashCode()` từ `Object`.

**Bẫy**: chỉ tính khi chữ ký **khớp chính xác** với `Object`. `equals(Hibernate o)` (không phải
`equals(Object o)`) **vẫn tính là abstract method riêng**, không được miễn:
```java
public interface Hibernate {
    String toString();
    boolean equals(Hibernate o);   // KHÁC equals(Object) -> vẫn tính, cùng rest() => 2 abstract method
    int hashCode();
    void rest();
}   // KHÔNG phải functional interface (2 SAM: equals(Hibernate) và rest())
```

## Bài tập

1. Xác định interface nào là functional interface:
   ```java
   interface A { void run(); }
   interface B { void run(); void stop(); }
   interface C { default void run() {} }
   interface D extends A { }
   ```
2. `interface E { int compareTo(Object o); }` — có phải functional interface không? So sánh với
   `Object.equals(Object)`.
3. Viết interface hợp lệ có 1 abstract method + `toString()` + 2 default method, xác nhận vẫn là
   functional interface.
4. Giải thích tại sao interface có `abstract int toString();` (đổi kiểu trả về) sẽ **không**
   compile được, dù đúng ý định "override" `Object.toString()`.

<details>
<summary>💡 Xem code mẫu</summary>

```java
@FunctionalInterface
public interface Transformer {
    String toString();          // KHÔNG tính (khớp Object)
    boolean equals(Object o);   // KHÔNG tính (khớp Object)
    int transform(int x);       // SAM duy nhất
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Interface có 3 method trùng đúng chữ ký với `Object` và 1 method khác — có bao nhiêu SAM?

<details><summary>Đáp án</summary>

**1.** 3 method trùng `Object` không tính vào số đếm SAM, chỉ method còn lại được tính.
</details>

**Q2.** `@FunctionalInterface` có bắt buộc để dùng lambda không?

<details><summary>Đáp án</summary>

Không. Đây chỉ là annotation kiểm tra hộ (báo lỗi biên dịch nếu vi phạm SAM) — bản chất "có phải
functional interface hay không" chỉ phụ thuộc **đúng 1 abstract method**, không phụ thuộc
annotation.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
