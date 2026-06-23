*Ý đồ thiết kế quy trình 3 bước
-Bài toán Rate Limiting trong hệ thống API Gateway không nên yêu cầu AI viết code ngay từ đầu. Một quy trình tốt sẽ đi từ:
+Lựa chọn thuật toán phù hợp (Token Bucket, Fixed Window, Sliding Window,...).
+Đánh giá khả năng hoạt động trong môi trường phân tán (nhiều server).
+Sinh mã nguồn sau khi đã chốt kiến trúc, đồng thời xử lý các tình huống lỗi thực tế (Redis outage, logging, fallback).
-Cách tiếp cận này giúp:
+Tránh chọn sai thuật toán.
+Tránh lỗi khi scale hệ thống.
*Nội dung của Prompt tương ứng với bước 1
"Role:Bạn là System Architect chuyên thiết kế API Gateway và hệ thống phân tán.
Goal:Tôi cần triển khai Rate Limiting cho ứng dụng tài chính SafePay.

Context:
Yêu cầu nghiệp vụ:
- Mỗi API Key được gửi tối đa 100 requests / phút.
- Nếu vượt quá giới hạn trả về HTTP 429 (Too Many Requests).

Constraint:
1. Không viết code ở bước này.
2. Đề xuất ít nhất 2 thuật toán phổ biến:
   - Fixed Window Counter
   - Token Bucket
3. Có thể bổ sung Sliding Window nếu cần.
4. Phân tích Trade-offs của từng thuật toán.

Format:
1. Giải thích nguyên lý hoạt động từng thuật toán.
2. Bảng so sánh:
   - Độ chính xác
   - Hiệu năng
   - Bộ nhớ
   - Khả năng triển khai trong Java
   - Khả năng scale
3. Khuyến nghị thuật toán phù hợp nhất cho SafePay."
*Nội dung của Prompt tương ứng với bước 2
"Role:Bạn là Distributed System Architect.

Goal:Phân tích bài toán Rate Limiting khi hệ thống chạy trên 3 máy chủ.

Context:
Giả sử SafePay có:
- API Gateway Instance A
- API Gateway Instance B
- API Gateway Instance C

Hiện tại bộ đếm Rate Limit đang được lưu trong bộ nhớ RAM cục bộ của từng máy.

What-if Scenario:Nếu cùng một API Key gửi request luân phiên qua 3 máy chủ thì chuyện gì xảy ra?
Constraint:
1. Phân tích tại sao Local Memory Rate Limiting bị sai.
2. Đề xuất Redis làm kho lưu trữ tập trung.
3. Giải thích cách Redis đảm bảo dữ liệu nhất quán.
4. Phân tích ưu/nhược điểm của Redis.
5. Chưa viết code.

Format:
- Problem Analysis
- Redis Architecture
- Trade-offs
- Recommendation
*Nội dung của Prompt tương ứng với bước 3
"Role:Bạn là Senior Java Developer và Spring Boot Architect.
Goal:Viết Rate Limiter phân tán cho SafePay.

Context:
- Java 17
- Spring Boot 3.x
- Spring Data Redis
- Redis lưu bộ đếm tập trung
- Mỗi API Key tối đa 100 requests/phút
- Vượt giới hạn trả HTTP 429

Constraint:
1. Trước khi viết code hãy phân tích từng bước:
   - Thiết kế Key Redis
   - TTL
   - Atomic Increment
   - Kiểm tra giới hạn
2. Sử dụng:
   - Spring Data Redis
   - StringRedisTemplate
   - Lombok @Slf4j
3. Phải xử lý ngoại lệ Redis:
   - Redis timeout
   - Redis connection failure
4. Thiết kế cơ chế Fallback:
   - Nếu Redis sập tạm thời:
     + Cho phép số lượng request tối thiểu an toàn
     + Ghi log cảnh báo
     + Không làm sập Gateway
5. Giải thích ưu nhược điểm của cơ chế Fallback.

Format:
Bước 1: Chain-of-Thought thiết kế
Bước 2: Mã nguồn Java
Bước 3: Giải thích Fallback Strategy"
*Minh chứng thực tế
-Phần so sánh các thuật toán ở Bước 1
| Tiêu chí    | Fixed Window | Token Bucket |
|------------ |--------------|--------------|
| Chính xác   | Trung bình   | Cao          |
| Hiệu năng   | Cao          | Cao          |
| Bộ nhớ      | Thấp         | Trung bình   |
| Chống Burst | Kém          | Tốt          |
| Scale       | Tốt          | Tốt          |
-Giải pháp thiết kế phân tán với Redis ở Bước 2
API Gateway Cluster
        +
Redis làm bộ đếm tập trung
        +
TTL 60 giây
        +
Atomic INCR
        +
Fallback khi Redis lỗi
-Mã nguồn Java tối ưu tích hợp Redis và logic xử lý ngoại lệ hoàn chỉnh ở Bước 3
@Service
@Slf4j
@RequiredArgsConstructor
public class RedisRateLimiter {

    private static final long LIMIT = 100;

    private final StringRedisTemplate redisTemplate;

    public boolean allowRequest(String apiKey) {

        String key = "rate_limit:" + apiKey;

        try {

            Long count =
                redisTemplate.opsForValue().increment(key);

            if (count != null && count == 1) {
                redisTemplate.expire(
                        key,
                        Duration.ofMinutes(1)
                );
            }

            return count != null && count <= LIMIT;

        } catch (Exception ex) {

            log.error(
                "Redis unavailable. Fallback mode enabled.",
                ex
            );

            return fallbackAllowRequest(apiKey);
        }
    }

    private boolean fallbackAllowRequest(String apiKey) {

        return true;
    }
}