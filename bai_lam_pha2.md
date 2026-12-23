# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:Nguyễn Tiến Đạt **
- **Lớp:CNTT4**
- **Link repository:https://github.com/tiendat1-cmy/HN-K25-CNTT4_CTDL-GT_H01..git**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://share.gemini.google/aeJ3qNIv96Kp**

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [X]  roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
2 passed, 1 warning in 0.02s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
 python kiem_chung.py
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False

```


| Trường hợp                                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| ---------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                       | đúng                      |                    |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng       | đúng                      |                    |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | đúng                      |                    |
| TH4. Mã tiêm chủng không có trong hàng                           | đúng                      |                    |

### b) Độ phức tạp của roi_hang


| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                     |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------ |
| Tìm node có giá trị value                                       | O(n)                         | Phải duyệt lần lượt từ head, xấu nhất là đi hết n node khi value ở cuối hoặc không có. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)                         | Chỉ đổi vài con trỏ (head, prev.next, tail) và giảm _size, không phụ thuộc n.                |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, roi_hang vẫn là O(n) vì vẫn phải duyệt tuần tự để tìm node; liên kết đôi chỉ giúp biết node đứng trước, mà bước gỡ vốn đã là O(1).
Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?
