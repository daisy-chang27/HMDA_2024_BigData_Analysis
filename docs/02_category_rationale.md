# Cơ Sở Lý Luận & Căn Cứ Nghiệp Vụ Phân Chia Danh Mục (Category Rationale)
**Dự án:** Mortgage Lending Patterns, Loan Pricing, and Big Data Scalability: Evidence from the 2024 HMDA Dataset

---

## 1. Phân Chia Hành Động Hồ Sơ (`action_taken`) & Xác Lập Mẫu Phân Tích

| Mã | Tên Hành Động (HMDA Definition) | Vai trò trong phân tích | Căn cứ nghiệp vụ ngân hàng & Quy định CFPB |
|:---:|:---|:---|:---|
| **1** | Loan originated | **Sample A (Originated Cohort)** | Khoản vay được chấp thuận và giải ngân thành công; là nhóm được chọn cho RQ2 (lưu ý: một tỷ lệ nhỏ vẫn thiếu `interest_rate` hoặc `rate_spread`, xem Hình A1). |
| **2** | Application approved but not accepted | **Sample A** | Ngân hàng đã phê duyệt tín dụng nhưng khách hàng không nhận vay. Thể hiện sự chấp thuận về mặt rủi ro tín dụng. |
| **3** | Application denied | **Sample A (Denied Cohort)** | Hồ sơ bị từ chối chính thức sau thẩm định. Tử số của tỷ lệ từ chối (*Denial Rate*). |
| **4** | Application withdrawn by applicant | *Tách riêng / Sensitivity* | Khách hàng tự rút đơn trước khi có quyết định. 100% thiếu trường DTI (`pd.crosstab` chứng minh). |
| **5** | File closed for incompleteness | *Tách riêng / Sensitivity* | Hồ sơ đóng do thiếu chứng từ trước thẩm định. 100% thiếu trường DTI. |
| **6** | Loan purchased by the institution | *Loại khỏi mẫu nộp đơn* | Khoản vay mua lại trên thị trường thứ cấp, không phải hồ sơ xin vay mới. |
| **7 / 8** | Preapproval outcomes | *Tách riêng* | Quy trình tiền phê duyệt sơ bộ, khác giai đoạn thẩm định chính thức. |

---

## 2. Phân Nhóm Tỷ Lệ Nợ Trên Thu Nhập (`debt_to_income_ratio` - Analytical DTI Bands)

### Lưu Ý Quan Trọng Về Quy Định CFPB Năm 2024 (Cập Nhật Chính Xác)
Trong dữ liệu công khai HMDA, DTI được công bố theo khoảng (`<20%`, `20%-<30%`, `30%-<36%`, từng số nguyên `36` đến `49` **không có dấu `%`**, `50%-60%`, `>60%`, `NA`, `Exempt`). Nhóm tuyệt đối không nội suy thành số liên tục giả định.

**Lưu ý pháp lý năm 2024:** Trước đây, ngưỡng 43% DTI là trần bắt buộc của *General Qualified Mortgage (QM)* theo Phụ lục Q của Đạo luật Dodd-Frank. Quy tắc General QM sửa đổi có hiệu lực từ **ngày 01/03/2021** và bắt buộc tuân thủ từ **ngày 01/10/2022**, bãi bỏ giới hạn cứng 43% DTI và thay thế bằng tiêu chí định giá (APR trừ APOR) theo 12 CFR § 1026.43. Do đó, đối với dữ liệu năm 2024, 4 nhóm DTI của nghiên cứu được định danh chuẩn xác là **các nhóm phân tích gánh nặng nợ (Analytical Debt-Burden Bands)** chứ **không** gọi là "trần pháp lý QM năm 2024":

1. **`<36%` (Lower debt burden):** Vùng gánh nặng nợ thấp theo chuẩn bảo thủ truyền thống.
2. **`36–43%` (Moderate debt burden):** Vùng gánh nặng nợ trung bình (từng mang ý nghĩa lịch sử theo Phụ lục Q trước 10/2022, không còn là giới hạn pháp lý chung năm 2024).
3. **`44–49%` (Elevated debt burden):** Vùng nợ tăng cao thường yêu cầu các yếu tố bù đắp rủi ro (FICO cao, dự trữ thanh khoản) trong hệ thống xét duyệt tự động.
4. **`≥50%` (High debt burden):** Vùng nợ cao vượt chuẩn rủi ro thông thường của các tổ chức thứ cấp.
5. **`Unknown` (`NA` / `Exempt` / Unmapped):** Giữ nguyên làm nhóm riêng (`942,079` hồ sơ trong `Sample A`) để kiểm tra thiên lệch chọn mẫu (*Selection Bias*: tỷ lệ từ chối nhóm Unknown là `26.73%` so với `23.99%` ở nhóm có DTI).

---

## 3. Các Danh Mục Khác (`loan_purpose`, `loan_type`, `income_quartiles`, `pricing`)

* **`loan_purpose`:** Chỉ giữ 4 sản phẩm đồng nhất cho so sánh chéo (`1` Home Purchase, `2` Home Improvement, `31` Refinancing, `32` Cash-out Refinance); loại `4` (Other) và `5` (N/A) vì tính chất hỗn tạp.
* **`loan_type`:** Tách 4 chương trình (`Conventional`, `FHA`, `VA`, `USDA/RHS`) do khác biệt về bảo lãnh liên bang và phí bảo hiểm thế chấp (MIP/PMI).
* **`income_quartiles` (RQ4):** Tính trên toàn quốc cho mẫu hồ sơ bị từ chối có thu nhập dương (`Q1: (0, $51k]`, `Q2: ($51k, $82k]`, `Q3: ($82k, $131k]`, `Q4: >$131k`) để giảm phụ thuộc vào ngưỡng thu nhập tuyệt đối và bảo đảm so sánh đồng nhất toàn Hoa Kỳ (không loại bỏ độ lệch phải của phân phối thu nhập gốc).
* **`interest_rate` vs `rate_spread`:** Hai đại lượng khác nhau (`note rate %` vs `APR - APOR pp`); không gộp chung, và phân biệt rõ bộ lọc nghiên cứu cho RQ2 (`interest_rate` trong `(0, 20]`, `rate_spread` trong `[-10, 15]`) so với bộ lọc riêng của cohort hồi quy ML (`interest_rate` trong `(0.5, 15]`).
