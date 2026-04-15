Nguyên nhân: Trong Spring MVC, tham số BindingResult bắt buộc phải được đặt ngay sau đối tượng được validate (đối tượng có gắn @Valid hoặc @ModelAttribute).
Vấn đề trong code: Bạn đang đặt Model model xen giữa EmployeeDto employee và BindingResult bindingResult.
Kết quả: Spring không thể liên kết kết quả kiểm tra lỗi vào biến bindingResult được. Khi thấy dữ liệu sai (Tuổi 16),
thay vì điền lỗi vào bindingResult để bạn xử lý trong if, Spring sẽ tự động ném ra ngoại lệ và ngắt luồng xử lý ngay lập tức, dẫn đến trang trắng báo lỗi 400.