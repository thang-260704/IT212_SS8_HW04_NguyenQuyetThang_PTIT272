# IT212_SS8_HW04 - Thực hành Viết Unit Test

// Phác thảo các kịch bản kiểm thử biên cần thiết

Trong bài này, em cần thiết kế prompt để AI sinh unit test cho hai class quan trọng là `TransactionParser` và `LedgerBalanceCalculator`. Cả hai class đều xử lý dữ liệu đầu vào có thể bị lỗi, nên bộ test cần tập trung vào các trường hợp biên thay vì chỉ kiểm thử happy case.

Đối với `TransactionParser`, các kịch bản cần kiểm thử gồm:

- Chuỗi JSON đầu vào bị rỗng hoặc chỉ chứa khoảng trắng.
- Chuỗi JSON sai định dạng, ví dụ thiếu dấu ngoặc hoặc thiếu dấu phẩy.
- JSON hợp lệ nhưng có transaction chứa số tiền âm.
- JSON hợp lệ nhưng có dữ liệu đúng định dạng để đảm bảo parser trả về danh sách `TransactionDTO`.
- Có thể kiểm thử thêm trường hợp status không hợp lệ hoặc ngày sai định dạng.

Đối với `LedgerBalanceCalculator`, các kịch bản cần kiểm thử gồm:

- Danh sách `Account` bị null.
- Danh sách `Account` rỗng.
- Danh sách có phần tử account null.
- Danh sách có tài khoản có số dư âm hoặc bằng 0 thì không được cộng vào tổng.
- Kiểm thử `activeOnly = true` để chỉ cộng tài khoản có trạng thái `ACTIVE`.
- Kiểm thử `activeOnly = false` để cộng tất cả tài khoản hợp lệ có số dư dương trong đúng chi nhánh.

// Prompt kiểm thử logic do em thiết kế

```text
Bạn là một Senior QA Engineer có kinh nghiệm viết unit test cho Java 17, Spring Boot, JUnit 5 và Mockito.

Bối cảnh:
Tôi cần viết unit test để kiểm thử toàn diện 2 class trong phân hệ kiểm soát giao dịch của SecureBank:
1. TransactionParser
2. LedgerBalanceCalculator

Mục tiêu:
Hãy sinh mã nguồn JUnit 5 test class hoàn chỉnh, sạch, dễ đọc và có chú thích tiếng Việt.

Công nghệ sử dụng:
- JUnit 5
- Mockito
- @Mock
- @InjectMocks
- Assertions của JUnit 5

Thông tin class cần test:

1. TransactionParser:
- Nhận đầu vào là rawJson String.
- Sử dụng Jackson ObjectMapper để parse JSON.
- Trả về List<TransactionDTO>.
- Nếu rawJson null hoặc rỗng thì ném InvalidTransactionJsonException.
- Nếu JSON sai định dạng thì ném InvalidTransactionJsonException.
- Nếu một transaction có amount âm, amount không hợp lệ, id rỗng, status không hợp lệ hoặc ngày sai định dạng thì bỏ qua record đó, không làm sập toàn bộ tiến trình.
- TransactionDTO là record gồm id, amount, status, localDateTime.

Yêu cầu test cho TransactionParser:
- shouldThrowExceptionWhenJsonIsEmpty()
- shouldThrowExceptionWhenJsonFormatIsInvalid()
- shouldSkipTransactionWhenAmountIsNegative()
- shouldParseValidJsonSuccessfully()

2. LedgerBalanceCalculator:
- Method cần test:
  calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly)
- Nếu accounts null hoặc rỗng thì trả về 0.
- Chỉ tính account thuộc đúng branch.
- Nếu activeOnly = true thì chỉ tính account có status = "ACTIVE".
- Chỉ cộng account có balance > 0.
- Bỏ qua account null hoặc dữ liệu không hợp lệ.

Yêu cầu test cho LedgerBalanceCalculator:
- shouldReturnZeroWhenAccountListIsNull()
- shouldReturnZeroWhenAccountListIsEmpty()
- shouldIgnoreNegativeBalanceAndNullAccount()
- shouldCalculateOnlyActiveAccountsWhenActiveOnlyIsTrue()
- shouldCalculateAllPositiveAccountsWhenActiveOnlyIsFalse()

Ràng buộc đầu ra:
1. Viết mã nguồn Java hoàn chỉnh cho:
   - TransactionParserTest
   - LedgerBalanceCalculatorTest
2. Dùng Mockito để mock ObjectMapper nếu cần, hoặc inject ObjectMapper thật nếu hợp lý hơn.
3. Dùng @Mock và @InjectMocks trong test class nếu class có dependency.
4. Có chú thích tiếng Việt giải thích mục đích từng test case.
5. Code rõ ràng, dễ bảo trì.
```

