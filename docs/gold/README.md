# 🥇 Java Gold — Java SE 11 Programmer II (1Z0-816)

Yêu cầu đã vững [🥈 Silver](../silver/README.md) trước khi học phần này. Học theo đúng thứ tự
file bên dưới (đã đánh số, dễ → khó).

## 07. Beyond Classes
1. [Interface — Abstract/Default/Static/Private Method](07-beyond-classes/01-interface.md)
2. [Enum](07-beyond-classes/02-enum.md)
3. [Sealed Class (Java 17)](07-beyond-classes/03-sealed-class.md)
4. [Record](07-beyond-classes/04-record.md)
5. [Nested Class (Inner, Static Nested, Local, Anonymous)](07-beyond-classes/05-nested-class.md)
6. [Polymorphism](07-beyond-classes/06-polymorphism.md)

## 08. Lambdas & Functional Interfaces
1. [Cú pháp Lambda](08-lambdas-functional-interfaces/01-lambda-syntax.md)
2. [Functional Interface & Quy tắc SAM](08-lambdas-functional-interfaces/02-functional-interface.md)
3. [Method Reference (::)](08-lambdas-functional-interfaces/03-method-reference.md)
4. [Functional Interface có sẵn (java.util.function)](08-lambdas-functional-interfaces/04-built-in-functional-interfaces.md)
5. [Biến trong Lambda](08-lambdas-functional-interfaces/05-bien-trong-lambda.md)

## 09. Collections & Generics
1. [Collection API chung](09-collections-generics/01-collection-common-api.md)
2. [List Interface (ArrayList, LinkedList)](09-collections-generics/02-list.md)
3. [Set Interface (HashSet, TreeSet)](09-collections-generics/03-set.md)
4. [Queue & Deque Interface](09-collections-generics/04-queue-deque.md)
5. [Map Interface (HashMap, TreeMap)](09-collections-generics/05-map.md)
6. [So sánh các loại Collection](09-collections-generics/06-so-sanh-collection-types.md)
7. [Sắp xếp: Comparable & Comparator](09-collections-generics/07-sap-xep-comparable-comparator.md)
8. [Generics: Class, Type Erasure, Bounded Wildcard](09-collections-generics/08-generics.md)

## 10. Streams
1. [Optional](10-streams/01-optional.md)
2. [Stream Pipeline: Source, Intermediate, Terminal](10-streams/02-stream-pipeline-co-ban.md)
3. [Primitive Stream (IntStream, LongStream, DoubleStream)](10-streams/03-primitive-streams.md)
4. [Advanced Stream: Optional Chaining, Collectors nâng cao](10-streams/04-advanced-stream-collectors.md)

## 11. Exceptions & Localization
1. [Phân loại Exception: Checked, Unchecked, Error](11-exceptions-localization/01-loai-exception.md)
2. [Các lớp Exception thường gặp](11-exceptions-localization/02-exception-classes.md)
3. [try/catch/finally, Multi-catch](11-exceptions-localization/03-try-catch-finally.md)
4. [Try-with-Resources](11-exceptions-localization/04-try-with-resources.md)
5. [Định dạng số & ngày tháng](11-exceptions-localization/05-dinh-dang-so-ngay-thang.md)
6. [Internationalization & Locale](11-exceptions-localization/06-internationalization-locale.md)
7. [Resource Bundle & Properties](11-exceptions-localization/07-resource-bundle.md)

## 12. Modules
1. [Giới thiệu Java Platform Module System (JPMS)](12-modules/01-gioi-thieu-module.md)
2. [Tạo, biên dịch, chạy và đóng gói Module](12-modules/02-tao-chay-module.md)
3. [exports và requires — nhiều Module phối hợp](12-modules/03-exports-requires.md)
4. [exports to, requires transitive, opens](12-modules/04-module-declaration-nang-cao.md)
5. [Service: provides, uses, ServiceLoader](12-modules/05-service-provider.md)
6. [Khám phá Module: describe-module, jdeps, jlink](12-modules/06-kham-pha-module.md)
7. [3 loại Module: Named, Automatic, Unnamed](12-modules/07-loai-module.md)
8. [Migrate ứng dụng sang Module](12-modules/08-migrate-application.md)

## 13. Concurrency
1. [Thread cơ bản: Runnable, Thread, vòng đời, daemon](13-concurrency/01-thread-co-ban.md)
2. [Concurrency API: ExecutorService, Callable, Future](13-concurrency/02-concurrency-api-executorservice.md)
3. [Viết code Thread-safe: volatile, Atomic, synchronized, Lock](13-concurrency/03-thread-safe.md)
4. [Concurrent Collections](13-concurrency/04-concurrent-collections.md)
5. [Vấn đề Threading: Deadlock, Starvation, Livelock, Race Condition](13-concurrency/05-threading-problems.md)
6. [Parallel Stream](13-concurrency/06-parallel-streams.md)

## 14. I/O
1. [File & Path — Tạo tham chiếu tới file/thư mục](14-io/01-file-path.md)
2. [Thao tác trên File và Path (NIO.2)](14-io/02-thao-tac-file-path.md)
3. [I/O Stream cơ bản: Byte vs Character, Low-level vs High-level](14-io/03-io-stream-co-ban.md)
4. [Đọc & Ghi File (I/O Stream và Files/NIO.2)](14-io/04-doc-ghi-file.md)
5. [Serialization](14-io/05-serialization.md)
6. [Tương tác người dùng: System.in/out/err, Console](14-io/06-tuong-tac-nguoi-dung.md)
7. [API nâng cao: mark/reset, File Attributes, walk/find](14-io/07-advanced-api.md)
8. [Tổng ôn Key APIs của Chương I/O](14-io/08-review-key-apis.md)

## 15. JDBC
1. [Relational Database & SQL cơ bản](15-jdbc/01-relational-database-sql.md)
2. [5 Interface cốt lõi của JDBC](15-jdbc/02-jdbc-interfaces.md)
3. [Kết nối Database: JDBC URL & DriverManager](15-jdbc/03-ket-noi-database.md)
4. [PreparedStatement: execute, bind variable](15-jdbc/04-preparedstatement.md)
5. [ResultSet: duyệt và đọc dữ liệu](15-jdbc/05-resultset.md)
6. [CallableStatement: gọi Stored Procedure](15-jdbc/06-callablestatement.md)
7. [Transaction: commit, rollback, savepoint](15-jdbc/07-transaction.md)
8. [Đóng tài nguyên JDBC đúng cách](15-jdbc/08-dong-tai-nguyen.md)

---

Hoàn thành hết 9 chương này, bạn đã sẵn sàng thi thử 1Z0-816. Chúc bạn sớm lấy được **Java
Gold**! 🎉
