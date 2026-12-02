# ZilinVchat

**我的微信我做主 · Make WeChat Yours**

ZilinVchat 是一个基于 libxposed API 102 开发的 Android 微信增强模块，支持 Vector / LSPosed，提供丰富的界面定制、消息管理及媒体播放功能。

[![Telegram Group](https://img.shields.io/badge/Telegram-Join%20Community-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/zilinvchat)
[![QQ Group](https://img.shields.io/badge/QQ-186569587-12B7F5?style=for-the-badge&logo=qq&logoColor=white)](https://qun.qq.com/universal-share/share?ac=1&authKey=NUG3h2OBiG0g%2FCDy5FelL1X2njVsBcDu4bQ3qpryiurLFc4D7nwn3cKCFQccorQa&busi_data=eyJncm91cENvZGUiOiIxODY1Njk1ODciLCJ0b2tlbiI6IkVSSTNhOXV6endHV2lsamY4K3dGQUlOYzRxOEhJS3lqVHpxZkxFTW9EWmFaMjQ4djU4aXZZZy83WEtwMWFxV0kiLCJ1aW4iOiI5MDUyMzg4MzkifQ%3D%3D&data=UygWKvkWJdcBXIncyQiLrJhY8VMP5F5wbVpC2H9vng-YL-3xeeVmS9xnVVwd2qaN3Od917w1okO8HABtwT4Jgg&svctype=4&tempid=h5_group_info)
[![Downloads](https://img.shields.io/github/downloads/zilinhero/ZilinVchat/total?style=for-the-badge&logo=github&logoColor=white&color=2EA44F)](https://github.com/zilinhero/ZilinVchat/releases)

## 功能 | Features

### 界面定制

1. 隐藏「我」页面入口：独立隐藏朋友圈、作品、表情、小店与卡包。
2. 查看并复制好友 WXID。
3. 默认勾选发送原图。
4. 放宽单次选择九张图片的限制。
5. 悬浮底部导航栏：支持大小及透明度调节。

### 消息管理

6. 一键全部已读：按钮大小、位置及透明度可调。
7. 语音消息转发：支持收到及自己发出的语音。
8. 语音时长伪装：支持设置为 1–60 秒。
9. 屏蔽「正在输入」状态。
10. 防止消息撤回及本地提示。

### 媒体播放

11. 自定义语音消息播放倍速。
12. 自定义默认视频播放倍速。

### 聊天列表美化（v1.2.0 新增）

13. 隐藏会话分割线。
14. 隐藏置顶会话灰色背景。
15. 自定义聊天条目高度（50%–150%）。
16. 自定义聊天头像大小（50%–150%）。
17. 隐藏最后一条消息预览。
18. 隐藏企业微信橙色标识。

所有功能均可独立控制。聊天列表美化支持自由组合及一键恢复默认设置。

## 兼容性 | Compatibility

- 微信：Google Play 8.0.79（3183）
- 测试设备：Pixel 9 Pro
- 测试系统：Android 17
- Hook 框架：Vector / LSPosed
- Hook API：libxposed 102

其他微信版本及设备尚未验证。

## 使用方法 | Installation

1. 下载并安装最新 Release APK。
2. 在 Vector / LSPosed 中启用 ZilinVchat。
3. 将模块作用域设置为微信（com.tencent.mm）。
4. 通过框架的 App 列表打开模块设置页面。
5. 根据个人需求开启功能，确认设置同步成功。
6. 强制停止微信并重新打开。

## 注意事项 | Notes

- 新增功能默认不改变微信原生界面。
- 修改设置后，请重启微信。
- 隐藏置顶会话灰色背景目前仅支持浅色模式。
- 微信更新可能导致部分功能失效。
- 本模块不包含开发者运营的数据上传服务。

## 源码与反馈 | Source & Feedback

- GitHub: https://github.com/zilinhero/ZilinVchat
- Issues: https://github.com/zilinhero/ZilinVchat/issues
- Telegram: https://t.me/zilinvchat
- QQ Group: [186569587](https://qun.qq.com/universal-share/share?ac=1&authKey=NUG3h2OBiG0g%2FCDy5FelL1X2njVsBcDu4bQ3qpryiurLFc4D7nwn3cKCFQccorQa&busi_data=eyJncm91cENvZGUiOiIxODY1Njk1ODciLCJ0b2tlbiI6IkVSSTNhOXV6endHV2lsamY4K3dGQUlOYzRxOEhJS3lqVHpxZkxFTW9EWmFaMjQ4djU4aXZZZy83WEtwMWFxV0kiLCJ1aW4iOiI5MDUyMzg4MzkifQ%3D%3D&data=UygWKvkWJdcBXIncyQiLrJhY8VMP5F5wbVpC2H9vng-YL-3xeeVmS9xnVVwd2qaN3Od917w1okO8HABtwT4Jgg&svctype=4&tempid=h5_group_info)

## 免责声明 | Disclaimer

本项目为独立第三方项目，与腾讯及微信官方无关。使用本模块可能存在兼容性、稳定性及账号使用风险，请自行评估。

## 支持开发 | Support

开发不易，欢迎打赏。模块设置页面内提供自愿打赏入口。

**Make WeChat Yours.**
