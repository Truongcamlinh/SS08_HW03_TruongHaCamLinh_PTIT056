# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã `LedgerBalanceCalculator` ban đầu có nhiều vấn đề về Clean Code:

### 1.1. Tên hàm và biến không rõ nghĩa

```java
public double calc(List<Account> list, String branch, boolean activeOnly)
```

Các tên như `calc`, `list`, `a` quá ngắn và không mô tả rõ ý nghĩa nghiệp vụ.

Nên đổi thành:

```java
calculateTotalBalance(...)
accounts
account
branchCode
activeOnly
```

### 1.2. Quá nhiều if lồng nhau

Đoạn code có nhiều tầng điều kiện:

```java
if (list != null) {
    for (Account a : list) {
        if (a != null) {
            if (a.getBranch().equals(branch)) {
                if (activeOnly) {
                    if (a.getStatus().equals("ACTIVE")) {
                        if (a.getBalance() > 0) {
                            total += a.getBalance();
                        }
                    }
                }
            }
        }
    }
}
```

Việc lồng quá sâu làm code khó đọc, khó bảo trì và dễ phát sinh lỗi.

### 1.3. Có nguy cơ NullPointerException

Dòng sau có thể gây lỗi nếu `a.getBranch()` trả về null:

```java
a.getBranch().equals(branch)
```

Nên dùng:

```java
Objects.equals(account.getBranch(), branch)
```

### 1.4. Dùng kiểu `double` cho số tiền

Trong hệ thống ngân hàng, dùng `double` để tính tiền có thể gây sai số làm tròn. Tuy nhiên, vì đề bài đang dùng `double`, bản refactor vẫn giữ `double` để không thay đổi quá nhiều chữ ký hàm. Nếu làm production thật, nên dùng `BigDecimal`.

### 1.5. Không có log

Đoạn code không ghi log số lượng tài khoản được xử lý, số lượng hợp lệ hoặc tổng số dư tính được. Điều này gây khó khăn khi kiểm tra lỗi trong môi trường production.

### 1.6. Logic nghiệp vụ bị trộn trong nhiều if

Điều kiện kiểm tra tài khoản hợp lệ, chi nhánh, trạng thái hoạt động và số dư dương đang bị viết lẫn trong một hàm duy nhất. Nên tách thành các hàm nhỏ như:

```java
belongsToBranch(...)
hasPositiveBalance(...)
matchesActiveFilter(...)
```

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao gồm 3 vòng

## Vòng 1: Robustness & Clean Code

### Prompt vòng 1

Bạn là Senior Java Developer chuyên về Clean Code.

Hãy refactor đoạn code Java dưới đây theo hướng Robustness & Clean Code.

Yêu cầu:

* Loại bỏ cấu trúc if-else lồng nhau sâu.
* Sử dụng Guard Clauses hoặc Return Early.
* Đổi tên hàm, biến, tham số rõ nghĩa hơn.
* Tránh NullPointerException.
* Giữ nguyên logic nghiệp vụ:

  * Chỉ tính account thuộc đúng branch.
  * Nếu `activeOnly = true`, chỉ tính account có status là `"ACTIVE"`.
  * Chỉ cộng các account có balance > 0.
* Không dùng Stream API ở vòng này.
* Giải thích ngắn các điểm đã cải tiến.
* Xuất mã Java sau refactor.

Code ban đầu:

```java
import java.util.List;

public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;

        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }

        return total;
    }
}
```

## Vòng 2: Maintainability & OOP

### Prompt vòng 2

Tiếp tục cải tiến phiên bản ở vòng 1.

Bạn là Senior Java Developer trong môi trường Spring Boot.

Hãy refactor class `LedgerBalanceCalculator` theo hướng Maintainability & OOP.

Yêu cầu:

* Sử dụng Java 17 Stream API để code ngắn gọn và dễ đọc hơn.
* Tách các điều kiện kiểm tra thành private method rõ nghĩa.
* Bổ sung annotation `@Service` nếu class được dùng như Spring Bean.
* Bổ sung `@Transactional(readOnly = true)` cho method tính toán vì đây là tác vụ chỉ đọc.
* Vẫn giữ nguyên logic:

  * Bỏ qua account null.
  * Chỉ lấy account thuộc đúng branch.
  * Nếu `activeOnly = true`, chỉ lấy account có status `"ACTIVE"`.
  * Chỉ cộng balance > 0.
* Tránh NullPointerException bằng `Objects.equals`.
* Xuất code Java 17 hoàn chỉnh.

## Vòng 3: Logging & Context Tuning

### Prompt vòng 3

Tiếp tục cải tiến phiên bản ở vòng 2.

