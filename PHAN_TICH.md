# Phân tích lỗi trình phát Zing MP3

## Lần theo giá trị `current`

Sau `play_first()`, `current` trỏ tới node `ZM001`. Sau `next_song()`, nó trỏ tới node `ZM002`.

`prev_song()` trong mã cũ lại gán `current = current.next`, tức đi theo liên kết tiến. Vì vậy từ `ZM002`, nó tới `ZM003`, trong khi thao tác lùi đúng phải đi theo `prev` để về `ZM001`. Sửa dòng gán thành `self.current = self.current.prev`.

Sau lần bấm “Bài trước” thứ nhất theo mã cũ, `current` đang ở `ZM003`. Ở lần bấm thứ hai, `ZM003.next` là `None`, nên phép gán `self.current = self.current.next` làm `current` thành `None`. Dòng trả về sau đó đọc `self.current.value`; vì `None` không có thuộc tính `value`, Python báo `AttributeError: 'NoneType' object has no attribute 'value'`.

Sau phép gán lỗi, đối tượng `Player` không còn giữ node của bài nào trong `current`, nên không biết bài nào đang được chọn. Cần kiểm tra biên trước khi gán để giữ nguyên node hiện tại khi không thể di chuyển. Điều kiện chỉ dựa vào `current` là:

- Đang ở bài cuối: `self.current is not None and self.current.next is None`.
- Đang ở bài đầu: `self.current is not None and self.current.prev is None`.

## Trường hợp chưa phát bài nào

Với trình phát mới, `current` là `None`. Gọi `next_song()` theo mã cũ sẽ đánh giá `self.current.next` ngay trong dòng `self.current = self.current.next` và báo `AttributeError: 'NoneType' object has no attribute 'next'`.

Nếu danh sách trống, `play_first()` cũ gán `current = head` (cũng là `None`), rồi dòng `return "Đang phát: " + self.current.value` báo lỗi vì truy cập `value` trên `None`. Cần kiểm tra danh sách trước: giữ `current = None` và trả về `Danh sách phát đang trống.`

## Độ phức tạp

Với danh sách liên kết đôi, mỗi lần bấm nút cần tối đa một lần kiểm tra và một lần đi theo con trỏ `prev` hoặc `next`, nên tốn `O(1)` bước dù danh sách có 3 hay 3.000 bài.

Với danh sách liên kết đơn, đi tới bài sau vẫn tốn `O(1)`, nhưng đi tới bài trước cần bắt đầu từ đầu danh sách và lần theo `next` để tìm node đứng trước bài hiện tại. Trường hợp xấu nhất phải duyệt toàn bộ danh sách, nên tốn `O(n)` bước.
