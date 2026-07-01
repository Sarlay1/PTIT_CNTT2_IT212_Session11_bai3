# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích vì sao Prompt cũ thất bại

**Prompt cũ:**

> "Tìm lỗi và sửa code giúp tôi."

### Lý do thất bại

Prompt trên không cung cấp **ngữ cảnh nghiệp vụ (Business Context)** nên AI chỉ có thể phân tích dựa trên cú pháp và cấu trúc của mã nguồn. Trong trường hợp này:

* AI không biết quy tắc nghiệp vụ quy định **đơn hàng từ 500.000 VNĐ trở lên (>=) mới được miễn phí vận chuyển**.
* Điều kiện `order.getTotalAmount() > 500000` vẫn là cú pháp hợp lệ và không gây lỗi biên dịch.
* AI thường ưu tiên phát hiện các vấn đề về Clean Code như:

    * rút gọn `if-else`;
    * thay bằng toán tử ba ngôi (`?:`);
    * tối ưu cú pháp;
    * cải thiện khả năng đọc.
* Vì thiếu Business Rule nên AI không có cơ sở để kết luận toán tử `>` là sai và cần thay bằng `>=`.

### Kết luận

Lỗi trong ví dụ là **lỗi logic nghiệp vụ (Business Logic Bug)** chứ không phải lỗi cú pháp. Nếu không cung cấp ngữ cảnh và quy tắc nghiệp vụ, AI rất khó phát hiện vì đoạn mã vẫn hợp lệ về mặt kỹ thuật.

---

# 2. Prompt nâng cao

````text
Đóng vai một Senior Java Developer kiêm Software Architect có kinh nghiệm review code cho các hệ thống E-commerce.

Nhiệm vụ:
Đọc đoạn mã Java dưới đây, đối chiếu với Business Rule và xác định xem có tồn tại lỗi logic nghiệp vụ hay không. Sau đó Refactor đoạn mã theo tiêu chuẩn Clean Code.

Ngữ cảnh:
Đây là chức năng kiểm tra điều kiện miễn phí vận chuyển (Freeship) của hệ thống TechShop trước khi khách hàng thanh toán.

Business Rule:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ phải tính phí vận chuyển.
- Ưu tiên tính đúng nghiệp vụ trước khi tối ưu mã nguồn.

Ràng buộc:
- Phải kiểm tra xem toán tử so sánh hiện tại có đúng với Business Rule hay không.
- Nếu phát hiện sai phải giải thích nguyên nhân.
- Sau khi sửa, Refactor loại bỏ các khối if-else không cần thiết.
- Giữ nguyên tên phương thức.
- Không thay đổi nghiệp vụ ngoài yêu cầu.
- Giải thích ngắn gọn các thay đổi đã thực hiện.

Định dạng đầu ra:
1. Chỉ ra lỗi logic nghiệp vụ (nếu có).
2. Giải thích nguyên nhân.
3. Trả về đoạn mã Java đã Refactor trong một Java code block duy nhất.

Đây là đoạn code cần phân tích:

```java
public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```
````

---

# 3. Kết quả Refactor của AI

### Phát hiện lỗi

* Business Rule yêu cầu **đơn hàng từ 500.000 VNĐ trở lên** được miễn phí vận chuyển.
* Mã nguồn hiện tại sử dụng:

```java
order.getTotalAmount() > 500000
```

Điều này khiến các đơn hàng có giá trị **chính xác bằng 500.000 VNĐ** không được miễn phí vận chuyển, trái với yêu cầu nghiệp vụ.

### Mã nguồn sau khi Refactor

```java
public boolean isFreeShip(Order order) {
    return order.getTotalAmount() >= 500000;
}
```

### Giải thích thay đổi

* Thay toán tử `>` bằng `>=` để đáp ứng đúng Business Rule.
* Loại bỏ khối `if-else` dư thừa và trả về trực tiếp kết quả biểu thức điều kiện.
* Mã nguồn ngắn gọn, dễ đọc, đúng chuẩn Clean Code và vẫn giữ nguyên nghiệp vụ của hệ thống.

---

