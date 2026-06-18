# BÀI 3: ĐỌC HIỂU CODE & CẬP NHẬT ĐẶC TẢ HỆ THỐNG

## Prompt đề xuất cho Antigravity

**Vai trò (Role):**
Bạn là một System Analyst có kinh nghiệm phân tích mã nguồn Java Spring Boot và xây dựng tài liệu SRS.

**Mục tiêu (Goal):**
Phân tích đoạn mã CartService đã được index trong hệ thống, xác định các lỗ hổng logic nghiệp vụ và đề xuất các Business Rules cần bổ sung cho tài liệu SRS.

**Ngữ cảnh (Context):**
Đây là chức năng thêm sản phẩm vào giỏ hàng của hệ thống thương mại điện tử. Hệ thống quản lý sản phẩm, giỏ hàng và tồn kho (Inventory).

**Yêu cầu thực hiện:**

1. Phân tích luồng xử lý của phương thức `addToCart()`.
2. Chỉ ra các lỗ hổng logic hoặc trường hợp dữ liệu bất thường có thể xảy ra.
3. Đặc biệt kiểm tra:

   * Quantity nhỏ hơn hoặc bằng 0.
   * Quantity âm.
   * Quantity vượt quá số lượng tồn kho hiện có.
   * Tổng số lượng sản phẩm trong giỏ vượt quá tồn kho sau khi cộng dồn.
4. Giải thích hậu quả của từng lỗ hổng đối với hệ thống.
5. Xuất danh sách Business Rules theo chuẩn SRS để Dev thực hiện bản vá.

**Định dạng kết quả:**

### 1. Logic Issues

* Mô tả lỗi.
* Nguyên nhân.
* Tác động.

### 2. Business Rules (SRS)

BR-01: Số lượng sản phẩm thêm vào giỏ phải lớn hơn 0.

BR-02: Hệ thống không cho phép nhập số lượng âm.

BR-03: Số lượng yêu cầu thêm không được vượt quá tồn kho hiện có.

BR-04: Khi sản phẩm đã tồn tại trong giỏ, tổng số lượng sau khi cộng dồn không được vượt quá tồn kho.

BR-05: Nếu không đủ tồn kho, hệ thống phải từ chối yêu cầu và hiển thị thông báo phù hợp.

BR-06: Chỉ cho phép thêm sản phẩm còn tồn tại và đang hoạt động trong hệ thống.

### 3. Recommended Fix

Đề xuất các bước kiểm tra dữ liệu và tồn kho cần bổ sung trong phương thức `addToCart()`.

Prompt trên yêu cầu AI thực hiện đồng thời hai nhiệm vụ: **phát hiện lỗ hổng logic trong code** và **sinh ra Business Rules chuẩn SRS** để làm căn cứ sửa lỗi cho đội phát triển.
