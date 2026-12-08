# Phân tích Thiết kế API Công khai: GitHub REST API

---

## 1. Tổng quan về API được chọn

**GitHub REST API** là một trong những Web API công khai phổ biến và có tầm ảnh hưởng lớn nhất trong ngành phát triển phần mềm. Hệ thống này cho phép lập trình viên tương tác tự động với toàn bộ vòng đời phát triển phần mềm trên GitHub như quản lý mã nguồn, kho lưu trữ (`repositories`), vấn đề (`issues`), `pull requests`, `workflows` và người dùng.

Với quy mô hàng trăm triệu kho lưu trữ và hàng tỷ lượt gọi mỗi ngày, GitHub REST API là một case study tiêu biểu cho việc áp dụng bài bản các **API Design Patterns** nhằm đảm bảo tính nhất quán, khả năng mở rộng và trải nghiệm lập trình viên (DX). Tuy nhiên, do lịch sử phát triển lâu dài từ giai đoạn đầu của RESTful Web API và các yêu cầu đặc thù về bảo mật, hệ thống này vẫn tồn tại một số **Anti-patterns** đáng chú ý.

---

## 2. Phân tích các API Design Patterns được áp dụng

### 2.1. Resource-Oriented Design & Hierarchical URI Naming (Thiết kế hướng tài nguyên & Định danh phân cấp)

* **Cơ sở lý thuyết:** Theo JJ Geewax (*API Design Patterns*), tài nguyên nên được mô hình hóa dưới dạng danh từ số nhiều và tổ chức theo cấu trúc phân cấp thể hiện rõ mối quan hệ sở hữu (Parent–Child).
* **Cách GitHub áp dụng:**
  * Sử dụng danh từ số nhiều nhất quán cho các tập hợp tài nguyên (`collections`): `/users`, `/repos`, `/issues`, `/comments`.
  * Thể hiện quan hệ sở hữu trực tiếp qua đường dẫn URI:
    * Tài nguyên cấp 1: `GET /users/{username}`
    * Tài nguyên cấp 2 (thuộc owner): `GET /repos/{owner}/{repo}`
    * Tài nguyên cấp 3 (thuộc repo): `GET /repos/{owner}/{repo}/issues/{issue_number}`
    * Tài nguyên con cấp 4 (thuộc issue): `GET /repos/{owner}/{repo}/issues/{issue_number}/comments`
* **Lợi ích:** URL tự giải thích được ngữ nghĩa (self-descriptive), dễ đoán định cấu trúc endpoint mà không cần tra cứu tài liệu quá nhiều.

---

### 2.2. Pagination Pattern (Phân trang kết quả lớn với `Link` Header)

* **Cơ sở lý thuyết:** Tránh trả về toàn bộ tập dữ liệu lớn trong một lần gọi để giảm tải bộ nhớ, độ trễ mạng và bảo vệ cơ sở dữ liệu.
* **Cách GitHub áp dụng:**
  * Kết hợp query parameters `per_page` (mặc định `30`, tối đa `100`) và `page` cho các endpoint trả về danh sách.
  * Tuân thủ chuẩn **RFC 5988 (Web Linking)** bằng cách trả về header `Link` chứa các URL điều hướng (`next`, `prev`, `last`, `first`), giúp client không cần tự ghép chuỗi URL thủ công.
* **Ví dụ thực tế:**

```http
GET /repos/octocat/Hello-World/issues?per_page=10&page=2 HTTP/1.1
Host: api.github.com
Accept: application/vnd.github+json
```

```http
HTTP/1.1 200 OK
Link: <https://api.github.com/repositories/1296269/issues?per_page=10&page=3>; rel="next",
      <https://api.github.com/repositories/1296269/issues?per_page=10&page=15>; rel="last",
      <https://api.github.com/repositories/1296269/issues?per_page=10&page=1>; rel="first",
      <https://api.github.com/repositories/1296269/issues?per_page=10&page=1>; rel="prev"
```

