# UAT Smoke Test Checklist - Module Purchase Order (`uat_checklist_po.md`)

Tài liệu kiểm thử nhanh (Smoke Test) cho **Workflow phê duyệt Đơn đặt hàng (PO) - Hàng hóa từ bảng giá**, dùng để lưu trong thư mục dự án và gọi trực tiếp bằng `@uat_checklist_po.md` trên Google Antigravity.

## 1. Thông tin bản dựng & Môi trường UAT

| Hạng mục | Thông tin |
| :--- | :--- |
| **Dự án / Module** | Mua sắm tập trung - Module Purchase Order (PO) |
| **URL môi trường UAT** | `https://dprocess-uat.acfc.com.vn` |
| **Luồng phê duyệt** | `Requester` > `Verifier` > `CFO Verify` > `Authorized Signer Approve` > `CEO Approve` |
| **Xác thực đăng nhập** | Đăng nhập thủ công trực tiếp trên tab trình duyệt cho từng vai trò (không ghi mật khẩu trong file này) |
| **Khung hình kiểm tra** | Mặc định (Desktop) |
| **Tiêu chí kỹ thuật** | 0 lỗi Console nghiêm trọng; 0 lỗi API (`4xx`/`5xx`) ngoài kịch bản kiểm thử lỗi |

## 2. Quy tắc thực thi bắt buộc cho Agent (`/plan` & `/browser`)

- **Bắt buộc gửi Step-by-Step Plan trước khi chạy**: Trước khi mở trình duyệt hoặc bấm bất kỳ thao tác nào, Agent **PHẢI** trình bày rõ kế hoạch từng bước gồm:
  1. Danh sách kịch bản (`TC-01` đến `TC-05`) sẽ thực hiện.
  2. Dữ liệu mẫu dự kiến nhập (Mục đích, Ngày dự kiến hoàn thành, PR nguồn, các đợt thanh toán tổng 100%, Địa chỉ nhận hàng, file đính kèm).
  3. Các điểm dừng bắt buộc để người dùng đăng nhập / đổi vai trò và xác nhận trước khi duyệt.
  4. Tên file báo cáo sẽ tạo mới trong thư mục `reports/`.
  - **Dừng chờ phê duyệt**: Tuyệt đối không mở trình duyệt cho đến khi người dùng xác nhận đồng ý (ví dụ: *"OK, bắt đầu chạy"*).
- **Không chỉnh sửa file gốc**: Tuyệt đối **KHÔNG** ghi kết quả hay sửa đổi file `uat_checklist_po.md`. Toàn bộ kết quả Pass/Fail, ảnh chụp và Bug Log phải xuất ra file mới `reports/po-smoke-YYYY-MM-DD-vX.md` (theo mẫu ở Mục 5) để dễ re-run nhiều lần.
- **Giới hạn tên miền an toàn**: Chỉ truy cập và thao tác trong đúng tên miền `https://dprocess-uat.acfc.com.vn`.
- **Chuyển vai trò thủ công**: Khi chuyển giữa các cấp (`Requester` -> `Verifier` -> `CFO` -> `Authorized Signer` -> `CEO`), Agent dừng lại, thông báo rõ cho người dùng tự Logout/Login trên tab trình duyệt và chỉ chạy tiếp khi người dùng nhắn xác nhận đã đăng nhập xong.
- **Bằng chứng & Log kỹ thuật**: Chụp ảnh màn hình (screenshot) tại kết quả cuối mỗi TC, phần **Lịch sử phê duyệt / Approval information** và mọi điểm phát hiện lỗi; ghi đầy đủ lỗi Console và các API bị lỗi (`4xx`/`5xx`).
- **Xử lý khi bị chặn**: Nếu một kịch bản bị chặn (`Blocked`), ghi rõ nguyên nhân vào báo cáo và thông báo ngay cho người dùng.

## 3. Bộ kịch bản Smoke Test - Workflow Phê Duyệt Đơn Đặt Hàng (PO)

### TC-01: Tạo mới PO từ PR & Gửi duyệt (`Requester`)

