**1\. Nội Dung Prompt Thiết Kế Cho Antigravity** 

Vai trò: Hãy đóng vai trò là một Chuyên viên Phân tích Hệ thống (System Analyst) kiêm Kỹ sư Đảm bảo Chất lượng Phần mềm (QA Engineer).

Ngữ cảnh: Bạn đã index đoạn mã nguồn của lớp \`CartService.java\` xử lý tính năng thêm sản phẩm vào giỏ hàng (\`addToCart\`). Đoạn mã này hiện đang chứa một số lỗ hổng logic nghiêm trọng liên quan đến kiểm soát dữ liệu đầu vào và quản lý hàng tồn kho từ \`ProductRepository\`.

Mục tiêu: Hãy phân tích đoạn code trên và thực hiện đồng thời 2 tác vụ sau bằng tiếng Việt:

1\. Chỉ ra chi tiết các lỗ hổng logic, kịch bản lỗi (Edge Cases) hoặc rủi ro hệ thống mà đoạn code hiện tại chưa xử lý (Tập trung vào tính hợp lệ của số lượng \`quantity\`, số lượng tồn kho \`inventory/stock\` của sản phẩm).

2\. Viết lại một danh sách "Quy tắc Nghiệp vụ (Business Rules)" chuẩn hóa theo định dạng SRS (Software Requirements Specification). Danh sách này phải bao gồm các quy tắc kiểm tra nghiêm ngặt để làm căn cứ (Spec) cho đội ngũ Developer thực hiện bản vá code (Code Patch).

Yêu cầu định dạng: Trình bày rõ ràng theo 2 phần:

\- Phần 1: Phân tích lỗ hổng logic trong mã nguồn hiện tại (gạch đầu dòng kèm giải thích rủi ro).

\- Phần 2: Danh sách Quy tắc nghiệp vụ (Business Rules) chuẩn SRS.

**2\. Kết Quả Đầu Ra Từ AI** 

## PHẦN 1: PHÂN TÍCH LỖ HỔNG LOGIC TRONG MÃ NGUỒN HIỆN TẠI

* Lỗ hổng 1: Không validate số lượng đầu vào (quantity âm hoặc bằng 0\)  
  * *Rủi ro:* Tham số quantity nhận vào là kiểu int thô mà không có kiểm tra tính hợp lệ (quantity \<= 0). Kẻ xấu có thể gửi request với quantity \= \-5 hoặc quantity \= \-100.  
  * *Hệ quả:* Khi sản phẩm đã có trong giỏ hàng, phép tính item.getQuantity() \+ quantity sẽ biến thành phép trừ. Người dùng có thể giảm số lượng giỏ hàng xuống số âm hoặc tận dụng điều này để bypass các cổng thanh toán/giảm tổng giá trị đơn hàng một cách bất hợp pháp.  
* Lỗ hổng 2: Hoàn toàn bỏ qua kiểm tra số lượng tồn kho (Stock/Inventory)  
  * *Rủi ro:* Hệ thống lấy đối tượng Product từ DB nhưng không hề so sánh tham số quantity yêu cầu với số lượng hàng còn lại trong kho của sản phẩm đó (product.getStock()).  
  * *Hệ quả:* Người dùng có thể thêm vào giỏ hàng 1.000 sản phẩm trong khi kho chỉ còn 2 sản phẩm. Điều này dẫn đến lỗi nghiêm trọng ở luồng Thanh toán (Checkout) hoặc tệ hơn là gây ra tình trạng "bán lố" (Over-selling) nếu luồng sau đó cũng lỏng lẻo.  
* Lỗ hổng 3: Lỗi cộng dồn vượt ngưỡng tồn kho tối đa  
  * *Rủi ro:* Trong nhánh if (item \!= null), hệ thống thực hiện cộng dồn: item.setQuantity(item.getQuantity() \+ quantity). Ngay cả khi quantity đầu vào ở mỗi request là dương và nhỏ hơn kho, việc bấm "Thêm vào giỏ hàng" nhiều lần liên tiếp sẽ đẩy tổng số lượng của item đó vượt quá số lượng tồn kho thực tế của sản phẩm.  
* Lỗ hổng 4: Rủi ro tranh chấp dữ liệu đồng thời (Race Condition)  
  * *Rủi ro:* Phương thức không sử dụng bất kỳ cơ chế khóa (Locking) nào. Nếu một sản phẩm hot sắp hết hàng (còn 1 item trong kho) và có 2 request luồng khác nhau cùng chạy song song cho cùng 1 user (hoặc nhiều user khác nhau kiểm tra kho trước khi mua), hệ thống sẽ đọc ra trạng thái kho cũ và cho phép cả 2 thêm vào giỏ hàng thành công.  
* Lỗ hổng 5: Thiếu kiểm tra trạng thái hoạt động của sản phẩm  
  * *Rủi ro:* Chỉ kiểm tra sản phẩm có tồn tại (orElseThrow) chứ chưa kiểm tra sản phẩm đó có đang bị ẩn, ngừng bán, hay hết hạn hay không (ví dụ thuộc tính product.isActive()).

## PHẦN 2: DANH SÁCH QUY TẮC NGHIỆP VỤ (BUSINESS RULES) CHUẨN SRS

Để đội ngũ Developer thực hiện bản vá mã nguồn (Code Patch), hệ thống bắt buộc phải tuân thủ nghiêm ngặt các Quy tắc nghiệp vụ (Business Rules \- BR) mã hóa dưới đây:

### BR-CART-01: Kiểm tra tính hợp lệ của số lượng yêu cầu (Input Validation)

* Mô tả: Số lượng sản phẩm yêu cầu thêm vào giỏ hàng (quantity) phải là một số nguyên dương.  
* Điều kiện kiểm tra: quantity \> 0.  
* Hành vi hệ thống: Nếu quantity \<= 0, hệ thống ngay lập tức dừng xử lý, không truy cập sâu vào DB nghiệp vụ và ném ra ngoại lệ InvalidParameterException (Phản hồi phía API: HTTP 400 Bad Request).

### BR-CART-02: Kiểm tra trạng thái khả dụng của Sản phẩm (Product Availability)

* Mô tả: Chỉ cho phép thêm vào giỏ hàng các sản phẩm đang ở trạng thái kích hoạt mở bán.  
* Điều kiện kiểm tra: product.getStatus() \== ProductStatus.ACTIVE (hoặc product.getIsActive() \== true).  
* Hành vi hệ thống: Nếu sản phẩm không active, ném ra ngoại lệ ProductNotAvailableException (Phản hồi phía API: HTTP 410 Gone hoặc HTTP 400 Bad Request).

### BR-CART-03: Kiểm tra giới hạn Tồn kho khả dụng (Inventory Constraint)

* Mô tả: Tổng số lượng của một sản phẩm trong giỏ hàng sau khi tăng thêm không được phép vượt quá số lượng hàng tồn kho hiện tại của sản phẩm đó.  
* Công thức xác định tổng lượng mới ($Q\_{new}$):  
  * Trường hợp sản phẩm chưa có trong giỏ:  
    $$Q\_{new} \= quantity$$  
  * Trường hợp sản phẩm đã có trong giỏ:  
    $$Q\_{new} \= Q\_{current\\\_in\\\_cart} \+ quantity$$  
* Điều kiện kiểm tra:  
  $$Q\_{new} \\le Q\_{product\\\_inventory}$$  
* Hành vi hệ thống: Nếu $Q\_{new} \> Q\_{product\\\_inventory}$, hệ thống từ chối cập nhật giỏ hàng và ném ra ngoại lệ InsufficientStockException (Phản hồi phía API: HTTP 409 Conflict kèm thông tin số lượng tối đa có thể mua còn lại).

### BR-CART-04: Giới hạn số lượng tối đa trên một sản phẩm (Max Quantity Per Item)

* Mô tả: Để tránh hành vi đầu cơ hoặc phá hoại hệ thống (DoS tài nguyên), hệ thống quy định một tài khoản chỉ được phép có tối đa 50 đơn vị (units) của cùng một mã sản phẩm trong giỏ hàng tại một thời điểm.  
* Điều kiện kiểm tra:  
  $$Q\_{new} \\le 50$$  
* Hành vi hệ thống: Nếu vượt quá, ném ra ngoại lệ CartItemLimitExceededException (Phản hồi phía API: HTTP 400 Bad Request).

### BR-CART-05: Kiểm soát xử lý đồng thời (Concurrency Control)

* Mô tả: Đảm bảo dữ liệu tồn kho được kiểm tra là chính xác và không bị sai lệch khi có nhiều luồng cùng truy cập.  
* Giải pháp kỹ thuật yêu cầu: Developer phải áp dụng giải pháp Khóa bi quan (Pessimistic Locking \- SELECT FOR UPDATE) khi đọc thông tin sản phẩm từ ProductRepository, hoặc sử dụng Distributed Lock (Redis Redlock) nếu hệ thống chạy trên kiến trúc Microservices để cô lập tiến trình kiểm tra kho và cập nhật giỏ hàng.

