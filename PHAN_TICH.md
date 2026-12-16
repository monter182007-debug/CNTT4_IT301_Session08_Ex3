# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Input | Output khi đúng | Trường hợp sai |
|---|---|---|---|
| Xem toàn bộ | Chọn xem toàn bộ | Các mã khách nối bằng `->` và tổng số khách | Chọn sai cách xem: `Lựa chọn không hợp lệ.` |
| Xem một trang | Vị trí bắt đầu | Tối đa 3 khách, kèm vị trí của từng khách | Vị trí không phải số: `Vị trí phải là số nguyên`; ngoài khoảng: `Vị trí phải từ 1 đến n` |
| Khách đặt cọc | Mã khách dạng `KH` và 3 chữ số | Thêm vào cuối và báo vị trí mới | Mã sai: `Mã khách phải có dạng KH và 3 chữ số`; mã trùng: `Khách <mã> đã có trong danh sách` |
| Chèn khách ưu tiên | Mã khách và vị trí từ 1 đến n + 1 | Chèn vào vị trí đã chọn và báo kết quả | Mã được kiểm tra trước vị trí; vị trí sai báo số nguyên hoặc khoảng hợp lệ |
| Hủy suất | Vị trí từ 1 đến n | Xóa khách ở vị trí đó và báo mã khách | Danh sách rỗng: `Danh sách đặt cọc đang trống`; vị trí sai báo số nguyên hoặc khoảng hợp lệ |
| Menu chính | Chọn từ 1 đến 5 | Thực hiện chức năng đã chọn; chọn 5 thì thoát | Lựa chọn sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Người dùng nhập vị trí từ 1, còn trong danh sách liên kết chỉ số bắt đầu từ 0. Mã khách được bỏ khoảng trắng ở hai đầu và đổi thành chữ hoa trước khi dùng. Các hàm nghiệp vụ chỉ xử lý dữ liệu; việc nhập và in ra do menu thực hiện.

## 2. Luồng chương trình

1. Tạo danh sách ban đầu gồm `KH101` đến `KH105`.
2. In menu chính, nhận lựa chọn và làm chức năng tương ứng.
3. Khi thêm hoặc chèn, kiểm tra mã đúng dạng và chưa có trong danh sách. Với chèn, sau đó kiểm tra vị trí rồi nối node mới.
4. Khi hủy hoặc xem trang, kiểm tra vị trí trước khi đi qua các node.
5. Nếu dữ liệu sai, in thông báo lỗi và quay lại menu. Nếu chọn thoát, kết thúc chương trình.

## 3. Sơ đồ con trỏ khi chèn, hủy

Mũi tên là liên kết `next`. Node cần thay đổi được ghi rõ bên dưới.

**Chèn vào vị trí 1**

```text
Trước: head -> A -> B -> None
        tail ------------^
Tạo X:  X -> None
Cho X.next trỏ đến A, rồi chuyển head sang X:
Sau:   head -> X -> A -> B -> None
               tail ------------^
```

Chỉ đổi `head` và `X.next`. Nếu danh sách rỗng, `head` và `tail` cùng trỏ đến X.

**Chèn vào giữa A và B**

```text
Trước: head -> A -> B -> C -> None
                   tail --------^
Cho X.next trỏ đến B, rồi đổi A.next sang X:
Sau:   head -> A -> X -> B -> C -> None
                       tail --------^
```

Node A là node đứng trước vị trí chèn, nên chỉ đổi `A.next` và `X.next`. `head` và `tail` không đổi.

**Chèn vào vị trí n + 1**

```text
Trước: head -> A -> B -> None
                   tail -^
Đổi B.next sang X, rồi chuyển tail sang X:
Sau:   head -> A -> B -> X -> None
                           tail -^
```

Đổi `tail.next` và `tail`. Nếu danh sách rỗng thì trường hợp này cũng là chèn vị trí 1.

**Hủy vị trí n**

```text
Trước: head -> A -> B -> C -> None
                       tail -^
Đổi B.next thành None, rồi chuyển tail về B:
Sau:   head -> A -> B -> None
                   tail -^
```

Node đứng trước node bị hủy sẽ nối đến `None`; sau đó `tail` chuyển về node đó. Nếu danh sách chỉ có một node, xóa node ấy thì cả `head` và `tail` cùng thành `None`.

## 4. Số node đi qua và Big-O

Với chỉ số `k` bắt đầu từ 0:

| Phương thức | Số node đi qua | Big-O |
|---|---|---|
| `get(k)` | Tối đa k + 1 node | O(n) |
| `insert_at(k)` | k node để đến node đứng trước vị trí cần chèn; chèn đầu không cần đi qua node nào | O(n) |
| `remove_at(k)` | k + 1 node nếu xóa từ giữa trở đi; xóa đầu cần 1 node | O(n) |
| `page(start)` | Kiểm tra số node, đi đến vị trí bắt đầu và lấy tối đa 3 node | O(n) |

Ở danh sách liên kết, chèn đầu chỉ cần nối con trỏ nên riêng thao tác chèn tốn O(1). Với `list` Python, chèn đầu phải dời các phần tử sang phải nên tốn O(n). Nếu cần tìm một vị trí bất kỳ trong danh sách liên kết thì vẫn phải đi từ `head`, nên cả việc tìm rồi chèn ở vị trí đó có thể tốn O(n).

## 5. So với list Python

`PreorderList` lưu khách bằng các node và con trỏ `next`, không dùng `list` Python để giữ danh sách khách. `list` Python tiện truy cập theo chỉ số, còn danh sách liên kết cần đi qua các node để tìm vị trí. Bù lại, khi đã đến đúng chỗ, việc chèn hoặc nối lại node chỉ cần đổi một vài con trỏ, không phải dời các khách khác.
