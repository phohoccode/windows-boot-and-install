# Hướng dẫn sử dụng mediacreationtool_22h2.exe và Rufus để cài đặt Windows

## 1. Chuẩn bị

### Công cụ cần thiết:

- **mediacreationtool_22h2.exe**: Công cụ tạo file ISO Windows 10/11.
- **Rufus**: Phần mềm tạo USB boot.
- **USB**: Dung lượng tối thiểu 8GB.
- Máy tính có kết nối Internet.

### Tải xuống:

1. Tải mediacreationtool_22h2.exe từ trang web chính thức của Microsoft.
2. Tải Rufus từ trang web chính thức: [https://rufus.ie/](https://rufus.ie/).

---

## 2. Tạo file ISO bằng mediacreationtool_22h2.exe

1. Chạy file **mediacreationtool_22h2.exe**.
2. Chọn **Create installation media (USB flash drive, DVD, or ISO file)** và nhấn **Next**.
3. Chọn ngôn ngữ, phiên bản Windows và kiến trúc (32-bit hoặc 64-bit), sau đó nhấn **Next**.
4. Chọn **ISO file** và nhấn **Next**.
5. Chọn nơi lưu file ISO và đợi quá trình tải xuống hoàn tất.

---

## 3. Tạo USB boot bằng Rufus (Chi tiết)

1. **Cắm USB vào máy tính**:

   - Đảm bảo USB có dung lượng tối thiểu 8GB và không chứa dữ liệu quan trọng (vì sẽ bị xóa).

2. **Mở Rufus**:

   - Tải và cài đặt Rufus nếu chưa có.
   - Chạy Rufus với quyền quản trị viên (nhấp chuột phải và chọn **Run as administrator**).

3. **Chọn thiết bị USB**:

   - Trong mục **Device**, chọn USB bạn vừa cắm vào.

4. **Chọn file ISO**:

   - Trong mục **Boot selection**, chọn **Disk or ISO image**.
   - Nhấn **SELECT** và duyệt đến file ISO Windows đã tạo ở bước trước.

5. **Cấu hình các tùy chọn**:

   - **Partition scheme**:
     - Chọn **MBR** nếu máy tính sử dụng Legacy BIOS.
     - Chọn **GPT** nếu máy tính sử dụng UEFI.
   - **File system**: Chọn **NTFS** (hoặc FAT32 nếu cần).
   - Các tùy chọn khác để mặc định.

6. **Bắt đầu tạo USB boot**:

   - Nhấn **START**.
   - Nếu có cảnh báo về việc xóa dữ liệu, nhấn **OK** để xác nhận.

7. **Đợi quá trình hoàn tất**:

   - Rufus sẽ hiển thị tiến trình tạo USB boot.
   - Khi hoàn tất, thông báo **READY** sẽ xuất hiện.

8. **Kiểm tra USB boot**:
   - Đảm bảo USB đã được tạo đúng cách bằng cách kiểm tra trong File Explorer hoặc thử boot trên máy tính khác.

### Các lưu ý:

- Nếu gặp lỗi trong quá trình tạo USB boot:
  - Kiểm tra lại file ISO có bị lỗi không.
  - Đảm bảo USB không bị hỏng hoặc đầy bad sector.
- Nếu máy tính không nhận USB boot:
  - Thử cắm vào cổng USB khác.
  - Kiểm tra lại cấu hình BIOS/UEFI để bật chế độ boot từ USB.

---

## 4. Cài đặt Windows từ USB boot:

1. **Khởi động từ USB**:

   - Cắm USB vào máy tính cần cài đặt Windows.
   - Khởi động lại máy và vào **Boot Menu** (thường nhấn phím F2, F12, ESC hoặc DEL khi khởi động).
   - Chọn USB từ danh sách boot.

2. **Làm theo hướng dẫn trên màn hình**:

   - Chọn ngôn ngữ, múi giờ và định dạng bàn phím.
   - Nhấn **Install Now**.
   - Nhập key bản quyền (nếu có) hoặc chọn **I don’t have a product key** để bỏ qua.
   - Chọn phiên bản Windows phù hợp với key bản quyền của bạn.

3. **Chọn ổ đĩa để cài đặt**:

   - Nếu ổ đĩa đã có dữ liệu, hãy sao lưu trước khi tiếp tục.
   - Chọn ổ đĩa chính (thường là ổ SSD hoặc HDD chính) và nhấn **Next**.
   - Nếu cần, nhấn **Drive options (advanced)** để xóa, tạo hoặc định dạng phân vùng.

4. **Đợi quá trình cài đặt hoàn tất**:
   - Máy tính sẽ tự động khởi động lại nhiều lần trong quá trình cài đặt.
   - Không rút USB cho đến khi quá trình cài đặt hoàn tất.

### Các trường hợp có thể xảy ra và cách xử lý:

- **Không thấy USB trong Boot Menu**:

  - Kiểm tra lại USB đã được tạo boot đúng cách chưa.
  - Đảm bảo cổng USB hoạt động bình thường.
  - Vào BIOS và bật chế độ **Legacy Boot** hoặc **UEFI Boot** phù hợp.

- **Lỗi "Windows cannot be installed to this disk"**:

  - Kiểm tra chế độ ổ đĩa (MBR hoặc GPT):
    - Nếu dùng UEFI, ổ đĩa cần ở định dạng GPT.
    - Nếu dùng Legacy, ổ đĩa cần ở định dạng MBR.
  - Dùng công cụ Diskpart để chuyển đổi định dạng ổ đĩa (lưu ý: sẽ mất toàn bộ dữ liệu).

- **Lỗi thiếu driver ổ cứng hoặc USB**:

  - Đảm bảo USB boot được tạo đúng cách và không bị lỗi.
  - Tải driver từ trang web của nhà sản xuất và cài đặt thủ công.

- **Lỗi không nhận đĩa cứng trên máy tính dùng CPU Intel thế hệ 11**:

  - Nguyên nhân: Intel thế hệ 11 yêu cầu driver Intel Rapid Storage Technology (IRST) để nhận diện ổ cứng.
  - Cách xử lý:
    1. Tải driver IRST từ trang web chính thức của Intel hoặc nhà sản xuất máy tính.
    2. Giải nén file driver vào một thư mục trên USB boot hoặc một USB khác.
    3. Khi đến bước chọn ổ đĩa trong quá trình cài đặt Windows, nhấn **Load Driver**.
    4. Duyệt đến thư mục chứa driver IRST và chọn driver phù hợp.
    5. Sau khi driver được tải, ổ cứng sẽ hiển thị để tiếp tục cài đặt.
  - Tham khảo video hướng dẫn chi tiết: [Khắc phục lỗi không nhận đĩa cứng trên Intel thế hệ 11](https://www.youtube.com/watch?v=KWxsvTUImf8).

- **Máy tính tự khởi động lại liên tục**:

  - Kiểm tra lại USB boot có bị lỗi không.
  - Thử cài đặt lại từ đầu.

- **Không đủ dung lượng ổ đĩa**:

  - Xóa bớt các phân vùng không cần thiết.
  - Đảm bảo ổ đĩa có ít nhất 20GB dung lượng trống.

- **Màn hình đen sau khi cài đặt**:
  - Kiểm tra kết nối màn hình và cáp.
  - Cập nhật driver card đồ họa sau khi vào Windows.

---

## 5. Hoàn tất cài đặt

1. Thiết lập tài khoản người dùng, mật khẩu và các tùy chọn khác.
2. Cài đặt driver và cập nhật Windows (nếu cần).
3. Cài đặt các phần mềm cần thiết.

---

## Tham khảo thêm

Bạn có thể tham khảo hướng dẫn chi tiết hơn tại: [Hướng dẫn cài Windows 10 bằng USB](https://blogtinhoc.com/huong-dan-cai-windows-10-bang-usb.html)

---

## Video hướng dẫn

Bạn có thể tham khảo video hướng dẫn chi tiết tại: [Hướng dẫn cài Windows bằng USB](https://www.youtube.com/watch?v=1gsnLyMjbaE&t=841s)
