# Kế hoạch Triển khai: Reliability Engineering for Production Agents (Lab 25)

Tài liệu này là bản đồ hướng dẫn chi tiết (roadmap) để xây dựng một hệ thống gọi LLM API chịu lỗi tốt (Reliability Layer). Thay vì chỉ liệt kê công việc, tài liệu này sẽ giải thích rõ **tại sao** chúng ta cần làm từng bước và **mục đích** của chúng là gì.

## Tổng quan thời gian (Dự kiến: 4 giờ)

| Phase | Tên giai đoạn | Thời gian | Mục tiêu chính |
|:---:|---|:---:|---|
| 1 | Setup & Baseline | 30p | Ghi nhận hiện trạng hệ thống lúc chưa tối ưu. |
| 2 | Circuit Breaker & Fallback | 45p | Giúp hệ thống không bị "treo" khi LLM API lỗi. |
| 3 | Metrics & Chaos Testing | 45p | Đo lường bằng số liệu để chứng minh code hoạt động. |
| 4 | In-memory Cache | 45p | Lưu kết quả cũ để trả lời nhanh, tiết kiệm tiền. |
| 5 | Redis Shared Cache | 45p | Đồng bộ cache giữa nhiều server bằng Docker. |
| 6 | Báo cáo & Load Test | 30p | Hoàn thiện tài liệu nộp bài. |

---

## Chi tiết các Giai đoạn (Phases & Sprints)

### Phase 1: Setup and orientation (Khởi tạo và ghi nhận hiện trạng)
**Mục đích:** Trước khi sửa nhà, bạn cần chụp lại ảnh căn nhà lúc đang hỏng. Bước này giúp cài đặt môi trường và lấy số liệu "baseline" (hiện trạng ban đầu) để cuối bài lab có cái so sánh. Việc có một vài bài test lỗi (xfail) ở bước này là bình thường vì ta chưa viết code giải quyết chúng.

- **Các công việc (Tasks):**
  - [x] **Tạo môi trường ảo:** `python -m venv .venv` và kích hoạt nó. *(Lý do: Cô lập các thư viện Python, tránh xung đột với các dự án khác).*
  - [x] **Cài đặt thư viện:** `pip install -e ".[dev]"` *(Lý do: Cài các gói cần thiết như pytest, pydantic, redis... để dự án chạy được).*
  - [x] **Chạy test ban đầu:** Chạy `pytest -q` thay vì `make test` trên Windows. *(Lý do: Để thấy được các test liên quan đến tính năng chưa làm sẽ bị xfail/skip, thiết lập điểm xuất phát).*
  - [x] **Chạy Chaos Simulation:** Chạy `python scripts/run_chaos.py --config configs/default.yaml --out reports/metrics.json` *(Lý do: Mô phỏng hệ thống bị lỗi và ghi lại các chỉ số tệ hại ban đầu vào file metrics.json).*
  - [x] **Khảo sát Code:** Mở code và tìm tất cả các từ khóa `TODO(student)`. *(Lý do: Đây là các "lỗ hổng" kiến trúc do giảng viên để lại, bạn chỉ cần điền code vào đúng những chỗ này).*

---

### Phase 2: Circuit Breaker & Fallback (Ngắt mạch & Kế hoạch dự phòng)
**Mục đích:** Khi gọi API của OpenAI hay Gemini, đôi lúc mạng lag hoặc server sập. Nếu ta cứ cố gọi đi gọi lại liên tục (retry storm), app của ta cũng sẽ sập theo. Ta cần một cái "Cầu dao" (Circuit Breaker): Nếu lỗi 3 lần liên tiếp, cầu dao sẽ "ngắt" (OPEN) và ngay lập tức chuyển hướng sang dùng API dự phòng (Fallback) rẻ hơn hoặc ổn định hơn.

- **Các công việc (Tasks):**
  - [x] **Cầu dao (`circuit_breaker.py`):**
    - [x] `allow_request()`: Chuyển trạng thái từ OPEN sang HALF_OPEN sau một khoảng thời gian chờ (timeout) để thử lại xem API đã sống lại chưa.
    - [x] `record_success()`: Nếu gọi thành công trong lúc HALF_OPEN, đóng cầu dao lại (CLOSED) để hoạt động bình thường.
    - [x] `record_failure()`: Nếu gọi lỗi ở CLOSED đủ số lần, ngắt cầu dao (OPEN). Nếu đang thử nghiệm (HALF_OPEN) mà vẫn lỗi, ngắt ngay lập tức.
  - [x] **Định tuyến (`gateway.py`):**
    - [x] Ghi chú rõ lý do chọn đường đi: `"primary:gpt4"` hay `"fallback:backup"`. *(Lý do: Để lúc debug ta biết được câu trả lời này đến từ API chính hay API dự phòng).*
    - [x] Đo thời gian hàm `complete()`. *(Lý do: Để tính chính xác thời gian trễ (latency) của toàn bộ hệ thống).*

