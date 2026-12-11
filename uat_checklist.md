# UAT Smoke Test Checklist - Module Budget (`uat_checklist.md`)

Tài liệu kiểm thử nhanh (Smoke Test) cho **Workflow phê duyệt lập ngân sách - Module Budget**, dùng để lưu trong thư mục dự án và gọi trực tiếp bằng `@uat_checklist.md` trên Google Antigravity.

## 1. Thông tin bản dựng & Môi trường UAT

| Hạng mục | Thông tin |
| :--- | :--- |
| **Dự án / Module** | Mua sắm tập trung - Module Budget |
| **URL môi trường UAT** | `https://dprocess-uat.acfc.com.vn` |
| **Vai trò test cần chuẩn bị** | Người tạo Budget (`Requester`), Line Manager (`Approval`) |
| **Xác thực đăng nhập** | Đăng nhập thủ công trực tiếp trên tab trình duyệt cho từng vai trò (không ghi mật khẩu trong file này) |
| **Ngưỡng hạn mức cấu hình** | Không có |
| **Khung hình kiểm tra** | Mặc định (Desktop) |
| **Tiêu chí kỹ thuật** | 0 lỗi Console nghiêm trọng; 0 lỗi API (`4xx`/`5xx`) ngoài kịch bản kiểm thử lỗi |

## 2. Quy tắc thực thi bắt buộc cho Agent (`/plan` & `/browser`)

- **Bắt buộc gửi Step-by-Step Plan trước khi chạy**: Trước khi mở trình duyệt hoặc bấm bất kỳ thao tác nào, Agent **PHẢI** trình bày rõ kế hoạch từng bước gồm:
  1. Danh sách kịch bản (`TC`) sẽ thực hiện.
  2. Từng bước thao tác chi tiết và dữ liệu mẫu dự kiến nhập (số tiền từng ô và tổng tiền dự kiến).
  3. Các điểm dừng bắt buộc để người dùng đăng nhập / đổi vai trò.
  4. Tên file báo cáo sẽ tạo mới trong thư mục `reports/`.
  - **Dừng chờ phê duyệt**: Tuyệt đối không mở trình duyệt cho đến khi người dùng xác nhận đồng ý (ví dụ: *"OK, bắt đầu chạy"*).
- **Không chỉnh sửa file gốc**: Tuyệt đối **KHÔNG** ghi kết quả hay sửa đổi file `uat_checklist.md`. Toàn bộ kết quả Pass/Fail, ảnh chụp và Bug Log phải xuất ra file mới `reports/budget-smoke-YYYY-MM-DD-vX.md` (theo mẫu ở Mục 5) để dễ re-run nhiều lần.
- **Giới hạn tên miền an toàn**: Chỉ truy cập và thao tác trong đúng tên miền `https://dprocess-uat.acfc.com.vn`.
- **Chuyển vai trò thủ công**: Khi chuyển từ `Requester` sang `Line Manager (Approval)`, Agent dừng lại, thông báo rõ cho người dùng tự Logout/Login trên tab trình duyệt và chỉ chạy tiếp khi người dùng nhắn xác nhận đã đăng nhập xong.
- **Bằng chứng & Log kỹ thuật**: Chụp ảnh màn hình (screenshot) tại kết quả cuối mỗi TC, phần **Approval information** và mọi điểm phát hiện lỗi; ghi đầy đủ lỗi Console và các API bị lỗi (`4xx`/`5xx`).
- **Xử lý khi bị chặn**: Nếu một kịch bản bị chặn (`Blocked`), ghi rõ nguyên nhân vào báo cáo và chuyển sang bước tiếp theo (nếu độc lập).

## 3. Bộ kịch bản Smoke Test - Workflow Phê Duyệt Lập Ngân Sách

### TC-01: Tạo mới ngân sách & Gửi duyệt (Budget Creation & Submit)

