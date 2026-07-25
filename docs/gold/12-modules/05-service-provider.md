# 12.5. Service: provides, uses, ServiceLoader

> 🥇 Gold — Chương 12: Modules · Domain thi: Modules · ⏱ ~35 phút

## Lý thuyết

**Service** = interface (service provider interface) + logic tìm implementation (`ServiceLoader`).
**Service provider** = class implement interface đó (implementation thật sự).

### 4 vai trò — bảng bắt buộc thuộc (mấu chốt của toàn chương này)

| Artifact | Thuộc về service? | Directive cần |
|---|---|---|
| Service provider interface | Có | `exports` |
| Service locator | Có | `exports`, `requires`, `uses` |
| Service provider (implementation) | Không | `requires`, `provides` |
| Consumer (client) | Không | `requires` |

### 1. Interface (service provider interface)

```java
// module zoo.tours.api
public interface Tour {
    String name();
    int length();
}
module zoo.tours.api { exports zoo.tours.api; }
```

### 2. Service locator — dùng `ServiceLoader`

```java
// module zoo.tours.reservations
import java.util.ServiceLoader;
public class TourFinder {
    public static List<Tour> findAllTours() {
        List<Tour> tours = new ArrayList<>();
        ServiceLoader<Tour> loader = ServiceLoader.load(Tour.class);
        for (Tour t : loader) tours.add(t);
        return tours;
    }
}
module zoo.tours.reservations {
    exports zoo.tours.reservations;
    requires zoo.tours.api;
    uses zoo.tours.api.Tour;   // BẮT BUỘC để ServiceLoader hoạt động
}
```

### 3. Service provider — implementation, KHÔNG export package chứa nó

```java
// module zoo.tours.agency
public class TourImpl implements Tour {
    public String name() { return "Behind the Scenes"; }
    public int length() { return 120; }
}
module zoo.tours.agency {
    requires zoo.tours.api;
    provides zoo.tours.api.Tour with zoo.tours.agency.TourImpl;   // KHÔNG cần exports
}
```
Cú pháp: `provides <interface> with <implementation class>;`

### 4. Consumer — chỉ cần `requires`, KHÔNG cần biết implementation nào tồn tại

```java
module zoo.visitor {
    requires zoo.tours.api;
    requires zoo.tours.reservations;
}
```

### Cả `requires` VÀ `uses` đều cần ở service locator — 2 mục đích khác nhau

`requires` = cần cho **biên dịch** (thấy được interface `Tour`). `uses` = cần cho
**`ServiceLoader` tìm kiếm** implementation lúc runtime — thiếu `uses` thì `ServiceLoader.load()`
sẽ không tìm thấy gì dù có implementation tồn tại.

### `ServiceLoader.stream()` — trả `Stream<Provider<S>>`, cần gọi `.get()`

```java
ServiceLoader.load(Tour.class)
    .stream()
    .map(Provider::get)
    .mapToInt(Tour::length)
    .max()
    .ifPresent(System.out::println);
```

## Bài tập

1. Viết đủ `module-info.java` cho 4 module: interface, locator, provider, consumer của 1 service
   `PaymentGateway`.
2. Vì sao service locator cần cả `requires` lẫn `uses` cho cùng 1 interface?
3. Service provider có cần `exports` package chứa implementation không? Vì sao?
4. `ServiceLoader.load(X.class)` không tìm thấy implementation nào — chương trình có lỗi biên
   dịch không, chạy thì sao?

<details>
<summary>💡 Xem code mẫu</summary>

```java
// interface module
module zoo.tours.api { exports zoo.tours.api; }

// locator module
module zoo.tours.reservations {
    exports zoo.tours.reservations;
    requires zoo.tours.api;
    uses zoo.tours.api.Tour;
}

// provider module
module zoo.tours.agency {
    requires zoo.tours.api;
    provides zoo.tours.api.Tour with zoo.tours.agency.TourImpl;
}

// consumer module
module zoo.visitor {
    requires zoo.tours.api;
    requires zoo.tours.reservations;
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Service provider (implementation class) có cần `exports` package chứa nó không?

<details><summary>Đáp án</summary>

Không. Chỉ cần `provides ... with ...` — implementation được "ẩn" khỏi caller, chỉ truy cập được
qua interface thông qua `ServiceLoader`.
</details>

**Q2.** Thiếu `uses` trong service locator gây hậu quả gì?

<details><summary>Đáp án</summary>

`ServiceLoader.load()` sẽ **không tìm thấy** implementation nào lúc runtime, dù chúng thực sự
tồn tại và được `provides` đúng cách ở module khác.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
