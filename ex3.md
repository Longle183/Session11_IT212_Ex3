# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích vì sao Prompt cũ thất bại

Prompt cũ:

> **"Tìm lỗi và sửa code giúp tôi."**

### Lý do thất bại

* Prompt không cung cấp **Business Rule** của hệ thống.
* AI chỉ nhìn thấy đoạn mã hợp lệ về mặt cú pháp nên khó nhận biết đây là lỗi nghiệp vụ.
* Điều kiện `>` và `>=` đều đúng về cú pháp, vì vậy AI thường ưu tiên các tối ưu hình thức như:

  * Rút gọn `if-else`.
  * Đổi sang toán tử ba ngôi.
  * Đổi tên biến.
* AI không có cơ sở để biết rằng **đơn hàng đúng 500.000 VNĐ cũng phải được miễn phí vận chuyển**.
* Khi thiếu ngữ cảnh, AI dễ bỏ sót các lỗi logic ẩn (Business Logic Bugs) mặc dù code vẫn biên dịch và chạy bình thường.

---

# 2. Prompt nâng cao

````text id="ydu4vc"
Bạn hãy đóng vai trò là một Senior Java Developer kiêm Software Reviewer.

Mục tiêu:
Phân tích đoạn mã Java dưới đây, đối chiếu với Business Rule và tìm các lỗi logic nghiệp vụ. Sau đó refactor mã nguồn theo chuẩn Clean Code.

Ngữ cảnh:
Đây là hàm kiểm tra điều kiện miễn phí vận chuyển (Free Shipping) của hệ thống TechShop.

Business Rule:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ phải trả phí vận chuyển.

Đoạn code hiện tại:

```java
public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

Yêu cầu:

1. Đối chiếu code với Business Rule.
2. Chỉ rõ lỗi logic nếu có.
3. Giải thích nguyên nhân gây lỗi nghiệp vụ.
4. Refactor toàn bộ hàm theo chuẩn Clean Code.
5. Loại bỏ if-else dư thừa.
6. Không thay đổi nghiệp vụ ngoài việc sửa lỗi.
7. Trả về:
   - Phân tích lỗi.
   - Mã nguồn Java đã refactor.
````

---

# 3. Kết quả Refactor của AI

```java id="gfw6xq"
public class ShippingService {

    /**
     * Kiểm tra đơn hàng có đủ điều kiện miễn phí vận chuyển hay không.
     *
     * Business Rule:
     * Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên sẽ được miễn phí vận chuyển.
     *
     * @param order Đơn hàng cần kiểm tra.
     * @return true nếu được miễn phí vận chuyển, ngược lại false.
     */
    public boolean isFreeShip(Order order) {
        if (order == null) {
            throw new IllegalArgumentException("Order must not be null");
        }

        return order.getTotalAmount() >= 500000;
    }
}
```

### Phân tích lỗi được AI chỉ ra

* Điều kiện trong mã nguồn cũ sử dụng toán tử `>` thay vì `>=`.
* Theo Business Rule, đơn hàng có giá trị **500.000 VNĐ** cũng phải được miễn phí vận chuyển.
* Với điều kiện `>`, các đơn hàng đúng **500.000 VNĐ** vẫn bị tính phí vận chuyển, gây sai lệch nghiệp vụ.
* Hàm cũ sử dụng `if-else` để trả về `true/false`, trong khi có thể trả về trực tiếp biểu thức điều kiện giúp mã nguồn ngắn gọn, rõ ràng và tuân thủ Clean Code.
