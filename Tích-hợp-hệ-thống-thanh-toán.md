#####I. Mô hình hoạt động
<br/>
![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/fullsize_distr.jpg_zps85plq2sw.png)
         
#####II. Các hình thức và mệnh giá thanh toán
1. <b>Thẻ cào</b>: Là hình thức thanh toán cho phép tài khoản sử dụng các loại thẻ cào của nhà mạng (Viettel, MobiFone, VinaPhone) hoặc nhà phát hành (Gate, Vcoin, Zing) để thanh toán cho ứng dụng của Nhà phát triển.

   <b> Các mệnh giá (cho tất các các loại thẻ):</b>
    - 10.000 VND<br/>
    - 20.000 VND<br/>
    - 30.000 VND<br/>
    - 50.000 VND<br/>
    - 100.000 VND<br/>
    - 200.000 VND<br/>
    - 300.000 VND<br/>
    - 500.000 VND<br/>
2. <b>Internet Banking</b>: Là hình thức thanh toán cho phép tài khoản sử dụng tài khoản ngân hàng (có đăng ký dịch vụ Internet Banking) để thanh toán cho ứng dụng của Nhà phát triển.
    Các mệnh giá thanh toán phải lớn hơn ```20.000 (VND)``` và nhỏ hơn ```2.000.000 (VND)```.

3. <b>Google Play</b>: Là hình thức thanh toán cho phép tài khoản sử dụng tài khoản trên các kho ứng dụng Google Play để thanh toán cho ứng dụng của nhà phát triển.
    Hình thức thanh toán này chỉ sử dụng trên các ứng dụng được phát hành trên Google Play.
    Các mệnh giá tuân theo quy định của Google Play.

4. <b>SMS</b>: Là hình thức thanh toán cho phép người dùng nhắn tin trực tiếp đến nhà mạng để thanh toán cho ứng dụng của Nhà phát triển.

   <b> Các mệnh giá (cho tất các các loại thẻ):</b>
    - 1.000 VND<br/>
    - 2.000 VND<br/>
    - 3.000 VND<br/>
    - 4.000 VND<br/>
    - 5.000 VND<br/>
    - 10.000 VND<br/>
    - 15.000 VND<br/>


#####III. Thông báo giao dịch tức thời
1. <b>Thông báo giao dịch tức thời (Instant Payment Notification - IPN) là gì?</b>

    Ngay sau khi tài khoản hoàn thành giao dịch, hệ thống Ingame sẽ gửi thông báo giao dịch sang hệ thống của Nhà phát triển.
2. <b>Lựa chọn đường dẫn ```(callback_url)``` để gửi thông báo như thế nào?</b>

    Nếu Nhà phát triển khai báo biến ```callback_url``` trong hàm ```InGameSDK.getInstance().init()``` của InGameSDK, giá trị của biến này sẽ được sử dụng để làm đường dẫn để gửi thông báo. Ngược lại sẽ sử dụng đường dẫn mặc định khi đăng ký ứng dụng trên trang web của Ingame.
	
3. <b>Thông báo được gửi như thế nào?</b>

    Tuỳ theo hình thức thanh toán mà tài khoản sử dụng, hệ thống Ingame sẽ gửi các thông báo khác nhau đến hệ thống của Nhà phát triển.
   
   Trong trường hợp hệ thống Ingame gởi sang hệ thống Nhà phát triển nhưng không thành công hoặc nhận được giá trị trả về là 0 từ hệ thống của nhà phát triển. Hệ thống Ingame sẽ ngay lập tức gửi lại thông báo đó 2 lần và nếu vẫn không thành công, hệ thống Ingame sẽ gọi lại 3 lần tiếp theo sau 100 giây cho đến khi nhận được giá trị trả về là 1.
    
    3.1. <b>Hình thức thanh toán Thẻ cào</b>
    
    a. <b> Phương thức gởi dữ liệu</b>: HTTP/GET<br/>
b. <b>Tham số</b></br>

