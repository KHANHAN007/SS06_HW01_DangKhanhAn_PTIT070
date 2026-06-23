# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng

## What-if Scenario & Multiple Options

## 1. Phân tích bối cảnh

Trong hệ thống thương mại điện tử **SpeedyCart**, giỏ hàng là dữ liệu tạm thời nhưng có tần suất thay đổi rất cao. Mỗi lần người dùng thêm sản phẩm, xóa sản phẩm hoặc đổi số lượng, hệ thống đều phải đọc/ghi dữ liệu giỏ hàng. Nếu toàn bộ thao tác này đều ghi trực tiếp xuống SQL Database, hệ thống có thể bị tăng độ trễ, nghẽn kết nối database và giảm trải nghiệm người dùng.

Vì vậy, cần thiết kế một prompt đa chiều để AI không chỉ đề xuất một công nghệ duy nhất, mà phải phân tích nhiều lựa chọn, so sánh ưu nhược điểm, kiểm tra kịch bản lỗi Redis crash và đưa ra mã cấu hình triển khai an toàn trong Spring Boot.

## 2. Prompt tối ưu do em thiết kế

```text
Bạn là một System Architect có kinh nghiệm thiết kế hệ thống thương mại điện tử chịu tải cao.

Bối cảnh:
Tôi đang xây dựng chức năng Shopping Cart cho hệ thống SpeedyCart. Giỏ hàng tạm thời có tần suất đọc/ghi rất lớn khi người dùng thêm sản phẩm, xóa sản phẩm hoặc cập nhật số lượng. Việc ghi trực tiếp mọi thay đổi xuống SQL Database đang làm hệ thống bị nghẽn và tăng độ trễ.

Mục tiêu:
Hãy tư vấn giải pháp lưu trữ tối ưu cho dữ liệu giỏ hàng tạm thời.

Yêu cầu:
1. Đề xuất ít nhất 3 phương án công nghệ lưu trữ giỏ hàng:
   - SQL Database
   - In-memory Redis Cache
   - Client-side Session/Cookie
   - Có thể bổ sung phương án Hybrid nếu phù hợp.

2. Lập bảng so sánh các phương án theo tiêu chí:
   - Tốc độ đọc/ghi
   - Tính đồng nhất dữ liệu
   - Khả năng chịu lỗi hoặc mất mát dữ liệu
   - Độ phức tạp triển khai

3. Phân tích What-if Scenario:
   Nếu cụm Redis đột ngột crash hoặc mất nguồn điện thì giỏ hàng có bị mất không?
   Hãy đề xuất cách giảm rủi ro mất dữ liệu bằng:
   - Redis Persistence RDB
   - Redis Persistence AOF
   - Kết hợp Redis với fallback ghi tạm xuống SQL Database

4. Đề xuất kiến trúc phù hợp nhất cho SpeedyCart và giải thích lý do.

5. Cung cấp đoạn mã cấu hình RedisTemplate bằng Java Spring Boot an toàn, có serializer rõ ràng cho key và value.

Định dạng đầu ra:
- Bảng so sánh giải pháp.
- Phân tích kịch bản What-if.
- Kiến trúc đề xuất.
- Mã nguồn cấu hình RedisTemplate trong khối code markdown.
- Trình bày bằng tiếng Việt, ngắn gọn nhưng đủ ý.
```

## 3. Minh chứng chạy thực tế - Text log phản hồi AI

````markdown
## Phản hồi AI

### 1. Bảng so sánh các phương án lưu trữ giỏ hàng

