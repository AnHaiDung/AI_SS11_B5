BÀI LÀM BÀI 5: BÀI TẬP SÁNG TẠO - XÂY DỰNG WORKFLOW TÍCH HỢP

1. Thiết kế luồng xử lý hệ thống (System Flow Architecture)

A. Định nghĩa Dữ liệu Đầu vào & Đầu ra (Input/Output)
*   **Input (Dữ liệu đầu vào):**
    *   `orderAmount` (double): Tổng giá trị đơn hàng (Đơn vị: VNĐ).
    *   `isWeekend` (boolean): Trạng thái ngày mua hàng (`true` nếu là Thứ 7/Chủ Nhật, `false` nếu là ngày thường).
    *   `isVip` (boolean): Trạng thái hạng thành viên (`true` nếu là khách hàng VIP, `false` nếu là hạng thường).
*   **Output (Kết quả trả về):**
    *   `finalPoints` (int): Tổng số điểm thưởng tích lũy hợp lệ sau khi áp dụng toàn bộ các quy tắc cấu thành nhân/cộng dồn.

B. Sơ đồ luồng xử lý logic tính toán điểm thưởng (ASCII Flowchart)
```text
  [ Bắt đầu: Nhận dữ liệu đơn hàng ]
                  │
                  ▼
       Kiểm tra Edge Case dữ liệu
     ┌───────────────────────────┐
     │   orderAmount <= 0 ?      │───( Đúng )───► Trả về 0 Điểm
     └───────────────────────────┘
                  │ ( Sai )
                  ▼
       Bước 1: Tính điểm gốc
    [ basePoints = orderAmount / 100,000 ]
                  │
                  ▼
   Bước 2: Kiểm tra ngày mua hàng
     ┌───────────────────────────┐
     │      isWeekend == true ?  │───( Đúng )───► [ basePoints = basePoints * 2 ]
     └───────────────────────────┘
                  │ ( Sai )
                  ▼
    Bước 3: Kiểm tra hạng thành viên
     ┌───────────────────────────┐
     │        isVip == true ?    │───( Đúng )───► [ finalPoints = basePoints * 1.2 ]
     └───────────────────────────┘
                  │ ( Sai )
                  ▼
         [ finalPoints = basePoints ]
                  │
                  ▼
  [ Làm tròn thành số nguyên int và Trả về kết quả ]


2. Nội dung Mega-Prompt duy nhất sử dụng
Bạn là một AI Solution Architect kiêm Senior Java Developer tại hệ thống TechShop.

Nhiệm vụ của bạn là hiện thực hóa tính năng "Tính điểm thưởng (Loyalty Points)" từ các quy tắc nghiệp vụ (Business Rules) thô sơ thành mã nguồn sạch (Clean Code), có tài liệu Javadoc và bộ Unit Test tự động hóa bao phủ toàn bộ các trường hợp đặc biệt.

Hãy xử lý nghiêm ngặt các quy tắc nghiệp vụ sau:
1. Quy tắc gốc: Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng (Phép toán chia lấy phần nguyên).
2. Quy tắc cuối tuần: Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi (x2).
3. Quy tắc hạng VIP: Khách hàng thuộc hạng VIP luôn được cộng thêm 20% (+20%) vào số điểm cuối cùng (sau khi đã áp dụng quy tắc nhân đôi cuối tuần nếu có).

Hãy thực hiện chuỗi 3 tác vụ sau và xuất ra màn hình:
Tác vụ 1: Viết phương thức calculateLoyaltyPoints(double orderAmount, boolean isWeekend, boolean isVip) bằng ngôn ngữ Java 17. Yêu cầu mã nguồn viết tối giản, sạch sẽ, kiểm soát chặt chẽ lỗi dữ liệu âm hoặc bằng 0 (Edge Case: orderAmount <= 0 thì trả về 0 điểm ngay lập tức). Bổ sung Javadoc đầy đủ ở đầu hàm.
Tác vụ 2: Viết bộ Unit Test hoàn chỉnh bằng JUnit 5 để kiểm chứng tính đúng đắn của hàm trên, bao phủ tối thiểu 4 kịch bản:
- Đơn hàng ngày thường, khách thường.
- Đơn hàng cuối tuần, khách thường (Kiểm tra x2 điểm).
- Đơn hàng cuối tuần, khách VIP (Kiểm tra x2 điểm sau đó +20% điểm).
- Đơn hàng có giá trị âm hoặc bằng 0 (Kiểm tra xử lý Edge Case dữ liệu lỗi).

Chỉ trả về mã nguồn nằm gọn trong các khối code block tương ứng (khối code Java cho Logic và khối code Java cho Unit Test), không giải thích dông dài bên ngoài.

3. Nhật ký kiểm chứng thực tế (Text Log từ AI)

* A. Mã nguồn Logic xử lý (LoyaltyPointsService.java)

package com.techshop.loyalty;

/**
 * Hệ thống Quản lý Khách hàng Thân thiết - TechShop Loyalty Program.
 * Chịu trách nhiệm thực thi các logic tính toán điểm thưởng dựa trên chiến dịch kinh doanh.
 */
public class LoyaltyPointsService {

    private static final double AMOUNT_PER_POINT = 100000.0;
    private static final double VIP_BONUS_RATE = 1.2; // Cộng thêm 20% tương đương nhân với 1.2

    /**
     * Tính toán tổng số điểm thưởng tích lũy dựa trên giá trị đơn hàng, ngày mua và hạng thành viên.
     *
     * @param orderAmount  Tổng giá trị của đơn hàng (Đơn vị: VNĐ)
     * @param isWeekend    Trạng thái ngày mua hàng (true: Thứ 7/Chủ Nhật, false: Ngày thường)
     * @param isVip        Trạng thái khách hàng (true: Thành viên VIP, false: Thành viên thường)
     * @return Số điểm thưởng tích lũy hợp lệ (Kiểu số nguyên int)
     */
    public int calculateLoyaltyPoints(double orderAmount, boolean isWeekend, boolean isVip) {
        // Edge Case: Xử lý dữ liệu lỗi (Đơn hàng âm hoặc bằng 0 không được tích điểm)
        if (orderAmount <= 0) {
            return 0;
        }

        // Bước 1: Tính điểm gốc dựa trên quy tắc 100.000 VNĐ = 1 điểm
        double points = Math.floor(orderAmount / AMOUNT_PER_POINT);

        // Bước 2: Áp dụng hệ số nhân đôi nếu mua vào ngày cuối tuần
        if (isWeekend) {
            points *= 2;
        }

        // Bước 3: Áp dụng đặc quyền cộng thêm 20% điểm cho thành viên VIP
        if (isVip) {
            points *= VIP_BONUS_RATE;
        }

        // Làm tròn phần nguyên và ép kiểu về int trước khi trả về hệ thống
        return (int) points;
    }
}

* B. Mã nguồn Bộ Unit Test tự động (LoyaltyPointsServiceTest.java)
package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Bộ kiểm thử tự động JUnit 5 bảo phủ toàn bộ kịch bản nghiệp vụ của LoyaltyPointsService.
 */
class LoyaltyPointsServiceTest {

    private LoyaltyPointsService loyaltyService;

    @BeforeEach
    void setUp() {
        loyaltyService = new LoyaltyPointsService();
    }

    @Test
    @DisplayName("Kịch bản 1: Đơn hàng ngày thường, khách thường -> Điểm gốc")
    void testCalculatePoints_NormalDay_NormalCustomer() {
        // Tiêu 250.000đ -> Điểm gốc = 2 điểm. Không nhân, không cộng VIP.
        int actualPoints = loyaltyService.calculateLoyaltyPoints(250000, false, false);
        assertEquals(2, actualPoints, "Mua 250k ngày thường, khách thường phải nhận được 2 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 2: Đơn hàng cuối tuần, khách thường -> Nhân đôi điểm")
    void testCalculatePoints_Weekend_NormalCustomer() {
        // Tiêu 300.000đ -> Điểm gốc = 3 điểm. Cuối tuần x2 = 6 điểm.
        int actualPoints = loyaltyService.calculateLoyaltyPoints(300000, true, false);
        assertEquals(6, actualPoints, "Mua 300k vào cuối tuần, khách thường phải được nhân đôi thành 6 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 3: Đơn hàng cuối tuần, khách VIP -> Nhân đôi sau đó cộng thêm 20%")
    void testCalculatePoints_Weekend_VipCustomer() {
        // Tiêu 500.000đ -> Điểm gốc = 5 điểm. 
        // Cuối tuần x2 = 10 điểm. Khách VIP +20% của 10 điểm = 12 điểm.
        int actualPoints = loyaltyService.calculateLoyaltyPoints(500000, true, true);
        assertEquals(12, actualPoints, "Mua 500k cuối tuần, khách VIP phải được nhận 12 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 4: Xử lý Edge Case -> Giá trị đơn hàng âm hoặc bằng 0")
    void testCalculatePoints_EdgeCase_InvalidAmount() {
        // Trường hợp đơn hàng bằng 0đ
        int zeroAmountPoints = loyaltyService.calculateLoyaltyPoints(0, true, true);
        assertEquals(0, zeroAmountPoints, "Đơn hàng bằng 0 phải trả về 0 điểm.");

        // Trường hợp dữ liệu lỗi, giá trị đơn hàng âm
        int negativeAmountPoints = loyaltyService.calculateLoyaltyPoints(-150000, false, true);
        assertEquals(0, negativeAmountPoints, "Đơn hàng giá trị âm phải được xử lý an toàn và trả về 0 điểm.");
    }
}

