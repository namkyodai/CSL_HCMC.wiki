## Tổng Quan
Thư mục CSL_HCMC này trên Github được lập ra để lưu trữ tập hợp các dữ liệu được thu thập, được xử lý và được kết xuất phục vụ cho dự án xây dựng và phát triển nền tảng làm việc trực quan cho công tác lập kế hoạch đô thị.

Ngoài việc lưu trữ các tập hợp dữ liệu, thư mục còn chứa các đoạn mã code và query phục vụ cho việc xử lý dữ liệu.

Để đảm bảo tính đúng đắng, tính chính xác, tính thông suốt, và chất lượng của của dữ liệu, tài liệu này được viết ra để hướng dẫn các thành viên của dự án một cách chi tiết nhất có thể.

## Mục đích
- Đảm bảo tính trung thực của dữ liệu
- Đảm bảo tính thông suốt của dữ liệu
- Đảm bảo chất lượng của dữ liệu và tính thông suốt

## Cấu trúc của thư mục
Thư mục cơ bản có các đầu mục sau.

| STT | Thư mục chính | Thư mục con |     |            | Nội dung                                                                                       | Ghi chú                                                                                                                                                 |
|:---:|---------------|-------------|-----|------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
|  1  | Data          | Input       |     |            | Chứa các tài liệu dữ liệu gốc từ các nguồn khác nhau                                           | Tài liệu gốc nên được hiểu là các bảng và các files đã được tổng hợp từ các nguồn tài liệu  khác như PDF, Word, Excel.                                  |
|     |               |             | GIS | Road       | Các loại đường trong quận 4 - HCMC theo dạng line                                              |                                                                                                                                                         |
|     |               |             |     | POI        | Các loại địa điểm theo dạng điểm                                                               |                                                                                                                                                         |
|     |               |             |     | Building   | Các loại nhà theo Polygon                                                                      |                                                                                                                                                         |
|     |               |             |     | Population | Dân số theo phường                                                                             |                                                                                                                                                         |
|     |               |             |     | Scenario0  |                                                                                                |                                                                                                                                                         |
|     |               |             |     | Scenario1  |                                                                                                |                                                                                                                                                         |
|     |               |             |     | Scenario2  |                                                                                                |                                                                                                                                                         |
|     |               |             |     | Scenario3  |                                                                                                |                                                                                                                                                         |
|     |               | Output      |     |            | Chứa các files được kết xuất từ các files input hay từ các đoạn code chứa trong thư mục models |                                                                                                                                                         |
|  2  | Models        | Models      |     |            | Chứa các đoạn mã được sắp xếp theo trình tự khoa học                                           | Đảm bảo bất cứ thành viên nào của dự án cũng có thể tìm hiểu và có thể làm được ngay trong trường hợp thành viên khác bị ốm đau, hay không làm việc nữa |
|  4  | Visual        |             |     |            | Chứa các hình ảnh hay video của dự án                                                          |                                                                                                                                                         |
|  5  | CSL_HCMC.wiki |             |     |            | Chứa các files ở dạng Markdown để hướng dẫn người sử dụng                                      |                                                                                                                                                         |                                                                                                                                                    |
                                                                                                                                          |
## Tình trạng hiện tại
Hiện tại trên thư mục chính tồn tại 1 folder tên là Data, trong thư mục này có chứa 1 thư mục GIS mà trong đó chứa các dạng shapefiles.

Tuy nhiên các files này không có giải thích dõ dàng về nguồn gốc cũng như các trường trong đó. Ví dụ như các file dạng O-D được lấy dữ liệu từ đâu, lấy thế nào, đâu là nguồn dữ liệu sơ cấp và thứ cấp.

Trong các file population có 2 cột về dân số lấy số liệu từ đâu, với các scenario thì các files này sẽ được update ra sao.

Đề nghị các bạn họp và thống nhất cách thức mô tả và các thức cập nhật nên wiki của dự án.


## Thư mục Input


## Thư mục Models

## Thư mục Output
