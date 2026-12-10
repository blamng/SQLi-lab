### Luồng khai thác OOP SQLi:
- Phát hiện điểm nhập liệu dễ bị SQLi: kẻ tấn công tìm thấy một tham số đầu vào của website hoặc API được sử dụng trực tiếp trong câu truy vấn SQL.
- Chèn câu lệnh SQLi có khả năng tạo kết nối ra bên ngoài: thay vì chỉ yêu cầu database trả về dữ liệu, payload được thiết kế để kích hoạt một thao tác giao tiếp mạng.
- Database thực hiện kết nối với bên ngoài: database sử dụng chức năng hoặc cơ chế được hỗ trợ để gửi DNS query, HTTP request hoặc một yêu cầu mạng khác.
- Máy chủ bên ngoài nhận yêu cầu: máy chủ do kẻ tấn công kiểm soát ghi nhận yêu cầu đến, chẳng hạn một DNS query chứa thông tin được truyền đi.
- Thu thập và phân tích dữ liệu: kẻ tấn công phân tích thông tin trong yêu cầu nhận được để xác định dữ liệu mà database đã gửi ra ngoài.

### DNS Exfiltration
- Là một kỹ thuật lợi dụng các truy vấn DNS để truyền dữ liệu từ một hệ thống ra bên ngoài
- DNS vốn không được thiết kế để truyền dữ liệu database. Nhưng vì tên miền có thể chứa nhiều thành phần (subdomain), kẻ tấn công có thể lợi dụng điều này để mang thông tin truyền đi
#### Cơ chế DNS
- Ví dụ muốn truy cập website `www.example.com` => Máy tính cần biết địa chỉ IP máy chủ tương ứng với miền đó => Gửi một DNS query để hỏi địa chỉ IP
- Những thành phần tham gia quá trình phân giải DNS:
  + DNS Client: đây là thành phần trên máy tính của người dùng chịu trách nhiệm gửi yêu cầu phân giải tên miền
  + DNS Server: máy chủ tiếp nhận và xử lý yêu cầu phân giải tên miền
>[!NOTE]
>- DNS client cần biết địa chỉ IP của DNS server để gửi yêu cầu đến đó
>- Địa chỉ DNS server thường được cấu hình qua 2 cách:
>  + Tự động nhận từ router thông qua DHCP
>  + Được cấu hình thủ công

- Quy trình phân giải DNS:
  + DNS Client gửi yêu cầu đến DNS server của ISP, yêu cầu tìm địa chỉ IP của `www.example.com`
  + ISP DNS server hỏi Root DNS server:
    - Nếu như chưa có kết quả trong cache, DNS server của ISP sẽ hỏi Root DNS server\
    - Root DNS server không trực tiếp cung cấp IP của `www.example.com`, nó chỉ hướng dẫn DNS server tiếp tục truy vấn đến máy chủ quản lý tên miền cao cấp nhất `.com`
  + Hỏi TLD DNS server:
    - TLD (Top-level Domain) DNS server quản lý thông tin về tên miền cấp cao nhất, vd `.com`, `.org`, `.net`, `.vn`
    - máy chủ này hướng nó đến authoritative DNS server của `example.com`
  + Hỏi Authoritative DNS Server:
    - Đây là máy chủ có thẩm quyền đối với vùng DNS `example.com`
    => Nó có thể cung cấp bản ghi DNS tương ứng, chẳng hạn bản ghi A chứa địa chỉ IPv4 của `www.example.com`
  + Trả kết quả:
    - DNS Server của ISP nhận được địa chỉ IP và trả kết quả về cho máy tính

>[!IMPORTANT]
>- Máy tính không tự mình đi hỏi Root, TLD và Authoritative DNS Server
>- DNS Resolver của ISP thực hiện công việc đó thay máy tính
>- Resolver lần lượt truy vấn các DNS Server khác nhau cho đến khi tìm được kết quả

- DNS Cache:
  + Lưu kết quả phân giải để tái sử dụng
  + giảm số lượng truy vấn DNS trên internet
  + tăng tốc độ phân giải tên miền
  + Hạn chế: nếu IP của domain đó thay đổi nhưng DNS server vẫn giữ kết quả đó trong cache. Khi đó, nó có thể trả về địa chỉ IP không còn chính xác
