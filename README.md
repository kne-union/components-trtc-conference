# components-trtc-conference

用于实现一个基于trtc的视频会议系统

[更多文档](https://www.kne-union.top/#/components)

开始：

```shell
npm run start
```

<!--START_SECTION:DOC_MD-->

| 组件 | 简介 |
|------|------|
| [App](docs/App.md) | 基于腾讯实时音视频（TRTC）的视频会议系统，提供完整的会议创建、管理、邀请和实时音视频通讯能力。支持多人同时参会、屏幕分享、会议录制、AI语音转写等核心功能，通过模块化组件设计，可灵活集成到各类业务系统中。 核心特性： -… |
| [ConferenceDocument](docs/ConferenceDocument.md) | 会议文档展示组件，支持两种文档类型：文件列表预览和远程模块加载。文件列表模式下提供文件选择器和预览功能；远程模块模式下可加载自定义的远程组件，支持语音识别和会议结束回调的集成。 核心特性： - **文件列表模式**：支持… |
| [ConferenceInfo](docs/ConferenceInfo.md) | 会议信息管理组件集，提供会议列表展示、会议创建与编辑、成员管理、会议详情查看、邀请成员等完整的会议信息管理功能。 包含以下子组件： - **ConferenceInfo**：会议信息主组件，展示会议列表和侧边栏操作菜单 -… |
| [ConferenceRoom](docs/ConferenceRoom.md) | 会议房间组件，提供视频会议的核心交互界面，包含视频窗口布局、工具栏操作、网络信号指示等功能。支持四种布局模式切换、麦克风/摄像头控制、屏幕分享、邀请成员等操作，可配合 TRTC SDK 实现实时音视频通讯。 核心特性： -… |
| [DeviceTesting](docs/DeviceTesting.md) | 设备检测 |
| [Im](docs/Im.md) | 会议即时通讯面板，可单独嵌到弹窗、侧栏或其他业务页面。左侧会话列表和联系人列表都是可选的，不传 `conversations`、`contacts` 时只显示聊天。传入 `data`… |
| [RoomEvents](docs/RoomEvents.md) | 房间情况展示组件，基于 TRTC 房间事件数据展示实际会议时长、成员在线摘要、设备信息、质量分析图表和事件时间线。可被会议详情或其他平台（如 unfolds）直接复用。 |

<!--END_SECTION:DOC_MD-->