| Phương án | Tốc độ đọc/ghi | Tính đồng nhất dữ liệu | Khả năng chịu lỗi/mất mát dữ liệu | Độ phức tạp triển khai |
|---|---|---|---|---|
| SQL Database | Trung bình, có thể chậm khi tần suất ghi cao | Cao vì dữ liệu được lưu bền vững | Tốt nếu có backup, replication | Trung bình |
| Redis In-memory Cache | Rất nhanh vì lưu trên RAM | Trung bình, cần đồng bộ với database nếu cần bền vững | Có rủi ro mất dữ liệu nếu không bật persistence | Trung bình |
| Client-side Session/Cookie | Nhanh, giảm tải server | Thấp, khó đồng bộ giữa nhiều thiết bị | Dễ mất hoặc bị sửa nếu không mã hóa/ký số | Thấp |
| Hybrid Redis + SQL | Nhanh nhờ Redis, an toàn hơn nhờ SQL fallback | Tốt hơn Redis đơn lẻ | Tốt nếu có persistence và fallback | Cao hơn |

### 2. Phân tích từng phương án

#### SQL Database

SQL Database phù hợp với dữ liệu quan trọng và cần lưu lâu dài, ví dụ đơn hàng đã thanh toán. Tuy nhiên, với giỏ hàng tạm thời, việc ghi liên tục vào SQL có thể làm tăng số lượng transaction và gây nghẽn database khi lượng người dùng lớn.

#### Redis In-memory Cache

Redis phù hợp với giỏ hàng vì có tốc độ đọc/ghi rất cao. Dữ liệu có thể được lưu theo key như:

```text
cart:{userId}
```

Mỗi giỏ hàng có thể đặt TTL, ví dụ 7 ngày, để tự động xóa nếu người dùng không quay lại.

#### Client-side Session/Cookie

Cách này giúp giảm tải cho server nhưng có nhiều hạn chế. Cookie có dung lượng nhỏ, dữ liệu có thể bị chỉnh sửa nếu không ký số hoặc mã hóa. Ngoài ra, giỏ hàng khó đồng bộ khi người dùng đăng nhập trên nhiều thiết bị.

#### Hybrid Redis + SQL

Đây là phương án cân bằng. Redis được dùng làm nơi đọc/ghi chính để đảm bảo tốc độ. SQL được dùng làm nơi lưu dự phòng hoặc đồng bộ định kỳ để hạn chế mất dữ liệu khi Redis gặp sự cố.

### 3. What-if Scenario: Redis crash hoặc mất nguồn điện

Nếu Redis chỉ lưu dữ liệu trong RAM và không bật persistence, khi Redis crash hoặc mất nguồn điện, dữ liệu giỏ hàng có thể bị mất. Điều này khiến khách hàng quay lại website và thấy giỏ hàng trống, gây trải nghiệm rất tệ.

Để giảm rủi ro, có thể áp dụng các cơ chế sau:

#### Redis RDB

RDB tạo snapshot dữ liệu theo chu kỳ.

Ưu điểm:
- File backup gọn.
- Khôi phục nhanh.

Nhược điểm:
- Có thể mất dữ liệu phát sinh sau snapshot cuối cùng.

#### Redis AOF

AOF ghi lại các lệnh ghi dữ liệu vào file log.

Ưu điểm:
- Giảm khả năng mất dữ liệu hơn RDB.
- Có thể cấu hình ghi mỗi giây.

Nhược điểm:
- File log lớn hơn.
- Có thể ảnh hưởng hiệu năng ghi.

#### Kết hợp RDB + AOF

Trong hệ thống cần an toàn hơn, có thể bật cả RDB và AOF để cân bằng giữa tốc độ khôi phục và độ bền dữ liệu.

#### Fallback ghi tạm xuống SQL

Khi Redis không khả dụng, Cart Service có thể fallback ghi giỏ hàng xuống SQL Database. Khi Redis hoạt động trở lại, hệ thống có thể đồng bộ dữ liệu từ SQL về Redis.

Luồng xử lý đề xuất:

```text
User cập nhật giỏ hàng
        |
        v
Cart Service
        |
        |-- Redis hoạt động --> ghi vào Redis
        |
        |-- Redis lỗi -------> ghi tạm xuống SQL
        |
        v
Trả phản hồi cho người dùng
```

