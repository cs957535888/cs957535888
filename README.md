Jt1078StreamServer
🚗 JT/T 1078 国标流媒体服务（支持 HTTP-FLV 拉流 & 语音对讲）
项目简介
Jt1078StreamServer 是一套面向国标 JT/T 1078（车载视频/音频传输）的轻量级流媒体服务端，支持多厂商兼容（6/10字节SIM）、高并发、HTTP-FLV 拉流播放和平台到设备语音对讲（G.711A）功能。

🚦 高性能、低延迟：基于 Netty & Spring Boot 实现，无需第三方转码，原生推拉流。

🛰 支持多终端接入：兼容主流设备/通道自动识别，无需手动适配。

🔊 语音对讲支持：平台直接通过 TCP 实现语音下发、设备端无感对讲。

🎥 HTTP-FLV 拉流：即插即播，支持 VLC、ffmpeg、浏览器 flv.js 直接播放。

🔑 分离音视频会话、可扩展多端口，支持对讲/推流端口分离部署。

主要特性
国标JT/T 1078视频推流、自动拼帧、FLV封装

多通道&多设备并发拉流

6/10字节SIM自动兼容，无惧国标/厂商混用

G711A音频对讲，PC平台->服务器->设备全链路直通

支持自定义协议扩展和其它流媒体协议适配

代码结构清晰，便于二次开发

安装教程
克隆项目源码 git clone https://gitee.com/yourrepo/Jt1078StreamServer.git

使用 JDK 17+，Maven 构建项目 mvn clean package

启动服务端 java -jar target/Jt1078StreamServer.jar

使用说明
设备推流：设备通过 JT1078/自定义协议推送视频/音频到 Netty 推流端口（默认6078）

拉流播放：平台或PC使用 VLC/ffmpeg/浏览器访问 http://server:8080/stream/{sim}/{channel}.flv 拉流

平台对讲：平台TCP连接对讲端口，发送 SIM+G711A 音频即可对讲

贡献指南
Fork 项目仓库

新建功能分支 Feat_xxx

提交并描述您的更改

新建 Pull Request