---

### 2.3. Filtering & Sorting Pattern (Lọc và Sắp xếp trên Collection)

* **Cơ sở lý thuyết:** Cho phép client thu hẹp tập kết quả ngay từ phía server thông qua các tham số truy vấn chuẩn hóa thay vì tải toàn bộ dữ liệu về lọc ở phía client.
* **Cách GitHub áp dụng:**
  * Cung cấp bộ tham số lọc đa chiều trên endpoint danh sách issues:
    * `state`: `open`, `closed`, `all`
    * `labels`: lọc theo danh sách nhãn phân tách bằng dấu phẩy (`bug,enhancement`)
    * `assignee`: lọc theo người được giao việc
    * `since`: lọc các bản ghi cập nhật sau mốc thời gian chuẩn ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`)
  * Cung cấp tham số sắp xếp tách biệt tiêu chí và chiều: `sort=created|updated|comments` và `direction=asc|desc`.
* **Ví dụ thực tế:**

```http
GET /repos/octocat/Hello-World/issues?state=open&labels=bug&sort=updated&direction=desc HTTP/1.1
Host: api.github.com
```

---

### 2.4. Conditional Requests & Caching Pattern (`ETag` / `If-None-Match`)

* **Cơ sở lý thuyết:** Giảm thiểu truyền tải dữ liệu trùng lặp khi tài nguyên không thay đổi giữa các lần polling của client.
* **Cách GitHub áp dụng:**
  * Mọi response thành công đều đính kèm header `ETag` (mã băm đại diện cho phiên bản hiện tại của tài nguyên).
  * Ở lần gọi tiếp theo, client gửi kèm header `If-None-Match` chứa giá trị `ETag` đã lưu. Nếu dữ liệu chưa đổi, GitHub trả về `304 Not Modified` với body rỗng và **không trừ vào hạn mức Rate Limit** của người dùng.
* **Ví dụ thực tế:**

```http
GET /repos/octocat/Hello-World/issues/1 HTTP/1.1
Host: api.github.com
If-None-Match: "644b5b0155e6404a9cc4bd9d8b1ae730"
```

```http
HTTP/1.1 304 Not Modified
ETag: "644b5b0155e6404a9cc4bd9d8b1ae730"
X-RateLimit-Remaining: 4999
```

---

### 2.5. Rate Limiting & Standardized Error Handling Pattern

* **Cơ sở lý thuyết:** Bảo vệ hệ thống trước lưu lượng đột biến hoặc lạm dụng, đồng thời cung cấp phản hồi lỗi có cấu trúc thống nhất để client dễ dàng xử lý tự động (retry, backoff, thông báo người dùng).
* **Cách GitHub áp dụng:**
  * **Rate Limiting Headers:** Mọi response đều công khai trạng thái quota qua bộ header:
    * `X-RateLimit-Limit`: Tổng số request tối đa trong khung giờ.
    * `X-RateLimit-Remaining`: Số request còn lại.
    * `X-RateLimit-Reset`: Thời điểm reset quota (tính theo Unix epoch seconds).
    * `Retry-After`: Thời gian chờ tối thiểu (giây) khi bị giới hạn thứ cấp (`429 Too Many Requests` hoặc `403`).
  * **Structured Error Payload:** Khi xảy ra lỗi dữ liệu đầu vào (`422 Unprocessable Entity`), body trả về có cấu trúc nhất quán gồm thông điệp tổng quát, danh sách lỗi chi tiết theo từng trường và đường dẫn tài liệu:

```json
{
  "message": "Validation Failed",
  "errors": [
    {
      "resource": "Issue",
      "field": "title",
      "code": "missing_field"
    }
  ],
  "documentation_url": "https://docs.github.com/rest/issues/issues#create-an-issue"
}
```

---

### 2.6. API Versioning qua Custom Media Type (`Accept` Header)

* **Cơ sở lý thuyết:** Cho phép nâng cấp hoặc thay đổi hợp đồng dữ liệu (contract) mà không làm gãy các ứng dụng cũ đang vận hành.
* **Cách GitHub áp dụng:**
  * Sử dụng header `X-GitHub-Api-Version: 2022-11-28` kết hợp với vendor media type `Accept: application/vnd.github+json` thay vì nhồi số phiên bản vào URL (`/v3/...`), giữ cho định danh tài nguyên (URI) ổn định lâu dài.

---

## 3. Phân tích các Anti-Patterns (Điểm bất cập / Lệch chuẩn)

Mặc dù được thiết kế rất tốt, GitHub REST API vẫn tồn tại ít nhất **4 anti-patterns** điển hình:

### 3.1. Anti-pattern 1: Over-fetching & Payload Bloat (Phình to dữ liệu trả về)

* **Mô tả vấn đề:**
  * Khi gọi `GET /repos/{owner}/{repo}/issues`, mỗi phần tử `Issue` trong mảng kết quả không chỉ chứa thông tin cơ bản (`id`, `number`, `title`, `state`) mà còn nhúng nguyên vẹn các object lồng nhau rất lớn như `user` (hơn 15 trường URL phụ trợ), `assignee`, `assignees[]`, `labels[]`, `milestone`, `reactions`, và hàng loạt URL siêu liên kết nội bộ (`repository_url`, `labels_url`, `comments_url`, `events_url`...).
  * Một danh sách gồm 30 issues có thể tạo ra payload JSON nặng hàng trăm KB, ngay cả khi client chỉ cần hiển thị tiêu đề và trạng thái của issue trên giao diện danh sách.
* **Nguyên nhân & Hệ quả:**
  * API thiếu cơ chế **Sparse Fieldsets / Field Masking** (ví dụ tham số `?fields=id,number,title,state` như khuyến nghị của JJ Geewax).
  * Gây lãng phí băng thông mạng, tăng thời gian parse JSON trên thiết bị di động. Đây cũng chính là lý do trực tiếp thúc đẩy GitHub phát triển và ra mắt **GitHub GraphQL API (v4)** vào năm 2016 để khắc phục bài toán over-fetching của REST API (v3).

---

### 3.2. Anti-pattern 2: Semantic Ambiguity — Trả về `404 Not Found` cho lỗi phân quyền (`403 Forbidden`)

* **Mô tả vấn đề:**
  * Khi một client gửi request tới một repository hoặc issue riêng tư (`private`) mà token không có quyền truy cập, GitHub REST API thường trả về mã trạng thái **`404 Not Found`** kèm message `"Not Found"`, thay vì **`403 Forbidden`**.
* **Ví dụ minh họa:**

```http
GET /repos/company-org/secret-project/issues/12 HTTP/1.1
Host: api.github.com
Authorization: Bearer <token_khong_du_quyen>
```

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "message": "Not Found",
  "documentation_url": "https://docs.github.com/rest/issues/issues#get-an-issue"
}
```

