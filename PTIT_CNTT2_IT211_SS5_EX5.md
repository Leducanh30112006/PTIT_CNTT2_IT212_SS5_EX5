# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

---

### 1. Ý đồ thiết kế quy trình 3 bước
Quy trình này áp dụng trọn vẹn tư duy **Định hướng và Kiểm soát** thông qua kỹ thuật **Iterative Prompting** nâng cao, giúp kiểm soát chất lượng từ khâu tư duy kiến trúc đến thực thi mã nguồn:
* **Bước 1 (Multiple Options & Trade-offs):** Đóng vai trò là Kỹ sư trưởng định hình giải pháp. Ép AI không code vội mà phải phân tích và so sánh các thuật toán kinh điển, giúp lập trình viên hiểu rõ bản chất toán học và cơ chế vận hành của từng giải pháp.
* **Bước 2 (What-if Distributed Scenario):** Đưa hệ thống vào bối cảnh thực tế (Cụm phân tán đa máy chủ). Việc đặt kịch bản giả định này giúp bẻ gãy các tư duy lập trình đơn luồng nội bộ, ép AI nâng cấp giải pháp lên tầng hạ tầng cao cấp hơn (Redis cluster).
* **Bước 3 (Code Generation with CoT):** Ứng dụng mô hình **Chain-of-Thought (CoT)** để ép AI suy luận từng bước. Điều này đảm bảo AI bao bọc toàn bộ các trường hợp biên nguy hiểm (Edge Cases) và đặc biệt là cơ chế **Fallback (Phòng vệ)** khi hạ tầng mạng Redis sập đột ngột để bảo vệ tính sẵn sàng (Availability) cho cổng thanh toán "SafePay".

---

### 2. Thiết kế Chuỗi 3 Prompt Hệ Thống

#### Bước 1: Prompt tư vấn và lựa chọn thuật toán (Multiple Options & Trade-offs)
> "Hãy đóng vai trò là một Chuyên gia Kiến trúc phần mềm (Software Architect). Tôi đang thiết kế tính năng giới hạn tần suất truy cập (Rate Limiting) cho cổng API Gateway của ứng dụng tài chính 'SafePay'. Quy tắc nghiệp vụ: Mỗi API Key chỉ được phép gửi tối đa 100 requests/phút, vượt quá sẽ trả về HTTP Status 429. Đừng viết code ngay. Hãy phân tích và đưa ra ít nhất 2 thuật toán phổ biến (như Token Bucket và Fixed Window). Hãy lập bảng so sánh Trade-offs chi tiết chỉ rõ các tiêu chí: Thuật toán, Cơ chế hoạt động, Ưu điểm, Nhược điểm, Khả năng chống chịu hiện tượng Burst Traffic (lưu lượng tăng vọt đột ngột)."

#### Bước 2: Prompt phân tích kịch bản giả định (What-if Distributed Scenario)
> "Giữ nguyên phiên chat và bộ nhớ ngữ cảnh ở Bước 1. Hãy cùng phân tích kịch bản giả định sau: 'Nếu hệ thống SafePay được triển khai trên môi trường phân tán gồm cụm 3 máy chủ (Distributed System) đứng sau một bộ cân bằng tải (Load Balancer), việc lưu trữ biến đếm requests trong bộ nhớ cục bộ (Local memory/In-Memory Cache) của từng node sẽ dẫn đến sai lệch dữ liệu như thế nào?'. Hãy phân tích điểm nghẽn này và đề xuất giải pháp kiến trúc sử dụng Redis làm kho lưu trữ tập trung (Centralized Shared Cache) để đồng bộ hóa biến đếm toàn cục."

