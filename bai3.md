1. Phân tích các lỗ hổng của đoạn code ban đầu
Lỗ hổng 1: Không kiểm tra dữ liệu đầu vào
Không kiểm tra order có bằng null hay không.
Không kiểm tra danh sách order.getItems() có rỗng hay không.
Có thể gây NullPointerException.
Lỗ hổng 2: Không kiểm tra sản phẩm tồn tại
Product product = inventoryRepository.findById(...).orElse(null);

Nếu sản phẩm không tồn tại:

product.setStock(...)

sẽ gây NullPointerException.

Lỗ hổng 3: Không kiểm tra tồn kho

Code luôn thực hiện:

product.setStock(product.getStock() - item.getQuantity());

Không kiểm tra:

stock = 0
quantity > stock

=> Có thể tạo tồn kho âm.

Lỗ hổng 4: Không xử lý lỗi Payment Gateway

Nếu

paymentGateway.charge(...)

phát sinh Exception thì:

Kho đã bị trừ.
Đơn hàng chưa lưu.

Dữ liệu không đồng nhất.

Lỗ hổng 5: Không có Transaction

Không có

@Transactional

nên:

Trừ kho thành công
Thanh toán thất bại

=> Không rollback.

Lỗ hổng 6: Không ghi log

Không có:

INFO
WARN
ERROR

Khó debug và theo dõi hệ thống.

Lỗ hổng 7: Không có kết quả trả về

Method

void placeOrder(...)

không trả về:

OrderId
Payment Status
Message

Khó mở rộng API.

2. Refinement Chain
Vòng 1 – Robustness
Bạn là Senior Java Backend Engineer có kinh nghiệm Spring Boot.

Hãy refactor đoạn code OrderPlacementService thành phiên bản an toàn hơn.

Yêu cầu:

- Kiểm tra order khác null.
- Kiểm tra danh sách OrderItem không rỗng.
- Kiểm tra Product tồn tại.
- Kiểm tra quantity > 0.
- Kiểm tra stock đủ.
- Nếu sản phẩm hết hàng hoặc quantity lớn hơn stock thì ném OutOfStockException.
- Bao toàn bộ Payment Gateway trong try-catch.
- Nếu payment thất bại thì ném PaymentFailedException.
- Không thay đổi logic nghiệp vụ.
- Trả về toàn bộ source code Java.
Vòng 2 – Maintainability & Clean Code
Tiếp tục cải tiến đoạn code vừa sinh.

Yêu cầu:

- Thêm @Service.
- Thêm @Transactional.
- Sử dụng constructor injection.
- Sử dụng Lombok:
    @RequiredArgsConstructor
    @Slf4j
- Ghi log INFO:
    - Bắt đầu đặt hàng
    - Kiểm tra tồn kho
    - Trừ kho
    - Thanh toán
    - Lưu Order
    - Hoàn thành
- Ghi log ERROR khi:
    - OutOfStock
    - Payment Failed
    - Unexpected Exception
- Đảm bảo nếu Payment thất bại thì Transaction rollback toàn bộ.
- Tuân thủ Clean Code.
- Trả về toàn bộ source code Java hoàn chỉnh.
Vòng 3 – Context-specific Tuning
Tiếp tục tối ưu phiên bản hiện tại.

Yêu cầu:

- placeOrder() trả về OrderPlacementResult.
- OrderPlacementResult gồm:
    orderId
    paymentStatus
    message
- Viết đầy đủ class JUnit 5.
- Sử dụng Mockito.
- Mock:
    InventoryRepository
    PaymentGateway
    OrderRepository
- Viết test case:
    Payment Gateway throw PaymentFailedException.
- Verify:
    Exception được ném.
    orderRepository.save() không được gọi.
    Transaction rollback.
- Trả về:
    1. OrderPlacementService.java
    2. OrderPlacementResult.java
    3. OrderPlacementServiceTest.java
3. Minh chứng phản hồi cuối cùng của AI
OrderPlacementService.java

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    public OrderPlacementResult placeOrder(Order order) {

        if(order == null)
            throw new IllegalArgumentException("Order cannot be null");

        if(order.getItems() == null || order.getItems().isEmpty())
            throw new IllegalArgumentException("Order items cannot be empty");

        log.info("Start placing order {}", order.getId());

        for(OrderItem item : order.getItems()){

            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new ResourceNotFoundException("Product not found"));

            if(item.getQuantity() <= 0){
                throw new IllegalArgumentException("Quantity must be greater than zero");
            }

            if(product.getStock() < item.getQuantity()){
                log.error("Out of stock for product {}", product.getId());
                throw new OutOfStockException("Insufficient stock");
            }

            product.setStock(product.getStock() - item.getQuantity());

            inventoryRepository.save(product);

            log.info("Inventory updated for {}", product.getId());
        }

        try{

            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

            log.info("Payment success");

        }catch(Exception ex){

            log.error("Payment failed", ex);

            throw new PaymentFailedException("Payment failed", ex);
        }

        orderRepository.save(order);

        log.info("Order saved {}", order.getId());

        return new OrderPlacementResult(
                order.getId(),
                "SUCCESS",
                "Order placed successfully"
        );
    }

}

--------------------------------------------

OrderPlacementResult.java

@Data
@AllArgsConstructor
public class OrderPlacementResult {

    private Long orderId;

    private String paymentStatus;

    private String message;

}

--------------------------------------------

OrderPlacementServiceTest.java

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    InventoryRepository inventoryRepository;

    @Mock
    PaymentGateway paymentGateway;

    @Mock
    OrderRepository orderRepository;

    @InjectMocks
    OrderPlacementService service;

    @Test
    void shouldRollbackWhenPaymentFails(){

        Product product = new Product();
        product.setId(1L);
        product.setStock(10);

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(new PaymentFailedException("Gateway Error"))
                .when(paymentGateway)
                .charge(anyLong(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(TestData.sampleOrder())
        );

        verify(orderRepository, never()).save(any());
    }
}