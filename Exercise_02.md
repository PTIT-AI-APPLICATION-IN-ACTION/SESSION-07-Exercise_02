# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## Prompt sau khi tối ưu

Bạn hãy đóng vai trò là một **Java Debugger Senior Engineer** có kinh nghiệm phân tích Stack Trace và xử lý lỗi trong các dự án Java/Spring Boot.

### Bối cảnh

Tôi đang chạy thử lớp `PaymentProcessor` và chương trình bị sập với lỗi `NullPointerException`.

### Mã nguồn hiện tại

```java
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates;

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency);

        return amount * rate;

    }

}
```

### Stack Trace thực tế

```text
Exception in thread "main"
java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)
```

### Nhiệm vụ

Hãy thực hiện lần lượt các yêu cầu sau:

1. Phân tích Stack Trace và xác định chính xác dòng code gây lỗi.
2. Giải thích nguyên nhân gốc rễ (Root Cause) dẫn đến lỗi.
3. Giải thích vì sao lỗi xảy ra theo cơ chế hoạt động của Java.
4. Đề xuất cách sửa chữa an toàn nhất.
5. Khởi tạo `exchangeRates` bằng `ConcurrentHashMap`.
6. Không làm mất tính bao đóng (Encapsulation) của OOP.
7. Không chuyển thuộc tính thành `public`.
8. Sinh ra phiên bản mã nguồn Java hoàn chỉnh sau khi sửa.
9. Giải thích ngắn gọn lý do tại sao phiên bản mới an toàn hơn.

---

## Phản hồi nhận được từ AI

### Phân tích lỗi

Dòng gây lỗi:

```java
double rate = exchangeRates.get(currency);
```

Theo Stack Trace:

```text
at PaymentProcessor.processPayment(PaymentProcessor.java:7)
```

Lỗi xuất hiện tại dòng gọi:

```java
exchangeRates.get(currency)
```

---

### Root Cause

Biến thành viên:

```java
private Map<String, Double> exchangeRates;
```

được khai báo nhưng chưa được khởi tạo.

Do đó giá trị mặc định của nó là:

```java
null
```

Khi chương trình thực hiện:

```java
exchangeRates.get(currency)
```

Java cố gắng gọi phương thức `get()` trên một đối tượng `null`, dẫn đến:

```java
NullPointerException
```

---

### Vì sao lỗi xảy ra?

Trong Java, biến tham chiếu đối tượng nếu chưa được gán giá trị sẽ có giá trị mặc định là `null`.

Ví dụ:

```java
Map<String, Double> map = null;
map.get("USD");
```

JVM không thể tìm thấy đối tượng thực sự để thực thi phương thức `get()` nên sẽ ném ra `NullPointerException`.

---

### Mã nguồn Java sau khi sửa

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {

        this.exchangeRates = new ConcurrentHashMap<>();

        this.exchangeRates.put("USD", 1.0);
        this.exchangeRates.put("EUR", 0.92);
        this.exchangeRates.put("JPY", 157.25);
    }

    public double processPayment(
            String currency,
            double amount
    ) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Unsupported currency: " + currency
            );
        }       

        return amount * rate;
    }
}
```

---

### Vì sao phiên bản mới an toàn hơn?

- `exchangeRates` được khởi tạo ngay trong constructor nên không còn nguy cơ `NullPointerException`.
- Sử dụng `ConcurrentHashMap` giúp an toàn hơn trong môi trường đa luồng.
- Thuộc tính vẫn được giữ ở mức `private`, đảm bảo nguyên tắc đóng gói (Encapsulation) của OOP.
- Bổ sung kiểm tra trường hợp không tìm thấy tỷ giá để tránh phát sinh lỗi ngoài ý muốn.
- Sử dụng `final` giúp ngăn việc gán lại tham chiếu sau khi đối tượng được tạo.