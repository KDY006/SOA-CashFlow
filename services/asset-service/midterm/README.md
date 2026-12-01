# Asset Service Giữa kỳ (C# thuần)

- **Công nghệ:** C# trên .NET 10, dùng `HttpListener` và driver `MySql.Data`.
- **Cơ sở dữ liệu:** MySQL (`asset_db` trên port 3306)
- **Port phục vụ:** `8083`

## Các API Endpoints chính
- `GET /api/assets` - Danh sách tài sản/danh mục đầu tư của người dùng
- `POST /api/assets` - Khai báo tài sản mới (tài khoản ngân hàng, cổ phiếu, tiền tiết kiệm...)
- `GET /api/assets/{id}` - Chi tiết tài sản
- `PUT /api/assets/{id}` - Cập nhật giá trị tài sản
- `GET /api/assets/net-worth` - Tính toán tổng giá trị tài sản ròng (Net worth)

## Chạy Local

Cài .NET 10 SDK và nạp [`../db/init-asset-db.sql`](../db/init-asset-db.sql) vào MySQL. Chạy lệnh sau tại thư mục này. Nếu MySQL dùng cấu hình khác mặc định, đặt biến `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` và `DB_PASSWORD` trước khi chạy.

```bash
dotnet run
```
