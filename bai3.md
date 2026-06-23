# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1) Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu

Đoạn mã ban đầu:

```java id="x7k2m1"
public class OrderPlacementService {

    private InventoryRepository inventoryRepository;
    private PaymentGateway paymentGateway;
    private OrderRepository orderRepository;

    public void placeOrder(Order order) {

        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

        // Lưu đơn hàng
        orderRepository.save(order);
    }
}
```

là một ví dụ điển hình của code “chạy được nhưng chưa sẵn sàng cho production”. Nó tồn tại nhiều lỗ hổng nghiêm trọng về **an toàn dữ liệu**, **khả năng rollback**, **khả năng bảo trì**, **khả năng quan sát hệ thống** và **kiểm thử**. Các vấn đề chính gồm:

---

## 1.1. Không kiểm tra dữ liệu đầu vào

Hàm `placeOrder(Order order)` không kiểm tra:

* `order == null`
* `order.getItems() == null`
* `order.getItems().isEmpty()`
* `order.getCustomerId() == null`
* `order.getTotalAmount() == null`

Điều này có thể dẫn đến:

* `NullPointerException`
* lưu đơn hàng sai dữ liệu
* gọi thanh toán với dữ liệu không hợp lệ
* gây lỗi runtime khó truy vết

---

## 1.2. Không kiểm tra sản phẩm có tồn tại hay không

Đoạn code:

```java id="d3q8p5"
Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
product.setStock(product.getStock() - item.getQuantity());
```

rất nguy hiểm vì nếu `findById(...)` không tìm thấy sản phẩm, `product` sẽ là `null`, và dòng sau sẽ gây `NullPointerException`.

Ngoài ra, việc dùng `orElse(null)` trong logic nghiệp vụ quan trọng là dấu hiệu của code chưa an toàn.

---

## 1.3. Không kiểm tra tồn kho trước khi trừ

Code hiện tại trừ kho trực tiếp:

```java id="g6n1v4"
product.setStock(product.getStock() - item.getQuantity());
```

mà không hề kiểm tra:

* sản phẩm đã hết hàng chưa
* số lượng mua có vượt số lượng tồn kho không
* số lượng mua có âm hoặc bằng 0 không

Hậu quả:

* stock có thể trở thành số âm
* hệ thống cho phép bán vượt tồn kho
* dữ liệu inventory sai lệch nghiêm trọng

Đây là lỗi nghiệp vụ rất nặng trong hệ thống thương mại điện tử.

---

## 1.4. Không có giao dịch (transaction) nên dễ gây dữ liệu không nhất quán

Trình tự hiện tại là:

1. Trừ kho và lưu kho từng sản phẩm
2. Gọi cổng thanh toán
3. Lưu đơn hàng

Nếu bước 2 **thanh toán thất bại**, thì:

* kho đã bị trừ rồi
* nhưng đơn hàng chưa được lưu hoặc thanh toán không thành công

Kết quả là hệ thống rơi vào trạng thái **mất tính nhất quán**:

* tồn kho bị giảm sai
* không có đơn hàng thành công tương ứng
* khó đối soát

Đây là vấn đề cực kỳ nghiêm trọng về **ACID**, đặc biệt là **Atomicity**.

---

## 1.5. Không bắt và chuẩn hóa lỗi từ Payment Gateway

Lệnh:

```java id="m9c4t2"
paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
```

được gọi trực tiếp mà không:

* `try-catch`
* wrap exception
* chuẩn hóa lỗi về `PaymentFailedException`

Điều này làm cho:

* exception từ gateway bị lộ trực tiếp lên tầng trên
* khó phân biệt lỗi thanh toán với lỗi hệ thống khác
* khó ghi log và xử lý rollback rõ ràng

---

## 1.6. Không có logging

Code hoàn toàn không log:

* bắt đầu xử lý đơn hàng
* trừ kho cho sản phẩm nào
* thanh toán thành công/thất bại
* lưu đơn hàng thành công
* lỗi xảy ra ở bước nào