* **Hệ quả kỹ thuật (Anti-pattern):**
  * Vi phạm ngữ nghĩa chuẩn của giao thức HTTP: client không thể phân biệt được giữa hai kịch bản hoàn toàn khác nhau:
    1. Tài nguyên thực sự đã bị xóa hoặc nhập sai URL (`404`).
    2. Tài nguyên có tồn tại nhưng token hiện tại hết hạn phạm vi quyền (`scope`) hoặc chưa được cấp quyền (`403`), khiến luồng xử lý tự động xin cấp quyền hoặc thông báo lỗi cho người dùng bị sai lệch.
  * *Ghi chú đánh đổi (Trade-off):* GitHub chủ ý đánh đổi tính chuẩn xác của HTTP semantics để chống lại lỗ hổng **Resource Enumeration** (kẻ tấn công dò tên repo riêng tư dựa vào việc phân biệt mã `403` và `404`).

---

### 3.3. Anti-pattern 3: Offset-based Pagination (`page`) trên tập dữ liệu biến động cao

* **Mô tả vấn đề:**
  * Phần lớn các endpoint danh sách của GitHub sử dụng phân trang theo số trang (`?page=2&per_page=30`) thay vì **Cursor-based Pagination** (phân trang theo con trỏ).
* **Hệ quả kỹ thuật:**
  * Khi dữ liệu thay đổi liên tục (ví dụ một repository lớn có issue mới được tạo hoặc bị xóa trong lúc client đang duyệt từ `page=1` sang `page=2`), sự dịch chuyển chỉ mục (offset drift) sẽ làm:
    * **Trùng lặp bản ghi:** Một item ở cuối trang 1 bị đẩy sang đầu trang 2.
    * **Bỏ sót bản ghi:** Một item ở đầu trang 2 bị đẩy ngược lên trang 1 khi có item ở trang 1 bị xóa.
  * Hiệu năng truy vấn cơ sở dữ liệu giảm dần khi truy cập các trang có chỉ số `page` rất lớn (`OFFSET` lớn).

