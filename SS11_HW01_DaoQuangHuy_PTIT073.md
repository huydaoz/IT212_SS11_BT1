# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp Án Chọn: **PHƯƠNG ÁN B**

---

## I. Giải Thích Chi Tiết Lý Do Chọn Phương Án B

### 1. Cấu Trúc 5 Thành Phần Prompt Chuẩn

Phương án B tuân thủ đầy đủ 5 thành phần của một Prompt tối ưu:

| Thành Phần | Mô Tả | Phương Án B Áp Dụng |
|-----------|-------|-------------------|
| **1. Vai Trò (Role)** | Xác định AI đóng vai gì | "Đóng vai Senior Java Developer" |
| **2. Mục Tiêu (Goal)** | Rõ ràng định nghĩa nhiệm vụ | "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng" |
| **3. Ngữ Cảnh (Context)** | Cung cấp bối cảnh nghiệp vụ | "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán" |
| **4. Ràng Buộc (Constraints)** | Ghi rõ yêu cầu cụ thể | "Java 17, thuật toán Luhn, ném IllegalArgumentException, không chứa chữ cái" |
| **5. Định Dạng Output (Format)** | Chỉ định dạng kết quả | "Chỉ trả về mã nguồn Java trong code block, không giải thích" |

### 2. Lợi Ích Cụ Thể của Phương Án B

- **Kiểm soát chất lượng cao**: Vai trò "Senior Developer" giúp AI sinh code theo tiêu chuẩn chuyên nghiệp
- **Tránh hallucination**: Ràng buộc cụ thể (Java 17, Luhn, IllegalArgumentException) giảm khả năng AI sinh code không mong muốn
- **Đủ ngữ cảnh**: Biết được dùng trong hệ thống E-commerce giúp AI chọn cách triển khai phù hợp
- **Định dạng rõ ràng**: Yêu cầu "chỉ code, không giải thích" giúp dễ sử dụng ngay trong dự án
- **Khả năng tái sử dụng**: Code được sinh ra đã tuân thủ chuẩn dự án, không cần chỉnh sửa

---

## II. Phân Tích Chi Tiết 2 Phương Án Còn Lại

### A. Phương Án A: "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

#### Lỗ Hổng Chính:

| Vấn Đề | Chi Tiết | Hậu Quả |
|--------|---------|---------|
| **Thiếu vai trò rõ ràng** | Không chỉ định mức độ chuyên môn | AI có thể sinh code từ basic đến advanced không kiểm soát |
| **Ngữ cảnh mơ hồ** | Không nói rõ đây là E-commerce hay hệ thống khác | AI có thể đơn giản hóa quá mức, bỏ xử lý lỗi |
| **Ràng buộc không cụ thể** | Không ghi yêu cầu version Java, xử lý ngoại lệ | Code có thể dùng Java 8+ syntax hoặc không validate input |
| **"Code ngắn gọn"** | Yêu cầu mập mờ dễ gây hallucination | AI có thể bỏ validation input, không xử lý empty/chữ cái |
| **Định dạng không rõ** | Không chỉ định format output | AI trả về code kèm giải thích dài dòng, khó tích hợp |

#### Rủi Ro Cụ Thể:

```
❌ Không xử lý ngoại lệ cho input rỗng hoặc chứa chữ cái
❌ Có thể sử dụng Java 8 streams thay vì Java 17 features
❌ Code đi kèm paragraf giải thích, tốn thời gian copy-paste
❌ Logic Luhn có thể sai (ví dụ: quên multiply từng chữ số)
```

---

### B. Phương Án C: "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

#### Lỗ Hổng Chính:

| Vấn Đề | Chi Tiết | Hậu Quả |
|--------|---------|---------|
| **Scope creep (Lòi ra ngoài phạm vi)** | Yêu cầu vượt quá mục tiêu gốc | AI sinh thêm code SQL, JDBC connection, cài đặt DB |
| **Hallucination nghiêm trọng** | "Lưu thông tin thẻ" là rủi ro bảo mật lớn | **Lỗ hổng nguy hiểm**: Lưu full credit card info vi phạm PCI-DSS |
| **Yêu cầu mơ hồ** | "Hướng dẫn cách cài đặt" không ghi rõ DB nào | AI có thể chọn PostgreSQL, MySQL, SQLite tùy ý |
| **Không có ràng buộc bảo mật** | Không nhắc đến mã hóa, hashing, tokenization | Database code có thể lưu plaintext credit card |
| **Output phình to vô kiểm soát** | Trả về SQL + Java + hướng dẫn cài đặt dài dòng | Tệp kết quả > 1000 dòng, khó tích hợp |

#### Rủi Ro Bảo Mật Nghiêm Trọng:

```
🔴 NGUY HIỂM: Lưu plaintext credit card number trong database
🔴 Vi phạm PCI DSS Standard (lưu trữ dữ liệu nhạy cảm)
🔴 AI có thể sinh query dễ bị SQL Injection
🔴 Không tách biệt concern: PaymentValidator không nên biết về DB
🔴 Tăng attack surface của hệ thống
```

#### Mô Phỏng Output Không Kiểm Soát:

```
Phương Án C sẽ trả về:
1. Class PaymentValidator (100 dòng)
2. Entity class CreditCard (50 dòng)
3. DAO class CreditCardDAO với JDBC (150 dòng)
4. Database schema SQL (30 dòng)
5. Spring Boot configuration (20 dòng)
6. Hướng dẫn cài MySQL + JDBC driver (200 dòng text)
7. Example main() chạy thử (50 dòng)

📊 Tổng: ~600 dòng code + text, trong khi chỉ cần 30 dòng PaymentValidator!
```

---

## III. So Sánh Tổng Hợp 3 Phương Án

| Tiêu Chí | Phương Án A | Phương Án B | Phương Án C |
|----------|-----------|-----------|-----------|
| Đầy đủ 5 thành phần | ❌ Thiếu (2-3/5) | ✅ Đầy đủ (5/5) | ❌ Quá (6/5) |
| Kiểm soát output | 😐 Trung bình | ✅ Tốt | ❌ Kém |
| Rủi ro hallucination | ⚠️ Cao | ✅ Thấp | 🔴 Rất cao |
| Rủi ro bảo mật | ⚠️ Trung bình | ✅ Thấp | 🔴 Rất cao |
| Tích hợp vào dự án | 😐 Cần chỉnh | ✅ Tức thì | ❌ Cần loại bỏ |
| Thời gian review code | ⏱️ 20-30 phút | ✅ 5-10 phút | ❌ 1+ giờ |
| Phù hợp với dự án | ❌ Không rõ | ✅ Rõ ràng | ❌ Quá rộng |

---

## IV. Kết Luận

**Phương Án B** là lựa chọn tối ưu vì:

1. ✅ **Cấu trúc đúng**: Áp dụng đầy đủ 5 thành phần Prompt chuẩn
2. ✅ **Kiểm soát chặt**: Ràng buộc cụ thể giảm hallucination
3. ✅ **An toàn bảo mật**: Không yêu cầu lưu sensitive data
4. ✅ **Hiệu quả**: Output đúng đích, không phình ra ngoài scope
5. ✅ **Chuyên nghiệp**: Vai trò Senior Developer đảm bảo chất lượng code

---

## V. Bài Học Rút Ra

Khi dùng AI để sinh mã nguồn:

| Học Được | Áp Dụng |
|---------|---------|
| **Role rõ ràng** | Luôn ghi "Đóng vai [Senior/Expert] Developer" |
| **Context nghiệp vụ** | Nêu rõ "trong hệ thống [tên dự án], [mục đích]" |
| **Ràng buộc cụ thể** | Liệt kê version, framework, exception type, tên biến |
| **Format định dạng** | Yêu cầu "chỉ code, code block, không giải thích" |
| **Scope kiểm soát** | Nêu rõ "chỉ viết PaymentValidator class, không thêm gì khác" |


