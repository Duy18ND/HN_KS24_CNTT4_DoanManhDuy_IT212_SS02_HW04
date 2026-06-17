# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

### 1. Đáp án lựa chọn
**Phương án B**

### 2. Phân tích lập luận (Lý do chọn)
**Phương án B** là lựa chọn chuẩn xác nhất, thể hiện rõ trách nhiệm học thuật và năng lực của một "kiểm duyệt viên" (Verifier) chủ động. 
Về mặt kỹ thuật, trong các bài toán tài chính/ngân hàng, việc sử dụng `BigDecimal` kết hợp với chế độ làm tròn (`RoundingMode`) là tiêu chuẩn công nghiệp bắt buộc để triệt tiêu hoàn toàn sai số của dấu phẩy động. Việc sinh viên tự nhận diện được rủi ro này, chủ động tra cứu tài liệu chuẩn để tối ưu lại Prompt, và tự tay viết các test case với giá trị biên chứng minh người học đang làm chủ công nghệ. AI đóng vai trò là "người thực thi", còn sinh viên mới là "người định hướng và chịu trách nhiệm" về chất lượng đầu ra.

### 3. Phân tích nhược điểm và hành vi vi phạm ở các phương án còn lại
- **Phương án A (Tin tưởng mù quáng & Tư duy đối phó):** Vi phạm liêm chính học thuật khi phó mặc hoàn toàn việc làm bài cho AI. Việc lợi dụng hệ thống test case đơn giản của trường học để lấy điểm mà bỏ qua sai sót nghiệp vụ sẽ hình thành thói quen cẩu thả. Nếu bê nguyên tư duy này vào dự án thực tế, các sai số tích lũy nhỏ sẽ khuếch đại thành thiệt hại tài chính khổng lồ.
- **Phương án C (Sai lầm kỹ thuật & Thiếu trách nhiệm):** Đây là một pha xử lý "đi vào lòng đất". Việc đổi từ `double` (64-bit) xuống `float` (32-bit) không những không sửa được lỗi sai số mà còn làm rủi ro thất thoát dữ liệu trầm trọng hơn. Thái độ lười biếng, "không cần tra cứu tài liệu" đi ngược lại hoàn toàn với đạo đức nghề nghiệp và tinh thần tự học của một lập trình viên hiện đại.
