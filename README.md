# OldQQ

在 iPhone 4s / iOS 5+ 上运行的复古风格 QQ 客户端（第三方、非官方）。

本项目基于 [mougou666/QQ-iOS5](https://github.com/mougou666/QQ-iOS5) v1.3.1（GPL-3.0）二次开发，
依照 GPL-3.0 发布完整对应源码。原项目作者为 mougou666，感谢其开源工作。

## 相对上游的修改

### v1.3.5

- **QQ 空间相册**：用登录态（qzone p_skey + pt4_token）读自己空间相册，两级浏览（相册列表→照片网格）；mobile 接口失败自动回退 h5 jsonp 接口（fcg_list_album_v3 / cgi_list_photo），失败时附带服务器响应诊断片段；限前 5 册每册 50 张
- **提示音修复**：iOS 6 WebView 不支持 WebAudio，改为内置合成双音 ding.wav（E6→A5，19KB）由 AudioToolbox 原生播放（遵循静音键）
- **移除前台消息横幅**（小屏遮挡），保留震动+提示音+桌面角标+列表未读红点
- 聊天输入行：+号/发送按钮改小圆角矩形，输入框圆角同步
- 原「相册」更名「聊天图片」；「收藏」入口移除（QQ 主收藏协议未实现，收藏表情仍在聊天「+」内）

### v1.3.3

- **修复群消息丢失（上游原版 bug）**：轮询同步补拉通道将群标志硬编码为 0，群消息被当作私聊解析后丢弃；现按消息头是否含群信息字段自动判定群/私聊
- 侧滑抽屉新增「相册」（汇总各会话聊天图片，最近 200 张，点击可保存）与「收藏」（云端收藏表情浏览）
- 加好友弹窗内边距优化：加宽、留白、结果区限高可滚动
- 新增原生 gallery 命令（扫描本地历史记录提取图片）

### v1.3.2

- 侧滑抽屉移除「QQ空间 / 音乐 / 打赏」入口，删除打赏函数与收款页链接
- 设置页开关（seg）错位修复：消除行内空白间隙、垂直居中、长标签限宽
- 设置 / 设备面板右上角新增关闭按钮
- 会话列表新增红色未读角标（按已读水位统计，进入聊天清零）
- 消息通知三件套：前台应用内横幅（点击直达聊天）+ WebAudio 提示音 + 系统震动 + 桌面图标未读角标；后台本地通知附带角标数
- 「关于」页移除原作者邮箱，改为风险告知文案
- 应用更名 OldQQ，Bundle ID 改为 com.kaidaire.oldqq，图标更换为 WSL 企鹅（Microsoft 官方素材）
- 登录二维码加载修复：start 指令回执看门狗（3s）+ 无码自动重试（20s）
- 构建适配：兼容 ld64-450（移除 -adhoc_codesign，改用 ldid 伪签名）、修复 SDK tbd platform 字段、主界面加载忽略本地缓存
- LICENSE 全文随应用包分发

## 风险告知

- 本应用为第三方非官方客户端，仅供学习与个人研究，请勿用于商业用途
- 使用非官方协议存在账号被限制或封禁的风险，建议使用小号
- 聊天数据经由第三方接口传输，请勿发送敏感个人信息
- 按现状提供，不作任何担保

## 编译

环境：Linux / WSL（Ubuntu 24.04 验证通过）+ theos 社区 iOS 工具链
（[sbingner/llvm-project v10.0.0-1](https://github.com/sbingner/llvm-project/releases/tag/v10.0.0-1)，
需 libtinfo5 与 libssl1.1）。

```sh
# 工具链解压到 ~/build-ios6/theos-tc/linux/iphone/（或用 TC= 覆盖路径）
cd qqios
./build.sh          # 产物 build/Payload/QQ.app
cd build && zip -qry OldQQ.ipa Payload
```

安装：越狱设备 + AppSync Unified，或自行签名。

## 许可证

GPL-3.0，见 [LICENSE](LICENSE)。本仓库包含上游完整源码与全部修改，
满足 GPL-3.0 对二进制分发提供对应源码的要求。

WSL 企鹅图标版权归 Microsoft Corporation，仅作非商业标识使用。