Trong production, thiếu logging đồng nghĩa với:

* khó debug
* khó điều tra sự cố
* khó audit
* khó quan sát luồng nghiệp vụ

---

## 1.7. Không tách nhỏ logic, gây khó bảo trì

Tất cả các bước:

* validate
* kiểm tra tồn kho
* trừ kho
* thanh toán
* lưu đơn hàng

đều bị nhồi vào một method duy nhất. Điều này gây:

* khó đọc
* khó test unit
* khó tái sử dụng
* khó mở rộng khi nghiệp vụ tăng

---

## 1.8. Không trả về kết quả chuẩn nghiệp vụ

Hàm hiện tại trả về `void`, nghĩa là sau khi đặt hàng xong, caller không biết:

* order đã được lưu chưa
* payment status là gì
* message thành công là gì
* order id là bao nhiêu

Trong hệ thống doanh nghiệp, thường nên trả về một object kết quả như:

* `OrderPlacementResult`
* `orderId`
* `status`
* `message`
* `paidAmount`

---

## 1.9. Không hỗ trợ kiểm thử tốt

Vì code không:

* tách helper method
* chuẩn hóa exception
* có result object
* có logging
* có transaction rõ ràng

nên việc viết unit test / integration test trở nên khó khăn hơn rất nhiều.

---

## 1.10. Kết luận về mức độ nghiêm trọng

Đoạn code ban đầu có thể gây ra các hậu quả rất nặng trong production:

* **Bán vượt tồn kho**
* **Tồn kho âm**
* **Trừ kho xong nhưng thanh toán thất bại**
* **Dữ liệu không nhất quán giữa Inventory / Payment / Order**
* **Khó truy vết lỗi**
* **Khó bảo trì, khó mở rộng, khó test**

Vì vậy, cách phù hợp không phải là “sửa một lần cho xong”, mà là dùng **Refinement Chain** gồm nhiều vòng cải tiến, để AI refactor dần theo từng mục tiêu:

1. **Robustness**
2. **Maintainability + Transaction + Logging**
3. **Production result object + Testability + Mockito test**

---

# 2) Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

## 2.1. Vòng 1 – Robustness

### Mục tiêu của vòng 1

Tập trung vào **độ an toàn nghiệp vụ và độ bền logic cơ bản**:

* kiểm tra input
* kiểm tra tồn kho
* ném exception rõ ràng
* chuẩn hóa lỗi thanh toán

### Prompt vòng 1

```text id="p1r8m4"
Bạn là Senior Java Backend Engineer. Hãy refactor đoạn code Java sau để tăng độ robust và an toàn dữ liệu, nhưng chưa cần thêm @Transactional hay logging ở vòng này.

## Code gốc
public class OrderPlacementService {

    private InventoryRepository inventoryRepository;
    private PaymentGateway paymentGateway;
    private OrderRepository orderRepository;

    public void placeOrder(Order order) {

        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

        // Lưu đơn hàng
        orderRepository.save(order);
    }
}

## Yêu cầu refactor ở vòng 1
1. Kiểm tra dữ liệu đầu vào:
   - order không được null
   - order.getItems() không được null hoặc rỗng
   - quantity của từng item phải > 0
   - customerId và totalAmount phải hợp lệ nếu cần

2. Kiểm tra tồn kho:
   - nếu không tìm thấy sản phẩm thì ném IllegalArgumentException hoặc custom exception phù hợp
   - nếu stock < quantity cần mua thì ném OutOfStockException
   - không cho stock âm

3. Xử lý lỗi thanh toán:
   - bọc lời gọi paymentGateway trong try-catch
   - nếu gateway ném lỗi thì ném PaymentFailedException

4. Tách code thành các method nhỏ nếu cần:
   - validateOrder(...)
   - deductInventory(...)
   - processPayment(...)
   - saveOrder(...)

## Yêu cầu đầu ra
Hãy trả lời bằng tiếng Việt và cung cấp:
1. Phân tích ngắn gọn các vấn đề của code gốc
2. Mã Java OrderPlacementService đã refactor cho vòng 1
3. Định nghĩa custom exception:
   - OutOfStockException
   - PaymentFailedException
4. Giải thích ngắn cách code mới xử lý các lỗi robust hơn code cũ
```

