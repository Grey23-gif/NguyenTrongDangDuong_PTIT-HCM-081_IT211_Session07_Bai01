# Phân tích vấn đề Code Tangling

Việc chèn trực tiếp code đo thời gian bằng `System.currentTimeMillis()`
vào trong phương thức `processPayment()` đã vi phạm nguyên tắc
**Separation of Concerns**.

Cụ thể:

- `TransactionService` chỉ nên tập trung xử lý nghiệp vụ giao dịch.
- Việc đo thời gian thực thi và ghi log hiệu năng là một chức năng phụ, không thuộc nghiệp vụ chính.
- Khi trộn code xử lý giao dịch với code ghi log thời gian, chương trình bị **Code Tangling**.
- Nếu nhiều phương thức đều cần đo thời gian, ta phải lặp lại cùng một đoạn code ở nhiều nơi, gây **Code Scattering**.
- Điều này làm code khó đọc, khó bảo trì và khó mở rộng.

Giải pháp phù hợp là sử dụng **Spring AOP** với `@Around Advice` để tách logic đo thời gian ra khỏi service.