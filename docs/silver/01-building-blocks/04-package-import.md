# 1.4. Package Declarations và Imports

> 🥈 Silver — Chương 1: Building Blocks · Domain thi: Java Basics · ⏱ ~30 phút

## Lý thuyết

### Package là gì

Package là cách Java nhóm các class lại, giống thư mục lưu hồ sơ. `import` báo cho compiler biết
tìm class ở package nào.

```java
import java.util.Random;
public class NumberPicker {
    public static void main(String[] args) {
        Random r = new Random();
        System.out.println(r.nextInt(10));
    }
}
```

### Wildcard `*`

- `import java.util.*;` import **tất cả class trực tiếp** trong `java.util`, **không** kéo theo
  package con. Muốn dùng `AtomicInteger` (trong `java.util.concurrent.atomic`), phải import
  đúng `java.util.concurrent.atomic.*` — 2 import cha (`java.util.*`,
  `java.util.concurrent.*`) đều **không đủ**.
- Wildcard không làm chậm chương trình — compiler chỉ lấy đúng class cần.

### Import dư thừa (redundant)

- Package `java.lang` (chứa `String`, `System`...) **tự động import**, không cần khai báo.
- Import 1 class rồi import lại bằng wildcard của package chứa nó cũng là dư thừa.
- Import class cùng package với class hiện tại cũng dư thừa (Java tự tìm trong package hiện tại).

### Xung đột tên (naming conflict)

`java.util.Date` và `java.sql.Date` cùng tên `Date`:

```java
import java.util.*;
import java.sql.*;      // dùng Date ở đâu đó bên dưới → KHÔNG COMPILE (ambiguous)
```

- Import **tường minh (explicit)** luôn thắng wildcard:
  ```java
  import java.util.Date;  // thắng
  import java.sql.*;
  ```
- Import tường minh 2 class cùng tên → **luôn lỗi ambiguous**, không có "ai thắng":
  ```java
  import java.util.Date;
  import java.sql.Date;   // DOES NOT COMPILE
  ```
- Giải pháp khi cần dùng cả 2: dùng **fully qualified name** cho ít nhất 1 class:
  `java.sql.Date sqlDate;`

### Import không hợp lệ

```java
import java.nio.*;              // SAI - không kéo theo "file.Files"
import java.nio.*.*;            // SAI - chỉ 1 wildcard, đặt cuối
import java.nio.file.Paths.*;   // SAI - không import được method
```

### Compile & run với package

```bash
javac packagea/ClassA.java packageb/ClassB.java   # có thể dùng wildcard: packagea/*.java
javac -d classes packagea/ClassA.java packageb/ClassB.java   # -d: thư mục output
java -cp classes packageb.ClassB    # -cp / -classpath / --class-path đều tương đương
```

Classpath phân tách bằng `;` (Windows) hoặc `:` (Mac/Linux); `.` nghĩa là thư mục hiện tại;
`jar -cvf myFile.jar .` để đóng gói JAR.

### Thứ tự các phần trong 1 file (nhớ: **PIC** = Package, Import, Class)

| Thành phần | Bắt buộc? | Vị trí |
|---|---|---|
| `package` | Không | Dòng đầu tiên (bỏ qua comment/dòng trống) |
| `import` | Không | Ngay sau `package` nếu có |
| Class top-level | **Có** | Ngay sau `import` nếu có |
| Field/Method | Không | Bất kỳ đâu trong class |

```java
import java.util.*;
package structure;          // DOES NOT COMPILE - package phải trước import
```

## Bài tập

1. Cho 2 class `packagea.ClassA` và `packageb.ClassB` (ClassB dùng ClassA), viết đúng lệnh
   `javac` và `java` để biên dịch + chạy từ thư mục gốc chứa cả 2 package.
2. Liệt kê import nào dư thừa trong:
   ```java
   import java.lang.String;
   import java.util.List;
   import java.util.*;
   ```
3. Giải thích vì sao đoạn sau không compile và sửa lại:
   ```java
   import java.util.Date;
   import java.sql.Date;
   public class Log { Date d; }
   ```
4. Sắp xếp lại thứ tự hợp lệ (nếu có) cho: `class Foo{} import java.util.*; package demo;`

<details>
<summary>💡 Xem code mẫu</summary>

```java
package packageb;
import packagea.ClassA;

public class ClassB {
    public static void main(String[] args) {
        ClassA a;
        System.out.println("Got it");
    }
}
```

```bash
javac packagea/ClassA.java packageb/ClassB.java
java packageb.ClassB
# Got it
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** Cần dùng `AtomicInteger` (`java.util.concurrent.atomic.AtomicInteger`). Import nào
**đủ** để dùng được, không cần viết fully-qualified name?

<details><summary>Đáp án</summary>

Chỉ `import java.util.concurrent.atomic.*;` (hoặc import tường minh đúng class). Các wildcard
ở package cha (`java.util.*`, `java.util.concurrent.*`) **không** kéo theo package con.
</details>

**Q2.** Đoạn sau có compile không?
```java
import java.util.Date;
import java.util.*;
public class Foo { Date d; }
```

<details><summary>Đáp án</summary>

Có. Cả 2 import đều trỏ về cùng `java.util.Date`, không có xung đột — dòng `import java.util.*;`
chỉ dư thừa chứ không gây lỗi.
</details>

## 📎 Đề mock liên quan

Xem mục Silver trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