- ```status```: Integer (Trạng thái giao dịch: 1 - thành côngl, 0 -Thất bại)
- ```app_id```: String (AppID được cấp bởi Ingame)
- ```transaction_id```: String (ID của mỗi giao dịch, được tạo ra bởi Ingame)
- ```transaction_type```: CARD (Loại giao dịch - Thẻ cào, Internet Banking,....) 
- ```amount```: Float (Lượng tiền giao dịch)
- ```currency```: String (Đơn vị tiền tệ - VND, USD, ...)
- ```game_order```: String (Mã code được tạo ra bởi Nhà phát triển, dùng để chứng thực giao dịch)
- ```country_code```: String (Mã quốc gia - VN)
- ```response_time```:  String (Thời gian giao dịch)
- ```user_id```: Integer (Số ID của người dùng)
- ```username```: String (Tên của người dùng)
- ```card_code```: String (Mã sô thẻ nạp)
- ```card_serial```: String (Số sêri của thẻ nạp)
- ```card_vendor```: String (Nhà cung cấp: VIETTEL- Viettel mobile card, VINAPHONE – VinaPhone mobile card, MOBIFONE – MobiFone mobile card, FPT - FPT Gate Card, VNPTEPAY – MegaCard)
- ```hash```: String (Mã băm bảo mật nhằm xác nhận thông báo được gửi bởi hệ thống Ingame)

<b>Ghi chú:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + card_code + card_serial + card_vendor + app_secret);```

3.2. <b>Hình thức thanh toán Internet Banking</b>
    
a. <b>Phương thức gởi dữ liệu</b>: HTTP/GET<br/>
b. <b>Tham số</b></br>
- ```status```: Integer (Trạng thái giao dịch: 1 - thành côngl, 0 -Thất bại)
- ```app_id```: String (AppID được cấp bởi Ingame)
- ```transaction_id```: String (ID của mỗi giao dịch, được tạo ra bởi Ingame)
- ```transaction_type```: BANK (Loại giao dịch - Thẻ cào, Internet Banking,....) 
- ```amount```: Float (Lượng tiền giao dịch)
- ```currency```: String (Đơn vị tiền tệ - VND, USD, ...)
- ```game_order```: String (Mã code được tạo ra bởi Nhà phát triển, dùng để chứng thực giao dịch)
- ```country_code```: String (Mã quốc gia - VN)
- ```response_time```:  String (Thời gian giao dịch)
- ```user_id```: Integer (Số ID của người dùng)
- ```username```: String (Tên của người dùng)
- ```bank_id```: String (Mã phiên giao dịch do ngân hàng cung cấp)
- ```hash```: String (Mã băm bảo mật nhằm xác nhận thông báo được gửi bởi hệ thống Ingame)

<b>Ghi chú:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + bank_id + app_secret);```

3.3. <b>Hình thức thanh toán qua Google Play</b>
    
a. <b>Phương thức gởi dữ liệu</b>: HTTP/GET<br/>
b. <b>Tham số</b></br>
- ```status```: Integer (Trạng thái giao dịch: 1 - thành côngl, 0 -Thất bại)
- ```app_id```: String (AppID được cấp bởi Ingame)
- ```transaction_id```: String (ID của mỗi giao dịch, được tạo ra bởi Ingame)
- ```transaction_type```: GOOGLE (Loại giao dịch - Thẻ cào, Internet Banking,....) 
- ```amount```: Float (Lượng tiền giao dịch)
- ```currency```: String (Đơn vị tiền tệ - VND, USD, ...)
- ```game_order```: String (Mã code được tạo ra bởi Nhà phát triển, dùng để chứng thực giao dịch)
- ```country_code```: String (Mã quốc gia - VN)
- ```response_time```:  String (Thời gian giao dịch)
- ```user_id```: Integer (Số ID của người dùng)
- ```username```: String (Tên của người dùng)
- ```google_id```: String (Mã phiên giao dịch do google cung cấp)
- ```hash```: String (Mã băm bảo mật nhằm xác nhận thông báo được gửi bởi hệ thống Ingame)

