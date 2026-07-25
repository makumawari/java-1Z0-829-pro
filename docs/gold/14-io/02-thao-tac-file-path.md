# 14.2. Thao tác trên File và Path (NIO.2)

> 🥇 Gold — Chương 14: I/O · Domain thi: Java I/O API · ⏱ ~50 phút

## Lý thuyết

### Bảng method tương ứng I/O ↔ NIO.2 — bắt buộc thuộc

| Mô tả | I/O (`File`) | NIO.2 (`Files`, static, nhận `Path`) |
|---|---|---|
| Xoá | `delete()` | `deleteIfExists(Path)` ném `IOException` |
| Kiểm tra tồn tại | `exists()` | `exists(Path, LinkOption...)` |
| Đường dẫn tuyệt đối | `getAbsolutePath()` | `path.toAbsolutePath()` |
| Là thư mục? | `isDirectory()` | `isDirectory(Path, ...)` |
| Là file? | `isFile()` | `isRegularFile(Path, ...)` |
| Kích thước | `length()` | `size(Path)` ném `IOException` |
| Liệt kê nội dung | `listFiles()` | `list(Path)` trả `Stream<Path>`, ném `IOException` |
| Tạo thư mục | `mkdir()` | `createDirectory(Path, ...)` |
| Tạo cả thư mục cha | `mkdirs()` | `createDirectories(Path, ...)` |
| Đổi tên/di chuyển | `renameTo(File)` | `move(Path, Path, ...)` |

Hầu hết method NIO.2 **khai báo `IOException`** — quy tắc chung: nếu method yêu cầu path phải
**tồn tại** thì thường ném `IOException`; method chỉ kiểm tra (`exists()`) thì không (vì nếu
ném lỗi khi không tồn tại thì `exists()` sẽ không bao giờ trả `false` được!).

### Path là IMMUTABLE — giống String

```java
Path p = Path.of("whale");
p.resolve("krill");        // KHÔNG đổi p, kết quả bị bỏ (chưa gán lại)
System.out.println(p);     // whale
```

### Các method biến đổi Path — TRẢ VỀ Path MỚI, chain được

| Method | Ý nghĩa |
|---|---|
| `getFileName()` | Tên file/thư mục cuối cùng |
| `getParent()` | Thư mục cha (null nếu không có) |
| `getRoot()` | Phần root (null nếu là relative path) |
| `getNameCount()`/`getName(i)` | Đếm/lấy từng phần (KHÔNG tính root) |
| `subpath(begin, end)` | Cắt path, giống `substring()` (begin inclusive, end exclusive) |
| `resolve(other)` | **Nối** path — nếu `other` là absolute thì KẾT QUẢ = `other` luôn |
| `relativize(other)` | Tính đường đi TƯƠNG ĐỐI từ path này tới `other` |
| `normalize()` | Bỏ `.`/`..` dư thừa |
| `toRealPath()` | Trả path thật trên đĩa, ném exception nếu **không tồn tại**, theo symbolic link |

```java
Path.of("/cats/../panther").resolve("food");    // /cats/../panther/food (KHÔNG tự normalize)
Path.of("/turkey/food").resolve("/tiger/cage");   // /tiger/cage (absolute "thắng" hoàn toàn)

Path.of("fish.txt").relativize(Path.of("friendly/birds.txt"));  // ../friendly/birds.txt
```
`relativize()` yêu cầu **cả 2 path cùng loại** (đều absolute hoặc đều relative) — trộn lẫn ném
`IllegalArgumentException`.

```java
Path.of("./armadillo/../shells.txt").normalize();   // shells.txt
Path.of("/cats/../panther/food").normalize();          // /panther/food
```

### Tạo/copy/move/xoá — bẫy hay ra thi

```java
Files.createDirectory(path);    // lỗi nếu ĐÃ tồn tại hoặc thư mục cha chưa tồn tại
Files.createDirectories(path);   // tự tạo hết thư mục cha, không lỗi nếu đã tồn tại hoàn toàn

Files.copy(source, target);                                    // lỗi nếu target ĐÃ tồn tại
Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING); // ghi đè OK

Files.copy(fileSource, existingDirectoryPath);  // LỖI! Không tự "copy VÀO thư mục"
// -> phải chỉ định ĐÚNG tên file đích: Files.copy(fileSource, dir.resolve(fileSource.getFileName()))

Files.delete(path);            // ném exception nếu KHÔNG tồn tại
Files.deleteIfExists(path);     // trả false nếu không tồn tại, KHÔNG ném exception
```
`copy()`/`move()` khi thư mục copy chỉ là **shallow copy** (không copy nội dung con bên trong,
trừ khi tự viết đệ quy).

### So sánh file

```java
Files.isSameFile(p1, p2);   // resolve symbolic link, so sánh file THẬT (ném exception nếu 1 trong 2 không tồn tại, TRỪ khi p1.equals(p2))
Files.mismatch(p1, p2);      // -1 nếu giống hệt nội dung, ngược lại trả vị trí byte đầu tiên khác nhau
```

## Bài tập

1. Viết đoạn tạo thư mục `/a/b/c` (chưa tồn tại thư mục nào) chỉ bằng 1 lệnh.
2. `Files.copy(fileA, existingDir)` — kết quả gì? Sửa lại đúng cách copy file vào thư mục.
3. `Path.of("/x/y").relativize(Path.of("z"))` — compile/chạy có lỗi không? Vì sao?
4. So sánh `Files.delete()` và `Files.deleteIfExists()` khi path không tồn tại.

<details>
<summary>💡 Xem code mẫu</summary>

```java
import java.nio.file.*;

public class PathOpsDemo {
    public static void main(String[] args) throws Exception {
        Path dir = Path.of("/tmp/demo/sub");
        Files.createDirectories(dir);   // tạo hết cây thư mục nếu thiếu

        Path a = Path.of("/cats/../panther/food");
        System.out.println(a.normalize()); // /panther/food

        Path p1 = Path.of("fish.txt");
        Path p2 = Path.of("friendly/birds.txt");
        System.out.println(p1.relativize(p2)); // ../friendly/birds.txt
    }
}
```
</details>

## Câu hỏi ôn tập nhanh

**Q1.** `path1.resolve(path2)` khi `path2` là absolute path — kết quả là gì?

<details><summary>Đáp án</summary>

**Chính là `path2`** — khi tham số truyền vào `resolve()` là absolute path, nó "thắng" hoàn toàn,
bỏ qua path gốc.
</details>

**Q2.** `Files.createDirectory()` và `Files.createDirectories()` khác nhau ở điểm gì?

<details><summary>Đáp án</summary>

`createDirectory()` chỉ tạo **đúng 1 cấp**, lỗi nếu thư mục cha chưa tồn tại hoặc thư mục đích đã
tồn tại. `createDirectories()` tự tạo **hết mọi thư mục cha** còn thiếu, và không lỗi nếu đích đã
tồn tại sẵn.
</details>

## 📎 Đề mock liên quan

Xem mục Gold trong [docs/mock-exam-resources.md](../../mock-exam-resources.md).
