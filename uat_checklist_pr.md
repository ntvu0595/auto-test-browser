# UAT Smoke Test Checklist - Module Purchase Requisition (`uat_checklist_pr.md`)

Tài liệu kiểm thử nhanh (Smoke Test) cho **Workflow phê duyệt Đề xuất mua sắm (PR) - Hàng hóa từ bảng giá**, dùng để lưu trong thư mục dự án và gọi trực tiếp bằng `@uat_checklist_pr.md` trên Google Antigravity.

## 1. Thông tin bản dựng & Môi trường UAT

| Hạng mục | Thông tin |
| :--- | :--- |
| **Dự án / Module** | Mua sắm tập trung - Module Purchase Requisition (PR) |
| **URL môi trường UAT** | `https://dprocess-uat.acfc.com.vn` |
| **Luồng phê duyệt** | `Requester` > `Verifier` > `Business Unit Director (BUD)` > `Authorized Signer` |
| **Xác thực đăng nhập** | Đăng nhập thủ công trực tiếp trên tab trình duyệt cho từng vai trò (không ghi mật khẩu trong file này) |
| **Khung hình kiểm tra** | Mặc định (Desktop) |
| **Tiêu chí kỹ thuật** | 0 lỗi Console nghiêm trọng; 0 lỗi API (`4xx`/`5xx`) ngoài kịch bản kiểm thử lỗi |

## 2. Quy tắc thực thi bắt buộc cho Agent (`/plan` & `/browser`)

- **Bắt buộc gửi Step-by-Step Plan trước khi chạy**: Trước khi mở trình duyệt hoặc bấm bất kỳ thao tác nào, Agent **PHẢI** trình bày rõ kế hoạch từng bước gồm:
  1. Danh sách kịch bản (`TC-01` đến `TC-04`) sẽ thực hiện.
  2. Dữ liệu mẫu dự kiến nhập (Mục đích, mặt hàng, số lượng, hạng mục ngân sách phân bổ, SĐT người nhận, file đính kèm).
  3. Các điểm dừng bắt buộc để người dùng đăng nhập / đổi vai trò và xác nhận trước khi duyệt.
  4. Tên file báo cáo sẽ tạo mới trong thư mục `reports/`.
  - **Dừng chờ phê duyệt**: Tuyệt đối không mở trình duyệt cho đến khi người dùng xác nhận đồng ý (ví dụ: *"OK, bắt đầu chạy"*).
- **Không chỉnh sửa file gốc**: Tuyệt đối **KHÔNG** ghi kết quả hay sửa đổi file `uat_checklist_pr.md`. Toàn bộ kết quả Pass/Fail, ảnh chụp và Bug Log phải xuất ra file mới `reports/pr-smoke-YYYY-MM-DD-vX.md` (theo mẫu ở Mục 5) để dễ re-run nhiều lần.
- **Giới hạn tên miền an toàn**: Chỉ truy cập và thao tác trong đúng tên miền `https://dprocess-uat.acfc.com.vn`.
- **Chuyển vai trò thủ công**: Khi chuyển giữa các cấp (`Requester` -> `Verifier` -> `Business Unit Director` -> `Authorized Signer`), Agent dừng lại, thông báo rõ cho người dùng tự Logout/Login trên tab trình duyệt và chỉ chạy tiếp khi người dùng nhắn xác nhận đã đăng nhập xong.
- **Bằng chứng & Log kỹ thuật**: Chụp ảnh màn hình (screenshot) tại kết quả cuối mỗi TC, phần **Approval information / Lịch sử phê duyệt** và mọi điểm phát hiện lỗi; ghi đầy đủ lỗi Console và các API bị lỗi (`4xx`/`5xx`).
- **Xử lý khi bị chặn**: Nếu một kịch bản bị chặn (`Blocked`), ghi rõ nguyên nhân vào báo cáo và thông báo ngay cho người dùng.

## 3. Bộ kịch bản Smoke Test - Workflow Phê Duyệt Đề Xuất Mua Sắm (PR)

### TC-01: Tạo mới PR & Gửi duyệt (`Requester`)