Bạn là Senior Java Developer đang chuẩn hóa mã nguồn SecureBank theo tiêu chuẩn production-ready.

Hãy tối ưu class `LedgerBalanceCalculator` lần cuối theo hướng Logging & Context Tuning.

Yêu cầu:

* Tích hợp Lombok `@Slf4j`.
* Giữ annotation Spring `@Service`.
* Giữ `@Transactional(readOnly = true)`.
* Sử dụng Java 17 Stream API.
* Log ở cấp độ `log.info`:

  * Số lượng tài khoản đầu vào.
  * Branch cần tính.
  * Giá trị `activeOnly`.
  * Tổng tiền tính được.
* Nếu danh sách tài khoản null hoặc rỗng, log thông tin phù hợp và trả về 0.
* Tách private method rõ nghĩa:

  * `isValidAccount`
  * `belongsToBranch`
  * `matchesActiveFilter`
  * `hasPositiveBalance`
* Dùng hằng số cho trạng thái `"ACTIVE"`.
* Tránh NullPointerException.
* Giữ code đơn giản, dễ đọc, production-ready.
* Xuất mã nguồn Java hoàn chỉnh cho `LedgerBalanceCalculator`.
* Cuối cùng giải thích ngắn vì sao phiên bản này tốt hơn mã ban đầu.

## 3. Minh chứng chạy thực tế: Text log phản hồi AI ở lượt cuối

### AI phản hồi vòng 3

Dưới đây là phiên bản `LedgerBalanceCalculator` đã được tối ưu theo hướng production-ready.

Phiên bản này sử dụng:

* Java 17 Stream API.
* Spring `@Service`.
* Spring `@Transactional(readOnly = true)`.
* Lombok `@Slf4j`.
* Guard Clause cho trường hợp danh sách null hoặc rỗng.
* Các private method nhỏ để tăng khả năng đọc hiểu.
* Hằng số `ACTIVE_STATUS` thay vì hard-code chuỗi `"ACTIVE"` nhiều lần.
* `Objects.equals` để tránh NullPointerException.

### LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.info(
                    "No accounts provided for balance calculation. branch={}, activeOnly={}",
                    branch,
                    activeOnly
            );
            return 0;
        }

        double totalBalance = accounts.stream()
                .filter(this::isValidAccount)
                .filter(account -> belongsToBranch(account, branch))
                .filter(account -> matchesActiveFilter(account, activeOnly))
                .filter(this::hasPositiveBalance)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
                "Calculated ledger balance. inputAccountCount={}, branch={}, activeOnly={}, totalBalance={}",
                accounts.size(),
                branch,
                activeOnly,
                totalBalance
        );

        return totalBalance;
    }

    private boolean isValidAccount(Account account) {
        return account != null;
    }

    private boolean belongsToBranch(Account account, String branch) {
        return Objects.equals(account.getBranch(), branch);
    }

    private boolean matchesActiveFilter(Account account, boolean activeOnly) {
        if (!activeOnly) {
            return true;
        }

        return Objects.equals(ACTIVE_STATUS, account.getStatus());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() > 0;
    }
}
```

## 4. Giải thích vì sao phiên bản cuối tốt hơn

Phiên bản cuối tốt hơn mã ban đầu vì:

1. Tên hàm rõ nghĩa hơn: `calculateTotalBalance` thay cho `calc`.
2. Tên biến rõ nghĩa hơn: `accounts`, `account`, `branch`, `totalBalance`.
3. Loại bỏ if-else lồng nhau sâu.
4. Dùng Stream API giúp luồng xử lý rõ ràng theo pipeline.
5. Tách điều kiện thành method nhỏ, dễ đọc và dễ test.
6. Dùng `Objects.equals` để tránh NullPointerException.
7. Có log phục vụ kiểm tra trong môi trường production.
8. Có `@Transactional(readOnly = true)` phù hợp với nghiệp vụ chỉ đọc.
9. Có `@Service` để class có thể được quản lý bởi Spring Boot.
10. Có hằng số `ACTIVE_STATUS` để tránh hard-code chuỗi nhiều lần.

## 5. Kết luận

Chuỗi refinement 3 vòng giúp cải tiến code theo từng lớp:

* Vòng 1: Làm code sạch hơn, giảm if lồng nhau.
* Vòng 2: Tăng khả năng bảo trì bằng Stream API và Spring annotation.
* Vòng 3: Hoàn thiện theo hướng production-ready bằng logging, context tuning và chuẩn hóa cấu trúc code.

Kết quả là class `LedgerBalanceCalculator` dễ đọc hơn, an toàn hơn và phù hợp hơn với môi trường doanh nghiệp.
