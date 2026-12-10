Phân tích hệ thống danh sách đặt cọc CellphoneS

Dữ liệu và kết quả

PreorderList lưu các mã khách bằng Node liên kết đơn. head trỏ khách đầu, tail trỏ khách cuối. count trả về số node. add_last thêm mã hợp lệ vào cuối và cập nhật tail. get nhận chỉ số từ 0 và trả mã tại node đó. insert_at nhận chỉ số từ 0 đến số phần tử, chèn node mới và trả về danh sách sau khi liên kết. remove_at nhận chỉ số từ 0 đến số phần tử trừ một, tháo node và trả mã bị hủy.

deposit nhận chuỗi mã, chuẩn hóa bằng bỏ khoảng trắng và viết hoa, kiểm tra dạng KH cộng ba chữ số và kiểm tra trùng trước khi thêm cuối. Kết quả là mã và vị trí mới, vị trí bằng số khách trước khi thêm cộng một. prioritize kiểm tra mã trước, sau đó kiểm tra vị trí từ 1 đến n cộng 1 rồi chèn. cancel_at kiểm tra danh sách rỗng, kiểm tra vị trí từ 1 đến n rồi xóa. page nhận vị trí bắt đầu hợp lệ và trả tối đa ba cặp vị trí, mã; trang cuối có thể ít hơn ba khách.

Nếu mã sai, báo Mã khách phải có dạng KH và 3 chữ số. Nếu trùng, báo Khách KHxxx đã có trong danh sách. Vị trí không phải số nguyên báo Vị trí phải là số nguyên. Vị trí ngoài giới hạn báo Vị trí phải từ 1 đến giới hạn. Hủy danh sách rỗng báo Danh sách đặt cọc đang trống. Menu sai báo đúng thông báo riêng của menu.

Luồng chương trình

Khởi tạo danh sách mẫu. In menu chính. Với xem danh sách, chọn toàn bộ để duyệt từ head và in chuỗi liên kết cùng tổng số khách; chọn trang để đọc vị trí bắt đầu và in tối đa ba node. Với đặt cọc, đọc mã, kiểm tra, thêm sau tail. Với ưu tiên, đọc mã rồi vị trí, chèn đầu, giữa hoặc cuối. Với hủy, đọc vị trí, tháo node và cập nhật head hoặc tail. Lựa chọn 5 in thông báo kết thúc.

Sơ đồ con trỏ

Chèn đầu: node mới trỏ đến head cũ, sau đó head trỏ node mới. Nếu danh sách rỗng, head và tail cùng trỏ node mới.

Chèn giữa: node trước vị trí giữ nguyên; node mới trỏ node sau, rồi node trước trỏ node mới.

Chèn cuối: node mới trỏ None, tail cũ trỏ node mới, tail cập nhật node mới. Nếu danh sách rỗng cũng cập nhật cả head.

Hủy cuối: node trước cuối được tìm thấy, next của node đó đổi thành None và tail lùi về node đó. Hủy đầu làm head chuyển sang node kế; hủy node duy nhất đặt cả head và tail thành None.

Số node đi qua và độ phức tạp

Để truy cập vị trí k theo cách đếm từ 1, cần đi qua k node, nên get là O(k), xấu nhất O(n). Insert ở vị trí k cần đi đến node trước vị trí đó, tối đa k trừ một node, nên O(k), xấu nhất O(n). Remove tương tự O(k), xấu nhất O(n). Page đi đến vị trí bắt đầu rồi đọc tối đa ba node, có độ phức tạp O(start + 3), viết gọn là O(n) theo n và O(1) bộ nhớ phụ ngoài kết quả trang.

Danh sách Python khi chèn vị trí 1 phải dịch toàn bộ n phần tử, thời gian O(n). Danh sách liên kết chỉ đổi một liên kết sau khi đã có vị trí, nhưng vẫn phải đi qua k node để tìm vị trí; tại đầu là O(1). Cả hai cấu trúc đều không dùng list Python để lưu dữ liệu trong PreorderList.

Chạy tay trên danh sách mẫu

Ban đầu head KH101, sau đó KH102, KH103, KH104, tail KH105.

Chèn KH200 vị trí 1: KH200 trỏ KH101 và head đổi sang KH200.

Chèn KH201 vị trí 7 sau KH106: node KH106 trỏ KH201 và tail đổi sang KH201.

Hủy vị trí 8 khi tail là KH201: node trước đó trỏ None, tail đổi về node trước.

Kiểm chứng sửa lỗi

Gán customers = [..] bên trong hàm sẽ tạo list mới, biến bên ngoài vẫn trỏ list cũ nên không đáp ứng sửa tại chỗ. Cài đặt hiện tại chỉ thay đổi next, head và tail trên chính đối tượng PreorderList; do đó mọi tham chiếu đến đối tượng đều thấy cùng dữ liệu.

Các phương thức duyệt liên kết không tạo list Python để lưu danh sách. Bộ nhớ phụ của thao tác chèn, hủy và lấy phần tử là O(1), ngoài biến duyệt; thời gian phụ thuộc số node phải đi qua.
