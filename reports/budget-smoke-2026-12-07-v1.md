# Báo Cáo Kết Quả Kiểm Thử UAT Smoke Test — Module Budget (`budget-smoke-2026-12-07-v1.md`)

> Báo cáo này được xuất độc lập theo đúng kế hoạch đã phê duyệt và **không chỉnh sửa** file gốc [uat_checklist.md](../uat_checklist.md).

## 1. Thông tin đợt kiểm thử

| Hạng mục | Thông tin |
| :--- | :--- |
| **Dự án / Module** | Mua sắm tập trung — Module Budget (`Lập kế hoạch ngân sách`) |
| **URL môi trường UAT** | `https://dprocess-uat.acfc.com.vn` |
| **Phiên bản bản dựng** | `v1.0.7 - 12/07/2026, 10:28 AM` |
| **Thời điểm thực thi** | `07/12/2026` (13:52 – 14:11 GMT+7) |
| **Tài khoản Requester (TC-01)** | `NGUYỄN THỊ NGHĨA` (`nghia.nguyen` — Commercial Finance Manager) |
| **Tài khoản Approval (TC-02)** | `ĐẶNG PHƯƠNG ANH` (`anh.dangphuong` — Admin Executive, phụ trách duyệt `Procurement`) |
| **Tiêu chí kỹ thuật** | `0` lỗi Console nghiêm trọng; `0` lỗi API (`4xx`/`5xx`) xuyên suốt TC-01 và TC-02 |

---

## 2. Tóm tắt kết quả chạy

| Mã TC | Tên kịch bản | Mã giao dịch sinh ra | Kết quả (`Pass / Fail / Blocked`) | Ghi chú |
| :--- | :--- | :--- | :---: | :--- |
| TC-01 | Tạo mới ngân sách & Gửi duyệt (`Procurement` / `2029`) | `BI.26.9990601.00004` | **Pass** | Nhập 3 hạng mục tổng `60,000,000` VND; trạng thái `Chờ xác nhận` (`Waiting for verify`); hiển thị đúng người duyệt bước 1 (`DevOps, ĐẶNG PHƯƠNG ANH`); khớp 100% giữa Step 2, Danh sách và Detail mở lại. |
| TC-02 | Phê duyệt ngân sách (`Budget Approval`) | `BI.26.9990601.00004` | **Pass** | Tìm kiếm, đối chiếu đủ `60,000,000` VND, bấm `Xác nhận` thành công (`Xác nhận thành công`); chuyển sang `Đã phê duyệt` (`Completed`); `Approval information` ghi nhận đủ cả 2 mốc duyệt. |

---

## 3. Chi tiết kết quả từng kịch bản

### TC-01: Tạo mới ngân sách & Gửi duyệt — **PASS**
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/budget-planning/create/step/1`
- **URL chi tiết sau khi gửi duyệt**: `https://dprocess-uat.acfc.com.vn/budget-planning/edit/52`
- **Thông số Step 1**: `Year = 2029` (`01/01/2029` – `31/12/2029`), `Department/Brand = Procurement`.
- **Dữ liệu mẫu đã nhập (Step 2 — `VND`)**:

| STT | Nhóm chi phí | Hạng mục chi tiết | Số tiền đã nhập (VND) | Tổng nhóm tự tính (VND) |
| :---: | :--- | :--- | ---: | ---: |
| 1 | `Staff salary & benefits` | `- Outsource` | `30,000,000` | `30,000,000` |
| 2 | `Consumables & Stationery` | `- Stationery` | `10,000,000` | `10,000,000` |
| 3 | `Outside services fee` | `- Security services` | `20,000,000` | `20,000,000` |
| — | **GENERAL & OPERATING EXPENSES / Tổng chi phí** | **Tổng ngân sách** | — | **`60,000,000`** |

