# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Chuyển từ nguyên mẫu kiểm thử (Lab 19) sang thử nghiệm nhỏ 30 ngày trên 15–20 người dùng.
- **Kiến trúc:** **Kết hợp (nhúng lõi sản phẩm + dùng chung chuẩn đánh giá/bảo mật)** — **lý do:** đội chỉ có 3 người nên cần ghép chặt PM, AI/Prompt và UX/Ops trong cùng một luồng chạy thử để ra quyết định nhanh trong tuần; đồng thời kết nối nhẹ với chuyên gia Bảo mật và Kỹ sư API bên ngoài thay vì nuôi bộ phận riêng quá sớm. Điểm cần quản lý là tránh quá tải kiêm nhiệm ở giai đoạn kiểm thử ảnh chụp.
- **Loại team theo Team Topologies:** **Stream-aligned team** (nhóm bám theo luồng giá trị người dùng cuối) — **mục tiêu team sở hữu:** chịu trách nhiệm đầu-cuối cho luồng gom ghi chú/ảnh chụp vào Inbox 20:00 và đẩy tỷ lệ người dùng bấm duyệt đúng hạn lên ổn định mà không phát sinh lỗi trích sai hạn nghiêm trọng.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    PM["PM / Product Lead<br/>Lê Tuấn Đạt (Có)"] --> AI["AI / Prompt & Eval Lead<br/>Đỗ Thanh Mai (Có)"]
    PM --> UX["UX / Ops Lead<br/>Nguyễn Huy Tấn (Có)"]
    AI -. "Bổ sung #1 · Hợp tác/Part-time" .-> EVAL["Data & Eval Annotator<br/>(Thiếu hiện tại)"]
    UX -. "Bổ sung #2 · Thuê ngoài/Part-time" .-> INT["Mobile / Integration Eng.<br/>(Thiếu hiện tại)"]
    PM -. "Bổ sung #3 · Tham vấn" .-> SEC["Privacy & AI Compliance<br/>(Cần chốt trước pilot)"]
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| **PM / Product Lead** *(Đạt)* | Có | Cần có (toàn thời gian) | Giữ mục tiêu sản phẩm, làm việc với Nhà tài trợ, giữ quyền `A` nội bộ và quyết định tạm dừng hệ thống khi vượt ngưỡng lỗi. |
| **AI / Prompt & Eval Lead** *(Mai)* | Có | Cần có (toàn thời gian) | Thiết kế prompt trích xuất ảnh/note, xây bộ câu hỏi kiểm thử và theo dõi độ chính xác đầu ra hằng tuần. |
| **UX / Operations Lead** *(Tấn)* | Có | Cần có (toàn thời gian) | Thiết kế luồng Inbox 20:00, chip chọn giờ nhanh, vận hành pilot và tổng hợp phản hồi từ người dùng. |
| **Data & Eval Annotator** | Thiếu | Cần có (bán thời gian) | Gán nhãn bộ đề ảnh chụp màn hình đa dạng và rà lỗi trích sai hạn mỗi tuần. |
| **Mobile / Integration Engineer** | Thiếu | Cần có (toàn thời gian nếu mở rộng) | Đóng gói OCR cục bộ, tích hợp API Google Calendar / Zalo ổn định và tối ưu thông báo 20:00. |
| **Privacy & AI Compliance Reviewer** | Thiếu | Cần có (kiêm nhiệm / cố vấn) | Kiểm duyệt quy trình ẩn thông tin cá nhân trong ảnh chụp và tuân thủ Điều 9, 11 Luật AI. |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | **Data & Eval Annotator** *(Kiểm thử & gán nhãn bộ đề)* | **Hợp tác / Cộng tác viên theo giờ** | Trước khi mở pilot 30 ngày cần nhanh chóng mở rộng bộ ảnh chụp & note vội để đo độ chính xác trích xuất hạn chót; hợp tác theo giờ giúp AI Lead không bị quá tải mà chi phí vẫn gọn. |
| 2 | **Mobile / Integration Engineer** *(Tích hợp OCR & Lịch)* | **Thuê ngoài theo gói / Bán thời gian** | Hiện sản phẩm mới dừng ở nguyên mẫu giao diện; cần kỹ sư dựng luồng đẩy lịch Google Calendar sau khi bấm Duyệt và nối OCR an toàn nếu pilot đạt chỉ số tuần 2. |
| 3 | **Privacy & AI Compliance Reviewer** *(Rà soát dữ liệu & Luật AI)* | **Hợp tác / Tham vấn theo đợt** | Bắt buộc có chữ ký xác nhận quy trình che dữ liệu nhạy cảm trên ảnh chụp trước ngày mở rộng người dùng; dùng hình thức tham vấn theo mốc kiểm tra thay vì tuyển chính thức. |
