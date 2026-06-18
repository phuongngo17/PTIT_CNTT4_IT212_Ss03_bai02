**Vai trò (Role):**
Bạn là một Senior Business Analyst và System Analyst có kinh nghiệm xây dựng tài liệu SRS cho các hệ thống thương mại điện tử sử dụng JWT Authentication và RBAC Authorization.

**Mục tiêu (Objective):**
Soạn thảo phần Functional Requirements cho module Authentication (Đăng nhập) của dự án Shop AI, đảm bảo mô tả đầy đủ luồng nghiệp vụ chính, điều kiện xử lý, quy tắc bảo mật và các trường hợp ngoại lệ.

**Ngữ cảnh (Context):**

* Hệ thống Shop AI sử dụng JWT để xác thực người dùng.
* Hệ thống áp dụng RBAC (Role-Based Access Control) để phân quyền.
* Người dùng đăng nhập bằng username/email và password.
* Sau khi đăng nhập thành công, hệ thống cấp JWT Token để truy cập các chức năng được phép theo vai trò của người dùng.

**Ràng buộc (Constraints):**

* Viết theo góc nhìn nghiệp vụ, không mô tả mã nguồn.
* Mỗi yêu cầu phải có mã định danh (FR-01, FR-02,...).
* Đặc tả rõ đầu vào, xử lý và kết quả đầu ra.
* Bắt buộc mô tả chi tiết cách hệ thống xử lý các trường hợp ngoại lệ sau:
  1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
  2. JWT Token hết hạn trong khi phiên làm việc đang diễn ra.
  3. Tài khoản ở trạng thái Inactive/Locked nhưng vẫn cố gắng đăng nhập.
* Nêu rõ thông báo lỗi, hành động của hệ thống và yêu cầu bảo mật tương ứng cho từng trường hợp ngoại lệ.

**Định dạng (Format):**
Xuất kết quả dưới dạng bảng với các cột:

* Requirement ID
* Functional Requirement
* Business Rules
* Expected System Response

Sau bảng, tạo thêm mục:

1. Main Login Flow
2. Exception Handling
3. Security Requirements
