BÀI 3: Thực hành Refactor Clean Code – Refinement Process
I. Phân tích các điểm vi phạm Clean Code

Đoạn mã ban đầu tồn tại nhiều vấn đề về chất lượng mã nguồn:

1. Tên biến không rõ nghĩa
   calc không thể hiện đúng chức năng của phương thức.
   list nên đổi thành accounts.
   a nên đổi thành account.
   total nên đổi thành totalBalance.
2. Cấu trúc if-else lồng nhau quá sâu

Có nhiều tầng if lồng nhau làm:

Khó đọc.
Khó bảo trì.
Tăng Cyclomatic Complexity.
3. Thiếu Guard Clauses (Return Early)

Đoạn code kiểm tra list != null rồi bao toàn bộ logic trong khối if. Nên sử dụng Guard Clause để trả về sớm nếu danh sách rỗng hoặc null.

4. Có nguy cơ NullPointerException
   a.getBranch().equals(branch)

Nếu a.getBranch() bằng null thì sẽ phát sinh NullPointerException.

5. Magic String

Giá trị "ACTIVE" được viết trực tiếp trong code, nên khai báo thành hằng số hoặc Enum.

6. Chưa tận dụng Java 17

Vẫn sử dụng vòng lặp for truyền thống, có thể thay bằng Stream API giúp code ngắn gọn và dễ đọc hơn.

7. Thiếu Logging

Không ghi nhận:

Số lượng Account được xử lý.
Tổng Balance sau khi tính.

Điều này gây khó khăn khi debug và vận hành.

8. Thiếu Annotation Spring Boot

Nếu class thuộc tầng Service thì nên bổ sung:

@Transactional(readOnly = true)

để tối ưu thao tác chỉ đọc dữ liệu.

II. Prompt Vòng 1 – Robustness & Clean Code
Bạn là Senior Java Developer có hơn 15 năm kinh nghiệm.

Hãy refactor đoạn mã Java sau theo chuẩn Clean Code.

Yêu cầu:

1. Loại bỏ toàn bộ cấu trúc if-else lồng nhau bằng Guard Clauses hoặc Return Early.
2. Đổi tên các biến theo quy ước Clean Code:
    - calc → calculateTotalBalance
    - list → accounts
    - a → account
    - total → totalBalance
3. Giữ nguyên logic nghiệp vụ.
4. Tránh NullPointerException.
5. Chưa sử dụng Stream API.
6. Giải thích ngắn các thay đổi trước khi sinh code.
7. Sinh lại toàn bộ class.
   III. Prompt Vòng 2 – Maintainability & OOP
   Tiếp tục cải tiến phiên bản ở vòng 1.

Yêu cầu:

1. Chuyển toàn bộ vòng lặp sang Java 17 Stream API.
2. Giữ nguyên kết quả xử lý.
3. Viết code ngắn gọn và dễ đọc hơn.
4. Nếu class hoạt động trong Spring Boot thì bổ sung:

@Transactional(readOnly = true)

5. Bổ sung comment ngắn cho các bước chính.
6. Giải thích lợi ích của Stream API.
7. Sinh lại toàn bộ class.
   IV. Prompt Vòng 3 – Logging & Context Tuning
   Tiếp tục cải tiến phiên bản ở vòng 2.

Yêu cầu:

1. Tích hợp Lombok @Slf4j.
2. Ghi log.info:
    - số lượng Account được xử lý.
    - tổng Balance sau khi tính.
3. Nếu danh sách Account null hoặc rỗng thì ghi log.warn.
4. Viết code đạt chuẩn Production-ready.
5. Comment ngắn cho các bước quan trọng.
6. Sinh lại toàn bộ class hoàn chỉnh.
7. Giải thích tại sao phiên bản cuối cùng dễ bảo trì hơn.
   V. LedgerBalanceCalculator.java (Phiên bản cuối)
   package com.securebank.service;

import com.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    /**
     * Tính tổng số dư của các tài khoản thuộc một chi nhánh.
     *
     * @param accounts Danh sách tài khoản
     * @param branch Chi nhánh cần tính
     * @param activeOnly Chỉ tính tài khoản ACTIVE hay không
     * @return Tổng số dư hợp lệ
     */
    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts,
                                        String branch,
                                        boolean activeOnly) {

        // Guard Clause
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Account list is null or empty.");
            return 0.0;
        }

        log.info("Starting balance calculation...");
        log.info("Branch: {}", branch);
        log.info("Active only: {}", activeOnly);
        log.info("Total accounts received: {}", accounts.size());

        double totalBalance = accounts.stream()

                // Bỏ qua Account null
                .filter(Objects::nonNull)

                // Chỉ lấy Account thuộc đúng chi nhánh
                .filter(account ->
                        Objects.equals(account.getBranch(), branch))

                // Chỉ lấy Balance hợp lệ
                .filter(account ->
                        account.getBalance() > 0)

                // Nếu chỉ tính tài khoản ACTIVE
                .filter(account ->
                        !activeOnly ||
                        ACTIVE_STATUS.equals(account.getStatus()))

                // Lấy Balance
                .mapToDouble(Account::getBalance)

                // Tính tổng
                .sum();

        log.info("Balance calculation completed.");
        log.info("Total balance: {}", totalBalance);

        return totalBalance;
    }
}