// Minh chứng chạy thực tế - Text log phản hồi của AI

```text
AI RESPONSE:

Dưới đây là bộ unit test JUnit 5 cho TransactionParser và LedgerBalanceCalculator. 
Với TransactionParser, ObjectMapper có thể dùng object thật vì đây là dependency nhẹ và giúp test gần với thực tế parse JSON hơn.
Với LedgerBalanceCalculator, class không có repository hoặc service bên ngoài nên không bắt buộc phải mock dependency, nhưng vẫn có thể test trực tiếp logic nghiệp vụ.

Các test case tập trung vào dữ liệu biên:
- JSON rỗng
- JSON sai định dạng
- Transaction amount âm
- JSON hợp lệ
- Account list null/rỗng
- Account null
- Balance âm
- activeOnly true/false
```

// TransactionParserTest

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

public class TransactionParserTest {

    private TransactionParser transactionParser;

    @BeforeEach
    void setUp() {
        ObjectMapper objectMapper = new ObjectMapper();
        transactionParser = new TransactionParser(objectMapper);
    }

    @Test
    void shouldThrowExceptionWhenJsonIsEmpty() {

        /*
         * Kiểm tra trường hợp rawJson rỗng.
         * Parser phải ném InvalidTransactionJsonException.
         */
        assertThrows(
                InvalidTransactionJsonException.class,
                () -> transactionParser.parse(" ")
        );
    }

    @Test
    void shouldThrowExceptionWhenJsonFormatIsInvalid() {

        /*
         * JSON sai định dạng do thiếu dấu đóng ngoặc vuông.
         * Toàn bộ JSON không parse được nên phải ném exception.
         */
        String invalidJson = "[{\"id\":\"TX001\",\"amount\":100000";

        assertThrows(
                InvalidTransactionJsonException.class,
                () -> transactionParser.parse(invalidJson)
        );
    }

    @Test
    void shouldSkipTransactionWhenAmountIsNegative() {

        /*
         * Record có amount âm là dữ liệu không hợp lệ.
         * Parser không được làm sập toàn bộ tiến trình,
         * mà phải bỏ qua record này.
         */
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": -100000,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertEquals(0, result.size());
    }

