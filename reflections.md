# 📌 BÁO CÁO CÁ NHÂN

**Họ tên:** Phạm Anh Dũng  
**MS:** 2A202600251  
**Đề tài:** Chatbot tư vấn chính sách thai sản  

---

## I. Công việc cá nhân

Trong quá trình thực hiện đề tài, tôi đã tham gia các hoạt động chính sau:

### 1. Phân tích bài toán
- Thảo luận cùng nhóm để xác định **pain point** thực tế của người dùng (mẹ bầu cần tư vấn chính sách thai sản)
- Xác định phạm vi bài toán: chatbot tập trung vào **chính sách Vinmec**

### 2. Thiết kế hệ thống
- Xây dựng **User Stories** cho các tình huống sử dụng
- Thiết kế **workflow xử lý hội thoại chatbot**

### 3. Thiết kế luồng xử lý

#### 🔄 Flow chatbot tư vấn chính sách thai sản


User gửi câu hỏi
        │
        ▼
[ Câu hỏi có thuộc phạm vi chính sách thai sản không? ]
        │
        ├── Không → [ Chuyển sang bác sĩ / nhân viên hỗ trợ ]
        │
        └── Có
              │
              ▼
    [ Câu hỏi đã đủ thông tin chưa? ]
              │
              ├── Chưa đủ
              │      ▼
              │   [ Hỏi thêm: gói nào? tuần thai? bảo hiểm? ]
              │      │
              │      └─────────────── quay lại kiểm tra thông tin
              │
              └── Đủ
                    │
                    ▼
        [ Truy xuất Knowledge Base (chính sách Vinmec) ]
                    │
                    ▼
        [ Có nguồn chính thức đủ tin cậy không? ]
                    │
                    ├── Không → [ Thông báo chưa xác nhận → chuyển tư vấn viên ]
                    │
                    └── Có
                          │
                          ▼
            [ Tạo câu trả lời (quyền lợi + giá + điều kiện) ]
                          │
                          ▼
                [ User có hài lòng không? ]
                          │
                          ├── Không → [ Ghi nhận feedback → cải thiện hệ thống ]
                          │
                          └── Có
                                │
                                ▼
                    [ Kết thúc / Gợi ý đặt lịch tư vấn ]

- Thực hiện demo ban đầu


### 4. Triển khai
- Thực hiện **demo chatbot phiên bản ban đầu**
- Kiểm tra các case cơ bản (happy path + edge cases)

---

## II. Reflection cá nhân

### 1. Về bài toán
- Một sản phẩm AI tốt cần xuất phát từ **problem thực tế**, không phải từ công nghệ
- Pain point càng rõ → solution càng dễ triển khai và đúng hướng

### 2. Về kỹ thuật
- Chất lượng chatbot phụ thuộc lớn vào:
  - **System prompt**
  - **Constraint và rule**
- Prompt không chặt → dễ sinh lỗi, hallucination

### 3. Qua buổi hackathon
- Học được nhiều **hướng tiếp cận bài toán AI khác nhau**
- Nhận ra:
  - Cùng một problem nhưng có nhiều cách giải
  - Việc đặt câu hỏi đúng quan trọng không kém việc trả lời

---


