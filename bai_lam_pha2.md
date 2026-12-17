# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/2iN9SdcFOVWQ

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text

2 passed in 0.01s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
(Dán toàn bộ kết quả vào đây – xoá dòng này)

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | gọi roi_hang("DG-111")| roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True|
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng | Hàng chỉ có DG-111| roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True|
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng| sau đó thêm DG-444
   roi_hang trả True; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False|
| TH4. Mã đơn giặt không có trong hàng | Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)| roi_hang trả False; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False|

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value |$O(n)$ |Trong trường hợp xấu nhất phải duyệt tuần tự qua hết $n$ node từ head khi phần tử ở cuối hàng hoặc không tồn tại. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) |$O(1)$ |Chỉ cần cập nhật lại vài con trỏ (head, tail, prev.next) và giảm _size trong số thao tác cố định. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm (vẫn là $O(n)$ ở trường hợp xấu nhất), vì thao tác tìm node theo giá trị value vẫn phải duyệt tuần tự qua danh sách. Con trỏ prev có sẵn ở danh sách liên kết đôi chỉ giúp thao tác gỡ node thuận tiện hơn chứ không rút ngắn được bước tìm kiếm.