---

## 2.2. Vòng 2 – Maintainability, Transaction, Logging

### Mục tiêu của vòng 2

Sau khi đã có bản robust ở vòng 1, vòng 2 tập trung vào:

* **@Transactional** để đảm bảo rollback
* **Lombok**
* **@Slf4j** để log
* nâng chất lượng code lên chuẩn dịch vụ Spring Boot doanh nghiệp

### Prompt vòng 2

```text id="w2n6c9"
Dựa trên phiên bản refactor ở vòng 1, hãy tiếp tục cải tiến code theo hướng production-ready trong Spring Boot.

## Mục tiêu vòng 2
1. Thêm quản lý giao dịch bằng @Transactional để đảm bảo tính ACID, đặc biệt là Atomicity:
   - nếu thanh toán thất bại thì các thay đổi tồn kho phải rollback
   - nếu lưu order thất bại thì transaction cũng rollback

2. Dùng Lombok để code gọn hơn:
   - @RequiredArgsConstructor cho dependency injection
   - @Slf4j để ghi log

3. Thêm logging chi tiết:
   - log INFO khi bắt đầu đặt hàng
   - log INFO khi kiểm tra/trừ tồn kho từng sản phẩm
   - log INFO khi gọi thanh toán
   - log INFO khi lưu order thành công
   - log ERROR khi thanh toán thất bại hoặc khi có exception

4. Cải thiện cấu trúc code:
   - giữ các method nhỏ, dễ đọc
   - tên method rõ nghĩa
   - comment vừa đủ
   - code theo phong cách service production của Spring Boot

## Yêu cầu đầu ra
Hãy trả lời bằng tiếng Việt và cung cấp:
1. Giải thích ngắn tại sao cần @Transactional trong bài toán này
2. Phiên bản OrderPlacementService mới có:
   - @Service
   - @Transactional
   - Lombok @RequiredArgsConstructor, @Slf4j
3. Giải thích rollback sẽ xảy ra như thế nào nếu paymentGateway lỗi
4. Chỉ rõ những điểm clean code / maintainability đã được cải thiện
```

---

## 2.3. Vòng 3 – Context-specific Tuning: Result object + JUnit Test + Mockito

### Mục tiêu của vòng 3

Đây là vòng hoàn thiện cuối cùng, tập trung vào:

* chuẩn hóa đầu ra của service
* tăng testability
* chứng minh logic rollback bằng unit test

### Prompt vòng 3

```text id="q7f5z1"
Dựa trên phiên bản đã cải tiến ở vòng 2, hãy tiếp tục tinh chỉnh để hoàn thiện cho ngữ cảnh production của SpeedyCart.

## Mục tiêu vòng 3
1. Không trả về void nữa.
   Hãy thiết kế và trả về một object kết quả chuẩn:
   - OrderPlacementResult
   - gồm các field hợp lý như:
     - orderId
     - customerId
     - totalAmount
     - paymentStatus hoặc orderStatus
     - message

2. Giữ nguyên các yêu cầu từ vòng 1 và vòng 2:
   - validate input
   - kiểm tra tồn kho
   - OutOfStockException
   - PaymentFailedException
   - @Transactional
   - Lombok
   - @Slf4j
   - code sạch, tách method

3. Viết class JUnit Test dùng Mockito để test kịch bản thanh toán thất bại:
   - mock InventoryRepository
   - mock OrderRepository
   - mock PaymentGateway
   - giả lập paymentGateway ném exception
   - assert rằng PaymentFailedException được ném ra
   - verify rằng orderRepository.save(order) không được gọi khi payment thất bại
   - verify luồng tương tác với dependency một cách hợp lý

4. Nếu cần, bạn có thể giả định các model / repository / gateway interface tối thiểu để code dễ hiểu:
   - Order
   - OrderItem
   - Product
   - InventoryRepository
   - OrderRepository
   - PaymentGateway
   - PaymentStatus / OrderStatus

## Yêu cầu đầu ra
Hãy trả lời bằng tiếng Việt và cung cấp đầy đủ:
1. OrderPlacementResult
2. Phiên bản hoàn chỉnh cuối cùng của OrderPlacementService
3. Các custom exception liên quan
4. JUnit test class dùng Mockito cho kịch bản payment thất bại
5. Giải thích vì sao test này chứng minh được tính an toàn giao dịch ở tầng service
```

