# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
code ban đầu là while i < len(orders) - 1 làm cho i chỉ nhận các giá trị 0,1,2 đơn hàng ở vị trí 3
sẽ không bao giờ được xét 
## 2. Bảng chạy tay lần tra DH0903

| Lượt  | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|-------| |                     
| 1 |   | 0 |   1   | |DH0901 - Đã giao                   
| 2 |   | 1 |   1   | |DH0902 - Đã hủy                     
| 3 |   | 1 |   1   | |DH0902 - Đã hủy                     

Vì sao vòng lặp không dừng:
vì từ lượt 2 đổ đi giá trị i khoogn còn thay đổi , lệnh continue bỏ qua phần còn lại của lần lặp,
cả phần code i += 1 nên điều kiện vòng lặp luôn đúng làm vòng lặp k dừng

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
dòng continue làm bỏ qua i += 1. cách viết lại: 
        checked += 1
        if orders[i]["status"] != "Đã hủy":
            if orders[i]["code"] == code:
                return i, checked
        i += 1
## 4. Đơn đã hủy có được cộng vào checked không
 code kiểm tra trạng thái rồi continue trước khi được cộng vào checked nên không đơn hủy không cộng vào checked
## 5. Tra mã DH0902 phải trả về gì
Tra DH0902 phải trả về (None, 3).
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Trường hợp tốt nhất: 1 đơn được xét, khi mã cần tìm nằm ở vị trí đầu tiên và đơn đó không bị hủy
Trường hợp xấu nhất: n đơn được xét, khi mã nằm ở vị trí cuối, không tồn tại trong danh sách, 
hoặc chỉ khớp với đơn đã hủy nên phải tiếp tục tìm
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | orders = [
            {"code": "DH1001", "status": "Đang giao"},
            {"code": "DH1002", "status": "Đã giao"},]
          find_order(orders, "DH1002") kết quả mong đợi : (1,2) ; kết quả sau sửa : (1,2)
| Mã không có |orders = [
                {"code": "DH1001", "status": "Đang giao"},
                {"code": "DH1002", "status": "Đã giao"},] 
               find_order(orders, "DH9999") Kết quả mong đợi: (None, 2) ; kết quả sau sửa : (None , 4)
| Danh sách rỗng | orders = []
                find_order(orders, "DH1001") kết quả mong đợi : (None,0) kết quả sau sửa : (None , 0)