    @Test
    void shouldParseValidJsonSuccessfully() {

        /*
         * JSON hợp lệ có 2 giao dịch đúng định dạng.
         * Parser phải trả về danh sách gồm 2 TransactionDTO.
         */
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 100000,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-25T10:15:30"
                  },
                  {
                    "id": "TX002",
                    "amount": 50000,
                    "status": "FAILED",
                    "transactionDate": "2026-06-25T11:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertEquals(2, result.size());
        assertEquals("TX001", result.get(0).id());
        assertEquals(new BigDecimal("100000"), result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
    }
}
```

// LedgerBalanceCalculatorTest

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @BeforeEach
    void setUp() {
        ledgerBalanceCalculator = new LedgerBalanceCalculator();
    }

    @Test
    void shouldReturnZeroWhenAccountListIsNull() {

        /*
         * Nếu danh sách account là null,
         * calculator phải trả về 0 thay vì ném NullPointerException.
         */
        double result = ledgerBalanceCalculator.calculateTotalBalance(
                null,
                "HN",
                true
        );

        assertEquals(0.0, result);
    }

    @Test
    void shouldReturnZeroWhenAccountListIsEmpty() {

        /*
         * Nếu danh sách account rỗng,
         * tổng số dư phải bằng 0.
         */
        double result = ledgerBalanceCalculator.calculateTotalBalance(
                Collections.emptyList(),
                "HN",
                true
        );

        assertEquals(0.0, result);
    }

    @Test
    void shouldIgnoreNegativeBalanceAndNullAccount() {

        /*
         * Account null phải bị bỏ qua.
         * Account có balance âm cũng không được cộng vào tổng.
         */
        Account validAccount = new Account("HN", "ACTIVE", 1000.0);
        Account negativeBalanceAccount = new Account("HN", "ACTIVE", -500.0);

        List<Account> accounts = Arrays.asList(
                null,
                validAccount,
                negativeBalanceAccount
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(
                accounts,
                "HN",
                true
        );

        assertEquals(1000.0, result);
    }

    @Test
    void shouldCalculateOnlyActiveAccountsWhenActiveOnlyIsTrue() {

        /*
         * Khi activeOnly = true,
         * chỉ tài khoản ACTIVE thuộc đúng branch mới được tính.
         */
        Account activeAccount = new Account("HN", "ACTIVE", 1000.0);
        Account inactiveAccount = new Account("HN", "INACTIVE", 2000.0);
        Account otherBranchAccount = new Account("SG", "ACTIVE", 3000.0);

        List<Account> accounts = Arrays.asList(
                activeAccount,
                inactiveAccount,
                otherBranchAccount
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(
                accounts,
                "HN",
                true
        );

        assertEquals(1000.0, result);
    }

    @Test
    void shouldCalculateAllPositiveAccountsWhenActiveOnlyIsFalse() {

        /*
         * Khi activeOnly = false,
         * calculator cộng tất cả tài khoản có số dư dương
         * thuộc đúng branch, không phân biệt ACTIVE hay INACTIVE.
         */
        Account activeAccount = new Account("HN", "ACTIVE", 1000.0);
        Account inactiveAccount = new Account("HN", "INACTIVE", 2000.0);
        Account zeroBalanceAccount = new Account("HN", "ACTIVE", 0.0);
        Account otherBranchAccount = new Account("SG", "ACTIVE", 3000.0);

        List<Account> accounts = Arrays.asList(
                activeAccount,
                inactiveAccount,
                zeroBalanceAccount,
                otherBranchAccount
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(
                accounts,
                "HN",
                false
        );

        assertEquals(3000.0, result);
    }
}
```

// Account class mẫu dùng cho test

```java
public class Account {

    private String branch;
    private String status;
    private double balance;

    public Account(String branch, String status, double balance) {
        this.branch = branch;
        this.status = status;
        this.balance = balance;
    }

    public String getBranch() {
        return branch;
    }

    public String getStatus() {
        return status;
    }

    public double getBalance() {
        return balance;
    }
}
```

// Nhận xét cá nhân

Qua bài này, em thấy unit test cần tập trung vào các trường hợp biên thay vì chỉ test dữ liệu đúng. Với TransactionParser, dữ liệu từ hệ thống cũ có thể sai định dạng hoặc sai nghiệp vụ, nên cần test việc bỏ qua record lỗi và ném exception khi toàn bộ JSON sai.

Với LedgerBalanceCalculator, các tình huống như danh sách null, danh sách rỗng, tài khoản null, số dư âm và lọc theo activeOnly đều cần được kiểm thử. Việc dùng JUnit 5 giúp test rõ ràng, còn Mockito sẽ hữu ích khi class có dependency cần mock.