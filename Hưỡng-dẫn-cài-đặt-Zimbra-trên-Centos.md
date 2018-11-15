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

* ![Step1](https://i.imgur.com/Sv6o4j8.jpg)
* ![Step2](https://i.imgur.com/zzTrcP1.jpg)
* ![Step3](https://i.imgur.com/IzGUvYN.jpg)
* ![Step4](https://i.imgur.com/HouxTWd.jpg)
* ![Step5](https://i.imgur.com/5gEz83B.jpg)
* ![Step6](https://i.imgur.com/PM4prpU.jpg)
* ![Step7](https://i.imgur.com/4DKRIg7.jpg)
* ![Step8](https://i.imgur.com/wS7EEJs.jpg)
* ![Step9](https://i.imgur.com/uTFMxQi.jpg)
* ![Step10](https://i.imgur.com/uTFMxQi.jpg)
* ![Step11](https://i.imgur.com/5PHItW3.jpg)
* ![Step12](https://i.imgur.com/ksAamjW.jpg)
* ![Step13](https://i.imgur.com/VGasrGr.jpg)
* ![Step13](https://i.imgur.com/nOjYps4.jpg)

> `Nếu MTA bị Stop thì nó bị 1 ứng dụng nào khác chiếm mất cổng 25. Hãy dùng hàm  #netstat -ltnp | grep -w ':25' sau đó kill -9 [ID Process]`

> Truy cập mail bằng địa chỉ: https://mydomain:2443. Trang quản trị https://mydomain:7071