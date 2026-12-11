# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:**<br>• **Phụ trách Bảo mật & Tuân thủ Luật AI** *(Thận trọng / Blocker tiềm ẩn: lo lộ dữ liệu nhạy cảm từ ảnh chụp; được: quy trình chuẩn hóa sớm; mất: tăng việc kiểm duyệt)*<br>• **Kỹ sư API Lịch / Ghi chú đối tác** *(Thận trọng: lo tải gọi API & thay đổi quyền truy cập; được: tăng lượt dùng hệ sinh thái; mất: tốn công hỗ trợ tích hợp)* | **Quản lý chặt:**<br>• **Cố vấn / Nhà tài trợ sản phẩm (Sponsor)** *(Champion 1: ủng hộ nếu giảm tỷ lệ trễ việc; được: có sản phẩm mẫu thực tế; mất: tốn ngân sách OCR/LLM nếu không ai dùng)*<br>• **Sinh viên & người đi làm trẻ hay lưu note/ảnh** *(Champion 2: người dùng trực tiếp; được: không còn quên việc như ca Minh mất 7–8 phút tìm ảnh; mất: phiền nếu thông báo 20:00 làm mất kiểm soát)* |
| **Ảnh hưởng thấp** | **Theo dõi:**<br>• **Người dùng quen báo thức / note thủ công** *(Trung lập: ít quan tâm; được: có thêm lựa chọn; mất: đổi thói quen cũ)* | **Thông tin đầy đủ:**<br>• **Giảng viên / Đồng nghiệp chờ nộp việc đúng hạn** *(Ủng hộ: người bị ảnh hưởng gián tiếp; được: giảm trễ deadline từ học viên/nhân sự)*<br>• **Đội Vận hành / Tiếp nhận phản hồi lỗi (CSKH)** *(Ủng hộ thận trọng: được: bộ lọc phản hồi gọn; mất: tăng ticket nếu AI trích sai hạn)* |

## Đánh giá và chiến lược

Ghi ít nhất 6 người; xác định **Top 2 Champion** (`Cố vấn sản phẩm`, `Nhóm người dùng trẻ hay ghi chú nhanh`) và **Top 2 người thận trọng / Blocker** (`Phụ trách Bảo mật & Tuân thủ`, `Kỹ sư API đối tác`).

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **Cố vấn / Nhà tài trợ sản phẩm** *(Champion 1)* | Quản lý chặt · Ủng hộ | **Được:** minh chứng sản phẩm giải quyết sót việc. **Mất:** lãng phí chi phí thử nghiệm nếu người dùng bỏ app sau tuần đầu. | Chi phí gọi AI + OCR ảnh chụp tăng cao nhưng tỷ lệ mở Inbox 20:00 thấp. | Gửi pitch kết luận trước (Bài 2) xin duyệt thử nghiệm 30 ngày trên 15–20 người dùng và ngưỡng dừng rõ ràng. | Ngay sau buổi học (Tuần 1) |
| **Sinh viên & người đi làm trẻ** *(Champion 2)* | Quản lý chặt · Ủng hộ có điều kiện | **Được:** gom sạch ảnh/note vội không sót hạn. **Mất:** cảm giác mất quyền kiểm soát (Agency) nếu AI tự đặt nhắc sai. | AI tự bật lịch nhắc cho ảnh không phải việc (như ảnh slide học tập) hoặc bắt gõ tay nhiều bước. | Bật banner *"Lịch nhắc chỉ kích hoạt sau khi bạn bấm Duyệt"* kèm chip chọn giờ nhanh trong Inbox 20:00. | Trước ngày mở thử nghiệm (Tuần 1) |
| **Phụ trách Bảo mật & Tuân thủ Luật AI** *(Thận trọng / Blocker 1)* | Giữ hài lòng · Thận trọng | **Được:** kiểm soát tuân thủ Điều 9, 11 Luật AI. **Mất:** chịu trách nhiệm nếu lộ ảnh chụp tin nhắn/tài liệu cá nhân. | Ảnh chụp màn hình Zalo/tin nhắn chứa SĐT, dữ liệu nhạy cảm bị gửi thẳng lên API bên thứ ba mà không ẩn danh hoặc xin phép. | Chốt quy trình xử lý ảnh cục bộ / ẩn vùng nhạy cảm, ghi rõ nhãn AI và xin ký duyệt rà soát trước khi chạy với người dùng thật. | Trước khi mời 15–20 người thử nghiệm (Ngày 5) |
| **Kỹ sư API Lịch / Ghi chú đối tác** *(Thận trọng 2)* | Giữ hài lòng · Thận trọng | **Được:** tích hợp sâu luồng lịch nhắc. **Mất:** phát sinh lỗi đồng bộ hoặc quá tải giới hạn gọi API. | App gửi nhiều yêu cầu đồng bộ trùng lặp làm lỗi lịch Google Calendar của người dùng. | Gửi đặc tả đồng bộ chỉ ghi lịch **sau khi người dùng bấm Duyệt**, kèm giới hạn tần suất gọi API. | Tuần 2 |
| **Đội Vận hành / Tiếp nhận phản hồi** | Thông tin đầy đủ · Ủng hộ thận trọng | **Được:** dữ liệu lỗi rõ để cải thiện prompt. **Mất:** quá tải xử lý phản hồi nếu AI trích sai hạn hàng loạt. | Không có nút báo lỗi nhanh hoặc công tắc tắt chế độ tự trích xuất khi mô hình trả kết quả sai. | Thêm nút *"Không phải việc / Sửa hạn"* ngay trên thẻ Inbox và thiết lập kênh báo cáo lỗi hằng tuần. | Tuần 1–2 |
| **Giảng viên / Quản lý nhóm (bị ảnh hưởng)** | Thông tin đầy đủ · Ủng hộ | **Được:** giảm tình trạng trễ hạn nộp bài/đầu việc. **Mất:** hầu như không mất gì. | Người dùng ỷ lại hoàn toàn vào AI rồi đổ lỗi cho app khi quên việc gấp trước 20:00. | Cập nhật tóm tắt tiến độ pilot cuối tháng và bổ sung cảnh báo sớm cho việc có hạn trong ngày. | Cuối tuần 4 |
| **Người dùng quen báo thức thủ công** | Theo dõi · Trung lập | **Được:** không bị ép chuyển đổi. **Mất:** mất thói quen tự đặt báo thức quen thuộc. | Thông báo cuối ngày gây phiền nếu họ đã tự đặt báo thức sẵn. | Chỉ chia sẻ kết quả sau khi pilot 30 ngày chứng minh tỷ lệ giữ chân và giảm sót việc. | Sau ngày 30 |
