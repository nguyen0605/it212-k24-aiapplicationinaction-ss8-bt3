# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của đoạn mã thô ban đầu
Mã nguồn của lớp `LedgerBalanceCalculator` ban đầu vi phạm nghiêm trọng các chuẩn mực Clean Code:
1. **Mức độ lồng nhau sâu (Deep Nesting - Arrow Anti-pattern):** Lớp này sử dụng tới 6 tầng câu lệnh điều kiện `if-else` lồng nhau. Điều này khiến mã nguồn có cấu trúc hình mũi tên chĩa sang phải, cực kỳ khó đọc, khó hiểu luồng chạy và dễ tạo ra lỗi khi bảo trì.
2. **Đặt tên biến cẩu thả:** Các biến đặt tên viết tắt như `list` (nên là `accounts`), `a` (nên là `account`), `calc` (nên đặt rõ nghĩa là `calculateTotalBalance`).
3. **Lặp lại logic (Duplicated Logic):** Đoạn code tính toán cộng dồn số dư `total += a.getBalance()` bị lặp lại ở cả nhánh `activeOnly = true` và `activeOnly = false` một cách dư thừa.
4. **Không có Logging khi xảy ra lỗi:** Hoàn toàn không ghi log thông tin số lượng tài khoản được duyệt qua hoặc ghi lại vết khi gặp lỗi dữ liệu (như tài khoản có số dư âm hoặc null).

---

## 2. Chi tiết nội dung 3 lượt Prompt cải tiến

### Vòng 1 (Robustness & Clean Code Prompt)
```text
Hãy đóng vai trò là Senior Java Developer. Hãy refactor phương thức calc của lớp LedgerBalanceCalculator để tối ưu cấu trúc:
1. Loại bỏ toàn bộ các vòng if lồng nhau sâu bằng cách áp dụng kỹ thuật câu lệnh điều kiện bảo vệ (Guard Clauses / Return Early) để kiểm tra các điều kiện null của danh sách hoặc tài khoản trước.
2. Đổi tên toàn bộ các biến viết tắt (a, calc, list) thành tên biến rõ nghĩa theo quy ước Clean Code.

Mã nguồn ban đầu:
[Đoạn code LedgerBalanceCalculator ban đầu]
```

### Vòng 2 (Maintainability & OOP Prompt)
```text
Dựa trên mã nguồn ở Vòng 1, hãy tiếp tục tối ưu hóa:
1. Sử dụng Java 17 Stream API để viết ngắn gọn, lọc điều kiện và tính tổng số dư chỉ với một luồng xử lý (Stream) duy nhất.
2. Bổ sung Annotation @Transactional(readOnly = true) để tối ưu hóa hiệu năng truy vấn CSDL nếu class này chạy trong môi trường Spring Boot.
```

### Vòng 3 (Logging & Context Tuning Prompt)
```text
Dựa trên mã nguồn ở Vòng 2, hãy hoàn thiện mã nguồn doanh nghiệp:
1. Tích hợp thư viện Lombok (sử dụng @Slf4j) để log thông tin số lượng tài khoản được duyệt qua và tổng tiền tính được ở cấp độ log.info.
2. Đưa ra giải pháp bẫy log cảnh báo nếu phát hiện tài khoản nào có số dư bị âm (balance < 0) mà không làm ngắt quãng luồng tính toán.
```

---

## 3. Minh chứng thực tế (Prompt & Phản hồi của AI ở lượt chat cuối cùng)

```markdown
### Lượt Chat thứ 3: Tối ưu hoàn chỉnh LedgerBalanceCalculator với Logging & Stream API

**User Prompt (Vòng 3):**
> Dựa trên mã nguồn ở Vòng 2, hãy hoàn thiện mã nguồn doanh nghiệp:
> 1. Tích hợp thư viện Lombok (sử dụng @Slf4j) để log thông tin số lượng tài khoản được duyệt qua và tổng tiền tính được ở cấp độ log.info.
> 2. Đưa ra giải pháp bẫy log cảnh báo nếu phát hiện tài khoản nào có số dư bị âm (balance < 0) mà không làm ngắt quãng luồng tính toán.

**AI Response:**
Chào bạn, dưới đây là phiên bản tối ưu hoàn chỉnh cuối cùng của lớp `LedgerBalanceCalculator` đạt chuẩn sản xuất (Production-ready):

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Slf4j
public class LedgerBalanceCalculator {

    /**
     * Tính toán tổng số dư tài khoản của một chi nhánh cụ thể.
     *
     * @param accounts   Danh sách tài khoản đầu vào
     * @param branch     Tên chi nhánh cần lọc
     * @param activeOnly True nếu chỉ tính các tài khoản đang hoạt động (ACTIVE)
     * @return Tổng số dư tài khoản (double)
     */
    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        // Cầu lệnh điều kiện bảo vệ (Guard Clauses) kiểm tra null
        if (accounts == null || accounts.isEmpty() || branch == null) {
            log.info("Danh sách tài khoản trống hoặc thông tin chi nhánh không hợp lệ. Trả về tổng số dư = 0");
            return 0.0;
        }

        log.info("Bắt đầu tính tổng số dư cho chi nhánh: {}. Tổng số tài khoản duyệt ban đầu: {}, Chế độ lọc ACTIVE: {}", 
                branch, accounts.size(), activeOnly);

        // Duyệt nhanh để log cảnh báo các tài khoản lỗi dữ liệu (số dư âm) mà không dừng luồng
        accounts.stream()
                .filter(account -> account != null && account.getBalance() < 0)
                .forEach(account -> log.warn("Cảnh báo dữ liệu: Tài khoản ID {} tại chi nhánh {} có số dư âm: {}", 
                        account.getId(), account.getBranch(), account.getBalance()));

        // Thực hiện lọc và tính tổng số dư bằng Java Stream API
        double totalBalance = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> branch.equals(account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equalsIgnoreCase(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Hoàn tất tính toán chi nhánh {}. Tổng số dư tính được: {}", branch, totalBalance);
        return totalBalance;
    }
}
```
```
