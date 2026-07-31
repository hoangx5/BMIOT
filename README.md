# Bảo vệ khóa bí mật trên thiết bị IoT | Môn Bảo Mật Trong IoT | VHU 

Tác giả<br>
Tên: Lê Minh Hoàng<br>
MSSV: 231A010876<br>
Chuyên ngành: An toàn thông tin<br>

---------

# Giới thiệu

Đây là đồ án môn học với đề tài "Bảo vệ khóa bí mật trên thiết bị IoT". Mục tiêu của dự án là nghiên cứu các nguy cơ rò rỉ khóa bí mật trên thiết bị IoT, phân tích các phương pháp lưu trữ khóa không an toàn và đề xuất các giải pháp bảo vệ khóa theo các tiêu chuẩn bảo mật hiện đại.

# Mục tiêu

Phân tích cách khóa bí mật bị lộ trên thiết bị IoT.
Nghiên cứu các cách lưu trữ khóa: hard-code, plaintext, flash encryption, secure element.
Đề xuất nơi lưu khóa an toàn hơn.
Liên hệ secure element, flash encryption, debug lock.

# Nghiên cứu

Đề tài tập trung nghiên cứu các phương pháp bảo vệ khóa bí mật trên thiết bị IoT ở mức khái niệm và ứng dụng thực tế, với phạm vi cụ thể như sau:
Nghiên cứu các nguy cơ làm lộ khóa bí mật trong quá trình phát triển và triển khai thiết bị IoT.
Tìm hiểu các cơ chế bảo mật được hỗ trợ trên nền tảng ESP32 thông qua ESP-IDF như Flash Encryption và Secure Boot.
Nghiên cứu vai trò của Secure Element trong việc lưu trữ khóa bí mật an toàn.
Phân tích các rủi ro liên quan đến việc đọc Flash, trích xuất firmware, truy cập cổng UART/JTAG, rò rỉ log và sao lưu dữ liệu không được mã hóa.
Xây dựng mô hình lưu trữ khóa, bảng đánh giá rủi ro và checklist kiểm tra secret trong repository GitHub.

Đề tài không đi sâu vào việc thiết kế thuật toán mật mã mới hoặc triển khai hệ thống IoT hoàn chỉnh trên phần cứng thực tế, mà chủ yếu tập trung vào việc nghiên cứu, phân tích và đề xuất các giải pháp bảo vệ khóa bí mật dựa trên các tiêu chuẩn và tài liệu chính thống.


# Cấu trúc thư mục

BaoVeKhoaBiMatTrenThietBiIoT/<br>
    &nbsp;docs/<br>
        &nbsp;&nbsp;Huong_dan_chi_tiet_50_de_tai_Bao_mat_IoT.pdf<br>
        &nbsp;&nbsp;LeMinhHoang_CapNhat_TienDo.docx<br>
    &nbsp;Mau_BaoCao_Tuan02_BanThaoTichLuy_TheoChuong_50DeTai.docx<br>
    &nbsp;Mau_TieuLuan_CuoiKy_ChiTiet_50DeTai_BaoMatIoT.docx<br>
    &nbsp;temp.docx<br>
    &nbsp;images/<br>
        &nbsp;&nbsp;2.3.jpg<br>
        &nbsp;&nbsp;4.1.1.png<br>
        &nbsp;&nbsp;4.1.2.png<br>
        &nbsp;&nbsp;4.1.3.png<br>
        &nbsp;&nbsp;4.1.4.png<br>
        &nbsp;&nbsp;flash.png<br>
        &nbsp;&nbsp;hardCode.png<br>
        &nbsp;&nbsp;secureElement.png<br>
        &nbsp;&nbsp;sodo1_final.png<br>
    &nbsp;report/<br>
    	&nbsp;&nbsp;231A0231A010876_LeMinhHoang_DeTai42_TieuLuan_CuoiKy.docx<br>
        &nbsp;&nbsp;231A0231A010876_LeMinhHoang_DeTai42_TieuLuan_CuoiKy.pdf<br>
    &nbsp;README.md<br>

# Kết quả đạt được

Bài báo cáo trình bày đầy đủ nội dung nghiên cứu, phân tích và kết quả đạt được.
2 file báo cáo .docx, pdf và 1 file cập nhập tiến độ tích lũy về đề tài.
Sơ đồ mô hình lưu trữ khóa trên thiết bị IoT.
Bảng so sánh các phương pháp lưu khóa.
Checklist kiểm tra việc quản lý secret trong quá trình phát triển phần mềm.
Repository GitHub lưu trữ mã nguồn, tài liệu và các nội dung liên quan đến đề tài phục vụ học tập và nghiên cứu. 

# Tài liệu tham khảo

OWASP ISVS https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS<br>
ESP-IDF https://github.com/espressif/esp-idf<br>
Mbed TLS https://github.com/Mbed-TLS/mbedtls<br>
Adafruit-ATECC608-PCB https://github.com/adafruit/Adafruit-ATECC608-PCB<br>
Bộ Khoa học và Công nghệ Việt Nam, Cẩn trọng khi dùng thiết bị IoThttps://mst.gov.vn/can-trong-khi-dung-thiet-bi-iot-197250105050842715.htm.

# Cam Kết

Dự án được thực hiện phục vụ mục đích học tập và nghiên cứu, không nhằm mục đích thương mại.
Về việc sử dụng Trí tuệ nhân tạo (AI) trong quá trình nghiên cứu: Em xin minh bạch tuyên bố rằng, trong quá trình thực hiện đồ án này, em có sử dụng công cụ AI: ChatGPT, Google Gemini  để hỗ trợ cho các công việc: hiệu đính ngữ pháp, dịch thuật tài liệu, hỗ trợ biên soạn văn bản, tạo sơ đồ minh họa, gợi ý cấu trúc dàn ý. Các công cụ này chỉ đóng vai trò hỗ trợ; toàn bộ ý tưởng cốt lõi, phương pháp nghiên cứu, quá trình phân tích dữ liệu và kết luận của công trình đều do em tự thực hiện và hoàn toàn chịu trách nhiệm về tính nguyên bản, tính chính xác học thuật.
Tôi cam kết toàn bộ thử nghiệm được thực hiện trong môi trường cục bộ, thiết bị thuộc quyền sở hữu hoặc dữ liệu giả lập/được phép; không quét, khai thác hay thu thập dữ liệu từ hệ thống thật. Báo cáo, mã nguồn và minh chứng là kết quả làm việc của cá nhân; mọi nội dung kế thừa đều được trích dẫn rõ ràng. Repo không chứa secret, token, mật khẩu hoặc dữ liệu cá nhân thật.
