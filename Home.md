1/ Tổng quan

Express Tools là 1 ứng dụng miễn phí, open source để các nhà phát triển cùng xây dựng thêm các chức năng, tương thích với bản VinaCAD Standard 26.7 trở lên, được phát triển và quản lý bởi công ty Formax Technologies. Nếu các bạn thấy Express Tools hữu ích và phục vụ được trong công việc thì khi mua license VinaCAD, bạn vui lòng mua qua đơn vị bán hàng Formax. Bằng cách đó, 1 phần chi phí hóa đơn sẽ được tính cho công ty Formax, nhờ đó chúng tôi có kinh phí để phục vụ và làm các tính năng mới tốt hơn miễn phí cho các bạn trong tương lai. [Link mua license VinaCAD qua Formax](https://www.vina-cad.com/vi/pricing/VINACAD&VINACAD_WEB&vinataka&TAKACAD?affiliateId=9135f6cb-230e-4657-9191-fe9141da925a)

2/ Điều khoản sử dụng source code

Các nhà phát triển có thể tạo Pull Request để phát triển các chức năng đã có hoặc chức năng mới để phát hành miễn phí cho cộng đồng sử dụng. Các nhà phát triển được phép tham khảo source hiện có để phát triển các tính năng mới phục vụ mục đích thương mại. Các tính năng có sẵn không được phép thương mại

3/ Cách sử dụng source Code và điều khoản các Pull Request được merge vào nhánh phát triển

Trong Solution Configurations dùng chọn V2026 để build code, dùng c# net 8.0
 .Pull Request mục đích để sửa lỗi các tính năng hiện có hoặc tính năng mới hữu ích để phục vụ miễn phí cho cộng đồng. Coding cần tuân thủ mô hình MVVM và coding convention như sau:
+ Project .Model (chỉ chứa property phục vụ cho .ViewModel hiện thị lên View, không liên quan đến VinaCAD)
+ Project .View
+ Project .ViewModel (hạn chế xử lý logic ở đây)
+ Project .Action (tập trung xử lý logic ở đây)
+ Project .Modeling (model cho các property liên quan đến VinaCAD như id, solid, geometry...)
+ Các Definitions, Enum, Template, Images, Settings để hết vào project .Resources
+ Các hàm static, extension để hết vào project .Helper
+ Tuân thủ coding convention chung theo: https://www.c-sharpcorner.com/blogs/c-sharp-coding-guidelines-and-best-practices-v10