- **Mã tham chiếu (SRS / WBS)**: `[Điền mã FR / WBS nếu có]`
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-order/create/step/1`
- **Điều kiện tiên quyết**: Có tài khoản **Người đề xuất (`Requester`)** và đã có ít nhất 1 PR trạng thái **Đã phê duyệt** (ví dụ: PR tạo ở luồng PR trước đó).
- **Các bước thực hiện**:
  1. **Mở URL & Khởi tạo thông tin chung (Step 1)**:
     - Mở URL bắt đầu. **Điểm dừng (nếu cần)**: Nếu hệ thống yêu cầu đăng nhập, dừng lại chờ người dùng tự đăng nhập tài khoản `Requester` rồi mới tiếp tục.
     - Trên ngăn trượt **Tạo đơn đặt hàng**, nhập/chọn:
       - **Loại đơn hàng\***: `Hàng hóa từ bảng giá`
       - **Mục đích\***: `UAT Test PO - Mua sắm từ bảng giá`
     - Bấm nút **Xác nhận** (màu đỏ, góc dưới bên phải) để chuyển sang màn hình `.../purchase-order/create/step/2`.
  2. **Nhập chi tiết PO, chọn hàng hóa từ PR, kỳ thanh toán & giao nhận (Step 2)**:
     - **Thông tin chung**:
       - Chọn **Ngày dự kiến hoàn thành\*** (ví dụ: `31/12/2026`).
       - Kiểm tra trường **Mục đích\*** đã tự động điền `UAT Test PO - Mua sắm từ bảng giá`.
     - **Thông tin hàng hóa / dịch vụ**:
       - Bấm nút **+ Thêm hàng hóa** để thêm dòng mới, sau đó click vào ô **Chọn dữ liệu** ở cột *Tên hàng hóa\* để mở popup **Thuộc đề xuất mua sắm**.
       - Tìm kiếm theo phòng ban `Procurement` (hoặc đúng mã PR vừa duyệt ở quy trình PR), tick chọn 1 dòng hàng hóa (ví dụ: `Bàn để máy bằng kim loại...`, số lượng `1`, đơn giá `3,000,000 VND`) và bấm **Xác nhận** (màu đỏ).
       - Kiểm tra hệ thống tự động điền **Tên nhà cung cấp\***, **Thông tin ngân sách** và tự tính đúng **Tổng tiền trước thuế**, **Tổng tiền thuế**, **Tổng tiền sau thuế**.
     - **Thông tin nhà cung cấp**:
       - Chọn trường bắt buộc **Cần tạo hợp đồng?\***: `Không`.
     - **Thông tin thanh toán**:
       - Kiểm tra thông tin tài khoản ngân hàng của nhà cung cấp đã tự động hiển thị.
       - Bấm nút **+ Thêm kỳ thanh toán** 3 lần và nhập dữ liệu:
         - Đợt 1: Loại thanh toán\* = `Đặt cọc`, Tỷ lệ thanh toán (%)\* = `30`, Thời hạn thanh toán\* = `10`
         - Đợt 2: Loại thanh toán\* = `Thanh toán`, Tỷ lệ thanh toán (%)\* = `30`, Thời hạn thanh toán\* = `15`
         - Đợt 3: Loại thanh toán\* = `Thanh toán`, Tỷ lệ thanh toán (%)\* = `40`, Thời hạn thanh toán\* = `15`
       - Xác nhận dòng tổng hiển thị **`Tổng: 100 (%)`** và tổng số tiền 3 đợt khớp với **Tổng tiền sau thuế**.
     - **Thông tin giao nhận**:
       - Nhập trường bắt buộc **Địa chỉ nhận hàng\*** (ví dụ: `15 Lê Thánh Tôn, Sài Gòn, Hồ Chí Minh 700000`).
       - Kiểm tra các trường `Người nhận hàng*`, `SĐT người nhận hàng*`, `Email*` đã có đủ dữ liệu.
  3. **Đính kèm tệp tài liệu (nếu có / bắt buộc)**:
     - Click biểu tượng **kẹp giấy (Tệp đính kèm)** ở góc trên bên phải màn hình để mở ngăn trượt **Tệp đính kèm**.
     - Click **chọn tệp**, tải lên 1 file mẫu từ thư mục `attachments/` (≤ 10MB).
     - Khi popup **Danh sách tài liệu** bật lên, giữ nguyên thông tin mặc định và bấm **Tải lên** (màu đỏ).
     - Chờ file hiển thị trong danh sách, sau đó bấm **X** để đóng ngăn trượt.
  4. **Gửi duyệt**:
     - Bấm nút **Gửi duyệt** (màu đỏ, góc dưới bên phải) và xác nhận trên popup (nếu có).
  5. **Kiểm tra mã giao dịch vừa tạo**:
     - Ghi nhận **Số giao dịch (Mã PO)** vừa sinh ra và kiểm tra đúng cấu trúc `PO.<2 số cuối năm>.<Số tự tăng>` (ví dụ: `PO.26.00176`).
  6. **Kiểm tra trên màn hình danh sách & chi tiết**:
     - Quay về màn hình danh sách `https://dprocess-uat.acfc.com.vn/purchase-order`.
     - Tìm kiếm theo đúng **Số giao dịch PO** vừa ghi nhận ở Bước 5.
     - Kiểm tra **Trạng thái** (`Chờ xác nhận`) và **Tổng tiền (nguyên tệ)** hiển thị ngoài danh sách.
     - Mở trang chi tiết (Detail) của PO, đối chiếu hàng hóa, ngân sách, 3 đợt thanh toán, địa chỉ giao nhận và **xác nhận tài khoản `Requester` không nhìn thấy nút duyệt** của các cấp trên.