- **Mã tham chiếu (SRS / WBS)**: `[Điền mã FR / WBS nếu có]`
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-requisition/create/step/0`
- **Điều kiện tiên quyết**: Có tài khoản **Người đề xuất (`Requester`)**.
- **Các bước thực hiện**:
  1. **Mở URL & Khởi tạo thông tin chung (Step 0)**:
     - Mở URL bắt đầu. **Điểm dừng (nếu cần)**: Nếu hệ thống yêu cầu đăng nhập, dừng lại chờ người dùng tự đăng nhập tài khoản `Requester` rồi mới tiếp tục.
     - Trên ngăn trượt **Tạo đề xuất mua sắm**, nhập/chọn:
       - **Mục đích**: `UAT Test PR - Mua sắm từ bảng giá`
       - **Loại mua sắm\***: `Hàng hóa từ bảng giá`
       - **Phòng ban/Nhãn hàng\***: `Procurement`
     - Bấm nút **Xác nhận** (màu đỏ, góc dưới bên phải) để chuyển sang màn hình `.../purchase-requisition/create/step/1`.
  2. **Nhập chi tiết hàng hóa, phân bổ ngân sách & thông tin giao nhận (Step 1)**:
     - Kiểm tra trường **Mục đích\*** (nếu trống thì nhập lại `UAT Test PR - Mua sắm từ bảng giá`).
     - **Thêm hàng hóa**:
       - Dưới mục **Thông tin hàng hóa**, click biểu tượng giỏ hàng (**Thêm hàng hóa**).
       - Tại màn hình **Danh sách hàng hóa**, bấm **Thêm vào giỏ hàng** ở mặt hàng đầu tiên (ví dụ: `Bàn để máy bằng kim loại CP-31AT-20 China...`, số lượng `1`, đơn giá `3,000,000 VND`).
       - Tại ngăn trượt **Hàng hóa đã chọn** bên phải, bấm **Xác nhận** để đưa hàng hóa vào bảng.
     - **Phân bổ ngân sách**:
       - Tick checkbox **Chọn tất cả** (hoặc checkbox của dòng hàng hóa vừa thêm) để hiển thị nút **Phân bổ ngân sách** (biểu tượng ví tiền).
       - Click **Phân bổ ngân sách**, chọn 1 hạng mục chi phí có **Ngân sách hiện có** lớn hơn tổng tiền hàng hóa (ví dụ: `- Cleanning fee`).
       - Xác nhận bảng **Thông tin ngân sách** bên dưới tự động hiển thị đúng hạng mục và **Tổng số tiền chi tiêu** khớp **Tổng tiền** hàng hóa.
     - **Thông tin giao nhận**:
       - Nhập trường bắt buộc **SĐT người nhận\*** (ví dụ: `0901234567`). Kiểm tra các trường mặc định (`Người nhận hàng*`, `Ngày nhận hàng*`, `Phòng ban/nhãn hàng*`) đã có giá trị.
  3. **Đính kèm tệp tài liệu (nếu có / bắt buộc)**:
     - Click biểu tượng **kẹp giấy (Tệp đính kèm)** ở góc trên bên phải màn hình để mở ngăn trượt **Tệp đính kèm**.
     - Click **chọn tệp** và tải lên 1 file mẫu từ thư mục `attachments/` (định dạng `.pdf`, `.xlsx`, `.docx`… ≤ 10MB).
     - Khi popup **Danh sách tài liệu** bật lên, giữ nguyên thông tin mặc định và bấm nút **Tải lên** (màu đỏ).
     - Chờ file hiển thị trong danh sách đính kèm, sau đó bấm **X** để đóng ngăn trượt.
  4. **Gửi duyệt**:
     - Bấm nút **Gửi duyệt** (màu đỏ, góc dưới bên phải) và xác nhận trên popup (nếu có).
  5. **Kiểm tra mã giao dịch vừa tạo**:
     - Ghi nhận **Số giao dịch (Mã PR)** vừa sinh ra và kiểm tra đúng cấu trúc `PR.<2 số cuối năm>.<Mã phòng ban>.<Số tự tăng>` (ví dụ: `PR.26.9990601.00027`).
  6. **Kiểm tra trên màn hình danh sách & chi tiết**:
     - Quay về màn hình danh sách `https://dprocess-uat.acfc.com.vn/purchase-requisition`.
     - Tìm kiếm theo đúng **Số giao dịch** vừa ghi nhận ở Bước 5.
     - Kiểm tra **Trạng thái** (`Chờ xác nhận`) và **Tổng tiền** hiển thị ngoài danh sách.
     - Mở trang chi tiết (Detail) của PR, đối chiếu thông tin hàng hóa, phân bổ ngân sách, tệp đính kèm và **xác nhận tài khoản `Requester` không nhìn thấy nút duyệt** của các cấp trên.
