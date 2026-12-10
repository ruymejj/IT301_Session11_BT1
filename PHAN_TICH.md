# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Không có | `Tin nhắn: Chào anh Hùng` | Tin nhắn không còn từ nào: `Tin nhắn: (trống)` (bẫy 3) |
| 2. Gõ một từ | Một từ (`str`), 1–20 ký tự, không có khoảng trắng ở giữa; khoảng trắng hai đầu được bỏ | `Tin nhắn: Chào anh Lan` | Từ trống, có khoảng trắng, dài hơn 20 ký tự: `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` (bẫy 5) |
| 3. Xóa từ cuối | Không có | `Đã xóa "Hùng". Tin nhắn: Chào anh` | Tin nhắn trống: `Lỗi: Tin nhắn đang trống` (bẫy 5) |
| 4. Hoàn tác | Không có | `Đã hoàn tác (gõ "Lan"). Tin nhắn: Chào anh` | Hoàn tác một lần xóa thì từ quay lại cuối: `Đã hoàn tác (xóa "Hùng"). Tin nhắn: Chào anh Hùng` (bẫy 1). Hết thao tác: `Lỗi: Không có thao tác để hoàn tác` (bẫy 3) |
| 5. Làm lại | Không có | `Đã làm lại (xóa "Hùng"). Tin nhắn: Chào anh` | Chưa hoàn tác gì, hoặc vừa gõ/xóa mới sau khi hoàn tác: `Lỗi: Không có thao tác để làm lại` (bẫy 2) |
| 6. Thoát | Không có | `Đã lưu bản nháp. Tạm biệt!` | Không có |
| Menu | Lựa chọn (`str`) từ `1` đến `6` | Chạy chức năng tương ứng | Giá trị khác: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` (bẫy 5) |

Khi có lỗi, tin nhắn và hai ngăn xếp giữ nguyên, chương trình in lại menu.

**Bẫy 4 (`peek`)** là yêu cầu của `ArrayStack`, không hiện trên menu: `peek()` trả về `_items[-1]` mà không xóa, nên gọi hai lần liên tiếp cho cùng phần tử và `size()` không đổi. Gọi `peek()` hoặc `pop()` khi rỗng báo `IndexError("ngăn xếp rỗng")`.

## 2. Luồng chương trình

```
tạo draft
gõ sẵn "Chào", "anh", "Hùng" bằng type_word

lặp:
    in menu, đọc lựa chọn
    thử:
        1: in tin nhắn
        2: đọc từ, type_word, in tin nhắn
        3: delete_word, in từ đã xóa và tin nhắn
        4: undo, in thao tác đã hoàn tác và tin nhắn
        5: redo, in thao tác đã làm lại và tin nhắn
        6: in lời chào, thoát vòng lặp
        khác: báo lựa chọn không hợp lệ
    nếu gặp ValueError:
        in "Lỗi: <thông báo>"
```

Các hàm nghiệp vụ:

- `type_word(draft, text)`: bỏ khoảng trắng hai đầu → kiểm tra hợp lệ → thêm từ vào cuối → push `("gõ", từ)` vào ngăn hoàn tác → xóa sạch ngăn làm lại.
- `delete_word(draft)`: kiểm tra còn từ → lấy từ cuối ra → push `("xóa", từ)` vào ngăn hoàn tác → xóa sạch ngăn làm lại.
- `undo(draft)`: kiểm tra ngăn hoàn tác → pop thao tác → làm ngược (`gõ` thì bỏ từ cuối, `xóa` thì thêm lại từ) → push vào ngăn làm lại.
- `redo(draft)`: kiểm tra ngăn làm lại → pop thao tác → làm lại (`gõ` thì thêm từ, `xóa` thì bỏ từ cuối) → push vào ngăn hoàn tác.

## 3. Hai ngăn xếp sau từng thao tác

Ký hiệu: `g(x)` là `("gõ", x)`, `x(y)` là `("xóa", y)`.

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Bắt đầu | Chào anh Hùng | [g(Chào), g(anh), g(Hùng)] | [] |
| 1. Xem tin nhắn | Chào anh Hùng | [g(Chào), g(anh), g(Hùng)] | [] |
| 3. Xóa từ cuối | Chào anh | [g(Chào), g(anh), g(Hùng), x(Hùng)] | [] |
| 2. Gõ "Lan" | Chào anh Lan | [g(Chào), g(anh), g(Hùng), x(Hùng), g(Lan)] | [] |
| 4. Hoàn tác | Chào anh | [g(Chào), g(anh), g(Hùng), x(Hùng)] | [g(Lan)] |

## 4. Đỉnh ở cuối hay ở đầu list

| Vị trí đỉnh | push | pop |
|---|---|---|
| Cuối list | `append(value)`: O(1) trung bình (amortized) | `pop()`: O(1) |
| Đầu list | `insert(0, value)`: O(n) | `pop(0)`: O(n) |

List của Python lưu các phần tử liên tiếp nhau trong bộ nhớ. Thêm hoặc xóa ở cuối không phải di chuyển phần tử nào (thỉnh thoảng list phải cấp phát thêm chỗ, nhưng chia đều vẫn là O(1)). Thêm hoặc xóa ở đầu thì toàn bộ n phần tử còn lại phải dịch một vị trí. Vì vậy nên đặt đỉnh ngăn xếp ở cuối list.
