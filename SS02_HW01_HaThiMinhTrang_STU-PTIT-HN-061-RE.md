## 1. Đáp án lựa chọn: C

## 2. Phân tích chi tiết lý do lựa chọn Phương án C

Phương án C tuân thủ nguyên tắc **"đúng công cụ cho đúng việc"**, tối ưu hóa Phạm vi hiểu ngữ cảnh (Context Window) và triệt tiêu tối đa việc Chuyển đổi ngữ cảnh (Context Switching):

- **Viết tài liệu API bằng Web Chat:** Tận dụng tối đa thế mạnh của Web Chat cấp cao (ChatGPT/Claude) về khả năng tư duy ngôn ngữ tự nhiên, lập luận logic và định dạng Markdown chuẩn chỉnh cho các tài liệu dài. Tác vụ này không can thiệp vào code nên làm ngoài IDE là hợp lý.
- **Tái cấu trúc (Refactor) hệ thống bằng Agentic/Repository-wide Assistant:** Tác vụ chỉnh sửa đồng bộ 4 tệp tin (`Book.java`, `BookService.java`, `BookController.java`, `BookRepository.java`) đòi hỏi **ngữ cảnh toàn cục**. Trợ lý cấp cao (như Cursor, Copilot Workspace) có khả năng nạp toàn bộ cấu trúc dự án vào Context Window để phân tích sự phụ thuộc giữa các file và tự động cập nhật chính xác cùng một lúc.
- **Sửa lỗi cú pháp nhỏ bằng Inline Assistant:** Khắc phục lỗi tại chỗ (thiếu dấu `;`, sai kiểu dữ liệu) trong vài mili-giây. Lập trình viên không cần chuyển tab hay rời mắt khỏi dòng code, giữ nguyên mạch tư duy (Flow state).

---

## 3. Nhược điểm của các phương án còn lại

### Phương án A (Dùng Web Chat cho cả 3 tác vụ): CHƯA TỐT

- **Chuyển đổi ngữ cảnh quá nhiều (Context Switching):** Lập trình viên bị kiệt quệ do phải liên tục Alt-Tab và Copy-Paste thủ công giữa IDE và Trình duyệt.
- **Lãng phí và giới hạn Context Window:** Web Chat không tự hiểu cấu trúc dự án. Việc copy-paste thủ công dễ làm tràn/loãng ngữ cảnh của phiên chat, dẫn đến AI bị "ảo tưởng" (hallucination) hoặc sót lỗi khi chỉnh sửa 4 file.

### Phương án B (Dùng Inline Assistant cho cả 3 tác vụ): CHƯA TỐT

- **Thiếu ngữ cảnh toàn cục (Repository Context):** Inline Assistant chỉ nhìn thấy vài dòng code xung quanh con trỏ hoặc trong file đang mở. Nó **không thể** tự động nhận biết và cập nhật đồng bộ sang 3 file còn lại, lập trình viên vẫn phải sửa thủ công từng file.
- **Hiệu suất tạo văn bản dài kém:** Giao diện inline không phù hợp để viết và quản lý các tài liệu hướng dẫn (API Guide) có cấu trúc dài và phức tạp.
