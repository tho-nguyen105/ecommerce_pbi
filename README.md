# E-Commerce Data Analysis

Dự án phân tích dữ liệu thương mại điện tử (E-Commerce) sử dụng **Power BI** cùng bộ dữ liệu giao dịch, sản phẩm và lưu lượng truy cập website.

## Cấu trúc thư mục

```text
ecommerce/
├── README.md
├── .gitignore
└── e_commerce/
    ├── ecommerce.pbix                                       # File báo cáo Power BI
    └── [Đọc cái này trước] Tài liệu Data Dictionary.docx    # Tài liệu mô tả dữ liệu gốc
```

> **Lưu ý về dữ liệu:** Các file dữ liệu thô (`.csv`, `.xlsx`) đã được loại trừ trong `.gitignore` và không lưu trực tiếp trên repository này. Bạn có thể bổ sung link tải bộ dữ liệu (Google Drive / Kaggle) tại đây nếu muốn người xem tự tải về để refresh báo cáo Power BI.

---

## Data Dictionary

> **Ghi chú kỹ thuật:**
> - **PK (Primary Key):** Khóa chính, dùng để phân biệt các dòng dữ liệu, không được trùng lặp.
> - **FK (Foreign Key):** Khóa ngoại, dùng để liên kết thông tin giữa các bảng với nhau.

### 1. Bảng `orders` (Đơn hàng)
Lưu trữ thông tin tổng quát về các đơn hàng đã được đặt.

| Trường (Field) | Mô tả (Description) |
| --- | --- |
| `order_id` | Mã định danh duy nhất cho mỗi đơn hàng (PK). |
| `created_at` | Thời điểm (timestamp) đơn hàng được đặt. |
| `website_session_id` | Mã phiên truy cập website tương ứng (FK). |
| `user_id` | Mã định danh duy nhất của người dùng mua hàng (FK). |
| `primary_product_id` | Mã sản phẩm chính trong đơn hàng nếu đây là một combo/gói sản phẩm (FK). |
| `items_purchased` | Số lượng sản phẩm có trong đơn hàng. |
| `price_usd` | Tổng giá trị đơn hàng tính bằng USD. |
| `cogs_usd` | Tổng giá vốn hàng bán (Cost of Goods Sold) của đơn hàng bằng USD. |

### 2. Bảng `order_items` (Chi tiết sản phẩm trong đơn)
Lưu trữ thông tin chi tiết của từng sản phẩm cụ thể trong một đơn hàng.

| Trường (Field) | Mô tả (Description) |
| --- | --- |
| `order_item_id` | Mã định danh duy nhất cho mỗi sản phẩm trong đơn (PK). |
| `created_at` | Thời điểm sản phẩm được ghi nhận vào đơn hàng. |
| `order_id` | Mã đơn hàng mà sản phẩm này thuộc về (FK). |
| `product_id` | Mã định danh của sản phẩm (FK). |
| `is_primary_item` | Cờ nhị phân; giá trị là `1` nếu đây là sản phẩm chính của đơn hàng đó. |
| `price_usd` | Giá bán của riêng sản phẩm đó bằng USD. |
| `cogs_usd` | Giá vốn của riêng sản phẩm đó bằng USD. |

### 3. Bảng `order_item_refunds` (Hoàn tiền sản phẩm)
Theo dõi các giao dịch hoàn trả tiền cho khách hàng.

| Trường (Field) | Mô tả (Description) |
| --- | --- |
| `order_item_refund_id` | Mã định danh duy nhất cho mỗi lượt hoàn tiền (PK). |
| `created_at` | Thời điểm lệnh hoàn tiền được thực hiện. |
| `order_item_id` | Mã sản phẩm cụ thể được hoàn tiền (FK). |
| `order_id` | Mã đơn hàng chứa sản phẩm được hoàn tiền (FK). |
| `refund_amount_usd` | Số tiền được hoàn trả lại cho khách bằng USD. |

### 4. Bảng `products` (Sản phẩm)
Danh mục các sản phẩm có trên hệ thống.

| Trường (Field) | Mô tả (Description) |
| --- | --- |
| `product_id` | Mã định danh duy nhất cho sản phẩm (PK). |
| `created_at` | Thời điểm sản phẩm được ra mắt/đưa lên hệ thống. |
| `product_name` | Tên của sản phẩm. |

### 5. Bảng `website_sessions` (Phiên truy cập)
Lưu trữ dữ liệu về các lượt truy cập của người dùng vào website.

| Trường (Field) | Mô tả (Description) |
| --- | --- |
| `website_session_id` | Mã định danh duy nhất cho mỗi phiên truy cập (PK). |
| `created_at` | Thời điểm phiên truy cập bắt đầu. |
| `user_id` | Mã định danh người dùng (FK). |
| `is_repeat_session` | Cờ nhị phân; là `1` nếu người dùng này đã từng truy cập trước đó (khách cũ). |
| `utm_source` | Nguồn lưu lượng truy cập (ví dụ: `google`, `facebook`, `bings`). |
| `utm_campaign` | Tên chiến dịch marketing dẫn người dùng đến web. |
| `utm_content` | Nội dung cụ thể của quảng cáo hoặc biến thể nội dung. |
| `device_type` | Loại thiết bị người dùng sử dụng (`mobile` hoặc `desktop`). |
| `http_referer` | URL của trang web trước đó dẫn người dùng tới đây. |

### 6. Bảng `website_pageviews` (Lượt xem trang)
Chi tiết từng trang mà người dùng đã xem trong một phiên truy cập.

| Trường (Field) | Mô tả (Description) |
| --- | --- |
| `website_pageview_id` | Mã định danh duy nhất cho mỗi lượt xem trang (PK). |
| `created_at` | Thời điểm người dùng xem trang đó. |
| `website_session_id` | Mã phiên truy cập mà lượt xem trang này thuộc về (FK). |
| `pageview_url` | Đường dẫn (URL) của trang web đã được xem. |
