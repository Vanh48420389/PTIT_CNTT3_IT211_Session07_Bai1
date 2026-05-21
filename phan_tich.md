Việc chèn thủ công logic tính thời gian System.currentTimeMillis() vào từng phương thức vi phạm các nguyên tắc thiết kế cốt lõi sau:

Vi phạm nguyên tắc Single Responsibility Principle (SRP - Nguyên lý Đơn trách nhiệm):

Phương thức processPayment ở tầng Service đáng lẽ chỉ nên xử lý nghiệp vụ thanh toán cốt lõi. Việc bắt nó phải gánh thêm trách nhiệm "đo lường hiệu năng" (ghi log thời gian) khiến class bị quá tải trách nhiệm.

Vi phạm nguyên tắc DRY (Don't Repeat Yourself):

Đoạn code khai báo startTime, endTime và System.out.println sẽ phải copy-paste lặp đi lặp lại ở tất cả các phương thức trong toàn bộ các service khác. Điều này làm tăng nguy cơ sai sót và cực kỳ tốn công khi muốn thay đổi định dạng log (ví dụ: muốn đổi từ in ra console sang ghi vào file).

Gây ra hiện tượng Code Tangling (Tương giao mã) và Code Scattering (Phân tán mã):

Tangling: Logic nghiệp vụ (business logic) bị dính chặt và rối rắm với logic hệ thống (cross-cutting concerns như logging, security, performance monitoring).

Scattering: Logic đo lường hiệu năng bị phân tán rải rác khắp nơi trong project thay vì được quản lý tập trung tại một module duy nhất.