- **Ghi chú (`Chú thích`)**: `UAT Smoke Test TC-01 - Procurement Budget 2029`
- **Tệp đính kèm**: Không bắt buộc (bỏ qua theo checklist).
- **Cấu trúc mã giao dịch sinh ra**: `BI.26.9990601.00004` (`BI` = tiền tố lập ngân sách, `26` = 2 số cuối năm tạo phiếu `2026`, `9990601` = mã phòng ban `Procurement`, `00004` = số thứ tự tự tăng tiếp theo).
- **Đối chiếu Danh sách & Detail (Bước 5)**: Tìm kiếm `BI.26.9990601.00004` trên `/budget-planning` trả về đúng 1 dòng (`2029` | `Procurement` | `0.1` | `60,000,000` | `Chờ xác nhận` / `Waiting for verify` | `DevOps, ĐẶNG PHƯƠNG ANH`); mở lại `/budget-planning/edit/52` khớp 100% 3 ô số tiền, tổng cộng `60,000,000` VND và ghi chú.

### TC-02: Phê duyệt ngân sách — **PASS**
- **Điểm dừng chuyển tài khoản**: Đã dừng giữa TC-01 và TC-02 để người dùng tự Logout `NGUYỄN THỊ NGHĨA` và Login `ĐẶNG PHƯƠNG ANH`.
- **URL bắt đầu**: `https://dprocess-uat.acfc.com.vn/budget-planning` → Chi tiết: `https://dprocess-uat.acfc.com.vn/budget-planning/edit/52`.
- **Đối chiếu trước duyệt**: Phiếu `BI.26.9990601.00004` hiển thị trong cả `Cần xử lý` và `Tất cả`, khớp đủ 3 hạng mục (`30,000,000`, `10,000,000`, `20,000,000`) và **Tổng chi phí `60,000,000` VND**; hiển thị 2 nút thao tác `Trả về` và `Xác nhận`.
- **Thao tác phê duyệt**: Nhập ghi chú `UAT Smoke Test TC-02 - Approved by Line Manager`, bấm **`Xác nhận`** và xác nhận hộp thoại → API trả về HTTP `200`, hiển thị toast **`Xác nhận thành công`**.
- **Kết quả sau tải lại trang & trên danh sách**:
  - Trạng thái chuyển sang **`Đã phê duyệt`** (`Completed` trên giao diện tiếng Anh).
  - Phiếu rời khỏi tab `Cần xử lý` (`Tổng: 0`), xuất hiện tại `Tất cả` và `Đã xử lý` với cột `Người xử lý` trống.
  - `Quy trình phê duyệt`: Cả 2 bước `Khởi tạo` (`NGUYỄN THỊ NGHĨA`) và `Chờ xác nhận` (`ĐẶNG PHƯƠNG ANH`) đều có dấu tick xanh hoàn tất.
  - `Lịch sử phê duyệt` (`Approval information`):
    1. `07/12/2026 14:09:25` — `ĐẶNG PHƯƠNG ANH` — `Đã xác nhận ở bước Chờ xác nhận` — `UAT Smoke Test TC-02 - Approved by Line Manager`
    2. `07/12/2026 13:56:49` — `NGUYỄN THỊ NGHĨA` — `Đã gửi duyệt ở bước Khởi tạo` — `UAT Smoke Test TC-01 - Procurement Budget 2029`

---

## 4. Kết quả Smoke Check (5/5 PASS)

