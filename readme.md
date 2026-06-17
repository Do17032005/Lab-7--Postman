# BÁO CÁO THỰC HÀNH LAB 7 – KIỂM THỬ API VỚI POSTMAN

## Thông tin sinh viên

| Thông tin     | Chi tiết            |
|---------------|---------------------|
| **Họ và tên** | McDermott Lavinia   |
| **MSSV**      | Do17032005          |
| **Môn học**   | Kiểm thử phần mềm  |
| **Bài thực hành** | Lab 7 – Postman API Testing |
| **Ngày thực hiện** | 17/06/2026     |

---

## 1. Mục tiêu thực hành

- Làm quen với công cụ **Postman** để kiểm thử API REST.
- Thực hiện các phương thức HTTP cơ bản: **GET**, **POST**.
- Viết **Test Scripts** (kịch bản kiểm thử tự động) trong Postman.
- Quan sát kết quả **PASSED** và **FAILED** khi kiểm thử với các điều kiện khác nhau.

---

## 2. Công cụ và môi trường

| Thành phần | Chi tiết |
|---|---|
| Công cụ kiểm thử | Postman (phiên bản Desktop) |
| API sử dụng | [JSONPlaceholder](https://jsonplaceholder.typicode.com) – fake REST API miễn phí |
| Endpoint chính | `https://jsonplaceholder.typicode.com/posts` |
| Workspace | Do17032005's Workspace |
| Collection | Test Collection Of API |

---

## 3. Các test case thực hiện

### 3.1. Test Case 1 – Gửi yêu cầu GET

**Mô tả:** Gửi yêu cầu `GET` đến `https://jsonplaceholder.typicode.com/posts` để lấy danh sách bài viết.

**Cấu hình:**
- Method: `GET`
- URL: `https://jsonplaceholder.typicode.com/posts`
- Không có query params

**Kết quả mong đợi:** Status `200 OK`, trả về mảng JSON chứa danh sách posts.

**Kết quả thực tế:**
- Status: `200 OK`
- Thời gian phản hồi: `158 ms`
- Kích thước dữ liệu: `8.04 KB`
- Response Body: mảng JSON gồm các đối tượng có `userId`, `id`, `title`, `body`

**Ảnh minh họa:**

![Test GET Request](Ảnh%20test/test%20GET.png)

---

### 3.2. Test Case 2 – Gửi yêu cầu POST

**Mô tả:** Gửi yêu cầu `POST` đến `https://jsonplaceholder.typicode.com/posts` để tạo một bài viết mới.

**Cấu hình:**
- Method: `POST`
- URL: `https://jsonplaceholder.typicode.com/posts`
- Body (raw – JSON):

```json
{
    "title": "Bai thuc hanh Postman",
    "body": "Day la noi dung bai viet moi cua toi",
    "userId": 1
}
```

**Kết quả mong đợi:** Status `201 Created`, server trả về object vừa tạo kèm `id` mới.

**Kết quả thực tế:**
- Status: `201 Created`
- Thời gian phản hồi: `754 ms`
- Kích thước dữ liệu: `1.31 KB`
- Response Body:

```json
{
    "title": "Bai thuc hanh Postman",
    "body": "Day la noi dung bai viet moi cua toi",
    "userId": 1,
    "id": 101
}
```

> Server JSONPlaceholder trả về `id: 101` – là ID giả lập được gán tự động cho resource mới tạo.

**Ảnh minh họa:**

![Test POST Request](Ảnh%20test/test%20POST.png)

---

### 3.3. Test Case 3 – Viết Test Script kiểm tra status code (PASSED)

**Mô tả:** Sử dụng tab **Scripts** trong Postman để viết kịch bản kiểm tra tự động. Kiểm tra xem response có trả về status code `200` hay không.

**Script (Post-response):**

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

**Cấu hình request:**
- Method: `GET`
- URL: `https://jsonplaceholder.typicode.com/posts`

**Kết quả mong đợi:** Test PASSED – vì server trả về `200 OK`.

**Kết quả thực tế:**
- Status: `200 OK`
- Thời gian phản hồi: `170 ms`
- Test Results: `1/1`
- Kết quả: ✅ **PASSED** – `Status code is 200`

**Ảnh minh họa:**

![Test Scripts PASSED](Ảnh%20test/test%20Scripts.png)

---

### 3.4. Test Case 4 – Viết Test Script kiểm tra status code sai (FAILED)

**Mô tả:** Cố tình viết script kiểm tra status code `500` (sai) để quan sát kết quả **FAILED** khi điều kiện không thỏa mãn.

**Script (Post-response):**

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(500);
});
```

**Cấu hình request:**
- Method: `GET`
- URL: `https://jsonplaceholder.typicode.com/posts`

**Kết quả mong đợi:** Test FAILED – vì server trả về `200`, không phải `500`.

**Kết quả thực tế:**
- Status: `200 OK`
- Thời gian phản hồi: `163 ms`
- Test Results: `0/1`
- Kết quả: ❌ **FAILED** – `Status code is 200 | AssertionError: expected response to have status code 500 but got 200`

**Ảnh minh họa:**

![Test Scripts FAILED](Ảnh%20test/test%20Scipts%20lỗi.png)

---

## 4. Tổng kết kết quả

| STT | Test Case | Method | Endpoint | Status Code | Kết quả |
|-----|-----------|--------|----------|-------------|---------|
| 1 | Gửi GET request | GET | `/posts` | 200 OK | ✅ Thành công |
| 2 | Gửi POST request | POST | `/posts` | 201 Created | ✅ Thành công |
| 3 | Script kiểm tra status 200 | GET | `/posts` | 200 OK | ✅ PASSED |
| 4 | Script kiểm tra status 500 (sai) | GET | `/posts` | 200 OK | ❌ FAILED (như mong đợi) |

---

## 5. Nhận xét và kết luận

### Nhận xét
- **Postman** là công cụ mạnh mẽ, trực quan để kiểm thử REST API, hỗ trợ đầy đủ các phương thức HTTP.
- Tính năng **Test Scripts** cho phép tự động hóa việc kiểm tra các điều kiện của response như status code, thời gian phản hồi, nội dung body.
- Khi điều kiện trong script **đúng** → kết quả **PASSED** (màu xanh lá).
- Khi điều kiện trong script **sai** → kết quả **FAILED** (màu đỏ) kèm thông báo lỗi chi tiết giúp dễ debug.
- API `jsonplaceholder.typicode.com` phản hồi nhanh, ổn định, phù hợp để thực hành kiểm thử API.

### Kết luận
Qua bài thực hành Lab 7, đã nắm được:
1. Cách sử dụng Postman để gửi request với các phương thức `GET`, `POST`.
2. Cách đọc và phân tích response: status code, body, headers, thời gian phản hồi.
3. Cách viết **Test Scripts** cơ bản sử dụng thư viện `pm` (Postman SDK).
4. Phân biệt kết quả **PASSED** và **FAILED** trong tab Test Results.