---

### Phase 3: Metrics & Chaos Testing (Đo lường & Kiểm thử độ bền)
**Mục đích:** Code xong Circuit Breaker thì làm sao chứng minh nó hoạt động? Bằng cách tự tạo ra các kịch bản phá hoại (Chaos Testing) và ghi lại số liệu (Metrics). Nếu hệ thống tự phục hồi nhanh, điểm số sẽ cao.

- **Các công việc (Tasks):**
  - [x] **Viết kịch bản phá hoại (`chaos.py`):**
    - [x] Thêm kịch bản `primary_timeout_100`: Giả lập API chính lỗi 100%. *(Mục đích: Đảm bảo toàn bộ traffic được đẩy mượt mà sang API dự phòng).*
    - [x] Thêm kịch bản `primary_flaky_50`: Giả lập API lúc được lúc không 50%. *(Mục đích: Đảm bảo cầu dao bật/tắt đúng lúc).*
    - [x] Thêm kịch bản `cache_stale_candidate`: Kiểm tra việc nhận diện sai câu hỏi. *(Mục đích: Chuẩn bị cho Phase 4).*
  - [x] **Thu thập số liệu:**
    - [x] Tính `recovery_time_ms` (Thời gian hệ thống tự hồi phục) từ log của cầu dao. *(Lý do: Điểm mấu chốt để chứng minh hệ thống tự chữa lành nhanh thế nào).*

---

### Phase 4: In-memory Cache & Tuning (Bộ nhớ đệm & Tinh chỉnh)
**Mục đích:** Nếu 100 người dùng cùng hỏi một câu "Làm sao để đổi mật khẩu?", thay vì tốn tiền gọi API 100 lần, ta chỉ gọi 1 lần rồi lưu vào bộ nhớ đệm (Cache). 99 người sau sẽ nhận câu trả lời ngay lập tức (miễn phí và cực nhanh).

- **Các công việc (Tasks):**
  - [x] **Code bộ nhớ đệm (`cache.py`):**
    - [x] Cải thiện hàm `similarity()`: Dùng TF-IDF hoặc Vector để tính độ giống nhau của 2 câu hỏi. *(Lý do: "Mật khẩu quên đổi sao" và "Đổi mật khẩu thế nào" là 1 câu, cache phải hiểu được điều này).*
    - [x] Thêm hàng rào bảo mật (Privacy guardrails): Không cache những câu hỏi chứa thông tin cá nhân. *(Lý do: Tránh làm lộ thông tin nhạy cảm của người dùng này cho người dùng khác).*
    - [x] Chỉnh tham số `similarity_threshold`: Xác định xem giống nhau bao nhiêu % thì mới dùng lại câu trả lời cũ. *(Lý do: Sửa lỗi test_todo_requirements.py, phân biệt được "Chính sách 2024" và "Chính sách 2026").*

---

### Phase 5: Redis Shared Cache (Đồng bộ bộ nhớ đệm nhiều Server)
**Mục đích:** Khi ứng dụng lớn lên, ta chạy trên nhiều Server. Nếu Server A có cache nhưng Server B thì không, người dùng sẽ thấy kết quả lúc nhanh lúc chậm. Ta cần một cái "Kho lưu trữ chung" (Redis) để mọi Server cùng xài chung một bộ nhớ đệm.

- **Các công việc (Tasks):**
  - [x] Bật Redis qua Docker (`docker compose up -d`). *(Lý do: Tạo môi trường Redis thật ngay trên máy).*
  - [x] **Code Shared Cache (`cache.py`):**
    - [x] `set()`: Lưu câu hỏi/trả lời vào Redis có kèm thời gian sống (TTL).
    - [x] `get()`: Tìm kiếm chính xác hoặc tìm kiếm tương đồng trên Redis.
  - [x] **Kiểm tra:**
    - [x] Chạy lệnh `pytest -q` để xem 6 bài test Redis đã xanh (Passed) chưa.

---

### Phase 6: Load Test & Final Report (Kiểm thử tải & Báo cáo cuối)
**Mục đích:** Hoàn thành tài liệu nộp bài. Báo cáo không chỉ cần kết quả mà cần phải có những lời giải thích (Ví dụ: Tại sao bạn lại chọn cài đặt thời gian chờ là 2 giây? Tại sao độ giống nhau là 0.92?).

- **Các công việc (Tasks):**
  - [x] Đẩy số lượng `requests` lên cao để kiểm tra tải trọng hệ thống.
  - [x] Điền số liệu vào bảng so sánh giữa lúc "Có Cache" và "Không Cache".
  - [x] Phân tích điểm yếu còn sót lại của hệ thống.
  - [x] Chạy `ruff` (kiểm tra chuẩn code) và `mypy` (kiểm tra kiểu dữ liệu) để code gọn gàng, chuyên nghiệp.
