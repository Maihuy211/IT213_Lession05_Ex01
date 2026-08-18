# Bài 1: Phân tích & Lựa chọn — Thiết kế mô tả Tool (Metadata Description) tối ưu

## Khung làm bài của sinh viên

### Phương án lựa chọn: **Phương án B**

---

### Phân tích phương án chọn (Phương án B)

**1. Cơ chế Function Calling trong Spring AI — nền tảng để đánh giá:**

Khi đăng ký tool qua `@Bean` + `@Description` hoặc `@Tool(description = ...)`, Spring AI dùng `JsonSchemaGenerator` để sinh JSON Schema từ chữ ký phương thức (tên hàm, danh sách tham số, kiểu dữ liệu), rồi **gắn thêm chuỗi `description` vào từng hàm và từng tham số** trong schema này. Toàn bộ schema được nhúng vào prompt gửi tới LLM. Quá trình LLM quyết định tool nào được gọi diễn ra theo hai bước:

1. **Tool Selection (chọn hàm):** LLM đối chiếu ý định trong câu chat của người dùng với các mô tả (description) của từng tool bằng *semantic matching* — tức so sánh ngữ nghĩa câu nói với văn bản mô tả. Mô tả càng tường minh về mục đích nghiệp vụ, sự phân biệt giữa các tool càng rõ, khả năng gọi nhầm hàm càng thấp.
2. **Parameter Extraction (trích xuất tham số):** LLM trích xuất giá trị từ câu chat để điền vào tham số **dựa trên mô tả của từng tham số** và ví dụ minh họa. Tham số không có mô tả/ví dụ sẽ dễ bị truyền sai định dạng hoặc thiếu giá trị bắt buộc.

**2. Vì sao Phương án B tối ưu:**

| Đặc điểm của B | Tác động lên cơ chế Function Calling |
|---|---|
| Mô tả mục đích nghiệp vụ rõ ràng: "Kiểm tra tính trạng còn phòng trống..." vs "Tính toán tổng chi phí lưu trú..." | Phân biệt rõ 2 tool ở bước **Tool Selection** — LLM không nhầm "kiểm tra phòng trống" với "tính giá tiền" |
| Liệt kê đầy đủ tham số kèm **định dạng** và **ví dụ cụ thể**: `checkInDate` (yyyy-MM-dd), `roomType` (Deluxe, Standard) | Bước **Parameter Extraction** chuẩn xác: LLM biết phải đổi "20/09/2026" thành "2026-09-20" và chỉ dùng tên phòng có thật |
| Mô tả output của tool 1: "Trả về trạng thái và đơn giá mỗi đêm" | LLM hiểu tool 1 cung cấp đơn giá → có căn cứ điền đúng số ngày cho tool 2 (tiền đề cho tool chaining) |
| Ràng buộc nghiệp vụ trong tool 2: "chỉ được gọi sau khi đã xác định được roomType... numberOfDays phải lớn hơn 0" | Ngăn LLM gọi tool 2 khi thiếu tham số → tránh lỗi tham số âm/thiếu ở tầng Java |
| Mô tả bằng ngôn ngữ nghiệp vụ (không lộ chi tiết kỹ thuật nội bộ) | Description là "hợp đồng API" với LLM — ổn định, không lệ thuộc implementation |

**3. Kết luận:** B cung cấp đúng 3 thông tin mà LLM cần để gọi tool chính xác: **mục đích nghiệp vụ (để phân biệt tool), hợp đồng tham số (để trích xuất đúng), ràng buộc gọi (để tránh gọi sai thời điểm)**.

---

### Phân tích các phương án loại trừ

#### Phương án A (Mô tả tối giản) — Rủi ro cao