- **Kết quả mong đợi**:
  - PO được tạo thành công, sinh đúng cấu trúc mã `PO.<YY>.<Số tự tăng>`.
  - Trạng thái chuyển sang **Chờ xác nhận** và hiển thị đúng người duyệt bước 1 (`Verifier`).
  - Dữ liệu hàng hóa, thuế, ngân sách và 3 kỳ thanh toán (100%) khớp 100% giữa danh sách và trang chi tiết.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-02: Xác nhận PO (`Verifier`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `Requester` và **Login** tài khoản **`Verifier`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-order`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `Verifier`, PO từ `TC-01` đang ở trạng thái **Chờ xác nhận**.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch PO** đã ghi nhận ở `TC-01` và mở trang chi tiết (Detail).
  2. Đối chiếu Mục đích, Nhà cung cấp, Hàng hóa, Tổng tiền sau thuế, Ngân sách và 3 đợt thanh toán so với `TC-01`.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Báo cáo nhanh kết quả đối chiếu và hỏi người dùng: *"Dữ liệu PO đã khớp, bạn có muốn Verifier xác nhận không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Xác nhận / Verify** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-02.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái mới và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PO chuyển sang chờ **`CFO Verify`**.
  - Lịch sử phê duyệt ghi nhận đầy đủ: Vai trò `Verifier`, Người thực hiện, Hành động, Thời gian.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-03: Xác nhận cấp CFO (`CFO Verify`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `Verifier` và **Login** tài khoản **`CFO`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-order`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `CFO`, PO từ `TC-02` đang ở bước chờ `CFO Verify`.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch PO** từ `TC-01` và mở trang chi tiết (Detail).
  2. Kiểm tra nhanh Tổng tiền sau thuế, Ngân sách và xác nhận lịch sử duyệt của `Verifier` đã hiển thị.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Hỏi người dùng: *"Bạn có muốn CFO xác nhận (Verify) PO này không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Xác nhận / Verify** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-03.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái mới và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PO chuyển sang chờ **`Authorized Signer Approve`**.
  - Lịch sử phê duyệt ghi nhận đầy đủ bước `CFO Verify`.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-04: Phê duyệt cấp Authorized Signer (`Authorized Signer Approve`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `CFO` và **Login** tài khoản **`Authorized Signer`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-order`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `Authorized Signer`, PO từ `TC-03` đang ở bước chờ `Authorized Signer Approve`.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch PO** từ `TC-01` và mở trang chi tiết (Detail).
  2. Kiểm tra nhanh thông tin PO và xác nhận lịch sử duyệt của `Verifier` và `CFO` đã hiển thị đầy đủ.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Hỏi người dùng: *"Bạn có muốn Authorized Signer phê duyệt PO này không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Phê duyệt / Approve** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-04.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái mới và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PO chuyển sang chờ **`CEO Approve`**.
  - Lịch sử phê duyệt ghi nhận đầy đủ bước `Authorized Signer Approve`.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

---

### TC-05: Phê duyệt cuối cùng (`CEO Approve`)

- **Điểm dừng chuyển tài khoản (Bắt buộc)**: Dừng lại nhắc người dùng tự **Logout** tài khoản `Authorized Signer` và **Login** tài khoản **`CEO`**. Chỉ chạy tiếp khi người dùng xác nhận.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/purchase-order`
- **Điều kiện tiên quyết**: Đã đăng nhập tài khoản `CEO`, PO từ `TC-04` đang ở bước chờ `CEO Approve`.
- **Các bước thực hiện**:
  1. Tìm kiếm theo **Số giao dịch PO** từ `TC-01` và mở trang chi tiết (Detail).
  2. Kiểm tra nhanh thông tin PO và xác nhận lịch sử duyệt của `Verifier`, `CFO`, `Authorized Signer` đã hiển thị đầy đủ.
  3. **Điểm dừng xác nhận duyệt (Bắt buộc)**: Hỏi người dùng: *"Bạn có muốn CEO phê duyệt cuối cùng cho PO này không? (Có / Không)"*.
     - **Nếu CÓ**: Bấm nút **Phê duyệt / Approve** (và xác nhận trên popup nếu có), sau đó thực hiện Bước 4.
     - **Nếu KHÔNG**: Quay lại màn hình danh sách và kết thúc TC-05.
  4. Tải lại trang chi tiết hoặc quay lại danh sách để kiểm tra trạng thái cuối cùng và lịch sử phê duyệt.
- **Kết quả mong đợi**:
  - Trạng thái PO chuyển sang **Đã phê duyệt** (hoàn tất luồng).
  - Lịch sử phê duyệt ghi nhận đủ cả 5 bước: `Requester` -> `Verifier` -> `CFO Verify` -> `Authorized Signer Approve` -> `CEO Approve` kèm thời gian và người thực hiện.
  - Không phát sinh lỗi Console hoặc API `4xx`/`5xx`.

## 4. Checklist kiểm tra nhanh toàn trang (Smoke Check)

*(Ghi kết quả kiểm tra vào file báo cáo mới trong `reports/`, không đánh dấu trực tiếp vào file này.)*

- [ ] Nhãn trạng thái hiển thị đúng và nhất quán (`Chờ xác nhận`, `Đã phê duyệt`…), không lỗi font hoặc lộ mã kỹ thuật.
- [ ] Tính toán **Tổng tiền trước thuế**, **Thuế (VAT)**, **Tổng tiền sau thuế** và tổng 3 kỳ thanh toán (`100%`) chính xác 100%.
- [ ] Lịch sử phê duyệt hiển thị đủ 5 cấp: Cấp duyệt, Người thực hiện, Hành động, Thời gian.
- [ ] Phân quyền nút bấm hiển thị đúng vai trò đang đăng nhập.
- [ ] Không có lỗi JavaScript trong Console và không có request API thất bại (`4xx`/`5xx`).

## 5. Khuôn mẫu file báo cáo đầu ra (`reports/po-smoke-YYYY-MM-DD-vX.md`)

### Tóm tắt kết quả chạy

| Mã TC | Vai trò | Tên kịch bản | Số giao dịch PO | Kết quả (`Pass / Fail / Blocked`) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | Requester | Tạo mới PO từ PR & Gửi duyệt | `[PO.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-02 | Verifier | Xác nhận PO | `[PO.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-03 | CFO | Xác nhận cấp CFO | `[PO.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-04 | Authorized Signer | Phê duyệt cấp Authorized Signer | `[PO.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |
| TC-05 | CEO | Phê duyệt cuối cùng | `[PO.26...]` | `[Pass/Fail/Blocked]` | `[Ghi chú]` |

### Bảng tổng hợp lỗi (Bug Log)

| Mã lỗi | Mã TC | URL / Màn hình | Bước tái hiện | Thực tế vs. Mong đợi | Lỗi Console / API | Mức độ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[BUG-01]` | `[TC-xx]` | `[URL]` | `[Các bước ngắn gọn]` | `[Mô tả sai lệch]` | `[Log lỗi nếu có]` | `[Blocker / Critical / Major / Minor]` |

## 6. Câu lệnh mẫu để chạy trên Google Antigravity

**Bước 1 — Yêu cầu lập kế hoạch trước (hoặc dùng `/swarm` nếu muốn vẽ thêm sơ đồ song song):**

```text
/plan Đọc @uat_checklist_po.md. Trước khi mở trình duyệt, hãy gửi cho tôi kế hoạch thực hiện chi tiết từng bước (Step-by-Step Plan) cho TC-01 đến TC-05 và Smoke Check, nêu rõ dữ liệu mẫu bạn dự kiến nhập, các điểm dừng đổi tài khoản / hỏi trước khi duyệt và tên file báo cáo sẽ tạo trong thư mục reports/. Tuyệt đối chưa mở trình duyệt và không chỉnh sửa file @uat_checklist_po.md cho đến khi tôi xác nhận đồng ý.