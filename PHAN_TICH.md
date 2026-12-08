# Phân tích và thiết kế: minigame Shopee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Ghi nhớ lượt tham gia| text: str| Thêm vào cuối turns, in: Đã ghi lượt của <mã 6 chữ số>. Tổng <số lượt> lượt| Mã < 0, > 999999, có chữ, rỗng -> Lỗi: Mã người dùng phải là số từ 0 đến 999999|
| Danh sách người chơi| sub: str| In <k> người chơi: <tối đa 10 mã đầu, đủ 6 chữ số> (giữ thứ tự lượt đầu; turns rỗng -> 0 người chơi:)| Chọn khác 1/2 -> Lựa chọn không hợp lệ.|
| Số lượt của 1 người tham gia| text: str| In <mã 6 chữ số> đã lắc <số lượt> lượt. (chưa từng lắc -> 0 lượt)| Mã sai định dạng / ngoài 0..999999 → Lỗi: Mã người dùng phải là số từ 0 đến 999999|
| Đo so sánh 2 giải pháp| | In bảng n \| giải pháp 1 (ms) \| giải pháp 2 (ms) với n = 2000, 4000, 8000| Không có (tạo sẵn bằng make_big_turns(n))|
| Thoát, Menu| choice: str| Chọn 5 -> Đã khóa minigame. Tạm biệt! và thoát| Menu khác 1..5 → Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.|

## 2. Luồng chương trình
```
Khởi tạo turns = make_turns() (8 lượt mẫu).
Lặp while True: gọi show_menu() → đọc choice:
    "1": đọc mã → gọi add_turn(turns, text) → thành công in xác nhận; gặp ValueError in Lỗi: <thông báo>.
    "2": in menu phụ 1. Giải pháp 1  2. Giải pháp 2 → gọi unique_v1(turns) hoặc unique_v2(turns) và in 10 mã đầu; sai lựa chọn in Lựa chọn không hợp lệ..
    "3": đọc & kiểm tra mã hợp lệ 0..999999 → gọi count_turns(turns, user) và in số lượt; sai in lỗi.
    "4": gọi benchmark(SIZES) và in bảng thời gian.
    "5": in lời chào tạm biệt và break.
    Khác: in thông báo menu sai và lặp tiếp (không dừng chương trình vì lỗi nhập).
```

## 3. Hai giải pháp

### Giải pháp 1 - Đo tuyến tính trên danh sách kết quả
- Ý tưởng: Duyệt từng mã u trong turns, kiểm tra u not in result; nếu chưa có thì append(u) vào result

- Minh họa:
    - 100245 chưa có → result = [100245]

    - 532001 chưa có → [100245, 532001]

    - 100245 đã có → bỏ qua

    - 777777 chưa có → [100245, 532001, 777777]

    - 532001, 100245 đã có → bỏ qua

    - 3 chưa có → [100245, 532001, 777777, 3]

    - 888120 chưa có → [100245, 532001, 777777, 3, 888120]

- Mã giả: 
```
result = []
với mỗi u trong turns:
    nếu u chưa có trong result:
        thêm u vào cuối result
trả về result

```

- Số phần tử bị xét (trường hợp xấu nhất): Khi cả n lượt đều khác nhau, phần tử thứ i phải dò qua i - 1 phần tử đã có trong result → tổng số phần tử bị xét là: n(n - 1) / 2 => O(n^2)

### Giải pháp 2 - Mảng đánh dấu trực tiếp bằng list

- Ý tưởng: Khởi tạo seen = [False] * (MAX_ID + 1). Duyệt từng u trong turns; nếu seen[u] là False thì bật seen[u] = True và append(u) vào result.

- Minh họa:
    - 100245: seen[100245] là False → đặt True, result = [100245]
  
    - 532001: seen[532001] là False → đặt True, result = [100245, 532001]
  
    - 100245: seen[100245] đã True → bỏ qua ngay trong O(1)

    - Tiếp tục tương tự với 777777, 532001 (bỏ), 100245 (bỏ), 3, 888120 → kết quả [100245, 532001, 777777, 3, 888120].

- Mã giả: 
```
seen = [False] * (MAX_ID + 1)
result = []
với mỗi u trong turns:
    nếu not seen[u]:
        seen[u] = True
        thêm u vào cuối result
trả về result
```
## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(n^2) - Chậm khi n tăng| O(n + M) gần như phẳng ở n nhỏ; 300.000 lượt chỉ xấp xỉ 20 ms|
| Bộ nhớ phụ (getsizeof) | O(1)| O(M)|
| Độ dễ đọc | Rất ngắn gọn, trực quan| Ngắn gọn, dễ hiểu|
| Dễ bảo trì | Không phụ thuộc miền giá trị của mã| Phụ thuộc MAX_ID, nếu mã đổi sang chuỗi hoặc phạm vi quá lớn thì phải đổi cách làm|
| Phù hợp đợt 12.12 | Không phù hợp do hàng trăn nghìn lượt sẽ mất hàng chục s đến vài phút| Rất phù hợp (xử lí 300.000 lượt trong 0,02 s)|

Phiên bản Python, máy đo:

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 2.000 | 5.56| 2.47|
| 4.000 | 25.66| 2.72|
| 8.000 | 124.84| 2.74|

Lựa chọn và lý do: Chọn Giải pháp 2. Với ~7.63 MB RAM hoàn toàn chấp nhận được trên máy tính hiện đại, giải pháp 2 đạt tốc độ O(n + M), xử lý 300.000 lượt đợt 12.12 chỉ trong ~20 ms, giữ đúng thứ tự lượt đầu tiên và tuân thủ ràng buộc không dùng dict/set.