| STT | Tiêu chí kiểm tra | Kết quả | Bằng chứng thực tế |
| :---: | :--- | :---: | :--- |
| 1 | Nhãn trạng thái hiển thị đúng, nhất quán (không lỗi font / lộ mã kỹ thuật thô) | **Pass** | Nhãn hiển thị đồng nhất trên cả tiếng Việt và tiếng Anh: `Chờ xác nhận` ↔ `Waiting for verify`, `Đã phê duyệt` ↔ `Completed`, `Đã hủy` ↔ `Cancelled`; không lỗi font, không lộ mã kỹ thuật thô. |
| 2 | Mục **Approval information** hiển thị đủ 5 thông tin | **Pass** | Hiển thị đầy đủ cả 2 mốc (Khởi tạo & Chờ xác nhận) gồm: Cấp duyệt, Người thực hiện, Hành động, Thời gian (`13:56:49` & `14:09:25`), Ghi chú/Lý do. |
| 3 | Số tiền phân tách hàng nghìn & **Tổng ngân sách** cộng dồn chính xác | **Pass** | Định dạng phân tách hàng nghìn bằng dấu phẩy (`30,000,000`, `10,000,000`, `20,000,000`) và cộng dồn chính xác `60,000,000` VND trên Step 2, Danh sách và trang Detail ở cả 2 vai trò. |
| 4 | `0` lỗi JavaScript Console & `0` request API thất bại (`4xx`/`5xx`) | **Pass** | `0` lỗi Console nghiêm trọng và `0` lỗi API `4xx`/`5xx` (0 request lỗi trong 50 request kiểm tra ở cuối TC-01 và 50 request ở cuối TC-02). |
| 5 | Phân quyền nút bấm hiển thị đúng vai trò đang đăng nhập | **Pass** | `Requester` (`NGUYỄN THỊ NGHĨA`) chỉ thấy nút `Nhân bản` trên phiếu chờ xác nhận (không lộ nút duyệt); `Line Manager` (`ĐẶNG PHƯƠNG ANH`) không thấy nút `+ Thêm mới`/`Nhập từ excel` ngoài danh sách, chỉ thấy `Trả về`/`Xác nhận` khi phiếu chờ xác nhận và ẩn hoàn toàn sau khi phiếu đã phê duyệt. |

---

## 5. Bảng tổng hợp lỗi (Bug Log)

| Mã lỗi | Mã TC | URL / Màn hình | Bước tái hiện | Thực tế vs. Mong đợi | Lỗi Console / API | Mức độ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| BUG-01 | TC-01 / UI | `https://dprocess-uat.acfc.com.vn/budget-planning/create/step/1` & `.../step/2` | Mở màn hình tạo ngân sách ở khung hình mặc định hẹp (`895x914`) | **Thực tế**: Ở Step 1, nhãn/giá trị `Từ ngày` và `Đến ngày` bị cắt ngắn trong drawer hẹp; ở Step 2, hai cột cố định `Tên danh mục chi phí` và `Thao tác` che khuất cột `Tổng` (cần mở rộng lên `1920x1080` mới hiển thị đủ). **Mong đợi**: Bố cục form và bảng nhập liệu responsive, không bị che cột ở khung hình Desktop mặc định. | Không có | Minor |
| BUG-02 | TC-01 / Master Data | `https://dprocess-uat.acfc.com.vn/budget-planning/create/step/2` | Chọn `Procurement` năm `2029` → mở nhóm `Outside services fee` | **Thực tế**: Tên hạng mục chi phí hiển thị sai chính tả tiếng Anh `Cleanning fee`. **Mong đợi**: Hiển thị đúng chính tả `Cleaning fee`. | Không có | Minor |

---

## 6. Đường dẫn ảnh chụp bằng chứng

| Mô tả | Đường dẫn ảnh chụp |
| :--- | :--- |
| Kết quả cuối **TC-01** & mục **Lịch sử phê duyệt (`Approval information`)** trên `/budget-planning/edit/52` (`Procurement` / `2029`, ghi chú `UAT Smoke Test TC-01 - Procurement Budget 2029`) | [final_step_296.png](file:///C:/Users/NguyenTuanVu(P2P&Pap/.gemini/antigravity/brain/344be8a5-f2a6-4d87-a6be-9ae2d238b4d2/browser_evidence/814f75c8-1943-490a-8e45-37173c2d8015/final_step_296.png) |
| Kết quả cuối **TC-02** trên màn hình danh sách `/budget-planning` dưới tài khoản Approver `ĐẶNG PHƯƠNG ANH` (phiếu `BI.26.9990601.00004`, năm `2029`, `Procurement`, tổng `60,000,000`, trạng thái **`Đã phê duyệt`**, không lộ nút tạo mới) | [final_step_330.png](file:///C:/Users/NguyenTuanVu(P2P&Pap/.gemini/antigravity/brain/344be8a5-f2a6-4d87-a6be-9ae2d238b4d2/browser_evidence/814f75c8-1943-490a-8e45-37173c2d8015/final_step_330.png) |
