# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Người / vai trò:** Cố vấn / Nhà tài trợ sản phẩm (Người phê duyệt phạm vi và ngân sách thử nghiệm).
- **Mối lo chính:** Lo ngại chi phí OCR/LLM và công sức vận hành tăng cao trong khi người dùng có thể bỏ ngang Inbox 20:00 hoặc gặp rủi ro lộ dữ liệu từ ảnh chụp màn hình cá nhân.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất phê duyệt **đợt thử nghiệm nhỏ 30 ngày cho Sương Mai (Option B: Inbox Cuối Ngày Co-Creation)** trên quy mô **15–20 sinh viên và người đi làm trẻ** trước khi phát triển sâu hơn.
- **Lý do:** Mô hình Co-Creation giải quyết đúng nút thắt quên đầu việc nằm trong ảnh chụp màn hình và ghi chú vội mà vẫn giữ quyền kiểm soát (Agency) hoàn toàn ở người dùng nhờ bước bấm duyệt lúc 20:00.
- **Bằng chứng:** Kết quả phỏng vấn & kiểm thử nguyên mẫu (Lab 17–19, `K5-Track1-Day19-SuongMai`) cho thấy **3/3 người dùng** (`Minh`, `Trịnh Gia Huy`, `Nguyễn Huy Tấn`) đều từng sót hoặc trễ việc do thiếu thói quen rà lại ghi chú (ca `Minh` mất 7–8 phút tìm ảnh slide và nộp muộn 6 phút); khi thử 3 phương án, người thử ưu tiên **Option B** vì thấy rõ banner *"Lịch nhắc chỉ bật sau khi bạn bấm Duyệt"* và yêu cầu bổ sung chip chọn giờ nhanh. Đợt thử 30 ngày sẽ đo trực tiếp tỷ lệ mở Inbox 20:00, tỷ lệ bấm Duyệt và số lượt sửa hạn sai.
- **Việc cần quyết định:** Cố vấn sản phẩm **chấp thuận mở pilot 30 ngày (15–20 người)** với trần chi phí API thử nghiệm và điều kiện phải có xác nhận quy trình bảo mật ảnh chụp trước khi chạy.

**Phản biện có khả năng gặp:** *"Người dùng chụp ảnh tin nhắn Zalo hay tài liệu riêng tư để app đọc — nếu API bên thứ ba lưu ảnh hoặc AI trích sai giờ làm họ trễ deadline thì ai chịu trách nhiệm?"*

**Câu trả lời:** Thứ nhất, về quyền riêng tư, nhóm áp dụng cơ chế xin đồng ý rõ trước khi quét ảnh, không lưu ảnh gốc lên máy chủ chung sau khi trích xong văn bản nháp và phải có chữ ký rà soát của Phụ trách Bảo mật trước ngày mở pilot. Thứ hai, về rủi ro trích sai hạn, AI **không tự đặt lịch** — người dùng luôn nhìn thấy bản nháp và bấm **Duyệt** lúc 20:00 (kèm cảnh báo nếu có việc gấp trước 20:00), đồng thời Trưởng nhóm có quyền tạm dừng hệ thống ngay nếu tỷ lệ sửa tay vượt ngưỡng an toàn trong tuần đầu.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Xây dựng bộ dữ liệu kiểm thử & tinh chỉnh prompt trích việc từ ảnh/note | AI / Prompt Lead (Mai) | PM / Product Lead (Đạt) | UX / Ops Lead (Tấn) | Cố vấn sản phẩm |
| Thiết kế luồng Inbox 20:00, chip chọn giờ nhanh và nút báo lỗi | UX / Ops Lead (Tấn) | PM / Product Lead (Đạt) | AI / Prompt Lead (Mai) | Nhóm người dùng thử nghiệm |
| Rà soát ẩn danh dữ liệu ảnh chụp & dán nhãn AI theo Luật AI | AI / Prompt Lead (Mai), PM (Đạt) | PM / Product Lead (Đạt) | Phụ trách Bảo mật & Tuân thủ | Cố vấn sản phẩm |
| Vận hành pilot 30 ngày & tổng hợp tỷ lệ duyệt / sửa lỗi hằng tuần | UX / Ops Lead (Tấn) | PM / Product Lead (Đạt) | AI / Prompt Lead (Mai) | Cố vấn sản phẩm, Đội Vận hành |
| **Tạm dừng hệ thống** (khi tỷ lệ trích sai hạn > 20% hoặc có sự cố lộ dữ liệu) | AI / Prompt Lead (Mai), UX / Ops (Tấn) | PM / Product Lead (Đạt) | Phụ trách Bảo mật & Tuân thủ | Cố vấn sản phẩm, Người dùng pilot |
| **Xin quyết định dùng chính thức** (mở rộng sau pilot 30 ngày) | PM / Product Lead (Đạt) | Cố vấn / Nhà tài trợ sản phẩm *(xác nhận quyền)* | Phụ trách Bảo mật, Kỹ sư API đối tác | Toàn đội dự án, Người dùng pilot |

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
