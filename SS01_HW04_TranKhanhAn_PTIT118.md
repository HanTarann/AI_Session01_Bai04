# BÀI TẬP 4: PHÂN TÍCH & LỰA CHỌN (TỐI ƯU HÓA HIỆU NĂNG)

**Họ và tên:** Trần Khánh An  
**Mã sinh viên:** PTIT118  
**Môn học:** AI Application  

---

### 1. Đáp án lựa chọn
**Prompt 2**: "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

### 2. Lý do lựa chọn và giải thích
* **Lý do chọn Prompt 2**: Prompt này tuân thủ đúng tiêu chuẩn thiết kế prompt hiệu quả bằng cách cung cấp **bối cảnh và phương pháp cụ thể** (chuyển đổi sang Java Stream API), **mục tiêu rõ ràng** (code ngắn gọn, dễ bảo trì) và **yêu cầu đầu ra chi tiết** (giải thích lý do tối ưu). Điều này giúp AI định hình chính xác phạm vi công việc và cung cấp giải pháp đúng trọng tâm.
* **Lý do Prompt 1 chưa tốt**: Prompt 1 mắc lỗi quá chung chung và mơ hồ. Việc chỉ yêu cầu "chạy nhanh hơn" mà không có ràng buộc công nghệ cụ thể có thể khiến AI phản hồi lan man hoặc đưa ra các giải pháp phức tạp hóa vấn đề không cần thiết. Thêm vào đó, với các danh sách nhỏ, vòng lặp `for` truyền thống đôi khi còn xử lý nhanh hơn Stream API; mục đích chính của việc dùng Stream API ở đây là tăng tính dễ đọc (readability) và dễ bảo trì (maintainability) chứ không hoàn toàn nằm ở tốc độ thực thi.