#### Bước 3: Prompt sinh mã nguồn CoT (Code Generation with CoT)
> "Hãy đóng vai một Senior Developer. Dựa trên giải pháp Redis tập trung ở Bước 2, hãy triển khai mã nguồn Java Spring Boot cho tính năng Rate Limiter sử dụng thư viện Spring Data Redis.
> Quy trình thực hiện (CoT): Đừng viết code ngay lập tức. Hãy phân tích theo các bước:
> 1. Thiết lập cấu trúc thuật toán Fixed Window (hoặc Sliding Window Log) trên Redis bằng cấu trúc dữ liệu thích hợp và lệnh nguyên tử (Atomic Command như INCR, EXPIRE hoặc Redis Script).
> 2. Phân tích bẫy ngoại lệ: Nếu cụm Redis đột ngột sập (Connection Timeout/Down), hệ thống SafePay sẽ bị sập theo hay xử lý thế nào? Hãy thiết kế cơ chế Fallback (Fail-open hoặc Fail-close) phù hợp để bảo vệ ứng dụng không bị gián đoạn.
> 3. Sinh ra mã nguồn cấu hình và lớp Filter/Interceptor hoàn chỉnh tuân thủ các phân tích trên. Sử dụng Lombok và ghi log bằng `@Slf4j`."

---

### 3. Minh chứng thực tế: Nhật ký hội thoại 3 lượt chat trực tiếp với AI

#### LƯỢT CHAT 1: So sánh thuật toán Rate Limiting

##### **AI phản hồi:**
Chào bạn, là một Kiến trúc sư phần mềm, tôi xin gửi bảng phân tích Trade-offs chi tiết giữa 2 thuật toán Rate Limiting phổ biến cho hệ thống SafePay:

| Tiêu chí | Thuật toán Fixed Window (Cửa sổ cố định) | Thuật toán Token Bucket (Thùng chứa mã báo) |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | Chia thời gian thành các khoảng cố định (ví dụ: đúng 1 phút). Mỗi khoảng có một biến đếm (Counter). Đạt ngưỡng 100 thì chặn, hết phút thì reset counter về 0. | Một thùng chứa tối đa $N$ token. Định kỳ sau mỗi khoảng thời gian, một lượng token cố định được nạp vào thùng. Mỗi request đến sẽ tiêu thụ 1 token. Nếu thùng hết token, request bị chặn. |
| **Ưu điểm** | Cực kỳ đơn giản, dễ cài đặt, tốn rất ít bộ nhớ bộ nhớ lưu trữ (chỉ cần một biến đếm số nguyên). | Hỗ trợ xử lý rất tốt hiện tượng **Burst Traffic** (cho phép gửi nhanh một lượng requests lớn bằng dung lượng thùng ngay lập tức). |
| **Nhược điểm** | Gặp hiện tượng **Boundary Burst (Lỗi ranh giới)**: Người dùng có thể gửi 100 requests ở 30 giây cuối phút thứ nhất và 100 requests ở 30 giây đầu phút thứ hai. Hệ thống phải chịu 200 requests trong vòng 1 phút, vi phạm quy tắc 100 requests/phút. | Cấu hình phức tạp hơn, đòi hỏi thuật toán tính toán lượng token được nạp lại dựa trên khoảng chênh lệch thời gian giữa các requests. |

**Tư vấn kiến trúc:** Với hệ thống cổng thanh toán tài chính SafePay, tính chính xác và khả năng chống chịu tấn công tại thời điểm ranh giới là rất quan trọng. Tuy nhiên, để tối ưu hóa hiệu năng và độ trễ (latency) thấp, thuật toán Fixed Window kết hợp Redis Atomic là giải pháp tối ưu về chi phí vận hành nếu chúng ta chấp nhận sai số ranh giới nhỏ, hoặc ta có thể nâng cấp lên Sliding Window Log nếu cần chính xác tuyệt đối.

---

#### LƯỢT CHAT 2: Phân tích kịch bản phân tán (Distributed System)

##### **AI phản hồi:**
Khi hệ thống SafePay nâng cấp lên **cụm 3 máy chủ (Node A, Node B, Node C)** đứng sau Load Balancer, việc sử dụng bộ nhớ cục bộ (Local Memory như `ConcurrentHashMap` hay Guava Cache) sẽ dẫn đến các thảm họa kiến trúc sau:

