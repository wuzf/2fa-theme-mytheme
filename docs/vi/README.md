# Chủ đề cộng đồng 2FA

**[Trải nghiệm giao diện trực tuyến](https://2fa-themes.pages.dev/)**

Đây là kho lưu trữ công khai dành cho các chủ đề do cộng đồng [2FA](https://github.com/wuzf/2fa) tạo ra. Tác giả gửi gói chủ đề hoàn chỉnh qua pull request (PR). Sau khi nhóm bảo trì xem xét và hợp nhất PR, người dùng có thể chọn chủ đề trực tiếp trong các phiên bản 2FA hỗ trợ danh mục cộng đồng.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · **[Tiếng Việt](README.md)** · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Các gói chủ đề được lưu ngay trong kho này. Tác giả có thể thêm đường dẫn đến kho cá nhân để người dùng tham khảo. Nếu tác giả xóa, đổi tên, chuyển kho sang chế độ riêng tư hoặc ngừng bảo trì, các chủ đề đã được tiếp nhận vẫn còn ở đây. Các chủ đề đã cài đặt cũng không bị ảnh hưởng.

## Sử dụng chủ đề

Trong 2FA, mở **Cài đặt → Giao diện và chủ đề → Chủ đề → Chủ đề cộng đồng**. Chọn một chủ đề, xem trước rồi áp dụng. Tính năng chủ đề có từ phiên bản 2FA 2.0.0. Nếu đang dùng phiên bản cũ hơn, hãy nâng cấp trước. Nếu tạm thời không tải được danh mục, hãy tải `themes/<manifest.id>/2fa-theme.zip` và nhập tệp trong mục **Giao diện và chủ đề**.

Bạn có thể nhập chủ đề cá nhân từ tệp hoặc URL của kho riêng mà không cần đăng lên danh mục.

Để tạo chủ đề riêng, hãy bắt đầu với kho mẫu [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Xem thông tin về định dạng và API trong hai tài liệu tiếng Trung của dự án chính là [Chủ đề tùy chỉnh](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) và [Chủ đề cho toàn bộ giao diện và SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md).

## Gửi và cập nhật chủ đề

Xem các bước chi tiết trong [hướng dẫn đóng góp](../../CONTRIBUTING.md) (tiếng Trung). Mỗi thư mục chủ đề chỉ lưu các tệp của phiên bản hiện tại.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Gói chủ đề hoàn chỉnh, sẵn sàng cài đặt
├── theme.json      Mã giấy phép và URL kho của tác giả (không bắt buộc)
└── LICENSE         Toàn văn giấy phép gốc
```

Để cập nhật chủ đề, hãy thay tệp ZIP trong cùng thư mục rồi tạo lại `catalog.json`. Không thêm thư mục đặt tên theo số phiên bản, tệp ZIP cũ, mô-đun con hay con trỏ Git LFS. Nhóm bảo trì dùng lịch sử Git để xem xét thay đổi. Danh mục trong ứng dụng chỉ hiển thị phiên bản hiện tại.

Tên, tác giả, mô tả, phiên bản, mã gói, kích thước và giá trị băm SHA-256 trong `catalog.json` đều được lấy hoặc tính trực tiếp từ tệp ZIP. Ứng dụng tải gói từ kho này, không truy cập kho của tác giả ghi trong siêu dữ liệu và không chạy tập lệnh dựng gói của tác giả trên máy chủ.

## Kiểm tra kho lưu trữ

Chạy các lệnh sau với Node.js 22 trở lên.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

CI dùng `pull_request_target` để chạy quy trình của nhánh đích. Trình kiểm tra và các phần phụ thuộc được lấy từ đúng commit cơ sở của PR. CI chỉ lấy nội dung nhánh được gửi làm dữ liệu. Trình kiểm tra đối chiếu từng tệp với cây thư mục đáng tin cậy của commit cơ sở. PR chủ đề thông thường chỉ được thay đổi `themes/**` và `catalog.json`. Việc thêm, sửa hoặc xóa quy trình, trình kiểm tra, bài kiểm thử, tệp khai báo phần phụ thuộc, tài liệu hay bất kỳ tệp nào khác đều khiến bước kiểm tra thất bại. Liên kết và thư mục `node_modules` trong nhánh được gửi cũng bị từ chối. Tệp `.gitignore` của nhánh này không ảnh hưởng đến phạm vi kiểm tra.

Trình kiểm tra cũng xác minh định dạng tệp, danh sách tài nguyên, giá trị băm, sự trùng khớp giữa tên thư mục và mã chủ đề, giấy phép và tính nhất quán của danh mục. Quy trình chỉ có quyền `contents: read`. Quy trình không đọc dữ liệu bí mật, không chạy JavaScript hay tập lệnh cài đặt từ nhánh được gửi, không cài các phần phụ thuộc của kho tác giả và không tự động hợp nhất PR. Nhóm bảo trì vẫn xem xét chức năng, giao diện, quyền sử dụng tài nguyên của bên thứ ba và hành vi của chủ đề khi chạy.

Mã nguồn các công cụ trong kho này sử dụng giấy phép [MIT](../../LICENSE). Mỗi chủ đề tuân theo giấy phép trong thư mục và gói của chính chủ đề đó. Phông chữ, hình ảnh và các tài nguyên khác của bên thứ ba giữ nguyên giấy phép gốc.