- **Kết quả mong đợi**:
  - PR được tạo thành công, sinh đúng cấu trúc mã `PR.<YY>.<Mã phòng ban>.<Số tự tăng>`.
  - Trạng thái chuyển sang **Chờ xác nhận** và hiển thị đúng luồng duyệt tiếp theo (`Verifier`).
  - Thông tin hàng hóa, **Tổng tiền**, **Thông tin ngân sách** và tệp đính kèm khớp 100% với dữ liệu đã nhập.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-02: Xác nhận PR (`Verifier`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `Requester` và **Login** tài khoản **`Verifier`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-requisition`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `Verifier`, PR từ `TC-01` đang ở trạng thái **Chờ xác nhận**.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch** đã ghi nhận ở `TC-01` (lọc tab phù hợp nếu cần, ví dụ: *Cần xử lý / Tất cả*).
  2. Mở trang chi tiết (Detail), đối chiếu Mục đích, Hàng hóa, Phân bổ ngân sách, Tổng tiền và Tệp đính kèm so với `TC-01`.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Báo cáo nhanh kết quả đối chiếu và hỏi người dùng: *"Dữ liệu PR đã khớp, bạn có muốn Verifier xác nhận không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Xác nhận / Duyệt** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-02.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái mới và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PR chuyển sang **Chờ BUD phê duyệt** (hoặc trạng thái chờ cấp 2 tương ứng trên hệ thống).
  - Lịch sử phê duyệt ghi nhận đầy đủ: Vai trò `Verifier`, Người thực hiện, Hành động, Thời gian.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-03: Phê duyệt PR (`Business Unit Director`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `Verifier` và **Login** tài khoản **`Business Unit Director (BUD)`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-requisition`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `Business Unit Director`, PR từ `TC-02` đang ở trạng thái **Chờ BUD phê duyệt**.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch** từ `TC-01` và mở trang chi tiết (Detail).
  2. Đối chiếu nhanh thông tin PR, Tổng tiền và xác nhận lịch sử duyệt của `Verifier` đã hiển thị.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Hỏi người dùng: *"Bạn có muốn Business Unit Director phê duyệt PR này không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Phê duyệt / Xác nhận** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-03.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái mới và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PR chuyển sang chờ cấp **`Authorized Signer`** phê duyệt.
  - Lịch sử phê duyệt ghi nhận đầy đủ bước duyệt của `Business Unit Director`.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-04: Phê duyệt cuối cùng (`Authorized Signer`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `Business Unit Director` và **Login** tài khoản **`Authorized Signer`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-requisition`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `Authorized Signer`, PR từ `TC-03` đang chờ phê duyệt cuối.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch** từ `TC-01` và mở trang chi tiết (Detail).
  2. Đối chiếu nhanh thông tin PR, Tổng tiền và xác nhận lịch sử duyệt của `Verifier` và `Business Unit Director` đã hiển thị đầy đủ.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Hỏi người dùng: *"Bạn có muốn Authorized Signer phê duyệt cuối cùng cho PR này không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Phê duyệt / Xác nhận** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-04.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái cuối cùng và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PR chuyển sang **Đã phê duyệt** (hoàn tất luồng).
  - Lịch sử phê duyệt ghi nhận đủ cả 4 bước: `Requester` -> `Verifier` -> `Business Unit Director` -> `Authorized Signer` kèm thời gian và người thực hiện.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

## 4. Checklist kiểm tra nhanh toàn trang (Smoke Check)

*(Ghi kết quả kiểm tra vào file báo cáo mới trong `reports/`, không đánh dấu trực tiếp vào file này.)*

- [ ] Nhãn trạng thái hiển thị đúng và nhất quán (`Chờ xác nhận`, `Chờ BUD phê duyệt`, `Đã phê duyệt`…), không lỗi font hoặc lộ mã kỹ thuật.
- [ ] Số tiền, đơn giá, thành tiền và **Tổng số tiền chi tiêu** (ngân sách) định dạng chuẩn và cộng dồn chính xác.
- [ ] Lịch sử phê duyệt hiển thị đủ: Cấp duyệt, Người thực hiện, Hành động, Thời gian.
- [ ] Phân quyền nút bấm hiển thị đúng vai trò đang đăng nhập.
- [ ] Không có lỗi JavaScript trong Console và không có request API thất bại (`4xx`/`5xx`).

## 5. Khuôn mẫu file báo cáo đầu ra (`reports/pr-smoke-YYYY-MM-DD-vX.md`)

### Tóm tắt kết quả chạy

| Mã TC | Vai trò | Tên kịch bản | Số giao dịch PR | Kết quả (`Pass / Fail / Blocked`) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | Requester | Tạo mới PR & Gửi duyệt | `[PR.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-02 | Verifier | Xác nhận PR | `[PR.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-03 | BU Director | Phê duyệt cấp BUD | `[PR.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-04 | Authorized Signer | Phê duyệt cuối cùng | `[PR.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |

### Bảng tổng hợp lỗi (Bug Log)

| Mã lỗi | Mã TC | URL / Màn hình | Bước tái hiện | Thực tế vs. Mong đợi | Lỗi Console / API | Mức độ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[BUG-01]` | `[TC-xx]` | `[URL]` | `[Các bước ngắn gọn]` | `[Mô tả sai lệch]` | `[Log lỗi nếu có]` | `[Blocker / Critical / Major / Minor]` |

## 6. Câu lệnh mẫu để chạy trên Google Antigravity

**Bước 1 — Yêu cầu lập kế hoạch trước:**

```text
/plan Đọc @uat_checklist_pr.md. Trước khi mở trình duyệt, hãy gửi cho tôi kế hoạch thực hiện chi tiết từng bước (Step-by-Step Plan) cho TC-01 đến TC-04 và Smoke Check, nêu rõ dữ liệu mẫu bạn dự kiến nhập, các điểm dừng đổi tài khoản / hỏi trước khi duyệt và tên file báo cáo sẽ tạo trong thư mục reports/. Tuyệt đối chưa mở trình duyệt và không chỉnh sửa file @uat_checklist_pr.md cho đến khi tôi xác nhận đồng ý.