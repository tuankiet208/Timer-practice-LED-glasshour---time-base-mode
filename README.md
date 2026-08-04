Dự án 1: Đồng hồ cát LED – chế độ Time-base:
Tạo ra các khoảng thời gian chính xác mà không dùng hàm HAL_Delay().

Mục tiêu: Tính toán bộ chia PSC và giá trị nạp lại ARR để tạo ngắt mỗi 1 giây.

Hoạt động: Mỗi khi ngắt xảy ra, một đèn LED trong cụm 4 LED ngoài (trên Breadboard) sáng dần lên. Sau 4 giây (4 LED đều sáng), hệ thống sẽ nháy tất cả LED để báo hiệu hết giờ.

linh kiện cần dùng:
STM32F103C8T6, 
LED0 - PB0, LED1 - PB1, LED2 - PB10, LED3 - PB11, 
Jumper wire
