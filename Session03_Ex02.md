
## Câu 1: 

| Thành phần | Giá trị | Giải thích |
|------------|---------|-------------|
| **Method** | `POST` | Phương thức HTTP dùng để tạo mới tài nguyên trên server. |
| **URL** | `/api/sanpham` | Đường dẫn đến tài nguyên (danh sách sản phẩm) trên server. |
| **Headers** | | |
| `Host` | `example.com` | Tên miền của server (bắt buộc với HTTP/1.1). |
| `Content-Type` | `application/json` | Định dạng dữ liệu trong body là JSON. |
| `Authorization` | `Bearer abc123` | Token xác thực (Bearer token) để server kiểm tra quyền truy cập. |
| `Content-Length` | `48` | Kích thước (số byte) của phần body. |
| **Body** | `{"ten":"Laptop","gia":15000000,"tonkho":10}` | Dữ liệu gửi lên server (thông tin sản phẩm mới). |

## Câu 2: 

| Thành phần | Giá trị | Giải thích |
|------------|---------|-------------|
| **Status Line** | `HTTP/1.1 201 Created` | Phiên bản HTTP + mã trạng thái + cụm giải thích. |
| **Headers** | | |
| `Date` | `Mon, 10 Apr 2025 07:30:00 GMT` | Thời điểm server tạo response. |
| `Content-Type` | `application/json` | Định dạng dữ liệu response body. |
| `Location` | `/api/sanpham/101` | Đường dẫn đến tài nguyên vừa được tạo (thường dùng với 201). |
| **Body** | `{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}` | Dữ liệu sản phẩm đã được tạo, kèm theo ID do server sinh ra. |

**Mã trạng thái `201 Created`:**  
- Thuộc **nhóm 2xx (Success)**.  
- **Ý nghĩa:** Yêu cầu đã thành công và server đã tạo **tài nguyên mới** (thường là sau request POST hoặc PUT). Response thường chứa `Location` header trỏ đến tài nguyên mới và/hoặc body chứa nội dung của tài nguyên đó.

## Câu 3: 
**Mã trạng thái được trả về:** `404 Not Found`

**Giải thích:**  
- `404` thuộc nhóm **4xx (Client Error)**.  
- Ý nghĩa: Server không tìm thấy tài nguyên tương ứng với URL mà client yêu cầu. Trong trường hợp này, sản phẩm có ID = 999 không tồn tại trong cơ sở dữ liệu của server.

## Câu 4: 

**Mã trạng thái điển hình:** `500 Internal Server Error`

**Giải thích:**  
- `500` thuộc nhóm **5xx (Server Error)**.  
- **Ý nghĩa:** Server gặp một lỗi bất ngờ (không xác định cụ thể nguyên nhân) và không thể xử lý yêu cầu. Các mã 5xx khác có thể dùng trong tình huống cụ thể hơn:
  - `501 Not Implemented`: Server không hỗ trợ chức năng cần thiết.
  - `502 Bad Gateway`: Gateway/proxy nhận được response lỗi từ upstream server.
  - `503 Service Unavailable`: Server quá tải hoặc đang bảo trì.
  - `504 Gateway Timeout`: Gateway không nhận được kịp thời response từ upstream.