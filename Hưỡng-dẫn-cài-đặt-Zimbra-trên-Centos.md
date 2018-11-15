> Hướng dẫn dựa trên tài liệu gốc của Zimbra tại địa chỉ: https://zimbra.github.io/installguides/latest/single.html
### `Chạy các lệnh dưới đây`
* #cd /home>
* #wget https://files.zimbra.com/downloads/8.8.9_GA/zcs-8.8.9_GA_3019.RHEL6_64.20180809160254.tgz
(Hoặc truy cập vào https://www.zimbra.com/downloads/zimbra-collaboration-open-source/archives/ để tìm phiên bản khác)
* #tar xvzf zcs-8.8.9_GA_3019.RHEL6_64.20180809160254.tgz
* #cd zcs-8.8.9_GA_3019.RHEL6_64.20180809160254
* #./install.sh
#### Tham khảo thêm tại mục: https://zimbra.github.io/installguides/latest/single.html#Installing_Zimbra_Collaboration_Software
***
**Tiếp tục xem hình hướng dẫn theo ảnh chi tiết**

***

![Step1](https://i.imgur.com/Sv6o4j8.jpg)
#### Hệ thống bắt đầu kiểm tra các module của Zimbra trước khi thực hiện cài đặt
* ![Step2](https://i.imgur.com/zzTrcP1.jpg)
#### Chọn `Y` để tiếp tục quá trình cài đặt
* ![Step3](https://i.imgur.com/IzGUvYN.jpg)
#### Toàn bộ chọn `Y` Riêng chỉ có Zimbra imapd và Dnscache chọn `N`. Cái này mình theo tài liệu gốc của Zimbra chứ cũng không tìm hiểu kỹ về 2 module này.
* ![Step4](https://i.imgur.com/HouxTWd.jpg)
#### Tiếp tục chọn `Y` để cài đặt
* ![Step5](https://i.imgur.com/5gEz83B.jpg)
* ![Step6](https://i.imgur.com/PM4prpU.jpg)
* ![Step7](https://i.imgur.com/4DKRIg7.jpg)
#### Ở bước này hệ thống không tìm tháy bản ghi MX của subdomain nên hỏi chúng ta có muốn chuyển sang domain khác không? Chọn `Y` để thay đổi và nhập vào domain bạn đã trỏ bản ghi MX về server
* ![Step8](https://i.imgur.com/wS7EEJs.jpg)
#### Sau khi cài đặt thành công Chọn Phím `1` để cài đặt múi giờ chuẩn về Bangkok.
* ![Step9](https://i.imgur.com/uTFMxQi.jpg)
#### Chọn `r` để về menu chính. Sau đó chọn phím `6`, tiếp tục chọn phím `4` để sẻ mật khẩu cho tài khoản admin
* ![Step10](https://i.imgur.com/uTFMxQi.jpg)
#### Gõ mật khẩu cần set cho tài khoản
* ![Step11](https://i.imgur.com/5PHItW3.jpg)
#### Tiếp tục chọn phím `a` để Apply các thay đổi. Chọn `Y` để lưu cấu hình
* ![Step12](https://i.imgur.com/ksAamjW.jpg)
* ![Step13](https://i.imgur.com/VGasrGr.jpg)
#### Cài đặt thành công, gõ phím bất kỳ để thoát cài đặt
* ![Step13](https://i.imgur.com/nOjYps4.jpg)
> `Nếu MTA bị Stop thì nó bị 1 ứng dụng nào khác chiếm mất cổng 25. Hãy dùng hàm  #netstat -ltnp | grep -w ':25' sau đó kill -9 [ID Process]` và khởi động lại zmcontrol

> Truy cập mail bằng địa chỉ: https://mydomain:2443. Trang quản trị https://mydomain:7071

_Đây là chia sẻ cá nhân trong quá trình cài đặt Zimbra. Rất mong anh em đóng góp để tài liệu trở nên hoàn chỉnh hơn!_