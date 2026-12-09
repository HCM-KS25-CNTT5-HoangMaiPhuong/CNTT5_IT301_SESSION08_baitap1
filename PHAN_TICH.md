# Phân tích lỗi — Bài 1: Lỗi đếm và tìm bài hát trong danh sách phát Zing MP3

## 1. Chạy tay `count()` trên danh sách bốn bài

Danh sách ban đầu: `ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`

| Thời điểm | `current` (node hiện tại) | `current.next` | Điều kiện `current.next is not None` | `total` (sau bước) |
| :--- | :--- | :--- | :--- | :---: |
| Khởi tạo | `ZM001` | `ZM002` | `True` (vào vòng 1) | `0` |
| Sau vòng lặp 1 | `ZM002` | `ZM003` | `True` (vào vòng 2) | `1` |
| Sau vòng lặp 2 | `ZM003` | `ZM004` | `True` (vào vòng 3) | `2` |
| Sau vòng lặp 3 | `ZM004` | `None` | `False` (dừng vòng lặp) | `3` |

- **Vòng lặp dừng khi `current` đang ở node:** `ZM004` (node cuối cùng).
- **Node đó đã được đếm chưa?** **Chưa.** Vì điều kiện kiểm tra `current.next is not None` bị `False` ngay khi `current` trỏ tới `ZM004`, nên vòng lặp dừng trước khi tăng `total` cho node cuối cùng. Do đó hàm trả về `3` thay vì `4`.

---

## 2. Cần đổi điều kiện của vòng `while` trong `count` thành gì?

Đổi từ:
```python
while current.next is not None:
```
thành:
```python
while current is not None:
```

---

## 3. Vì sao `empty.count()` báo `AttributeError: 'NoneType' object has no attribute 'next'`? Sau khi đổi điều kiện ở câu trên, lỗi này còn không?

- **Nguyên nhân:** Với danh sách rỗng `empty`, `self.head` là `None`, nên khi gán `current = self.head` thì `current` có giá trị `None`. Ở dòng `while current.next is not None:`, chương trình cố gắng truy cập thuộc tính `.next` trên đối tượng `None` (kiểu `NoneType`), gây ra `AttributeError`.
- **Sau khi đổi điều kiện thành `while current is not None:`:** **Lỗi này không còn nữa.** Khi danh sách rỗng (`current` là `None`), điều kiện `current is not None` trả về `False` ngay lập tức mà không truy cập `.next`, vòng lặp không thực thi và hàm trả về `0`.

---

## 4. Trong `find`, biến nào đang bị dời đi sau mỗi vòng lặp? Sau lệnh `find("ZM003")`, `head` đang trỏ tới node nào?

- Biến đang bị dời đi sau mỗi vòng lặp là **`self.head`** (do câu lệnh `self.head = self.head.next`).
- Sau lệnh `find("ZM003")`, **`self.head` đang trỏ tới node `ZM003`**, khiến danh sách phát chỉ còn `ZM003 -> ZM004 -> None`.

---

## 5. Các node `ZM001`, `ZM002` còn nằm trong bộ nhớ không, và còn cách nào đi tới chúng không?

- **Còn cách nào đi tới chúng không?** **Không.** Trong danh sách liên kết đơn, `self.head` là lối vào duy nhất để duyệt danh sách và các node chỉ liên kết một chiều qua `.next`. Khi `self.head` đã bị dời sang `ZM003`, không còn đường đi nào từ `playlist` tới `ZM001` hay `ZM002`.
- **Chúng còn nằm trong bộ nhớ không?** Do không còn biến hay tham chiếu nào trỏ tới `ZM001` (và `ZM002` chỉ còn được trỏ bởi `ZM001.next`), cơ chế quản lý bộ nhớ của Python (reference counting / garbage collector) sẽ tự động giải phóng các node này khỏi bộ nhớ ngay khi chúng mất tham chiếu. Về mặt chương trình, chúng đã bị mất hoàn toàn.

---

## 6. Vì sao `find("ZM999")` trả về `2`? Khi không tìm thấy, `find` phải trả về gì?

- **Vì sao trả về `2`:**
  - Sau lệnh `find("ZM003")` trước đó, danh sách chỉ còn lại 2 node: `ZM003 -> ZM004 -> None`.
  - Khi gọi `find("ZM999")`, vòng lặp duyệt qua `ZM003` (`position` tăng lên `1`, `self.head` sang `ZM004`), rồi duyệt qua `ZM004` (`position` tăng lên `2`, `self.head` sang `None`) thì dừng vòng lặp.
  - Do dòng cuối của hàm viết `return position` thay vì `return None`, hàm trả về giá trị cuối của `position` là **`2`** (đồng thời làm `self.head` thành `None`, khiến danh sách trống trơn).
- **Khi không tìm thấy, `find` phải trả về:** **`None`**.

---

## 7. Viết lại vòng lặp của `find` với biến `current`

```python
def find(self, code):
    position = 0
    current = self.head
    while current is not None:
        if current.value == code:
            return position
        current = current.next
        position += 1
    return None
```

---

## 8. `count` và `find` có Big-O thời gian là bao nhiêu (n là số bài)? Vì sao?

- **`count()` có độ phức tạp thời gian là `O(n)`:** Vì danh sách không lưu sẵn biến đếm số phần tử, để đếm toàn bộ bài hát, thuật toán phải duyệt tuần tự qua tất cả `n` node từ `head` đến `None`, mỗi node thực hiện số phép toán hằng số `O(1)`.
- **`find(code)` có độ phức tạp thời gian là `O(n)`** (xấu nhất và trung bình; tốt nhất là `O(1)` khi bài cần tìm nằm ở ngay `head`): Vì danh sách liên kết đơn không cho phép truy cập trực tiếp theo chỉ số, thuật toán phải duyệt tuần tự từ `head`. Trong trường hợp xấu nhất (bài cần tìm nằm ở cuối danh sách hoặc không tồn tại), hàm phải duyệt hết cả `n` node.
