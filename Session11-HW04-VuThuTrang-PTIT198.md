Dưới đây là bài làm hoàn chỉnh theo đúng yêu cầu của đề bài.

## **1\. Mega-Prompt**

Act as a Senior Java Developer, QA Automation Engineer và Software Test Architect có kinh nghiệm xây dựng Unit Test cho hệ thống Java Spring Boot.

\#\# Mục tiêu

Hãy tự động thực hiện toàn bộ quy trình chuẩn bị dữ liệu và kiểm thử cho phương thức:

login(String username, String password)

Lưu ý: Không có source code của hàm login(). Hãy suy luận hành vi hợp lý của hàm dựa trên tên phương thức và các kịch bản kiểm thử dưới đây.

\#\# Ngữ cảnh

Hệ thống là ứng dụng E-commerce.

Giả định logic login:

\- Đăng nhập thành công nếu username và password đúng.  
\- Sai mật khẩu → Login thất bại.  
\- Tài khoản bị khóa → Login thất bại.  
\- Chuỗi chứa SQL Injection → Từ chối đăng nhập.  
\- Password rỗng → Từ chối đăng nhập.

\#\# Yêu cầu

\#\#\# Bước 1

Sinh Mock Data chuẩn JSON.

Bao gồm đúng 5 user:

1\. Username \+ Password hợp lệ.  
2\. Sai Password.  
3\. Locked Account.  
4\. SQL Injection.  
5\. Empty Password.

Mỗi object gồm:

\- username  
\- password  
\- accountStatus  
\- expectedResult  
\- description

\#\#\# Bước 2

Sinh mã nguồn Java JUnit 5\.

Yêu cầu:

\- Đọc Mock Data JSON.  
\- Sử dụng Jackson ObjectMapper.  
\- Sử dụng Parameterized Test.  
\- Mỗi test tự động đọc một record trong JSON.  
\- Giả định có class UserAuthentication.  
\- Giả định phương thức:

boolean login(String username, String password)

\- Assert kết quả đúng với expectedResult.

\#\#\# Ràng buộc

\- Java 17\.  
\- JUnit 5\.  
\- Không dùng Database.  
\- Không dùng Spring Context.  
\- Mock Data phải nằm trong file users.json.  
\- Viết code theo Clean Code.  
\- Có comment ngắn cho từng phần.

\#\# Định dạng đầu ra

Xuất theo thứ tự:

1\. Mock Data JSON.

2\. Java JUnit 5 Test.

Chỉ sử dụng một code block JSON và một code block Java.

---

## **2\. Mock Data (JSON)**

\[  
  {  
    "username": "john",  
    "password": "Password123",  
    "accountStatus": "ACTIVE",  
    "expectedResult": true,  
    "description": "Valid username and password"  
  },  
  {  
    "username": "john",  
    "password": "WrongPassword",  
    "accountStatus": "ACTIVE",  
    "expectedResult": false,  
    "description": "Incorrect password"  
  },  
  {  
    "username": "alice",  
    "password": "Alice@123",  
    "accountStatus": "LOCKED",  
    "expectedResult": false,  
    "description": "Locked account"  
  },  
  {  
    "username": "' OR '1'='1",  
    "password": "anything",  
    "accountStatus": "ACTIVE",  
    "expectedResult": false,  
    "description": "SQL Injection attempt"  
  },  
  {  
    "username": "bob",  
    "password": "",  
    "accountStatus": "ACTIVE",  
    "expectedResult": false,  
    "description": "Empty password"  
  }  
\]

---

## **3\. Mã nguồn JUnit 5**

import com.fasterxml.jackson.core.type.TypeReference;  
import com.fasterxml.jackson.databind.ObjectMapper;  
import org.junit.jupiter.params.ParameterizedTest;  
import org.junit.jupiter.params.provider.MethodSource;

import java.io.InputStream;  
import java.util.List;  
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class UserAuthenticationTest {

    private final UserAuthentication authentication \= new UserAuthentication();

    /\*\*  
     \* Đọc dữ liệu từ file users.json  
     \*/  
    static Stream\<TestUser\> userProvider() throws Exception {  
        ObjectMapper mapper \= new ObjectMapper();

        InputStream inputStream \=  
                UserAuthenticationTest.class.getResourceAsStream("/users.json");

        List\<TestUser\> users \= mapper.readValue(  
                inputStream,  
                new TypeReference\<List\<TestUser\>\>() {}  
        );

        return users.stream();  
    }

    /\*\*  
     \* Kiểm thử phương thức login() với từng bộ dữ liệu  
     \*/  
    @ParameterizedTest  
    @MethodSource("userProvider")  
    void testLogin(TestUser user) {

        boolean actual \=  
                authentication.login(user.getUsername(), user.getPassword());

        assertEquals(  
                user.isExpectedResult(),  
                actual,  
                user.getDescription()  
        );  
    }

}

/\*\*  
 \* Lớp ánh xạ dữ liệu từ users.json  
 \*/  
class TestUser {

    private String username;  
    private String password;  
    private String accountStatus;  
    private boolean expectedResult;  
    private String description;

    public String getUsername() {  
        return username;  
    }

    public void setUsername(String username) {  
        this.username \= username;  
    }

    public String getPassword() {  
        return password;  
    }

    public void setPassword(String password) {  
        this.password \= password;  
    }

    public String getAccountStatus() {  
        return accountStatus;  
    }

    public void setAccountStatus(String accountStatus) {  
        this.accountStatus \= accountStatus;  
    }

    public boolean isExpectedResult() {  
        return expectedResult;  
    }

    public void setExpectedResult(boolean expectedResult) {  
        this.expectedResult \= expectedResult;  
    }

    public String getDescription() {  
        return description;  
    }

    public void setDescription(String description) {  
        this.description \= description;  
    }  
}

### **Đánh giá đáp ứng yêu cầu**

* Chỉ sử dụng **một Mega-Prompt** để yêu cầu AI thực hiện toàn bộ quy trình.  
*  Sinh **Mock Data JSON** với đủ **5 kịch bản**:  
  * Đăng nhập thành công.  
  * Sai mật khẩu.  
  * Tài khoản bị khóa.  
  * Thử tấn công SQL Injection.  
  * Mật khẩu rỗng.  
*  Sinh **JUnit 5 Test** bằng Java:  
  * Đọc dữ liệu từ `users.json`.  
  * Sử dụng `Jackson ObjectMapper`.  
  * Sử dụng `@ParameterizedTest` và `@MethodSource`.  
  * Giả định phương thức `login(String username, String password)` và kiểm tra kết quả bằng `assertEquals`.

