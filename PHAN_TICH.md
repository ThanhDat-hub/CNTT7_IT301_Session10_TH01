# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Không | `Tin nhắn: <nội dung>` | Chưa có từ nào: `Tin nhắn: (trống)` |
| 2. Gõ một từ | `str`: một từ | `Tin nhắn: <nội dung>` | Trống, có khoảng trắng ở giữa, dài hơn 20 ký tự: `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| 3. Xóa từ cuối | Không | `Đã xóa "<từ>". Tin nhắn: <nội dung>` | Tin nhắn trống: `Lỗi: Tin nhắn đang trống` |
| 4. Hoàn tác | Không | `Đã hoàn tác (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung>` | Hết thao tác: `Lỗi: Không có thao tác để hoàn tác` |
| 5. Làm lại | Không | `Đã làm lại (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung>` | Ngăn làm lại rỗng: `Lỗi: Không có thao tác để làm lại` |
| 6. Thoát | Không | `Đã lưu bản nháp. Tạm biệt!` | Không |
| Menu | `str`: 1 đến 6 | Chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

Các bẫy dữ liệu:
- Bẫy 1: hoàn tác một lần xóa thì từ được thêm lại vào cuối tin nhắn.
- Bẫy 2: gõ hoặc xóa mới sau khi hoàn tác thì ngăn làm lại bị xóa sạch.
- Bẫy 3: hoàn tác hết thì tin nhắn là `(trống)`, hoàn tác tiếp thì báo lỗi.
- Bẫy 4: `peek` chỉ đọc phần tử cuối, gọi nhiều lần `size` không đổi.
- Bẫy 5: dữ liệu sai chỉ in thông báo, không thay đổi tin nhắn và hai ngăn xếp.

## 2. Luồng chương trình

```
tạo Draft, gõ sẵn "Chào", "anh", "Hùng"
lặp:
    in menu, đọc lựa chọn
    thử:
        1: in tin nhắn
        2: đọc từ -> type_word -> in tin nhắn
        3: delete_word -> in từ đã xóa và tin nhắn
        4: undo -> in thao tác và tin nhắn
        5: redo -> in thao tác và tin nhắn
        6: in lời chào, thoát vòng lặp
        khác: in lựa chọn không hợp lệ
    nếu ValueError: in "Lỗi: <thông báo>"
    nếu hết dữ liệu nhập hoặc Ctrl+C: thoát
```

- `type_word`: bỏ khoảng trắng hai đầu, kiểm tra, thêm từ, đẩy `("gõ", từ)` vào ngăn hoàn tác, xóa ngăn làm lại.
- `delete_word`: kiểm tra trống, bỏ từ cuối, đẩy `("xóa", từ)` vào ngăn hoàn tác, xóa ngăn làm lại.
- `undo`: kiểm tra rỗng, lấy thao tác, làm ngược lại, đẩy sang ngăn làm lại.
- `redo`: kiểm tra rỗng, lấy thao tác, thực hiện lại, đẩy về ngăn hoàn tác.

## 3. Hai ngăn xếp sau từng thao tác

Ký hiệu: g = gõ, x = xóa. Ví dụ `g:Chào` là `("gõ", "Chào")`.

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Bắt đầu | Chào anh Hùng | [g:Chào, g:anh, g:Hùng] | [] |
| 1. Xem | Chào anh Hùng | [g:Chào, g:anh, g:Hùng] | [] |
| 3. Xóa từ cuối | Chào anh | [g:Chào, g:anh, g:Hùng, x:Hùng] | [] |
| 2. Gõ "Lan" | Chào anh Lan | [g:Chào, g:anh, g:Hùng, x:Hùng, g:Lan] | [] |
| 4. Hoàn tác | Chào anh | [g:Chào, g:anh, g:Hùng, x:Hùng] | [g:Lan] |

## 4. Đỉnh ở cuối hay ở đầu list

| Vị trí đỉnh | push | Big-O | pop | Big-O |
|---|---|---|---|---|
| Cuối list | `append(value)` | O(1) phân bổ | `pop()` | O(1) |
| Đầu list | `insert(0, value)` | O(n) | `pop(0)` | O(n) |

Nên đặt đỉnh ở cuối list vì thêm và lấy ở cuối không phải dời các phần tử khác. Nếu đặt ở đầu, mỗi lần thêm hoặc lấy đều phải dời toàn bộ phần tử còn lại một ô, tin nhắn càng nhiều thao tác thì càng chậm.