1. **Sai lệch hạn mức (Rate Limit Inaccuracy):** Nếu Load Balancer chia tải theo thuật toán Round-Robin, một khách hàng có API Key X gửi 300 requests liên tiếp trong 1 phút có thể bị chia đều: 100 vào Node A, 100 vào Node B, 100 vào Node C. Cả 3 node đều thấy Key X chưa vượt hạn mức 100 nên đều cho qua. Kết quả: Khách hàng phá luật, gửi thành công **300 requests/phút**, hệ thống lõi phía sau chịu tải gấp 3 lần dự kiến.
2. **Không đồng bộ trạng thái (State Statelessness):** Nếu Node A bị sập hoặc ứng dụng tự động Scale-out thêm Node D, bộ đếm của khách hàng tại các Node cũ biến mất hoặc không được đồng bộ sang Node mới, làm mất tính chính xác toàn cục.

##### Giải pháp kiến trúc tập trung với Redis:
Để giải quyết triệt để, chúng ta biến các Node ứng dụng thành các dịch vụ không trạng thái (**Stateless**). Toàn bộ trạng thái bộ đếm được đưa ra một kho lưu trữ dùng chung tập trung là **Redis Cache**.
* Khi một request gửi đến kèm API Key, ứng dụng sẽ gọi lệnh sang Redis để kiểm tra và cập nhật biến đếm toàn cục một cách nguyên tử (**Atomic Operation**). Dù request có rơi vào bất kỳ Node nào trong cụm 3 máy chủ, dữ liệu kiểm tra vẫn thống nhất 100%.

```text
Request (Key X) ──► [ Load Balancer ]
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
   [ Server Node A ] [ Server Node B ] [ Server Node C ]
        │                │                │
        └────────────────┼────────────────┘
                         ▼
             [ Centralized REDIS Cluster ]
               (Key: rate:safePay:KeyX)
```
LƯỢT CHAT 3: Sinh mã nguồn CoT tích hợp Redis và cơ chế Fallback phòng vệ
AI phản hồi:
Chào bạn, dưới đây là tiến trình phân tích Chain-of-Thought và mã nguồn Java Spring Boot hoàn chỉnh triển khai bộ giới hạn tần suất phân tán bảo vệ hệ thống SafePay:

Bước 1: Phân tích cấu trúc thuật toán trên Redis
Ta sử dụng cấu trúc dữ liệu String của Redis làm bộ đếm. Cấu trúc Key sẽ là: rate:safepay:[API_KEY]:[CURRENT_MINUTE].

Ví dụ: Tại phút thứ 22 của giờ hiện tại, Key sẽ là rate:safepay:vjp_key_123:22.

Ta sử dụng lệnh nguyên tử INCR của Redis. Nếu Key chưa tồn tại, Redis tự khởi tạo bằng 0 và tăng lên 1. Lần đầu tiên tăng, ta lập tức đặt lệnh EXPIRE cho Key đó là 60 giây. Toàn bộ logic này được bao bọc trong một khối lệnh nguyên tử để tránh hiện tượng mất cấu hình TTL (Time-To-Live).

Bước 2: Phân tích bẫy ngoại lệ và Cơ chế Fallback phòng vệ (Fail-Open)
Đối với một hệ thống tài chính như SafePay, tính sẵn sàng (Availability) của cổng thanh toán là tối thượng. Nếu cụm hạ tầng Redis đột ngột sập, mạng bị rớt (Connection Timeout), hệ thống KHÔNG ĐƯỢC PHÉP CHẶN GIAO DỊCH của khách hàng (Không chọn Fail-Close).

Giải pháp Fallback (Fail-Open): Khi Redis xảy ra ngoại lệ (RedisConnectionFailureException), ta sẽ try-catch toàn bộ ngoại lệ đó, ghi log cảnh báo mức độ ERROR khẩn cấp hệ thống, và cho phép request đi qua an toàn (return true). Hệ thống chấp nhận tạm thời không giới hạn tần suất trong vài phút để bảo toàn doanh thu, thay vì làm sập toàn bộ cổng thanh toán.

