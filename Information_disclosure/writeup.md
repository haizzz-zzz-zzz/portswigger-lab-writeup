# Lab: Information disclosure in error messages
![alt text](image/1.png)

Vào trang web thì ta thấy một trang web quen thuộc

Mục tiêu của bài lab này là tim ra phiên bản của framewwork mà trang web trang sử dụng.

Để có thể lấy được kết quả thi ra cần làm trang wewb xuất hiện lỗi 

![alt text](image/2.png)

sau khi tìm hiểu trang web thì ta thấy một req tiền năng là req xem sản phẩm.

Tâ có theer thấy trang web sử dụng id của sản phẩm để để định danh cho bài viết của sản phẩm đó 

Ta thử đổi id của sản phẩm thành một kiểu khác để xem trang web phản ứng thế nào 
![alt text](image/3.png)

Sau khi đôi id thì ta thấy res trả về là 500.

Tìm tòi một lúc thì ta thấy một dòng
```texxt
Apache Struts 2 2.3.31
```

Vậy là trang web đang sử dung framework Apache Struts phiên bản 2 2.3.31

![alt text](image/4.png)

Việc còn lại là diền đáp án

![alt text](image/5.png)

# Lab: Information disclosure on debug page
![alt text](image/6.png)

![alt text](image/7.png)

Vẫn là trang web quen thuộc 

Đề bài yêu cầu chúng ta tìm `SECRET_KEY` trong một trang gỡ lỗi tiết lộ thông tin nhạy cảm về ứng dụng

Ta dùng tính năng scan trong Burp thì thấy endpoint `/cgi-bin/phpinfo.php`dẫn đến trang gỡ lỗi 
 
![alt text](image/8.png)

Ta tìm `SECRET_KEY` trong trang này thì thấy giá trị của nó là `7oyjym40xmhon6wdrvvcraehf5oczmei`

Việc còn lại là gửi đáp án thôi

![alt text](image/9.png)

# Lab: Source code disclosure via backup files

![alt text](image/10.png)

Muc tiêu của bài này là tìm mật khẩu của database năm trong file backup
![alt text](image/11.png)

Ta dùng dirseach để quét endpoint ẩn thì thấy `/backup`

Truy cập vào thì ta thấy một file .bak
![alt text](image/12.png)

Đọc file này thì ta thấy đoạn code
```java
private void readObject(ObjectInputStream inputStream) throws IOException, ClassNotFoundException
    {
        inputStream.defaultReadObject();

        ConnectionBuilder connectionBuilder = ConnectionBuilder.from(
                "org.postgresql.Driver",
                "postgresql",
                "localhost",
                5432,
                "postgres",
                "postgres",
                "2y8dyes33ggv55o6z5ve4wywoa9rinwo"
        ).withAutoCommit();
```

Đoạn này cho ta biết trang web sử dụng `postgresql` mà mật khẩu là `2y8dyes33ggv55o6z5ve4wywoa9rinwo`

![alt text](image/13.png)

# Lab: Authentication bypass via information disclosure

![alt text](image/14.png)

Để hoàn thành bài lab nay ta cần xóa user carlos bằng quyền admin

Đề bài có gợi í là để leo lên quyền admin thì ta cần thêm một header được custom vào req

Vì đây là header được custom nên ta không thể đoán được vậy nên ta dung method TRACE để xem req đầy đủ đươch gửi đển server ntn

![alt text](image/15.png)

Đọc res thì ta thầy req đầy đủ có thêm header `X-Custom-IP-Authorization`.

Có vẻ như header này dung để xác định quyền truy cập của req thông qua ip 

Vậy ta thử đổi ip sang ip local để giả mạo quyền truy cập từ máy chủ

![alt text](image/16.png)

vậy là này hiệu quả khi ta có thể truy cập admin panel 

Việc còn lại là xóa carlos

![alt text](image/17.png)

![alt text](image/18.png)

# Lab: Information disclosure in version control history
![alt text](image/19.png)

Bài này cầm ta đăng nhập vào tk admin và xóa carlos

![alt text](image/20.png)

Ta dùng dirsearch để quét thì thấy có endpoint `/.git` chứa nhiều file

Ta dùng lệnh  để tải các file này về
```bash
wget -r https://0a2200e604f8ba8181f34d95008a0044.web-security-academy.net/.git/
```
Đọc các file tải về thì ta thấy một  commit  bất thường `Remove admin password from config`

Đi ssau vào tìm hiểu commit này ta thấy commit thày thay đổi hai file admin.conf và admin_panel.php
![alt text](image/21.png)

Đọc file admin.conf thì ta thấy mật khẩu của admin
![alt text](image/22.png)

Việc còn lại là đăng nhập và xóa carlos
![alt text](image/23.png)
---