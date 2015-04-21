
###  Ready for AWS SNS

* 开发者账号追加Push notification Service

[developer.app.com参考URL](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/ConfiguringPushNotifications/ConfiguringPushNotifications.html#//apple_ref/doc/uid/TP40012582-CH32-SW1)

1. Member Center-->Certificates, Identifiers & Profiles-->Identifiers
2. App IDs-->Edit
3. Push Notifications-->Enabled
4. Create an additional certificate for Devolopment SSL Certificate,Production SSL Certificate
![Capture 1](https://cloud.githubusercontent.com/assets/5706609/7243642/4855caf8-e802-11e4-9f29-2ab630474a70.png)
5. Download the Certificates
6. Provisioning Profile-->Development（Please select created AppID）
7. Provisioning Profile-->Distribution(Please select created AppID)
8. Confirm--->Display the enable services include Push notification in the Devolopment/Distribution Provisioning Profile
![Capture 2](https://cloud.githubusercontent.com/assets/5706609/7243681/ba19b096-e802-11e4-9890-674d34eec982.png)
![Capture 3](https://cloud.githubusercontent.com/assets/5706609/7243686/c275405c-e802-11e4-9e41-8c405bff25cc.png)
* XCode 設定

1. Top menu-->Xcode-->Preferences-->Add an Apple ID-->View Details
2. Click the refresh icon
3. Please select the 7. step to distribute.

* AWS SNS发信用证明书做成（.p12）

[AWS 参考URL](http://docs.aws.amazon.com/zh_cn/sns/latest/dg/mobile-push-apns.html)

1. MAC的Key chain选择第5步下载的Devolopment证书
2. File-->Export-->*.p12文件做成并输入证书使用密码（备用）
3. MAC的Key chain选择第5步下载的Production证书
4. File-->Export-->*.p12文件做成并输入证书使用密码（备用）

### AWS SNS Config

1. AWS Console-->Mobile Services-->SNS
2. Applications-->Create platform application(Devolopment)
3. Input an application name,select Push notification platform,select APNS_SANDBOX
4. Choose the Devolopment .p12 file and enter the password
5. Remind the Application ARN like as "arn:aws:sns:ap-northeast-1:xxxxxxxxx:app/APNS_SANDBOX/yyyyyy"
6. Create platform application(Production)
7. Input an application name,select Push notification platform,select APNS
8. Choose the Production .p12 file and enter the password
9. Remind the Application ARN like as "arn:aws:sns:ap-northeast-1:xxxxxxxxx:app/APNS/yyyyyy"

### Callback function(AppDelegate.m)

* Confim PUSH Notification dialog 

didFinishLaunchingWithOptions[Sample Code URL for iOS7 & iOS8](http://qiita.com/peromasamune/items/90970e9f9d5c34d21cfd)

* Register to setting

didRegisterUserNotificationSettings

* Register device token to APNS

didRegisterForRemoteNotificationsWithDeviceToken

* Register false to APNS

didFailToRegisterForRemoteNotificationsWithError

* Alert message from APNS

didReceiveRemoteNotification


### PHP SDK API

[参考URL](http://docs.aws.amazon.com/zh_cn/sns/latest/dg/mobile-push-api.html)

### Push 流程

1. 客户端安装应用并注册用户
2. didRegisterForRemoteNotificationsWithDeviceToken 负责注册客户端的deviceToken发送请求保存相关信息到DB

   推送时需要deviceToken和AWSToken，所以server端保存相关信息是要调用createAwsEndpointarn。

3. didFinishLaunchingWithOptions 负责弹出是否接受push通知请求 并把接受和不接受的flag保存到DB
4. 