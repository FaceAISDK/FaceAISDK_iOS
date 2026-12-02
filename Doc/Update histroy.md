## V2026.12.02
- fix crash bug
- new iOS SDK


## V2026.09.22
- adaptation for iOS 27 

## V2026.07.31
- Initial adaptation for iOS 27 has been completed.
- Silent liveness threshold (iOS/Android): 0.85–0.95. Actual performance varies with camera and lighting—adjust based on scenario.

## V2026.07.27
- Optimize the stability of Silent passive liveness detection
- update for flutter RN plugin
- update silent failed tips
- support retry when failed
- support no need liveness
 
## V2026.07.01
- 添加中英文支持
- 缩减SDK体积，优化性能

 
## V2026.06.01
- 适配三方插件更多参数控制
- 人脸初始化没有进入镜头画面不校验是否无人脸避免一打开人脸识别就停止
 
 
## V2026.04.02
- 添加人脸运行可不需要确认框
- 静默活体通过阈值降低到0.8
 
## V2026.03.27
- 静默活体检测稳定版本
- 优化人脸检测和识别精度 
 
## V2026.03.23
- 静默活体检测Beta,强光环境优化
- 解决SDK内部问题
- 优化人脸检测和识别精度
 
## V2026.03.12
- 支持静默活体检测
- 完善参数传递
- 优化人脸检测和识别精度
 
## V2026.01.03
- 最低支持iOS 15系统，对齐微信
- 新加炫彩活体检测beat
- 优化UI交互细节和多语言
- 提高不同设备相机的兼容性

## V2025.12.22
- 修改细节以便封装UTS api插件助力uniapp开发者

## V2025.12.03
- 解决运行时tensorflow Interpreter delegates 无法访问问题

## V2025.12.01
- 提示iOS 版本识别精度
- 支持Xcode15.2+
- 人脸特征值处理优化
 
 
## V2025.11.29
- 统一Android&iOS 的人脸特征值长度为1024
- 识别精确度优化阶段1
- 其它API 精简优化 
 
 
## V2025.11.15
- 人脸录入裁剪方式修改，**老的人脸需要重新矫正一次数据或重新录入人脸**
- SDK 内部流程优化
- 支持通过相册UIImage添加人脸 

 
## V2025.10.28
- SDK闪退问题处理
- 动作活体随机组合优化

 
## V2025.10.21
- 动作活体支持 1.张张嘴 2.微笑 3.眨眨眼 4.摇头 5.点头 自由组合
- SwiftUI 更新，UI卡顿优化
- 所有返回添加状态码，以便根据状态码多语言国际化


## V2025.09.30
- 降级Swift版本到6.0 ，默认Xcode 版本16.2
- 更新ReadME 说明和注释
- 处理 Not enough bits to represent the passed value 问题


## V2025.09.11
- 使用Swift + SwiftUI 重构SDK Demo

## V2025.05.31
- 废弃Object C SDK 接入Demo示范，规划Swift实现

## V2024.12.31
- init