### 4. Kiến trúc đề xuất cho SpeedyCart

Phương án phù hợp nhất là **Hybrid Redis + SQL fallback**.

Lý do:

- Redis xử lý nhanh các thao tác đọc/ghi tần suất cao.
- SQL đảm bảo có bản sao bền vững hơn khi Redis gặp lỗi.
- Redis TTL giúp tự động dọn giỏ hàng cũ.
- RDB/AOF giúp giảm rủi ro mất dữ liệu khi Redis crash.
- Fallback SQL giúp giỏ hàng không biến mất hoàn toàn nếu Redis tạm thời không khả dụng.

Kiến trúc tổng quát:

```text
Frontend
   |
   v
Cart API
   |
   |-- Redis Cache: đọc/ghi chính
   |
   |-- SQL Database: fallback/dự phòng
```

### 5. Mã nguồn cấu hình RedisTemplate trong Spring Boot

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory
    ) {
        RedisTemplate<String, Object> redisTemplate =
                new RedisTemplate<>();

        redisTemplate.setConnectionFactory(connectionFactory);

        StringRedisSerializer stringSerializer =
                new StringRedisSerializer();

        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.registerModule(new JavaTimeModule());
        objectMapper.disable(
                SerializationFeature.WRITE_DATES_AS_TIMESTAMPS
        );

        GenericJackson2JsonRedisSerializer jsonSerializer =
                new GenericJackson2JsonRedisSerializer(objectMapper);

        redisTemplate.setKeySerializer(stringSerializer);
        redisTemplate.setHashKeySerializer(stringSerializer);

        redisTemplate.setValueSerializer(jsonSerializer);
        redisTemplate.setHashValueSerializer(jsonSerializer);

        redisTemplate.afterPropertiesSet();

        return redisTemplate;
    }
}
```

### 6. Ví dụ service lưu giỏ hàng vào Redis

```java
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
@RequiredArgsConstructor
public class CartCacheService {

    private static final String CART_KEY_PREFIX = "cart:";
    private static final Duration CART_TTL = Duration.ofDays(7);

    private final RedisTemplate<String, Object> redisTemplate;

    public void saveCart(Long userId, ShoppingCart cart) {
        String key = CART_KEY_PREFIX + userId;

        redisTemplate.opsForValue().set(
                key,
                cart,
                CART_TTL
        );
    }

    public Object getCart(Long userId) {
        String key = CART_KEY_PREFIX + userId;

        return redisTemplate.opsForValue().get(key);
    }

    public void removeCart(Long userId) {
        String key = CART_KEY_PREFIX + userId;

        redisTemplate.delete(key);
    }
}
```

### 7. Kết luận

Với SpeedyCart, Redis là lựa chọn rất phù hợp để lưu giỏ hàng tạm thời vì tốc độ đọc/ghi cao. Tuy nhiên, không nên chỉ phụ thuộc hoàn toàn vào Redis nếu muốn giảm rủi ro mất dữ liệu. Giải pháp an toàn hơn là dùng Redis làm cache chính, bật persistence RDB/AOF và thiết kế fallback ghi tạm xuống SQL Database khi Redis gặp sự cố.
````

## 4. Kết luận

Prompt trên đáp ứng đầy đủ 5 thành phần:

* **Role:** System Architect.
* **Goal:** Tư vấn giải pháp lưu trữ giỏ hàng tối ưu.
* **Context:** SpeedyCart có giỏ hàng đọc/ghi cực lớn, SQL bị nghẽn.
* **Constraint:** Phải có Multiple Options, Trade-offs, What-if Redis crash, Redis Persistence và fallback SQL.
* **Format:** Bảng so sánh, phân tích kịch bản, kiến trúc đề xuất và code RedisTemplate.

Nhờ vậy, AI tạo ra phản hồi có chiều sâu hơn, vừa phân tích kiến trúc vừa có ví dụ mã nguồn triển khai.
