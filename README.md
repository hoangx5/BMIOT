# Bảo vệ khóa bí mật trên thiết bị IoT | Môn Bảo Mật Trong IoT | VHU 

-Tác giả-
Tên: Lê Minh Hoàng
MSSV: 231A010876
Chuyên ngành: An toàn thông tin
---------

# Giới thiệu

Đây là đồ án môn học với đề tài "Bảo vệ khóa bí mật trên thiết bị IoT". Mục tiêu của dự án là nghiên cứu các nguy cơ rò rỉ khóa bí mật trên thiết bị IoT, phân tích các phương pháp lưu trữ khóa không an toàn và đề xuất các giải pháp bảo vệ khóa theo các tiêu chuẩn bảo mật hiện đại.

Dự án tham khảo các tài liệu và mã nguồn từ OWASP IoT Security Verification Standard (ISVS), ESP-IDF và Mbed TLS nhằm xây dựng cơ sở lý thuyết, mô hình hệ thống và các biện pháp giảm thiểu rủi ro trong quản lý khóa.

# Mục tiêu
Phân tích cách khóa bí mật bị lộ trên thiết bị IoT.
Đề xuất nơi lưu khóa an toàn hơn.
Liên hệ secure element, flash encryption, debug lock.

# Nghiên cứu:
Đề tài tập trung nghiên cứu các phương pháp bảo vệ khóa bí mật trên thiết bị IoT ở mức khái niệm và ứng dụng thực tế, với phạm vi cụ thể như sau:
Nghiên cứu các nguy cơ làm lộ khóa bí mật trong quá trình phát triển và triển khai thiết bị IoT.
Tìm hiểu các cơ chế bảo mật được hỗ trợ trên nền tảng ESP32 thông qua ESP-IDF như Flash Encryption và Secure Boot.
Nghiên cứu vai trò của Secure Element trong việc lưu trữ khóa bí mật an toàn.
Phân tích các rủi ro liên quan đến việc đọc Flash, trích xuất firmware, truy cập cổng UART/JTAG, rò rỉ log và sao lưu dữ liệu không được mã hóa.
Xây dựng mô hình lưu trữ khóa, bảng đánh giá rủi ro và checklist kiểm tra secret trong repository GitHub.

Đề tài không đi sâu vào việc thiết kế thuật toán mật mã mới hoặc triển khai hệ thống IoT hoàn chỉnh trên phần cứng thực tế, mà chủ yếu tập trung vào việc nghiên cứu, phân tích và đề xuất các giải pháp bảo vệ khóa bí mật dựa trên các tiêu chuẩn và tài liệu chính thống.


# Cấu trúc thư mục
. 
├── docs/ 
│ └── Le Minh Hoang_231A010876_INT441002.docx
│ │ 
│ └── LeMinhHoang_CapNhat_TienDo.docx
│
└── Slide/ 
│ └── Le Minh Hoang_231A010876_INT441002.pptx
│ 
└── Images/ 
│ └── qr1.png
│ 
├──Policies/
│ 
└── README.md

# Kết quả đạt được
Bài báo cáo trình bày đầy đủ nội dung nghiên cứu, phân tích và kết quả đạt được.
Slide thuyết trình về đề tài.
Sơ đồ mô hình lưu trữ khóa trên thiết bị IoT.
Bảng so sánh các phương pháp lưu khóa đúng và sai.
Bảng phân tích rủi ro đối với các hình thức tấn công làm lộ khóa bí mật.
Code minh họa hoặc quy trình kiểm tra khóa, hàm băm (Hash) hoặc chữ ký số sử dụng Mbed TLS hoặc ESP-IDF.
Checklist kiểm tra việc quản lý secret trong quá trình phát triển phần mềm.
Chính sách (Policy) không lưu trữ thông tin bí mật trên GitHub và hướng dẫn quản lý secret an toàn.
Repository GitHub lưu trữ mã nguồn, tài liệu và các nội dung liên quan đến đề tài phục vụ học tập và nghiên cứu. 

# Tài liệu tham khảo
OWASP ISVS https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS
ESP-IDF https://github.com/espressif/esp-idf
Mbed TLS https://github.com/Mbed-TLS/mbedtls

*Dự án được thực hiện phục vụ mục đích học tập và nghiên cứu, không nhằm mục đích thương mại.