- **Mã tham chiếu (SRS / WBS)**: `[Điền mã FR / WBS nếu có]`
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/budget-planning/create/step/1`
- **Điều kiện tiên quyết**: Người dùng đã đăng nhập thành công bằng tài khoản **Người tạo Budget (`Requester`)**.
- **Các bước thực hiện**:
  1. Tại màn hình Step 1, chọn thông tin:
     - **Year**: `2029`
     - **Department / Brand**: `Procurement`
     - Bấm nút **Confirm**.
  2. Tại màn hình nhập chi tiết ngân sách:
     - Nhập số tiền thực tế vào 2–3 ô đầu tiên (ví dụ: `10,000,000` và `20,000,000` — xác nhận cụ thể trong Step-by-Step Plan trước khi chạy) và ghi nhận **Tổng ngân sách dự kiến**.
  3. Đính kèm tệp tài liệu (nếu hệ thống bắt buộc thì dùng file mẫu trong thư mục `attachments/`; nếu không bắt buộc thì bỏ qua) và bấm nút **Gửi duyệt (Submit)**.
     - Click vào biểu tượng **kẹp giấy (Tệp đính kèm)** ở góc trên bên phải màn hình để mở ngăn trượt **Tệp đính kèm**.
     - Trong khung tải tệp, click vào chữ **chọn tệp** (hoặc truyền thẳng file vào `<input type="file">`) và chọn 1 file mẫu từ thư mục `attachments/` (định dạng `.pdf`, `xlsx`, `.docx`… dung lượng ≤ 10MB).
     - Khi popup **Danh sách tài liệu** bật lên, giữ nguyên các trường mặc định (Tiêu đề, Thư mục: `Budget folder`) và bấm nút **Tải lên** (màu đỏ).
     - Chờ hệ thống tải lên thành công (file xuất hiện trong danh sách của ngăn **Tệp đính kèm**), sau đó click nút **X** (đóng) ở góc trên bên trái ngăn trượt để quay lại màn hình chính.
     - Bấm nút **Gửi duyệt** (màu đỏ ở góc dưới bên phải màn hình).
  4. Ghi nhận mã giao dịch vừa sinh ra và kiểm tra cấu trúc `BI.<Năm>.<Mã Department>.<Số tự gen>` (ví dụ: `BI.2028.PRO.0001` hoặc `BI.2028.Procurement.0001` theo chuẩn thực tế của hệ thống).
  5. Quay về màn hình danh sách `https://dprocess-uat.acfc.com.vn/budget-planning`:
     - Tìm kiếm theo đúng mã giao dịch vừa sinh ở Bước 4.
     - Kiểm tra trạng thái và **Tổng ngân sách** hiển thị ngoài danh sách.
     - Mở trang chi tiết (Detail) của giao dịch đó, đối chiếu lại các giá trị input đã nhập ở Bước 2 và tổng cộng.
- **Kết quả mong đợi**:
  - Giao dịch được tạo thành công, sinh đúng cấu trúc mã `BI.<Năm>.<Department>.<Số tự gen>`.
  - Trạng thái chuyển sang **Waiting for verify** và phần **Approval information** hiển thị đúng người duyệt bước 1 (`Line Manager`).
  - Dữ liệu các ô đã nhập và **Tổng ngân sách** trên danh sách lẫn trang chi tiết khớp 100% với số đã nhập.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

### TC-02: Phê duyệt ngân sách (Budget Approval)