**Lỗi 1 — Mô tả quá ngắn, không phân biệt được tool (Tool Selection fail):**
- `"Check phòng trống khách sạn"` và `"Tính toán giá tiền phòng"` đều ngắn, chứa chung cụm "phòng khách sạn". Với câu khách hàng như *"Phòng Deluxe 3 đêm giá bao nhiêu?"*, hai ý định "kiểm tra phòng" và "tính tiền" nằm cạnh nhau trong cùng một câu → semantic matching dễ chọn nhầm tool. LLM có thể gọi `calculateTotalPrice` trước khi biết phòng còn trống, hoặc gọi `getRoomAvailability` rồi không gọi tiếp tool tính giá.

**Lỗi 2 — Không mô tả tham số (Parameter Extraction fail):**
- `checkInDate`, `checkOutDate` không khai báo định dạng → LLM tự bịa: có thể truyền `"20/09/2026"`, `"20-09-2026"` hoặc `"tomorrow"` vào tham số ngày → `LocalDate.parse()` ném `DateTimeParseException` → **HTTP 500, crash API** (đúng lỗi nghiệp vụ mà đề bài nêu).
- `roomType` không có ví dụ → LLM truyền `"phòng đẹp"`, `"2 người"`... thay vì `"Deluxe"`.

**Lỗi 3 — Phong cách khai báo không nhất quán:**
- `getRoomAvailability` đăng ký kiểu `@Bean` + `@Description` với input là record `RoomCheckRequest`, còn `calculateTotalPrice` dùng `@Tool(description=...)` với 2 tham số String/int. Hai kiểu đăng ký → schema sinh ra khác cấu trúc, khiến LLM khó nhận diện mối quan hệ giữa hai tool.

#### Phương án C (Mô tả kỹ thuật nội bộ) — Sai trọng tâm

**Lỗi 1 — Mô tả chi tiết triển khai, không mô tả nghiệp vụ:**
- LLM không cần biết "kết nối tới bảng `room_status` trong MySQL qua JPA" hay "tích của đơn giá nhân với số ngày" ở tầng Java. Function Calling chỉ cần *hợp đồng bên ngoài*: tool làm gì, cần tham số gì, trả về gì. Các chi tiết nội bộ (tên class, tên bảng, JPA) là **nhiễu ngữ nghĩa** làm loãng tín hiệu phân biệt tool — mô tả dài nhưng vẫn không nói rõ *khi nào nên gọi* tool này thay vì tool kia.

**Lỗi 2 — Không có ví dụ, không có định dạng tham số:**
- Không nói `checkInDate` phải là `yyyy-MM-dd`, không ví dụ `roomType` → vẫn chịu rủi ro `DateTimeParseException` như phương án A.

**Lỗi 3 — Rò rỉ cấu trúc nội bộ & nhanh lỗi thời:**
- Description nhúng tên bảng `room_status`, tên class `BookingService` → lộ thông tin hạ tầng ra prompt (gửi tới bên thứ ba khi dùng cloud model). Khi refactor đổi bảng/đổi tên method, mô tả trở thành **sai lệch** mà không ai nhớ cập nhật → LLM được "dạy" thông tin sai, gọi tool lệch hành vi.

**Lỗi 4 — Thiếu ràng buộc nghiệp vụ:**
- Không nói `numberOfDays` phải > 0, không nói thứ tự gọi → LLM có thể truyền số ngày âm/0 → kết quả chi phí vô nghĩa, không có cơ chế để AI nhận ra lỗi.

---

### Bảng tổng kết so sánh

| Tiêu chí | A (tối giản) | B (tường minh) | C (kỹ thuật nội bộ) |
|---|---|---|---|
| Phân biệt mục đích 2 tool | ✗ | ✓ | Một phần (nhiễu) |
| Định dạng + ví dụ tham số | ✗ | ✓ | ✗ |
| Ràng buộc nghiệp vụ / thứ tự gọi | ✗ | ✓ | ✗ |
| Ổn định khi refactor | ✓ | ✓ | ✗ (lỗi thời theo DB) |
| An toàn bảo mật (không lộ nội bộ) | ✓ | ✓ | ✗ |
| Kết luận | Rủi ro gọi sai tool + crash parse ngày | **Tối ưu** | Sai trọng tâm, rò rỉ hạ tầng |
