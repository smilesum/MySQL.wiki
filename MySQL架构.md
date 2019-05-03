## 架构图
![](https://upload-images.jianshu.io/upload_images/838913-fb7f263a0d00afe7.png?imageMogr2/auto-orient/)

1. 第一层(连接管理、授权认证):客户端每个连接都对应着一个线程，服务端维护一个线程池，避免频繁的创建和销毁线程。
2. 第二层(查询解析、分析、优化、缓存)
3. 第三层(存储引擎层):负责数据的存储和提取。