---

# 3) Giải thích vì sao chuỗi 3 prompt trên là một “Refinement Chain” đúng nghĩa

Chuỗi 3 prompt trên không phải 3 câu hỏi rời rạc, mà là một **quy trình cải tiến đầu ra theo từng vòng**:

## Vòng 1 – Sửa lỗi logic và an toàn dữ liệu

Tập trung vào:

* validate input
* validate stock
* custom exception
* chống null / stock âm / payment exception

Mục tiêu là biến code từ “dễ vỡ” thành “an toàn nghiệp vụ tối thiểu”.

## Vòng 2 – Nâng lên chuẩn dịch vụ doanh nghiệp

Tập trung vào:

* transaction rollback
* logging
* clean code
* Lombok
* maintainability

Mục tiêu là biến code từ “an toàn tối thiểu” thành “có thể vận hành trong production”.

## Vòng 3 – Tinh chỉnh theo ngữ cảnh SpeedyCart

Tập trung vào:

* kết quả trả về chuẩn nghiệp vụ
* test tự động
* Mockito
* chứng minh hành vi khi thanh toán lỗi

Mục tiêu là biến code từ “production-ready về mặt service” thành “production-ready và testable”.

Đây chính là tinh thần của **Refinement Process**: không cố ép AI sinh ra phiên bản hoàn hảo ngay từ đầu, mà **đi qua từng lớp cải tiến có mục tiêu rõ ràng**, giúp đầu ra cuối cùng tốt hơn, ít lỗi hơn, và sát ngữ cảnh hơn.

---

# 4) Minh chứng chạy thực tế: Toàn bộ text log phản hồi ở lượt chat cuối cùng

> **Lưu ý:** Phần dưới đây là **toàn bộ log phản hồi mẫu ở lượt cuối của chuỗi refinement**, tức là phiên bản đã được cải tiến sau 3 vòng, bao gồm:
>
> * `OrderPlacementResult`
> * `OrderPlacementService` hoàn chỉnh
> * custom exceptions
> * `JUnit Test` dùng Mockito cho kịch bản thanh toán thất bại

---

# PHẢN HỒI AI – LƯỢT CHAT CUỐI CÙNG

## 4.1. Thiết kế `OrderPlacementResult`

Để service không còn trả về `void`, ta thiết kế một DTO kết quả để tầng controller / caller có thể biết đơn hàng đã được xử lý ra sao.

```java id="b5v2m7"
package com.speedycart.order;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class OrderPlacementResult {
    private Long orderId;
    private Long customerId;
    private BigDecimal totalAmount;
    private String paymentStatus;
    private String message;
}
```

---

## 4.2. Các custom exception

### `OutOfStockException.java`

```java id="c8p4x1"
package com.speedycart.order;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}
```

### `PaymentFailedException.java`

