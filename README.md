# Băng Rôn TP.HCM — App hiện trường Android

Ứng dụng dành cho nhân viên hiện trường quản lý băng rôn trên địa bàn TP.HCM:
chụp ảnh nhanh, ghi nhận tọa độ và cập nhật thông tin hiện trường theo tuyến đường.

**[Tải bản mới nhất](https://github.com/PhamQuangMien/bangron/releases/latest)**

- Phiên bản: **1.0.6** (versionCode 7)
- Dung lượng: **18,79 MB** · ABI **arm64-v8a**
- Yêu cầu: Android **7.0** trở lên

## Chức năng chính

- **Chụp nhanh băng rôn**: camera chiếm 2/3 màn hình; ảnh gửi lên được đóng dấu
  GPS, ngày giờ và mã bản ghi.
- **Đơn vị thực hiện**: Doanh nghiệp / Phường-Xã / Sở-Ban-Ngành.
- **Trạng thái**: Không phép / Có phép, gửi kèm bản ghi để máy chủ phân loại.
- **Tự lấy vị trí**: tọa độ GPS và tuyến đường/phường, xã theo vị trí hiện tại;
  có thể chỉnh tay trước khi lưu.
- **Bản ghi theo tuyến đường**: tự chọn tuyến gần vị trí điện thoại nhất; **ưu
  tiên bản ghi có yêu cầu tháo gỡ** (nhãn đỏ **Tháo gỡ**), sau đó sắp theo
  khoảng cách gần nhất. Mở bản ghi để xem nhanh, chụp ảnh, nhập nội dung và gửi
  cập nhật cho quản trị/giám sát.
- **Ghi chú bản ghi** hiển thị phía trên tuyến đường trong xem nhanh và màn hình
  cập nhật hiện trường.
- **Dùng được khi mất mạng**: danh sách tuyến/bản ghi được lưu sẵn; thao tác mới
  được xếp hàng và tự đồng bộ khi có mạng.
- **Kiểm tra cập nhật** ngay trong app, xác thực qua `update.json` của kho này.

## Cài đặt

1. Tải APK từ trang Releases.
2. Cho phép cài ứng dụng ngoài Google Play nếu máy hỏi.
3. Mở app, nhập tên đăng nhập và mật khẩu do quản trị cấp. Địa chỉ máy chủ đã
   được cấu hình sẵn trong ứng dụng.

## Cập nhật phiên bản

App đọc `update.json` tại kho này và chỉ chấp nhận APK thuộc
`github.com/PhamQuangMien/bangron`. Khi có bản mới, mở màn hình đăng nhập hoặc
mục Tài khoản và bấm **Kiểm tra cập nhật phiên bản**.

## Quyền riêng tư

- App chỉ dùng **camera** và **vị trí** khi bạn chụp ảnh/ghi nhận hiện trường.
- Ảnh, tọa độ, ghi chú và tài khoản được gửi tới **máy chủ do quản trị dự án
  cấu hình**, không gửi tới dịch vụ quảng cáo hay bên thứ ba.
- Phiên đăng nhập được lưu cục bộ trên máy. App không thu thập số điện thoại,
  danh bạ, tin nhắn hay lịch sử duyệt web.
- Kiểm tra cập nhật chỉ tải `update.json` từ GitHub.

## Phạm vi kho

Kho này chỉ chứa `README.md` và `update.json`. **Mã nguồn, khóa ký ứng dụng và
tài liệu nội bộ không được công bố.** APK được đính kèm trong mục Releases.
