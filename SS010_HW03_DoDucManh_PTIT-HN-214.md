# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## Prompt thiết kế

```text
Vai trò:
Bạn là một Senior System Analyst có kinh nghiệm phân tích nghiệp vụ và xây dựng tài liệu SRS từ mã nguồn Java Spring Boot.

Mục tiêu:
Phân tích đoạn mã CartService đã được index trong Antigravity để phát hiện các lỗ hổng logic và cập nhật tài liệu SRS.

Ngữ cảnh:
Đoạn mã thuộc module Cart của hệ thống Guai-api. Chức năng addToCart(Long userId, Long productId, int quantity) cho phép người dùng thêm sản phẩm vào giỏ hàng. Hệ thống đã index toàn bộ source code nên có thể tham chiếu các Repository, Entity và Service liên quan.

Ràng buộc:
- Không sửa mã nguồn Java.
- Phân tích các lỗ hổng logic hiện có.
- Đặc biệt kiểm tra các trường hợp:
  + quantity <= 0.
  + quantity vượt quá số lượng tồn kho (Inventory).
  + Sản phẩm không tồn tại.
  + Người dùng thêm nhiều lần cùng một sản phẩm.
- Sau khi phân tích, hãy chuyển các phát hiện thành danh sách Business Rules theo chuẩn SRS để nhóm phát triển sử dụng làm căn cứ vá lỗi.
- Chỉ mô tả nghiệp vụ, không sinh code.

Định dạng:
Kết quả gồm 2 phần:
1. Logic Issues Found
2. Business Rules (SRS Format)
```

---

## Business Rules do AI trả về

```text
# Business Rules (SRS)

BR-01:
Hệ thống chỉ cho phép thêm sản phẩm đang tồn tại trong cơ sở dữ liệu.

BR-02:
Số lượng (quantity) phải lớn hơn 0. Nếu quantity nhỏ hơn hoặc bằng 0, hệ thống từ chối yêu cầu và trả về thông báo lỗi phù hợp.

BR-03:
Tổng số lượng của một sản phẩm trong giỏ hàng sau khi cập nhật không được vượt quá số lượng tồn kho hiện có.

BR-04:
Nếu sản phẩm đã tồn tại trong giỏ hàng của người dùng, hệ thống cập nhật số lượng bằng:
Quantity mới = Quantity hiện tại + Quantity được thêm.

BR-05:
Nếu sản phẩm chưa tồn tại trong giỏ hàng, hệ thống tạo mới CartItem với số lượng hợp lệ.

BR-06:
Nếu sản phẩm đã hết hàng hoặc số lượng tồn kho bằng 0, hệ thống không cho phép thêm vào giỏ hàng.

BR-07:
Nếu số lượng yêu cầu vượt quá tồn kho, hệ thống từ chối thao tác và trả về thông báo "Insufficient inventory".

BR-08:
Mọi thay đổi dữ liệu giỏ hàng phải được lưu thành công trước khi trả kết quả cho người dùng.

BR-09:
Hệ thống phải ghi nhận đầy đủ các trường hợp thêm sản phẩm thất bại để phục vụ kiểm tra và xử lý sự cố.

BR-10:
Khi phát sinh lỗi nghiệp vụ (quantity không hợp lệ, sản phẩm không tồn tại hoặc vượt tồn kho), dữ liệu giỏ hàng không được phép thay đổi.
```