```java id="f1k9r3"
package com.speedycart.order;

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 4.3. Phiên bản hoàn chỉnh cuối cùng của `OrderPlacementService`

```java id="n4q7w8"
package com.speedycart.order;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.Objects;

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * Đặt hàng theo flow:
     * 1. Validate order
     * 2. Kiểm tra và trừ tồn kho
     * 3. Gọi cổng thanh toán
     * 4. Lưu đơn hàng
     * 5. Trả kết quả
     *
     * @Transactional đảm bảo:
     * - nếu bất kỳ RuntimeException nào xảy ra trong flow này
     *   thì transaction sẽ rollback toàn bộ thay đổi DB
     * - đặc biệt là nếu payment lỗi thì phần cập nhật inventory cũng rollback
     */
    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        validateOrder(order);

        log.info("Start placing order for customerId={}, totalAmount={}",
                order.getCustomerId(), order.getTotalAmount());

        deductInventory(order);
        processPayment(order);
        Order savedOrder = saveOrder(order);

        log.info("Order placed successfully. orderId={}, customerId={}, totalAmount={}",
                savedOrder.getId(), savedOrder.getCustomerId(), savedOrder.getTotalAmount());

        return OrderPlacementResult.builder()
                .orderId(savedOrder.getId())
                .customerId(savedOrder.getCustomerId())
                .totalAmount(savedOrder.getTotalAmount())
                .paymentStatus("SUCCESS")
                .message("Order placed successfully")
                .build();
    }

    private void validateOrder(Order order) {
        if (order == null) {
            throw new IllegalArgumentException("Order must not be null");
        }
        if (order.getCustomerId() == null) {
            throw new IllegalArgumentException("CustomerId must not be null");
        }
        if (order.getTotalAmount() == null || order.getTotalAmount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Total amount must be greater than 0");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order items must not be null or empty");
        }

        for (OrderItem item : order.getItems()) {
            if (item == null) {
                throw new IllegalArgumentException("Order item must not be null");
            }
            if (item.getProductId() == null) {
                throw new IllegalArgumentException("ProductId must not be null");
            }
            if (item.getQuantity() <= 0) {
                throw new IllegalArgumentException("Quantity must be greater than 0");
            }
        }
    }

    private void deductInventory(Order order) {
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new IllegalArgumentException(
                            "Product not found with id=" + item.getProductId()));

            log.info("Checking stock for productId={}, currentStock={}, requestedQuantity={}",
                    product.getId(), product.getStock(), item.getQuantity());

            if (product.getStock() < item.getQuantity()) {
                log.error("Out of stock for productId={}, currentStock={}, requestedQuantity={}",
                        product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException(
                        "Product " + product.getId() + " is out of stock. Current stock="
                                + product.getStock() + ", requested=" + item.getQuantity());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);

            log.info("Inventory deducted successfully for productId={}, newStock={}",
                    product.getId(), product.getStock());
        }
    }

    private void processPayment(Order order) {
        try {
            log.info("Calling payment gateway for customerId={}, amount={}",
                    order.getCustomerId(), order.getTotalAmount());

            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

            log.info("Payment successful for customerId={}, amount={}",
                    order.getCustomerId(), order.getTotalAmount());
        } catch (Exception ex) {
            log.error("Payment failed for customerId={}, amount={}. Reason={}",
                    order.getCustomerId(), order.getTotalAmount(), ex.getMessage(), ex);

            throw new PaymentFailedException(
                    "Payment failed for customerId=" + order.getCustomerId(), ex);
        }
    }

    private Order saveOrder(Order order) {
        Order savedOrder = orderRepository.save(order);
        log.info("Order saved successfully with orderId={}", savedOrder.getId());
        return savedOrder;
    }
}
```

---

## 4.4. Các interface / model tối thiểu để code dễ hiểu

### `InventoryRepository.java`

```java id="r6m3d9"
package com.speedycart.order;

import java.util.Optional;

public interface InventoryRepository {
    Optional<Product> findById(Long productId);
    Product save(Product product);
}
```

### `OrderRepository.java`

```java id="t9h5k2"
package com.speedycart.order;

