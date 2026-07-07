# BÀI 2: Tối ưu Prompt

## Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi

## 1. Nội dung Prompt sau khi tối ưu

````markdown
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger).

Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng tên là UserManager. Khi gọi phương thức addUser(), chương trình bị lỗi NullPointerException.

Mã nguồn hiện tại:

```java
import java.util.List;

public class UserManager {

    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
````

Stack Trace thực tế trên Console:

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

Yêu cầu:

1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException.
2. Chỉ ra dòng code gây lỗi dựa trên Stack Trace.
3. Đề xuất cách sửa an toàn nhất bằng cách khởi tạo danh sách bằng ArrayList.
4. Không phá vỡ tính bao đóng (Encapsulation) của OOP.
5. Không đổi tên class, không đổi tên phương thức addUser().
6. Trả về mã nguồn Java hoàn chỉnh trong khối code markdown.
7. Giải thích ngắn gọn bằng tiếng Việt sau phần mã nguồn.

````

---

## 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        if (user == null || user.isBlank()) {
            throw new IllegalArgumentException("User name must not be null or blank");
        }

        users.add(user);
    }

    public List<String> getUsers() {
        return Collections.unmodifiableList(users);
    }
}
````

## 3. Giải thích ngắn gọn

Lỗi xảy ra vì biến `users` được khai báo nhưng chưa được khởi tạo, nên giá trị mặc định của nó là `null`.

Khi chương trình chạy đến dòng:

```java
users.add(user);
```

Java cố gọi phương thức `add()` trên một đối tượng đang là `null`, nên sinh ra lỗi `NullPointerException`.

Cách sửa an toàn nhất là khởi tạo danh sách trong constructor:

```java
this.users = new ArrayList<>();
```

Ngoài ra, thuộc tính `users` được khai báo là `private final` để đảm bảo danh sách chỉ được quản lý bên trong class. Phương thức `getUsers()` trả về `Collections.unmodifiableList(users)` để bên ngoài chỉ có thể xem danh sách, không thể sửa trực tiếp. Điều này giúp giữ đúng tính bao đóng (Encapsulation) trong OOP.
    