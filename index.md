# Chính sách quyền riêng tư — Lịch Âm Dương

**Ngày hiệu lực:** 12/12/2026

Ứng dụng **Lịch Âm Dương** (package `com.khanhduy.lichamduong`) được phát triển bởi **Khanh Duy**.

## 1. Thu thập dữ liệu

Ứng dụng **không thu thập, không truyền đi và không chia sẻ** bất kỳ dữ liệu cá nhân nào của người dùng lên máy chủ:

- Không có tài khoản, không đăng nhập, không đồng bộ đám mây.
- Không tích hợp quảng cáo, không có công cụ phân tích hành vi (analytics), không theo dõi người dùng.
- Không thu thập vị trí, danh bạ, ảnh, micro hay bất kỳ thông tin thiết bị nào.

## 2. Dữ liệu lưu trên thiết bị

Các sự kiện âm lịch do người dùng tạo (tên sự kiện, ngày âm, ghi chú, số ngày nhắc trước) được lưu **cục bộ ngay trên thiết bị** của người dùng (bộ nhớ `SharedPreferences` của Android) để ứng dụng đặt lịch nhắc. Dữ liệu này chỉ nằm trên máy của người dùng, không rời khỏi thiết bị trừ khi người dùng tự sao chép.

Xóa ứng dụng sẽ xóa toàn bộ dữ liệu cục bộ này.

## 3. Thông báo và quyền hệ thống

Để nhắc sự kiện đúng giờ, ứng dụng sử dụng:

- Quyền **Thông báo** (`POST_NOTIFICATIONS`): để hiển thị nhắc nhở sự kiện. Người dùng có thể tắt trong Cài đặt của Android bất kỳ lúc nào.
- Quyền **Báo thức đúng giờ** (`SCHEDULE_EXACT_ALARM`): để báo thức nhắc đúng 08:00. Quyền này do người dùng tự cấp trong Cài đặt hệ thống; nếu không cấp, thông báo vẫn được gửi nhưng có thể chậm hơn một chút.
- Quyền **Khởi động lại sau khi tắt nguồn** (`RECEIVE_BOOT_COMPLETED`): để đặt lại lịch nhắc sau khi điện thoại khởi động lại.

Ứng dụng không dùng các quyền này cho mục đích nào khác.

## 4. Kết nối mạng

Ứng dụng không kết nối mạng để gửi dữ liệu người dùng. Mọi phép tính lịch âm/dương đều chạy trực tiếp trên thiết bị.

## 5. Trẻ em

Ứng dụng không nhắm tới trẻ em và không thu thập dữ liệu từ bất kỳ người dùng nào.

## 6. Thay đổi chính sách

Nếu chính sách này thay đổi, phiên bản mới sẽ được đăng tại trang này kèm ngày hiệu lực mới.

## 7. Liên hệ

Mọi thắc mắc về quyền riêng tư, vui lòng liên hệ:

- Email hỗ trợ: trankhanhduy2929@gmail.com