Bước 3: Mã nguồn Java Spring Boot triển khai Rate Limiter phân tán
```Java
package com.safepay.gateway.filter;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Component;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.TimeUnit;

@Slf4j
@Component
@RequiredArgsConstructor
public class DistributedRateLimiter {

    private final StringRedisTemplate redisTemplate;
    
    private static final long MAX_REQUESTS_PER_MINUTE = 100;
    private static final long WINDOW_EXPIRE_SECONDS = 60;

    /**
     * Kiểm tra xem API Key có vượt quá tần suất truy cập cho phép hay không.
     * @param apiKey Khóa định danh của khách hàng
     * @return true nếu request hợp lệ (được đi qua), false nếu bị chặn (HTTP 429)
     */
    public boolean isAllowed(String apiKey) {
        if (apiKey == null || apiKey.trim().isEmpty()) {
            return false; // Chặn các API Key rỗng/lỗi biên cấu trúc
        }

        // Tạo cấu trúc Key động theo từng phút để triển khai Fixed Window
        long currentMinute = System.currentTimeMillis() / 60000;
        String redisKey = "rate:safepay:" + apiKey + ":" + currentMinute;

        try {
            // 🛡️ Bước 1: Thực hiện tăng bộ đếm nguyên tử bằng Redis Cluster
            Long currentCount = redisTemplate.opsForValue().increment(redisKey);

            if (currentCount != null && currentCount == 1) {
                // Nếu đây là request đầu tiên trong phút này, đặt thời gian sống cho Key là 60s
                redisTemplate.expire(redisKey, WINDOW_EXPIRE_SECONDS, TimeUnit.SECONDS);
            }

            // Kiểm tra xem số lượng request hiện tại đã vượt ngưỡng 100 hay chưa
            if (currentCount != null && currentCount > MAX_REQUESTS_PER_MINUTE) {
                log.warn("[RATE LIMIT] ❌ API Key: {} đã vượt quá hạn mức. Yêu cầu hiện tại: {}/{}", 
                        apiKey, currentCount, MAX_REQUESTS_PER_MINUTE);
                return false; // Trả về false để Controller xuất mã lỗi HTTP 429
            }

            return true; // Hạn mức hợp lệ, cho phép đi tiếp

        } catch (Exception redisException) {
            // 🛡️ Bước 2: Cơ chế Fallback Phòng vệ (Fail-Open) khi hạ tầng Redis gặp sự cố sập đột ngột
            log.error("[CRITICAL LỖI HẠ TẦNG] ⚠️ Hệ thống Redis gặp sự cố kết nối hoặc bị sập! " +
                    "Kích hoạt cơ chế Fail-Open để bảo vệ tính sẵn sàng của cổng SafePay. " +
                    "Cho phép API Key {} đi qua. Chi tiết lỗi: {}", apiKey, redisException.getMessage());
            
            // Chấp nhận bỏ qua bước giới hạn tần suất để duy trì hoạt động thông suốt của luồng thanh toán
            return true; 
        }
    }
}
```
```Java
package com.safepay.gateway.interceptor;

import com.safepay.gateway.filter.DistributedRateLimiter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

@Component
@RequiredArgsConstructor
public class RateLimitInterceptor implements HandlerInterceptor {

    private final DistributedRateLimiter rateLimiter;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // Trích xuất API Key từ Header của Request
        String apiKey = request.getHeader("X-SafePay-API-Key");

        // Gọi bộ lọc Rate Limiter phân tán Redis
        if (!rateLimiter.isAllowed(apiKey)) {
            // Thiết lập phản hồi lỗi HTTP 429 nếu vượt ngưỡng tần suất cho phép
            response.setStatus(429); // Too Many Requests
            response.setContentType("application/json;charset=UTF-8");
            response.getWriter().write("{\"status\": 429, \"error\": \"Too Many Requests\", \"message\": \"Tần suất truy cập vượt quá giới hạn cho phép (Hạn mức: 100 req/min). Vui lòng thử lại sau.\"}");
            return false; // Ngắt luồng, chặn không cho vào Controller
        }

        return true; // Hợp lệ, cho phép chuyển tiếp vào luồng xử lý nghiệp vụ thanh toán
    }
}
```