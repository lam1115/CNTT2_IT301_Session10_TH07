# Phân tích và thiết kế: cáp treo Vinpearl

## 1. Input / Output

| Chức năng      | Dữ liệu nhập (kiểu)                       | Kết quả khi hợp lệ                                               | Thông báo trong các bẫy                                                                  |
| -------------- | ----------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Xem hàng chờ   | Không có                                  | In danh sách vé theo thứ tự FIFO và số khách đang chờ / sức chứa | Nếu đầy, thêm `(đầy)`                                                                    |
| Khách xếp hàng | Số khách (`str`), từ 1 đến 10             | Cấp vé `CTxxxx` và thêm cả nhóm vào cuối hàng                    | Số khách sai: `Số khách phải từ 1 đến 10`; nhóm không đủ chỗ: `Hàng chờ chỉ còn <r> chỗ` |
| Cabin rời ga   | Không có                                  | Lấy tối đa 6 khách đầu hàng                                      | Hàng trống: `Không có khách đang chờ`                                                    |
| Chọn giải pháp | `1` hoặc `2` (`str`)                      | Chuyển QueueV1 / QueueV2 và giữ nguyên khách cùng thứ tự         | Lựa chọn khác: `Lựa chọn không hợp lệ.`                                                  |
| Đo so sánh     | Không có; dùng n = 20.000, 40.000, 80.000 | In thời gian hai giải pháp                                       | Không áp dụng                                                                            |
| Thoát          | `6` (`str`)                               | Kết thúc chương trình                                            | Lựa chọn không hợp lệ được thông báo và menu hiện lại                                    |

## 2. Luồng chương trình

1. Tạo ga mẫu sức chứa 12 và cấp sẵn 8 vé.
2. Hiển thị menu chính.
3. Nhận lựa chọn của người dùng.
4. Xem hàng: lấy danh sách bằng `items()` và in số khách đang chờ.
5. Khách xếp hàng: đọc số khách, kiểm tra 1–10 và kiểm tra còn đủ chỗ cho cả nhóm. Chỉ cấp vé khi cả nhóm có thể vào hàng.
6. Cabin rời ga: lấy tối đa 6 vé đầu hàng. Nếu hàng rỗng thì báo lỗi.
7. Chọn giải pháp: tạo hàng đợi mới cùng sức chứa, lần lượt đưa các vé cũ vào để giữ thứ tự.
8. Đo: đo riêng thời gian thực hiện `workload` trên hai cách cài đặt.
9. Thoát hoặc quay lại menu nếu lựa chọn không hợp lệ.

## 3. Hai giải pháp

### Giải pháp 1 – QueueV1 dùng list

- Dữ liệu được lưu trong list `_data`.
- `enqueue`: dùng `append()` để thêm cuối hàng.
- `dequeue`: dùng `pop(0)` để lấy đầu hàng.
- `peek`: đọc `_data[0]`.
- `size`: dùng `len(_data)`.
- `is_full`: so sánh số phần tử với sức chứa.
- `items`: trả về bản sao list để không làm thay đổi hàng đợi.

Độ phức tạp:

- `enqueue`: O(1) khấu hao.
- `dequeue`: O(n), vì các phần tử còn lại phải dịch về đầu.
- `peek`, `size`, `is_full`: O(1).
- `items`: O(n).

### Giải pháp 2 – QueueV2 dùng mảng vòng

Tạo list cố định `[None] * capacity` đúng một lần trong `__init__`. Dùng ba thuộc tính:

- `_front`: vị trí phần tử đầu hàng.
- `_size`: số phần tử hiện có.
- `_data`: vùng lưu trữ cố định.

Vị trí thêm cuối hàng được tính bằng:

`rear = (_front + _size) % capacity`

Sau khi thêm, tăng `_size`. Khi lấy đầu hàng, đọc `_data[_front]`, đặt ô đó về `None`, tăng `_front` theo vòng tròn và giảm `_size`.

`enqueue`, `dequeue`, `peek`, `size`, `is_full` đều O(1). `items()` duyệt theo thứ tự vòng tròn và tạo list kết quả O(n).

### Sơ đồ Bẫy 1 – Sức chứa 3

Ký hiệu `F` là vị trí đầu hàng.

| Thao tác | Vùng lưu trữ | Đầu hàng | Kết quả                  |
| -------- | ------------ | -------: | ------------------------ |
| Ban đầu  | `[_, _, _]`  |        0 | Hàng rỗng                |
| Thêm a   | `[a, _, _]`  |        0 | a                        |
| Thêm b   | `[a, b, _]`  |        0 | a, b                     |
| Thêm c   | `[a, b, c]`  |        0 | a, b, c                  |
| Lấy đầu  | `[_, b, c]`  |        1 | Lấy a                    |
| Thêm d   | `[d, b, c]`  |        1 | Hàng theo thứ tự b, c, d |

Ở QueueV1, mỗi lần `pop(0)` phải dịch chuyển các phần tử phía sau; khi lấy a, hai phần tử b và c phải dịch vị trí. Ở QueueV2, chỉ cập nhật chỉ số đầu và kích thước, không dời các phần tử còn lại.

## 4. So sánh

| Tiêu chí        | Giải pháp 1 – list                       | Giải pháp 2 – mảng vòng                                          |
| --------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| Tốc độ (Big-O)  | Thêm cuối O(1) khấu hao; lấy đầu O(n)    | Thêm cuối và lấy đầu O(1)                                        |
| Bộ nhớ          | Lưu các phần tử trong list, tự co giãn   | Cấp phát trước `capacity` ô, có thể còn ô trống                  |
| Độ dễ đọc       | Dễ hiểu, ít thuộc tính                   | Cần hiểu chỉ số đầu, kích thước và phép chia dư                  |
| Dễ bảo trì      | Code ngắn, dễ sửa                        | Cần cẩn thận khi cập nhật chỉ số vòng                            |
| Phù hợp ngày lễ | Kém hơn khi hàng dài và lấy đầu liên tục | Phù hợp hơn với hàng chờ lớn, thao tác hai đầu không dời phần tử |

### Kết quả đo trên máy thực hiện

Phiên bản Python: ........................................  
CPU / máy đo: ..............................................

|      n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
| -----: | ---------------: | ---------------: |
| 20.000 |         ........ |         ........ |
| 40.000 |         ........ |         ........ |
| 80.000 |         ........ |         ........ |

Nhận xét theo kết quả đo thực tế:

- Khi n tăng, thời gian QueueV1 tăng nhanh do mỗi lần lấy đầu phải dịch chuyển phần tử.
- QueueV2 không phải dịch chuyển phần tử khi lấy đầu, vì vậy thời gian tăng gần tuyến tính theo tổng số thao tác.
- Số đo cụ thể phụ thuộc máy và phiên bản Python; cần điền số đo từ lần chạy thực tế.

## 5. Lựa chọn và lý do

Chọn **QueueV2 – mảng vòng** cho hệ thống cáp treo Vinpearl. Khu chờ có sức chứa giới hạn và cần thêm, lấy khách thường xuyên ở hai đầu. Mảng vòng sử dụng vùng nhớ cố định, không dịch chuyển phần tử khi lấy khách, nên phù hợp với hàng chờ lớn trong ngày lễ.

QueueV1 vẫn dễ đọc và phù hợp để minh họa hàng đợi cơ bản, nhưng thao tác lấy đầu O(n) khiến hiệu năng giảm khi số lượng khách tăng.

_Điền phiên bản Python, thông tin máy và số đo benchmark thực tế trước khi nộp._