<b>Ghi chú:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + google_id + app_secret);```

3.4. <b>Hình thức thanh toán qua Apple Store</b>
    
a. <b>Phương thức gởi dữ liệu</b>: HTTP/GET<br/>
b. <b>Tham số</b></br>
- ```status```: Integer (Trạng thái giao dịch: 1 - thành côngl, 0 -Thất bại)
- ```app_id```: String (AppID được cấp bởi Ingame)
- ```transaction_id```: String (ID của mỗi giao dịch, được tạo ra bởi Ingame)
- ```transaction_type```: APPLE (Loại giao dịch - Thẻ cào, Internet Banking,....) 
- ```amount```: Float (Lượng tiền giao dịch)
- ```currency```: String (Đơn vị tiền tệ - VND, USD, ...)
- ```game_order```: String (Mã code được tạo ra bởi Nhà phát triển, dùng để chứng thực giao dịch)
- ```country_code```: String (Mã quốc gia - VN)
- ```response_time```:  String (Thời gian giao dịch)
- ```user_id```: Integer (Số ID của người dùng)
- ```username```: String (Tên của người dùng)
- ```apple_id```: String (Mã phiên giao dịch do apple cung cấp)
- ```hash```: String (Mã băm bảo mật nhằm xác nhận thông báo được gửi bởi hệ thống Ingame)

<b>Ghi chú:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + apple_id + app_secret);```

3.5. <b>Hình thức thanh toán qua SMS điện thoại</b>
    
a. <b>Phương thức gởi dữ liệu</b>: HTTP/GET<br/>
b. <b>Tham số</b></br>
- ```status```: Integer (Trạng thái giao dịch: 1 - thành côngl, 0 -Thất bại)
- ```app_id```: String (AppID được cấp bởi Ingame)
- ```transaction_id```: String (ID của mỗi giao dịch, được tạo ra bởi Ingame)
- ```transaction_type```: SMS (Loại giao dịch - Thẻ cào, Internet Banking,....) 
- ```amount```: Float (Lượng tiền giao dịch)
- ```currency```: String (Đơn vị tiền tệ - VND, USD, ...)
- ```game_order```: String (Mã code được tạo ra bởi Nhà phát triển, dùng để chứng thực giao dịch)
- ```country_code```: String (Mã quốc gia - VN)
- ```response_time```:  String (Thời gian giao dịch)
- ```user_id```: Integer (Số ID của người dùng)
- ```username```: String (Tên của người dùng)
- ```sms_id```: String (Mã phiên giao dịch do nhà mạng cung cấp)
- ```hash```: String (Mã băm bảo mật nhằm xác nhận thông báo được gửi bởi hệ thống Ingame)

<b>Ghi chú:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + sms_id + app_secret);```


#####IV. Xác nhận giao dịch
 1/ <b>Tại sao phải xác nhận giao dịch?</b>

Các giao dịch khi hệ thống Ingame gọi sang hệ thống của Nhà phát triển ```(callback_url)``` để thông báo đã được bảo mật 1 phần nhờ việc tính và so sánh giá trị hash.

Trong trường hợp ứng dụng bị lộ thông tin về ```app_secret``` và ```callback_url``` (thông qua dịch ngược mã nguồn hoặc 1 lý do nào đó), việc giả mạo các giao dịch là hoàn toàn có thể xảy ra.

 2/ <b>Mô tả API payment/confirm </b>

<b>Đường dẫn</b>: https://api.ingamemobi.com/sdk/confirm<br/>
<b>Phương thức gửi dữ liệu</b>: HTTP/POST<br/>
<b>Danh sách tham số</b>:<br/>
```transaction_id```: String (Mã giao dịch muốn xác nhận)<br/>
```app_id```: String<br/>
<b>Định dạng dữ liệu trả về</b>: JSON<br/>
    ```status```: Integer (Trạng thái giao dịch: 0 - Truy vấn thành công,
1 - Dữ liệu truy vấn không chính xác, 99 - Hệ thống không thể truy vấn vào thời điểm này.)<br/>
    ```data```: Object (Thông tin giao dịch)<br/>
    ```data.transaction_id```: String (Mã giao dịch)<br/>
    ```data.type```: String (Loại giao dịch: SMS, CARD, BANK, GOOGLE_PLAY)<br/>
    ```data.amount```: Float (Giá trị giao dịch)<br/>
    ```data.currency```: String (Đơn vị tiền tệ của giao dịch - VND, USD, ...)<br/>
    ```data.game_order```: String (Mã giao dịch do Nhà phát triển cung cấp)<br/>
    ```data.time```: String (Thời gian giao dịch)<br/>