- **Mã tham chiếu (SRS / WBS)**: `[Điền mã FR / WBS nếu có]`
- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Trước khi bắt đầu `TC-02`, Agent dừng lại và nhắc người dùng tự **Logout** tài khoản `Requester`, sau đó **Login** tài khoản **Line Manager (`Approval`)**. Chỉ chạy tiếp khi người dùng nhắn xác nhận đã đăng nhập.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/budget-planning`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản **Line Manager (`Approval`)** và giao dịch từ `TC-01` đang ở trạng thái **Waiting for verify**.
- **Các bước thực hiện**:
  1. Tại màn hình danh sách Budget, tìm kiếm theo mã giao dịch đã ghi nhận ở `TC-01`.
  2. Mở trang chi tiết (Detail) của giao dịch, đối chiếu các giá trị input và **Tổng ngân sách** hiển thị.
  3. Bấm nút **Xác nhận (Confirm)** (và xác nhận trên popup nếu có).
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái cuối cùng và mục **Approval information**.
- **Kết quả mong đợi**:
  - Trạng thái giao dịch chuyển sang **Completed** (Đã phê duyệt).
  - Mục **Approval information** ghi nhận đầy đủ: Cấp duyệt, Người thực hiện (`Line Manager`), Hành động, Thời gian.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

## 4. Checklist kiểm tra nhanh toàn trang (Smoke Check)

*(Ghi kết quả kiểm tra các mục dưới đây vào file báo cáo mới trong `reports/`, không đánh dấu trực tiếp vào file này.)*

- [ ] Nhãn trạng thái hiển thị đúng và nhất quán theo chuẩn hệ thống (`Waiting for verify`, `Completed`…), không bị lỗi font hoặc lộ mã kỹ thuật thô.
- [ ] Mục **Approval information** hiển thị đủ: Cấp duyệt, Người thực hiện, Hành động, Thời gian, Ghi chú/Lý do.
- [ ] Số tiền hiển thị đúng định dạng phân tách hàng nghìn và **Tổng ngân sách** cộng dồn chính xác.
- [ ] Không có lỗi JavaScript trong Console và không có request API thất bại (`4xx`/`5xx`) trong tab Network.
- [ ] Phân quyền nút bấm hiển thị đúng vai trò đang đăng nhập (tài khoản `Requester` không thấy nút duyệt của `Line Manager`).

## 5. Khuôn mẫu file báo cáo đầu ra (`reports/budget-smoke-YYYY-MM-DD-vX.md`)

Agent sử dụng cấu trúc dưới đây để tạo file kết quả mới sau mỗi lần chạy:

### Tóm tắt kết quả chạy

| Mã TC | Tên kịch bản | Mã giao dịch sinh ra | Kết quả (`Pass / Fail / Blocked`) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| TC-01 | Tạo mới ngân sách & Gửi duyệt | `[Mã BI...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-02 | Phê duyệt ngân sách | `[Mã BI...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |

### Bảng tổng hợp lỗi (Bug Log)

| Mã lỗi | Mã TC | URL / Màn hình | Bước tái hiện | Thực tế vs. Mong đợi | Lỗi Console / API | Mức độ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[BUG-01]` | `[TC-xx]` | `[URL]` | `[Các bước ngắn gọn]` | `[Mô tả sai lệch]` | `[Log lỗi nếu có]` | `[Blocker / Critical / Major / Minor]` |

## 6. Câu lệnh mẫu để chạy trên Google Antigravity

**Bước 1 — Yêu cầu lập kế hoạch trước (chưa chạy trình duyệt):**

```text
/plan Đọc @uat_checklist.md. Trước khi mở trình duyệt, hãy gửi cho tôi kế hoạch thực hiện chi tiết từng bước (Step-by-Step Plan) cho TC-01, TC-02 và Smoke Check, nêu rõ dữ liệu mẫu bạn dự kiến nhập, các điểm sẽ dừng chờ tôi đổi tài khoản và tên file báo cáo sẽ tạo trong thư mục reports/. Tuyệt đối chưa mở trình duyệt và không chỉnh sửa file @uat_checklist.md cho đến khi tôi xác nhận đồng ý.
```

**Bước 2 — Sau khi bạn xem kế hoạch và đồng ý, nhắn tiếp:**

```text
/browser Kế hoạch ổn rồi, hãy bắt đầu chạy TC-01. Nhớ dừng lại trước TC-02 để tôi đổi sang tài khoản Line Manager và xuất toàn bộ kết quả ra file báo cáo mới trong thư mục reports/.
```