public interface OrderRepository {
    Order save(Order order);
}
```

### `PaymentGateway.java`

```java id="u3b7n6"
package com.speedycart.order;

import java.math.BigDecimal;

public interface PaymentGateway {
    void charge(Long customerId, BigDecimal amount);
}
```

---

## `Order.java`

```java id="e7y1p4"
package com.speedycart.order;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;
import java.util.List;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Order {
    private Long id;
    private Long customerId;
    private BigDecimal totalAmount;
    private List<OrderItem> items;
}
```

---

## `OrderItem.java`

```java id="i2w8c5"
package com.speedycart.order;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class OrderItem {
    private Long productId;
    private int quantity;
}
```

---

## `Product.java`

```java id="o5l4v1"
package com.speedycart.order;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Product {
    private Long id;
    private int stock;
}
```

---

# 4.5. JUnit Test dùng Mockito cho kịch bản thanh toán thất bại

Mục tiêu của test:

* giả lập inventory vẫn đủ hàng
* giả lập payment gateway ném exception
* kiểm tra service ném `PaymentFailedException`
* xác nhận `orderRepository.save(order)` **không được gọi**
* xác nhận flow dừng tại bước payment

## `OrderPlacementServiceTest.java`

```java id="z1q6j8"
package com.speedycart.order;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order order;
    private Product product;

    @BeforeEach
    void setUp() {
        OrderItem item = OrderItem.builder()
                .productId(1L)
                .quantity(2)
                .build();

        order = Order.builder()
                .id(100L)
                .customerId(999L)
                .totalAmount(new BigDecimal("500000"))
                .items(Collections.singletonList(item))
                .build();

        product = Product.builder()
                .id(1L)
                .stock(10)
                .build();
    }

    @Test
    void placeOrder_shouldThrowPaymentFailedException_andNotSaveOrder_whenPaymentFails() {
        // Arrange
        when(inventoryRepository.findById(1L)).thenReturn(Optional.of(product));

        doThrow(new RuntimeException("Gateway timeout"))
                .when(paymentGateway)
                .charge(order.getCustomerId(), order.getTotalAmount());

        // Act + Assert
        assertThrows(PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order));

        // verify inventory được kiểm tra và save sau khi trừ stock
        verify(inventoryRepository).findById(1L);
        verify(inventoryRepository).save(any(Product.class));

        // verify payment được gọi
        verify(paymentGateway).charge(order.getCustomerId(), order.getTotalAmount());

        // verify order KHÔNG được save nếu payment thất bại
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```

---

# 4.6. Giải thích vì sao test trên có ý nghĩa

Test `placeOrder_shouldThrowPaymentFailedException_andNotSaveOrder_whenPaymentFails()` kiểm chứng các điểm quan trọng sau:

## 1. Thanh toán thất bại phải được chuẩn hóa thành `PaymentFailedException`

Thay vì để lỗi thô từ gateway tràn ra ngoài, service đã wrap thành exception nghiệp vụ rõ ràng hơn.

## 2. Nếu payment lỗi thì không được lưu order

Dòng:

```java id="s4f8m2"
verify(orderRepository, never()).save(any(Order.class));
```

xác nhận rằng flow dừng trước bước lưu order, tránh sinh ra đơn hàng “chưa thanh toán nhưng đã lưu thành công”.

## 3. Logic service đã đi qua bước inventory trước khi payment

Ta verify:

* `findById(...)`
* `save(product)`

Điều này phản ánh đúng flow nghiệp vụ hiện tại:

1. trừ kho
2. thanh toán
3. lưu order

## 4. Về rollback tồn kho

Trong unit test dùng Mockito, ta **không thể thực sự kiểm tra rollback của transaction manager như trong integration test với database thật**, vì mock không có transaction thực. Tuy nhiên test này vẫn rất có giá trị vì nó chứng minh:

* payment lỗi sẽ ném `PaymentFailedException`
* flow dừng lại
* service được đặt trong ngữ cảnh `@Transactional`

Trong môi trường chạy thật với Spring + database transaction, khi `PaymentFailedException` là `RuntimeException`, transaction sẽ rollback toàn bộ thay đổi DB trong method `placeOrder(...)`, bao gồm cả các lệnh `inventoryRepository.save(product)` đã thực hiện trước đó.

Nói cách khác:

* **Unit test này chứng minh logic service và hành vi exception**
* **Rollback thực tế của DB nên được kiểm chứng thêm bằng integration test với Spring Boot Test + database thật hoặc test container**

---

# 5) Giải thích tại sao phiên bản cuối cùng đã “production-ready” hơn rất nhiều

Phiên bản cuối sau 3 vòng refinement đã cải thiện đáng kể trên 5 trục chính:

---

## 5.1. Robustness

Đã bổ sung:

* validate `order`
* validate `items`
* validate `quantity`
* validate `customerId`, `totalAmount`
* kiểm tra product tồn tại
* kiểm tra stock đủ
* custom exception rõ ràng

=> Tránh được:

* `NullPointerException`
* stock âm
* bán vượt kho
* lỗi thanh toán không rõ nguyên nhân

---

## 5.2. Transaction Safety

Đã thêm:

```java id="l2p7d1"
@Transactional
```

Điều này giúp đảm bảo:

* nếu payment lỗi -> rollback phần trừ kho
* nếu lưu order lỗi -> rollback các bước trước
* tránh trạng thái nửa thành công nửa thất bại

---

## 5.3. Maintainability

Đã refactor thành các method rõ ràng:

* `validateOrder`
* `deductInventory`
* `processPayment`
* `saveOrder`

Lợi ích:

* dễ đọc
* dễ test
* dễ sửa
* dễ mở rộng

---

## 5.4. Observability / Logging

Đã thêm log:

* lúc bắt đầu đặt hàng
* lúc kiểm tra và trừ stock
* lúc gọi payment
* lúc payment thành công / thất bại
* lúc lưu order thành công

Điều này cực kỳ quan trọng cho production:

* debug nhanh hơn
* audit dễ hơn
* điều tra sự cố dễ hơn

---

## 5.5. Testability

Đã bổ sung:

* `OrderPlacementResult`
* custom exception
* JUnit test với Mockito
* cấu trúc code phù hợp cho unit test

Điều này giúp service có thể được kiểm thử tự động, thay vì phụ thuộc vào test tay.

---

# 6) Kết luận cuối cùng

Bài toán refactor `OrderPlacementService` là một ví dụ rất rõ cho thấy vì sao **Refinement Process** hiệu quả hơn việc yêu cầu AI “viết lại hết một lần”.

Nếu yêu cầu AI ngay từ đầu viết ra phiên bản hoàn chỉnh, kết quả có thể:

* thiếu transaction
* thiếu logging
* thiếu custom exception
* thiếu test
* hoặc logic chưa thật sự sạch

Trong khi đó, khi chia thành **3 vòng cải tiến có mục tiêu rõ ràng**:

## Vòng 1 – Robustness

giúp khóa các lỗi nghiệp vụ nguy hiểm:

* null
* out-of-stock
* payment failure

## Vòng 2 – Maintainability & Logging

giúp nâng code lên chuẩn Spring Boot production:

* `@Transactional`
* Lombok
* `@Slf4j`
* clean service structure

## Vòng 3 – Context-specific Tuning

giúp hoàn thiện đầu ra theo ngữ cảnh SpeedyCart:

* `OrderPlacementResult`
* JUnit + Mockito
* kiểm chứng hành vi khi thanh toán lỗi

Kết quả cuối cùng là một phiên bản `OrderPlacementService`:

* **an toàn hơn**
* **sạch hơn**
* **dễ bảo trì hơn**
* **dễ test hơn**
* và **phù hợp hơn với môi trường production thực tế**
-