1. Prompt:

Hãy viết class VNPayPaymentService bằng Java để thực hiện thanh toán trực tuyến qua VNPay với các yêu cầu sau:

Tuyệt đối không hardcode API Key, secret key hay bất kỳ thông tin nhạy cảm nào trực tiếp trong mã nguồn.
Tất cả thông tin nhạy cảm như HASH_SECRET phải được nạp từ biến môi trường thông qua System.getenv().
Nếu biến môi trường bị thiếu (null hoặc rỗng), class phải ném ra ngoại lệ phù hợp ngay khi khởi tạo để ngăn hệ thống chạy trong trạng thái thiếu cấu hình.
URL thanh toán VNPay sử dụng: https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
Viết thêm method buildPaymentUrl nhận vào số tiền và mã đơn hàng, trả về URL thanh toán đã được tạo chữ ký HMAC-SHA512.

AI's answer:

setx VNP_TMNCODE ABCDEF01
setx VNP_HASH_SECRET your_secret_key
setx VNP_RETURN_URL http://localhost:8080/vnpay/return
setx VNP_PAY_URL https://sandbox.vnpayment.vn/paymentv2/vpcpay.html

`import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

public class VNPayPaymentService {

    private final String tmnCode;
    private final String hashSecret;
    private final String returnUrl;
    private final String payUrl;

    public VNPayPaymentService() {
        this.tmnCode = getEnvOrThrow("VNP_TMNCODE");
        this.hashSecret = getEnvOrThrow("VNP_HASH_SECRET");
        this.returnUrl = getEnvOrThrow("VNP_RETURN_URL");
        this.payUrl = getEnvOrThrow("VNP_PAY_URL");
    }

    private String getEnvOrThrow(String key) {
        String value = System.getenv(key);
        if (value == null || value.isBlank()) {
            throw new IllegalStateException(
                "Missing required environment variable: " + key
            );
        }
        return value;
    }

    /**
     * @param amount  số tiền (VND)
     * @param orderId mã đơn hàng
     * @return URL thanh toán VNPay đã ký HMAC-SHA512
     */
    public String buildPaymentUrl(long amount, String orderId) {
        Map<String, String> params = new HashMap<>();

        params.put("vnp_Version", "2.1.0");
        params.put("vnp_Command", "pay");
        params.put("vnp_TmnCode", tmnCode);
        params.put("vnp_Amount", String.valueOf(amount * 100)); // VNPay dùng *100
        params.put("vnp_CurrCode", "VND");
        params.put("vnp_TxnRef", orderId);
        params.put("vnp_OrderInfo", "Thanh toan don hang " + orderId);
        params.put("vnp_OrderType", "other");
        params.put("vnp_Locale", "vn");
        params.put("vnp_ReturnUrl", returnUrl);
        params.put("vnp_IpAddr", "127.0.0.1");

        String createDate = LocalDateTime.now()
                .format(DateTimeFormatter.ofPattern("yyyyMMddHHmmss"));
        params.put("vnp_CreateDate", createDate);

        // Sắp xếp tham số theo alphabet
        List<String> fieldNames = new ArrayList<>(params.keySet());
        Collections.sort(fieldNames);

        StringBuilder hashData = new StringBuilder();
        StringBuilder query = new StringBuilder();

        for (String fieldName : fieldNames) {
            String value = params.get(fieldName);
            if (value != null && !value.isBlank()) {
                hashData.append(fieldName)
                        .append('=')
                        .append(value)
                        .append('&');

                query.append(URLEncoder.encode(fieldName, StandardCharsets.UTF_8))
                        .append('=')
                        .append(URLEncoder.encode(value, StandardCharsets.UTF_8))
                        .append('&');
            }
        }

        // Xóa dấu &
        hashData.setLength(hashData.length() - 1);
        query.setLength(query.length() - 1);

        String secureHash = hmacSHA512(hashSecret, hashData.toString());

        return payUrl
                + "?"
                + query
                + "&vnp_SecureHash="
                + secureHash;
    }

    private String hmacSHA512(String key, String data) {
        try {
            Mac mac = Mac.getInstance("HmacSHA512");
            SecretKeySpec secretKey =
                    new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), "HmacSHA512");
            mac.init(secretKey);
            byte[] rawHmac = mac.doFinal(data.getBytes(StandardCharsets.UTF_8));
            return bytesToHex(rawHmac);
        } catch (Exception e) {
            throw new RuntimeException("Failed to generate HMAC-SHA512", e);
        }
    }

    private String bytesToHex(byte[] bytes) {
        StringBuilder hex = new StringBuilder(bytes.length * 2);
        for (byte b : bytes) {
            hex.append(String.format("%02x", b));
        }
        return hex.toString();
    }
}`