---

### 3.4. Anti-pattern 4: Lẫn lộn giữa REST Resource và RPC Action trong một số Endpoint

* **Mô tả vấn đề:**
  * Bên cạnh các endpoint chuẩn RESTful (dùng danh từ + HTTP verb `PUT`/`DELETE`), một số endpoint của GitHub sử dụng động từ hành động trực tiếp trong URI (phong cách RPC), ví dụ:
    * `PUT /repos/{owner}/{repo}/issues/{issue_number}/lock` (khóa issue)
    * `DELETE /repos/{owner}/{repo}/issues/{issue_number}/lock` (mở khóa issue)
    * `POST /repos/{owner}/{repo}/merges` (thực hiện hành động merge)
    * `POST /markdown` (dịch văn bản Markdown sang HTML — hoạt động như một hàm tiện ích phi trạng thái thay vì quản lý tài nguyên).
* **Hệ quả kỹ thuật:**
  * Làm giảm tính nhất quán về mặt mô hình hóa tài nguyên trong toàn bộ hệ thống: lập trình viên phải ghi nhớ trường hợp nào cập nhật thuộc tính bằng `PATCH /issues/{number}` (ví dụ `{"state": "closed"}`), trường hợp nào lại phải gọi sub-resource động từ riêng (`/lock`).

---

## 4. Bảng tổng hợp đánh giá

| Tiêu chí | Loại | Đánh giá / Ghi chú |
| :--- | :--- | :--- |
| **Định danh tài nguyên phân cấp** | Pattern | Rất tốt, trực quan, tuân thủ RESTful resource-oriented design. |
| **Phân trang qua `Link` header** | Pattern | Chuẩn RFC 5988, giảm phụ thuộc cấu trúc URL phía client. |
| **Caching với `ETag` & `304`** | Pattern | Tối ưu băng thông và bảo vệ quota rate limit hiệu quả. |
| **Rate Limit Headers & Error JSON** | Pattern | Minh bạch, dễ tích hợp cơ chế retry/backoff tự động. |
| **Payload cồng kềnh (Over-fetching)** | Anti-pattern | Thiếu field projection trên REST; buộc phải chuyển sang GraphQL nếu cần tối ưu payload. |
| **Dùng `404` thay cho `403`** | Anti-pattern | Đánh đổi ngữ nghĩa HTTP lấy bảo mật chống dò tìm tài nguyên riêng tư. |
| **Phân trang theo `page` (Offset)** | Anti-pattern | Dễ lệch/trùng dữ liệu khi tập dữ liệu biến động theo thời gian thực. |
| **Pha trộn endpoint kiểu RPC** | Anti-pattern | Một số thao tác dùng động từ (`/lock`, `/merges`) thay vì nhất quán trạng thái tài nguyên. |