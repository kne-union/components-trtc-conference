<!--START_SECTION:DOC_MD-->

# App

### 概述

基于腾讯实时音视频（TRTC）的视频会议系统，提供完整的会议创建、管理、邀请和实时音视频通讯能力。支持多人同时参会、屏幕分享、会议录制、AI语音转写等核心功能，通过模块化组件设计，可灵活集成到各类业务系统中。

核心特性：
- **全流程会议管理**：覆盖会议创建、编辑、邀请成员、加入会议、结束会议的完整生命周期
- **多种布局模式**：支持网格、顶部成员列表、右侧成员列表、底部成员列表四种视频布局，满足不同会议场景
- **实时音视频通讯**：基于TRTC SDK实现低延迟、高质量的音视频通话，支持屏幕分享
- **会议文档协作**：支持文件预览和远程模块两种文档展示方式，可配置文档全员可见
- **AI语音转写**：支持实时语音识别，自动将会议语音转为文字记录
- **会议录制**：支持音频和视频两种录制模式，会议结束后可回放录制内容


### 示例(全屏)

#### 示例代码

- 基础用法
- 配置基础路由和用户信息，展示完整的视频会议应用
- _App(@components/App),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),reactRouterDom(react-router-dom)

```jsx
const { default: App } = _App;
const { default: preset, mockUserInfo } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Route, Routes, Navigate } = reactRouterDom;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <Routes>
        <Route
          path="/conference/*"
          element={<App baseUrl="/conference" userInfo={mockUserInfo} headerName="x-trtc-conference-code" name="conference" />}
        />
        <Route path="*" element={<Navigate to="/conference" replace />} />
      </Routes>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 详情页返回首页
- 登录用户进入 /detail 时，左侧显示返回按钮，点击回到系统首页（会议列表）
- _App(@components/App),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),reactRouterDom(react-router-dom)

```jsx
const { default: App } = _App;
const { default: preset, mockUserInfo } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Route, Routes, Navigate } = reactRouterDom;

const DetailExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <Routes>
        <Route
          path="/conference/*"
          element={<App baseUrl="/conference" userInfo={mockUserInfo} headerName="x-trtc-conference-code" name="conference" />}
        />
        <Route path="*" element={<Navigate to="/conference/detail" replace />} />
      </Routes>
    </PureGlobal>
  );
});

render(<DetailExample />);

```

- 会议页返回首页
- 进入会议后，会议名称左侧显示返回按钮，点击回到系统首页（会议列表）。示例用会议房间 UI 演示返回按钮，避免文档环境连真实 TRTC
- _App(@components/App),_ConferenceRoom(@components/ConferenceRoom),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),reactRouterDom(react-router-dom)

```jsx
const { default: App } = _App;
const { default: ConferenceRoom } = _ConferenceRoom;
const { default: preset, mockConferenceList, mockUserInfo } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Route, Routes, Navigate, useNavigate } = reactRouterDom;

const conference = mockConferenceList.pageData[0];
const now = new Date();

const ConferenceBackRoom = () => {
  const navigate = useNavigate();
  return (
    <ConferenceRoom
      conference={{ ...conference, startTime: now.toISOString() }}
      isMaster
      isInvitationAllowed
      signalLevel={3}
      onBack={() => {
        navigate('/conference');
      }}
      devices={{
        cameras: [
          { deviceId: 'cam-1', label: '内置摄像头' },
          { deviceId: 'cam-2', label: '外接摄像头' }
        ],
        microphones: [
          { deviceId: 'mic-1', label: '内置麦克风' },
          { deviceId: 'mic-2', label: '外接麦克风' }
        ]
      }}
      list={Array.from({ length: 4 }).map((_, index) => (
        <div
          key={index}
          style={{
            width: '100%',
            height: '100%',
            background: &#96;hsl(${index * 80}, 60%, 30%)&#96;,
            display: 'flex',
            alignItems: 'center',
            justifyContent: 'center',
            color: '#fff',
            fontSize: 24
          }}
        >
          参会者 {index + 1}
        </div>
      ))}
      actions={{
        shareScreen: () => {},
        invite: () => {},
        leave: () => {
          navigate('/conference/detail');
        },
        end: () => {
          navigate('/conference/detail');
        }
      }}
    />
  );
};

const ConferenceExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <Routes>
        <Route
          path="/conference/*"
          element={<App baseUrl="/conference" userInfo={mockUserInfo} headerName="x-trtc-conference-code" name="conference" />}
        />
        <Route path="/room" element={<ConferenceBackRoom />} />
        <Route path="*" element={<Navigate to="/room" replace />} />
      </Routes>
    </PureGlobal>
  );
});

render(<ConferenceExample />);

```

### API

#### App

视频会议主应用组件，提供路由管理和全局上下文配置，包含首页、详情、邀请和会议四个页面。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| baseUrl | string | 是 | - | 应用路由基础路径，所有子路由基于此路径 |
| userInfo | object | 是 | - | 当前登录用户信息，包含 id、nickname、email、avatar 等字段 |
| headerName | string | 否 | `'x-trtc-conference-code'` | 请求头中用于传递会议认证码的字段名 |
| name | string | 否 | `'conference'` | 应用标识名称 |

##### userInfo 数据结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | string | 用户唯一标识 |
| nickname | string | 用户昵称 |
| email | string | 用户邮箱 |
| avatar | string | 用户头像地址 |

##### 路由结构

| 路径 | 组件 | 说明 |
|------|------|------|
| `{baseUrl}` | Home | 首页，展示会议列表 |
| `{baseUrl}/invite` | Invite | 邀请页，通过邀请链接加入会议 |
| `{baseUrl}/detail` | Detail | 会议详情页 |
| `{baseUrl}/conference` | Conference | 会议进行页面 |

# ConferenceDocument

### 概述

会议文档展示组件，支持两种文档类型：文件列表预览和远程模块加载。文件列表模式下提供文件选择器和预览功能；远程模块模式下可加载自定义的远程组件，支持语音识别和会议结束回调的集成。

核心特性：
- **文件列表模式**：支持 PDF、图片、Office 文档等多种格式的文件预览和切换
- **远程模块模式**：支持加载自定义远程组件，灵活扩展文档协作功能
- **语音识别集成**：远程模块模式下支持接入语音输入和语音识别事件
- **会议生命周期回调**：支持获取会议结束回调，用于文档组件的清理操作


### 示例

#### 示例代码

- 文件列表模式
- 文件列表模式：顶部下拉切换；文件名超长省略，列表超长可滚动/搜索
- _ConferenceDocument(@components/ConferenceDocument),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: ConferenceDocument } = _ConferenceDocument;
const { default: preset } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const LONG_NAME =
  '2026年Q2产品规划与跨部门协作方案-最终版-含附录与修订记录-v3.2.1.pdf';

const MANY_FILES = [
  { filename: LONG_NAME, id: 'file-001' },
  { filename: '竞品分析报告.xlsx', id: 'file-002' },
  { filename: '技术架构概览.pdf', id: 'file-003' },
  { filename: '用户访谈纪要-华东区-2026-03.docx', id: 'file-004' },
  { filename: '预算明细表-市场部与产品部联合评审.xlsx', id: 'file-005' },
  { filename: '视觉设计规范.pdf', id: 'file-006' },
  { filename: '接口文档-会议模块-OpenAPI.yaml', id: 'file-007' },
  { filename: '上线检查清单.md', id: 'file-008' },
  { filename: '客户反馈汇总-超长文件名用于验证省略显示效果-请打开下拉查看完整列表.html', id: 'file-009' },
  { filename: '附录A-参考资料.pdf', id: 'file-010' }
];

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ height: 500, maxWidth: 420, border: '1px dashed #d9d9d9', padding: 12, boxSizing: 'border-box' }}>
        <ConferenceDocument type="files" files={MANY_FILES} />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 远程模块模式
- 展示会议文档的远程模块模式，加载自定义远程组件并传递语音识别和会议结束回调
- _ConferenceDocument(@components/ConferenceDocument),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: ConferenceDocument } = _ConferenceDocument;
const { default: preset } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Flex } = antd;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <Flex vertical gap={16}>
        <div style={{ color: '#999', fontSize: 12 }}>
          远程模块模式需要配置有效的远程模块路径，此示例展示组件的调用方式
        </div>
        <div style={{ height: 400 }}>
          <ConferenceDocument
            type="remote-module"
            module="components-example:CustomDocument"
            moduleProps={{
              conferenceStep: 'waiting',
              customProp: '示例数据'
            }}
            getSpeechInput={onSpeechInput => {
              console.log('已注册语音输入回调');
            }}
            onSpeechStart={() => console.log('语音识别开始')}
            onSpeechEnd={() => console.log('语音识别结束')}
            getEndConferenceCallback={callback => {
              console.log('已注册会议结束回调');
            }}
          />
        </div>
      </Flex>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

### API

#### ConferenceDocument

会议文档展示组件，根据类型渲染不同的文档内容。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| type | string | 是 | - | 文档类型：`'files'` 文件列表模式、`'iframe'` 内嵌页面模式、`'remote-module'` 远程模块模式 |
| files | array | 否 | - | 文件列表（type为'files'时使用） |
| url | string | 否 | - | 内嵌页面地址（type为'iframe'时使用） |
| module | string | 否 | - | 远程模块路径（type为'remote-module'时使用） |
| moduleProps | object | 否 | - | 传递给远程模块的属性 |
| getSpeechInput | function | 否 | - | 获取语音输入回调函数的函数，参数为回调函数 |
| onSpeechStart | function | 否 | - | 语音识别开始回调 |
| onSpeechEnd | function | 否 | - | 语音识别结束回调 |
| getEndConferenceCallback | function | 否 | - | 获取会议结束回调函数的函数，参数为回调函数 |

##### files 数据结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| filename | string | 文件名 |
| id | string | 文件ID，用于文件预览 |

##### moduleProps 常用字段

| 字段名 | 类型 | 说明 |
|--------|------|------|
| conferenceStep | string | 会议阶段，如 'waiting'、'ongoing' 等 |
| 其他属性 | any | 根据远程模块需求自定义 |

# ConferenceInfo

### 概述

会议信息管理组件集，提供会议列表展示、会议创建与编辑、成员管理、会议详情查看、邀请成员等完整的会议信息管理功能。

包含以下子组件：
- **ConferenceInfo**：会议信息主组件，展示会议列表和侧边栏操作菜单
- **ConferenceFormInner**：会议表单内部组件，用于创建和编辑会议的表单字段
- **MemberFormInner**：成员表单内部组件，用于编辑参会成员信息
- **ConferenceDetail**：会议详情组件，展示会议详情、参会人员、会议文档和录制资源；房间情况通过独立组件 `RoomEvents` 展示
- **InviteMember**：邀请成员组件，生成邀请链接和会议信息

房间情况展示请使用独立组件 `RoomEvents`（`components-trtc-conference:RoomEvents`），可被 unfolds 等平台直接复用。


### 示例(全屏)

#### 示例代码

- 会议列表
- 展示会议信息主组件，包含侧边栏操作菜单和会议列表，支持创建会议、快速会议、查看和编辑
- _ConferenceInfo(@components/ConferenceInfo),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: ConferenceInfo } = _ConferenceInfo;
const { default: preset, mockConferenceList, mockUserInfo } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  const [current, setCurrent] = React.useState(1);

  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 980, maxWidth: '100%', margin: '0 auto', '--box-width': '900px' }}>
        <ConferenceInfo
          user={mockUserInfo}
          current={current}
          pageSize={20}
          onPageChange={({ currentPage }) => setCurrent(currentPage)}
          getDetailUrl={item => &#96;/conference/detail?id=${item.id}&#96;}
          data={mockConferenceList}
          reload={() => {}}
          apis={preset.apis.conference}
          actions={{
            remove: ({ id }) => console.log('删除会议', id),
            getMemberShorten: item => Promise.resolve({ shorten: 'shorten-' + item.id })
          }}
        />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 会议表单
- 展示创建会议的表单组件，包含会议名称、时间、时长、邀请设置、成员和高级设置
- _ConferenceInfo(@components/ConferenceInfo),remoteLoader(@kne/remote-loader)

```jsx
const { ConferenceFormInner } = _ConferenceInfo;
const { createWithRemoteLoader } = remoteLoader;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:FormInfo', 'components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [FormInfo, PureGlobal] = remoteModules;
  const { Form, SubmitButton } = FormInfo;
  return (
    <PureGlobal preset={{ ajax: () => Promise.resolve({ data: { code: 0, data: null } }) }}>
      <Form
        onSubmit={data => {
          console.log('提交的会议数据:', data);
        }}
      >
        <ConferenceFormInner />
        <div>
          <SubmitButton>创建会议</SubmitButton>
        </div>
      </Form>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 会议详情（进行中）
- 展示进行中会议的详情页面，包含当前用户信息、倒计时、邀请成员、参会人员列表和文档
- _ConferenceInfo(@components/ConferenceInfo),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { ConferenceDetail } = _ConferenceInfo;
const { default: preset, mockConferenceList } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const conference = mockConferenceList.pageData[0];

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ '--box-width': '100%' }}>
        <ConferenceDetail
          {...conference}
          current={conference.members[0]}
          apis={preset.apis.conference}
          isAdmin
          onEnter={() => console.log('进入会议')}
          onReload={() => {}}
          onEdit={() => console.log('编辑会议')}
        />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 会议详情（已结束）
- 展示已结束会议的详情页面，包含参会人员列表和录制资源回放
- _ConferenceInfo(@components/ConferenceInfo),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { ConferenceDetail } = _ConferenceInfo;
const { default: preset, mockConferenceList, mockAiTranscriptionContent } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const conference = mockConferenceList.pageData[2];

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ '--box-width': '100%' }}>
        <ConferenceDetail
          {...conference}
          current={conference.members[0]}
          apis={preset.apis.conference}
          isAdmin
          aiTranscriptionContent={mockAiTranscriptionContent}
          onReload={() => {}}
        />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 成员表单
- 展示成员信息编辑表单，包含头像、昵称和邮箱字段
- _ConferenceInfo(@components/ConferenceInfo),remoteLoader(@kne/remote-loader)

```jsx
const { MemberFormInner } = _ConferenceInfo;
const { createWithRemoteLoader } = remoteLoader;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:FormInfo', 'components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [FormInfo, PureGlobal] = remoteModules;
  const { Form, SubmitButton } = FormInfo;
  return (
    <PureGlobal preset={{ ajax: () => Promise.resolve({ data: { code: 0, data: null } }) }}>
      <Form
        data={{
          nickname: '张三',
          email: 'zhangsan@company.com',
          avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=zhangsan'
        }}
        onSubmit={data => {
          console.log('提交的成员数据:', data);
        }}
      >
        <MemberFormInner />
        <div>
          <SubmitButton>保存</SubmitButton>
        </div>
      </Form>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 邀请成员
- 展示邀请成员弹窗，包含会议邀请信息和复制链接功能
- _ConferenceInfo(@components/ConferenceInfo),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { InviteMember } = _ConferenceInfo;
const { default: preset, mockInviteData } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Flex, App } = antd;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <App>
        <Flex vertical gap={16}>
          <InviteMember
            type="primary"
            size="large"
            shape="round"
            apis={preset.apis.conference}
          >
            邀请成员(3/10)
          </InviteMember>
        </Flex>
      </App>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

### API

#### ConferenceInfo

会议信息主组件，展示会议列表和侧边栏操作菜单，支持分页浏览、创建会议、快速会议和会议管理。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| className | string | 否 | - | 自定义CSS类名 |
| user | object | 是 | - | 当前登录用户信息，包含 value 字段（含 avatar/email/nickname） |
| current | number | 否 | `1` | 当前页码 |
| pageSize | number | 否 | `20` | 每页显示数量 |
| onPageChange | function | 否 | - | 页码变化回调，参数为 `{currentPage, pageSize}` |
| getDetailUrl | function | 是 | - | 获取会议详情URL的函数，参数为会议对象，返回URL字符串 |
| data | object | 是 | - | 会议列表数据，包含 pageData（会议数组）和 totalCount（总数） |
| reload | function | 否 | - | 刷新数据的回调函数 |
| apis | object | 是 | - | API接口配置对象 |
| actions | object | 是 | - | 操作回调集合 |

##### actions 结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| remove | function | 删除会议，参数为 `{id}` |
| getMemberShorten | function | 获取成员短链接，参数为成员对象 |

#### ConferenceFormInner

会议表单内部组件，提供创建和编辑会议所需的表单字段。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| isEdit | boolean | 否 | `false` | 是否为编辑模式，编辑模式下开始时间和成员列表不可修改 |

##### 表单字段

| 字段名 | 类型 | 说明 |
|--------|------|------|
| name | string | 会议名称（必填，最长100字） |
| startTime | Date | 开始时间（必填，创建后不可修改） |
| duration | number | 会议时长，可选15/30/45/60/90/120/180分钟 |
| options.allowExtend | boolean | 是否允许主持人延长会议（默认开启；开启后剩余不足15分钟时可延长15分钟） |
| options.allowEarlyEnter | boolean | 是否允许提前进入房间（默认开启；开启后开始时间之前即可进入） |
| options.forceExitGrace | number | 计划结束时间之后再等待的分钟数，到时强制退出房间。`0` 表示到点立即退出，留空则不强制退出 |
| isInvitationAllowed | boolean | 是否允许邀请（默认允许） |
| maxCount | number | 最大参会成员数（默认2） |
| options.attention | string | 会议注意事项（富文本 HTML，使用 CKEditor 编辑） |
| options.documentType | string | 文档类型：`'files'` 文件列表、`'iframe'` 内嵌页面 |
| options.document | array | 会议文档文件列表（最多10个，type为 files 时使用） |
| options.documentUrl | string | 内嵌页面地址（type为 iframe 时使用） |
| options.documentVisibleAll | boolean | 文档是否全员可见（默认仅主持人可见） |
| members | array | 参会成员列表（仅创建时可编辑） |
| includingMe | boolean | 我也参加（默认选中，仅创建时显示） |
| options.setting.record | string | 录制模式：`''`不启用、`'audio'`录制音频、`'video'`录制视频 |
| options.setting.speech | boolean | 是否开启实时语音识别 |

#### MemberFormInner

成员表单内部组件，用于编辑参会成员的昵称、头像和邮箱信息。

##### 表单字段

| 字段名 | 类型 | 说明 |
|--------|------|------|
| avatar | string | 成员头像 |
| nickname | string | 成员昵称（必填，最长100字） |
| email | string | 成员邮箱（需符合邮箱格式） |

#### ConferenceDetail

会议详情组件，展示会议完整信息，包括当前用户状态、注意事项、参会人员列表、会议文档和录制资源。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| className | string | 否 | - | 自定义CSS类名 |
| id | string | 否 | - | 会议ID |
| current | object | 否 | - | 当前用户信息，包含 avatar/nickname/isMaster 等字段 |
| inviter | object | 否 | - | 邀请者信息，包含 nickname 字段 |
| startTime | string | 否 | - | 会议开始时间（ISO格式） |
| duration | number | 否 | - | 会议时长（分钟） |
| name | string | 是 | - | 会议名称 |
| status | number | 是 | - | 会议状态：0-进行中/待开始、1-已结束 |
| isInvitationAllowed | boolean | 否 | - | 是否允许邀请成员 |
| maxCount | number | 否 | - | 最大参会成员数 |
| members | array | 否 | `[]` | 参会成员列表，成员含 `attended`（是否参加过会议） |
| options | object | 否 | - | 会议选项配置 |
| apis | object | 否 | - | API接口配置 |
| onReload | function | 否 | - | 数据刷新回调 |
| onEnter | function | 否 | - | 进入会议回调 |
| onDetailEnter | function | 否 | - | 进入其他成员详情回调 |
| onDetailLinkCopy | function | 否 | - | 复制成员详情链接回调 |
| onEdit | function | 否 | - | 编辑会议回调 |
| onBack | function | 否 | - | 返回回调 |
| isAdmin | boolean | 否 | - | 是否为管理员视角 |

#### InviteMember

邀请成员组件，生成邀请链接和会议信息文本，支持复制邀请信息或链接。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| apis | object | 是 | - | API接口配置 |
| id | string | 否 | - | 会议ID |
| disabled | boolean | 否 | - | 是否禁用邀请按钮（如人数已满时） |

##### 静态方法

| 方法名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| renderModal | `{inviter, conference, shorten, message}` | Modal配置对象 | 渲染邀请信息的弹窗配置 |

# ConferenceRoom

### 概述

会议房间组件，提供视频会议的核心交互界面，包含视频窗口布局、工具栏操作、网络信号指示等功能。支持四种布局模式切换、麦克风/摄像头控制、屏幕分享、邀请成员等操作，可配合 TRTC SDK 实现实时音视频通讯。

核心特性：
- **四种布局模式**：网格布局、顶部成员列表、右侧成员列表、底部成员列表，灵活适配不同参会人数
- **音视频控制**：麦克风开关、摄像头开关、屏幕分享等一键操作
- **网络状态监控**：实时显示网络信号强度，帮助判断通话质量
- **文档协同展示**：支持会议文档与视频画面并列展示，可调整分屏比例
- **主持人特权**：主持人可结束会议，普通参会者仅可退出会议
- **可拖拽分屏**：视频窗口与文档区域支持拖拽调整大小，并自动记忆用户偏好


### 示例(全屏)

#### 示例代码

- 基础用法
- 展示会议房间的基础用法，包含视频画面、工具栏和会议信息头部
- _ConferenceRoom(@components/ConferenceRoom),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: ConferenceRoom } = _ConferenceRoom;
const { default: preset, mockConferenceList } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const conference = mockConferenceList.pageData[0];
const now = new Date();

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <ConferenceRoom
        conference={{ ...conference, startTime: now.toISOString() }}
        isMaster
        isInvitationAllowed
        signalLevel={3}
        devices={{
          cameras: [
            { deviceId: 'cam-1', label: '内置摄像头' },
            { deviceId: 'cam-2', label: '外接摄像头' }
          ],
          microphones: [
            { deviceId: 'mic-1', label: '内置麦克风' },
            { deviceId: 'mic-2', label: '外接麦克风' }
          ]
        }}
        list={Array.from({ length: 4 }).map((_, index) => (
          <div key={index} style={{ width: '100%', height: '100%', background: &#96;hsl(${index * 80}, 60%, 30%)&#96;, display: 'flex', alignItems: 'center', justifyContent: 'center', color: '#fff', fontSize: 24 }}>
            参会者 {index + 1}
          </div>
        ))}
        actions={{
          shareScreen: () => console.log('分享屏幕'),
          invite: () => console.log('邀请成员'),
          leave: () => console.log('退出会议'),
          end: () => console.log('结束会议')
        }}
      />
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 剩余时间与延长会议
- 切换普通时间 / 15分钟以内，以及是否允许延长，预览倒计时预警与延长按钮
- _ConferenceRoom(@components/ConferenceRoom),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: ConferenceRoom } = _ConferenceRoom;
const { default: preset, mockConferenceList } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Flex, Card, Radio, Switch, Button, Tooltip, message } = antd;
const { useEffect, useState } = React;

const conference = mockConferenceList.pageData[0];
const EXTEND_SECONDS = 15 * 60;

const RemainingTimeExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  const [timeMode, setTimeMode] = useState('normal');
  const [allowExtend, setAllowExtend] = useState(true);
  const [startTime, setStartTime] = useState(() => new Date().toISOString());
  const [duration, setDuration] = useState(60 * 60);

  useEffect(() => {
    setStartTime(new Date().toISOString());
    setDuration(timeMode === 'warning' ? EXTEND_SECONDS : 60 * 60);
  }, [timeMode]);

  const showExtendAction = allowExtend && duration <= EXTEND_SECONDS;

  const onExtendDuration = () => {
    setDuration(current => current + EXTEND_SECONDS);
    message.success('已延长 15 分钟');
  };

  return (
    <PureGlobal preset={preset}>
      <Flex vertical gap={16}>
        <Card title="剩余时间与延长会议" size="small">
          <Flex vertical gap={12}>
            <Flex gap={8} align="center" wrap="wrap">
              <span>剩余时间：</span>
              <Radio.Group
                optionType="button"
                buttonStyle="solid"
                value={timeMode}
                onChange={e => setTimeMode(e.target.value)}
                options={[
                  { value: 'normal', label: '普通时间' },
                  { value: 'warning', label: '15分钟以内' }
                ]}
              />
            </Flex>
            <Flex gap={8} align="center">
              <span>允许延长：</span>
              <Switch checked={allowExtend} onChange={setAllowExtend} />
              <span style={{ color: '#667085', fontSize: 12 }}>
                {showExtendAction
                  ? '主持人可看到「延长 15 分钟」按钮'
                  : timeMode === 'warning' && !allowExtend
                    ? '剩余不足 15 分钟，但不显示延长按钮'
                    : duration > EXTEND_SECONDS && timeMode === 'warning'
                      ? '已延长，剩余时间恢复为普通状态'
                      : '普通时间下不显示延长按钮'}
              </span>
            </Flex>
          </Flex>
        </Card>
        <ConferenceRoom
          key={&#96;${timeMode}-${startTime}&#96;}
          conference={{
            ...conference,
            name: '剩余时间演示会议',
            startTime,
            duration,
            options: {
              ...conference.options,
              allowExtend
            }
          }}
          isMaster
          isInvitationAllowed
          signalLevel={3}
          headerExtra={
            showExtendAction ? (
              <Tooltip title="距离会议结束不足 15 分钟，是否延长 15 分钟？">
                <Button size="small" type="primary" onClick={onExtendDuration}>
                  延长 15 分钟
                </Button>
              </Tooltip>
            ) : null
          }
          devices={{
            cameras: [
              { deviceId: 'cam-1', label: '内置摄像头' },
              { deviceId: 'cam-2', label: '外接摄像头' }
            ],
            microphones: [
              { deviceId: 'mic-1', label: '内置麦克风' },
              { deviceId: 'mic-2', label: '外接麦克风' }
            ]
          }}
          list={Array.from({ length: 4 }).map((_, index) => (
            <div
              key={index}
              style={{
                width: '100%',
                height: '100%',
                background: &#96;hsl(${index * 80}, 60%, 30%)&#96;,
                display: 'flex',
                alignItems: 'center',
                justifyContent: 'center',
                color: '#fff',
                fontSize: 24
              }}
            >
              参会者 {index + 1}
            </div>
          ))}
          actions={{
            shareScreen: () => console.log('分享屏幕'),
            invite: () => console.log('邀请成员'),
            leave: () => console.log('退出会议'),
            end: () => console.log('结束会议')
          }}
        />
      </Flex>
    </PureGlobal>
  );
});

render(<RemainingTimeExample />);

```

- 布局类型选择器
- 展示LayoutType布局类型选择器，支持四种布局模式切换
- _ConferenceRoom(@components/ConferenceRoom),antd(antd)

```jsx
const { LayoutType } = _ConferenceRoom;
const { useState } = React;
const { Flex, Radio, Card } = antd;

const BaseExample = () => {
  const [layoutType, setLayoutType] = useState(1);
  return (
    <Flex vertical gap={16}>
      <Card title="布局类型选择器" size="small">
        <LayoutType value={layoutType} onChange={setLayoutType} />
      </Card>
      <div>当前选中的布局类型: {layoutType}</div>
      <Radio.Group
        value={layoutType}
        onChange={e => setLayoutType(e.target.value)}
        options={[
          { value: 1, label: '网格' },
          { value: 2, label: '顶部成员列表' },
          { value: 3, label: '左侧成员列表' },
          { value: 4, label: '底部成员列表' }
        ]}
      />
    </Flex>
  );
};

render(<BaseExample />);

```

- 视频窗口组件
- 展示Window组件的布局切换、文档显示和分屏功能
- _ConferenceRoom(@components/ConferenceRoom),antd(antd)

```jsx
const { Window, Provider } = _ConferenceRoom;
const { Flex, Radio, Switch } = antd;
const { useState } = React;

const BaseExample = () => {
  const [layoutType, setLayoutType] = useState(1);
  const [hasDocument, setHasDocument] = useState(true);
  const [documentInside, setDocumentInside] = useState(true);
  const [setting, setSetting] = useState({ layoutType: 1, mainIndex: 0, microphoneOpen: true, cameraOpen: true, documentInside: true });

  const mockDevices = {
    cameras: [
      { deviceId: 'cam-1', label: '内置摄像头' },
      { deviceId: 'cam-2', label: '外接摄像头' }
    ],
    microphones: [
      { deviceId: 'mic-1', label: '内置麦克风' },
      { deviceId: 'mic-2', label: '外接麦克风' }
    ]
  };

  const members = ['陈建国', '李明辉', '王芳', '赵磊', '刘洋', '孙婷', '周伟', '吴晓燕'];

  return (
    <Provider value={{ setting, setSetting, devices: mockDevices }}>
      <Flex vertical gap={12}>
        <Flex gap={16} align="center">
          <div>布局模式：</div>
          <Radio.Group
            value={layoutType}
            onChange={e => {
              const value = e.target.value;
              setLayoutType(value);
              setSetting(prev => ({ ...prev, layoutType: value }));
            }}
            options={[
              { value: 1, label: '网格' },
              { value: 2, label: '顶部成员列表' },
              { value: 3, label: '右侧成员列表' },
              { value: 4, label: '底部成员列表' }
            ]}
          />
          <div>显示文档：</div>
          <Switch checked={hasDocument} onChange={setHasDocument} />
          {hasDocument && layoutType !== 1 && (
            <>
              <div>文档内嵌：</div>
              <Switch checked={documentInside} onChange={setDocumentInside} />
            </>
          )}
        </Flex>
        <Window
          layoutType={layoutType}
          documentInside={documentInside}
          document={hasDocument ? <div style={{ width: '100%', height: '100%', background: '#f0f0f0', display: 'flex', alignItems: 'center', justifyContent: 'center', color: '#999' }}>会议文档区域</div> : null}
          list={members.map((name, index) => (
            <div key={index} style={{ width: '100%', height: '100%', background: &#96;hsl(${index * 45}, 50%, 35%)&#96;, display: 'flex', alignItems: 'center', justifyContent: 'center', color: '#fff', fontSize: 16 }}>
              {name}
            </div>
          ))}
        />
      </Flex>
    </Provider>
  );
};

render(<BaseExample />);

```

- 信号强度指示
- 展示不同信号强度等级的显示效果
- _ConferenceRoom(@components/ConferenceRoom),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader),antd(antd)

```jsx
const { default: ConferenceRoom } = _ConferenceRoom;
const { default: preset, mockConferenceList } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { Flex, Card } = antd;
const { useState } = React;

const conference = mockConferenceList.pageData[0];
const now = new Date();

const SignalExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  const [signalLevel, setSignalLevel] = useState(3);

  return (
    <PureGlobal preset={preset}>
      <Flex vertical gap={16}>
        <Card title="信号强度切换" size="small">
          <Flex gap={8}>
            {[0, 1, 2, 3].map(level => (
              <button
                key={level}
                onClick={() => setSignalLevel(level)}
                style={{
                  padding: '4px 12px',
                  border: signalLevel === level ? '2px solid #4F185A' : '1px solid #d9d9d9',
                  borderRadius: 4,
                  background: signalLevel === level ? '#f5e6f8' : '#fff',
                  cursor: 'pointer'
                }}
              >
                Level {level}
              </button>
            ))}
          </Flex>
        </Card>
        <ConferenceRoom
          conference={{ ...conference, name: '网络质量测试会议', startTime: now.toISOString() }}
          isMaster
          isInvitationAllowed
          signalLevel={signalLevel}
          devices={{
            cameras: [
              { deviceId: 'cam-1', label: '内置摄像头' },
              { deviceId: 'cam-2', label: '外接摄像头' }
            ],
            microphones: [
              { deviceId: 'mic-1', label: '内置麦克风' },
              { deviceId: 'mic-2', label: '外接麦克风' }
            ]
          }}
          list={Array.from({ length: 2 }).map((_, index) => (
            <div key={index} style={{ width: '100%', height: '100%', background: &#96;hsl(${index * 120}, 60%, 30%)&#96;, display: 'flex', alignItems: 'center', justifyContent: 'center', color: '#fff', fontSize: 24 }}>
              参会者 {index + 1}
            </div>
          ))}
          actions={{
            shareScreen: () => console.log('分享屏幕'),
            invite: () => console.log('邀请成员'),
            leave: () => console.log('退出会议'),
            end: () => console.log('结束会议')
          }}
        />
      </Flex>
    </PureGlobal>
  );
});

render(<SignalExample />);

```

### API

#### ConferenceRoom

会议房间主组件，管理会议视频布局、工具栏操作和全局状态。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| className | string | 否 | - | 自定义CSS类名 |
| conference | object | 是 | - | 会议信息对象，包含 name、startTime、duration、options 等字段 |
| list | array | 否 | `[]` | 视频画面列表，每项为 ReactNode |
| document | ReactNode | 否 | - | 会议文档内容组件 |
| isMaster | boolean | 否 | - | 当前用户是否为会议主持人 |
| isInvitationAllowed | boolean | 否 | - | 是否允许邀请成员加入会议 |
| defaultValue | object | 否 | 见下方 | 初始设置值 |
| signalLevel | number | 否 | `3` | 网络信号强度等级，0-3，0最差3最好 |
| actions | object | 否 | - | 操作回调集合 |
| devices | object | 否 | - | 可用设备列表，包含 cameras 和 microphones 数组 |
| value | object | 否 | - | 受控设置值 |
| onChange | function | 否 | - | 设置变化回调 |

##### defaultValue 结构

| 字段名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| layoutType | number | `1` | 布局类型：1-网格、2-顶部成员列表、3-右侧成员列表、4-底部成员列表 |
| mainIndex | number | `0` | 主画面索引 |
| microphoneOpen | boolean | `true` | 麦克风是否开启 |
| cameraOpen | boolean | `true` | 摄像头是否开启 |
| documentInside | boolean | `true` | 文档是否内嵌显示（非网格布局时） |
| microphoneId | string | - | 当前选中的麦克风设备ID |
| cameraId | string | - | 当前选中的摄像头设备ID |

##### conference 数据结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| name | string | 会议名称 |
| startTime | string | 会议开始时间（ISO格式） |
| duration | number | 会议时长（分钟） |
| options | object | 会议选项配置，包含 setting（layoutType/record/speech）、documentType、document 等 |

##### actions 结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| shareScreen | function | 屏幕分享/停止分享 |
| invite | function | 邀请成员 |
| leave | function | 退出会议 |
| end | function | 结束会议（仅主持人可用） |

##### devices 结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| cameras | array | 可用摄像头列表，每项包含 deviceId 和 label |
| microphones | array | 可用麦克风列表，每项包含 deviceId 和 label |

#### LayoutType

布局类型选择器组件，用于切换会议视频窗口的布局模式。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| defaultValue | number | 否 | `1` | 默认选中的布局类型：1-网格、2-顶部成员列表、3-左侧成员列表、4-底部成员列表 |
| value | number | 否 | - | 受控选中的布局类型 |
| onChange | function | 否 | - | 布局类型变化回调 |

#### Window

视频窗口组件，根据布局类型渲染视频画面列表，支持文档与视频分屏显示。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| layoutType | number | 是 | - | 布局类型：1-网格、2-顶部成员列表、3-右侧成员列表、4-底部成员列表 |
| list | array | 否 | `[]` | 视频画面列表 |
| document | ReactNode | 否 | - | 会议文档组件 |
| documentInside | boolean | 否 | `true` | 非网格布局时文档是否内嵌在成员列表中显示 |

# DeviceTesting

### 概述

设备检测


### 示例

#### 示例代码

- 这里填写示例标题
- 这里填写示例说明
- _DeviceTesting(@components/DeviceTesting)

```jsx
const {default:DeviceTesting} = _DeviceTesting;
const BaseExample = ()=>{
    return <DeviceTesting />;
};

render(<BaseExample />);

```

### API

|属性名|说明|类型|默认值|
|  ---  | ---  | --- | --- |

# Im

### 概述

会议即时通讯面板，可单独嵌到弹窗、侧栏或其他业务页面。左侧会话列表和联系人列表都是可选的，不传 `conversations`、`contacts` 时只显示聊天。传入 `data` 时可直接用静态消息预览，不必连接会话。支持文字、表情、图片、文件、常用语和举手。语音通话和视频通话默认关闭，可用 `showVoiceCall`、`showVideoCall` 或 `features` 打开。当前会话里至少还有一名其他成员在线时才能发起，接通后媒体走 TRTC，结束后在消息列表留下通话记录。静态 `data` 预览不检查在线状态。同一页面只保持一条会话连接，面板关闭后仍可由连接组件继续收消息并累计未读，同时在页面右上角弹出通知。自己发出且对方还未读的消息会显示未读圆点，悬停可以撤回。相邻消息间隔超过 5 分钟时，在中间显示发送时间。

其他项目通过远程模块 `components-trtc-conference:Im` 渲染聊天面板。页面进入时挂载 `components-trtc-conference:Im@ImConnection` 保持连接。未读按钮使用 `components-trtc-conference:Im@ImUnreadButton`，右侧通知使用 `components-trtc-conference:Im@ImNotice`。传入 `onNotify` 可改为外部系统展示通知。会议场景的会话接口返回 `wsToken`、`conversationId`、`memberId`，连接只属于一个会话。业务系统的站内聊天可让会话接口只返回 `wsToken`、`userId`，切换为用户级模式：一条连接接收该用户全部会话的消息和来电，切换会话不重连，左侧未读、预览和排序实时更新。


### 示例

#### 示例代码

- 会议群聊
- 使用会议群聊的 mock 数据渲染完整面板，包含文字、文件、举手、撤回和未读
- _Im(@components/Im),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: Im } = _Im;
const { default: preset, mockIm } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 420, height: 560, maxWidth: '100%', margin: '0 auto', border: '1px solid #f0f0f0', borderRadius: 8, overflow: 'hidden' }}>
        <Im data={mockIm} />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 会话和联系人
- 左侧列表可选。不传 conversations 和 contacts 时只有聊天；同时传入时可在聊天和通讯录之间切换。通讯录里点发消息会打开或新建与该联系人的会话
- _Im(@components/Im),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: Im } = _Im;
const { default: preset, mockIm } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;
const { useState } = React;

const threads = {
  group: mockIm,
  li: {
    memberId: mockIm.memberId,
    memberName: mockIm.memberName,
    peerReadSeq: 1,
    messages: [
      {
        id: 'li-1',
        seq: 1,
        senderId: 'im-member-li',
        sender: { nickname: '李明辉' },
        type: 'text',
        content: { type: 'text', value: '方案我发你了，看完回我。' },
        status: 0,
        createdAt: new Date().toISOString()
      }
    ]
  }
};

const conversations = [
  { id: 'group', name: '产品需求评审', preview: '收到，我先看一下方案。', time: '10:24' },
  { id: 'li', name: '李明辉', preview: '方案我发你了，看完回我。', time: '09:12', unread: 2, contactId: 'im-member-li' }
];

const contacts = [
  { id: 'im-member-li', name: '李明辉', remark: '产品' },
  { id: 'im-member-wang', name: '王芳', remark: '设计' }
];

const emptyThread = () => ({
  memberId: mockIm.memberId,
  memberName: mockIm.memberName,
  peerReadSeq: 0,
  messages: []
});

const DirectoryExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  const [threadMap, setThreadMap] = useState(threads);
  const [activeId, setActiveId] = useState('group');
  const openConversation = item => {
    setThreadMap(current => {
      if (current[item.id]) {
        return current;
      }
      const next = Object.assign({}, current);
      next[item.id] = emptyThread();
      return next;
    });
    setActiveId(item.id);
  };
  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 760, height: 560, maxWidth: '100%', margin: '0 auto', border: '1px solid #f0f0f0', borderRadius: 8, overflow: 'hidden' }}>
        <Im
          data={threadMap[activeId]}
          conversations={conversations}
          contacts={contacts}
          activeConversationId={activeId}
          onConversationSelect={openConversation}
        />
      </div>
    </PureGlobal>
  );
});

render(<DirectoryExample />);

```

- 只发文字和表情
- 关闭举手、图片和文件，并换成业务自己的常用语
- _Im(@components/Im),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: Im } = _Im;
const { default: preset, mockIm } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const TextExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 420, height: 560, maxWidth: '100%', margin: '0 auto', border: '1px solid #f0f0f0', borderRadius: 8, overflow: 'hidden' }}>
        <Im data={mockIm} showRaiseHand={false} showImage={false} showFile={false} phrases={['收到', '我看一下', '马上处理']} />
      </div>
    </PureGlobal>
  );
});

render(<TextExample />);

```

- 语音和视频通话
- 默认关闭。通过 features 打开后，可发起通话；示例不进 TRTC 房间，挂断后在列表留下记录
- _Im(@components/Im),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: Im } = _Im;
const { default: preset, mockIm } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 420, height: 560, maxWidth: '100%', margin: '0 auto', border: '1px solid #f0f0f0', borderRadius: 8, overflow: 'hidden' }}>
        <Im data={mockIm} features={{ voiceCall: true, videoCall: true }} />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 未读按钮
- 按钮上展示未读徽标，count 可传入静态数字
- _Im(@components/Im)

```jsx
const { ImUnreadButton } = _Im;

const BaseExample = () => {
  return (
    <ImUnreadButton count={6} type="primary">
      聊天
    </ImUnreadButton>
  );
};

render(<BaseExample />);

```

- 右侧通知
- 收到消息后在页面右侧展示通知，也可改为外部系统处理
- _Im(@components/Im),antd(antd)

```jsx
const { ImNotice } = _Im;
const { Button, Space } = antd;
const { useState } = React;

const BaseExample = () => {
  const [message, setMessage] = useState(null);
  const [external, setExternal] = useState(false);
  const [log, setLog] = useState('');
  return (
    <Space direction="vertical">
      <Space>
        <Button
          onClick={() =>
            setMessage({
              id: Date.now(),
              name: '李明辉',
              text: '我到了，声音正常。'
            })
          }
        >
          收到一条消息
        </Button>
        <Button onClick={() => setExternal(value => !value)}>{external ? '改回内部通知' : '接入外部通知'}</Button>
      </Space>
      {log ? <div>外部通知：{log}</div> : null}
      <ImNotice message={message} onNotify={external ? item => setLog(&#96;${item.name}：${item.text}&#96;) : undefined} />
    </Space>
  );
};

render(<BaseExample />);

```

### API

#### Im

即时通讯面板。调用会话接口拿到 WebSocket 凭证后拉取历史并收发消息。会话接口返回 `conversationId` 时为会议模式，连接只属于这一个会话。不返回 `conversationId` 时为用户级模式，一条连接接收该用户全部会话的消息，切换会话不重连，各会话的未读、最后一条消息和排序实时更新。自己的未读消息显示圆点，悬停可撤回。发送时间在消息间隔超过 5 分钟时居中显示。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| className | string | 否 | - | 根节点类名 |
| avatarShape | `'circle' \| 'rounded'` | 否 | `circle` | 头像形状。`circle` 为圆形，`rounded` 为圆角矩形。作用于会话列表、联系人、消息和通话头像 |
| sessionUrl | string | 否 | - | 创建或加入会话的 POST 地址。会议模式成功时 `data` 含 `wsToken`、`conversationId`、`memberId`；用户级模式只含 `wsToken`、`userId`（对应 IM 成员的 `userId`）。传入 `data` 时不需要 |
| data | object | 否 | - | 静态消息。传入后不建立连接，直接渲染。字段：`memberId`、`memberName`、`peerReadSeq`、`messages` |
| devApiHost | string | 否 | - | 本地开发时的 WebSocket 主机，例如 `localhost:8042`。不传则使用当前页面主机 |
| wsPath | string | 否 | `/api/v1/im/ws` | WebSocket 路径，接在接口主机后面 |
| uploadUrl | string | 否 | `/api/v1/static/upload` | 图片和文件上传地址 |
| showPhrases | boolean | 否 | `true` | 是否显示常用语 |
| showEmoji | boolean | 否 | `true` | 是否显示表情 |
| showImage | boolean | 否 | `true` | 是否允许发送图片 |
| showFile | boolean | 否 | `true` | 是否允许发送文件 |
| showRaiseHand | boolean | 否 | `true` | 是否显示举手，举手超过 10 秒自动放下 |
| showVoiceCall | boolean | 否 | `false` | 是否显示语音通话。接通后使用 TRTC，通话记录写入消息列表。当前会话里至少还有一名其他成员在线时才可发起 |
| showVideoCall | boolean | 否 | `false` | 是否显示视频通话。接通后使用 TRTC，通话记录写入消息列表。当前会话里至少还有一名其他成员在线时才可发起 |
| features | object | 否 | - | 统一开关。字段：`phrases`、`emoji`、`image`、`file`、`raiseHand`、`voiceCall`、`videoCall`。传入的字段覆盖同名 `show*` |
| callUrl | string | 否 | - | 签发 TRTC 进房参数的 POST 地址。请求体 `{ roomId }`，成功时 `data` 含 `sdkAppId`、`userId`、`userSig`、`roomId` |
| phrases | string[] | 否 | 内置会议常用语 | 自定义常用语，点击后直接发送 |
| conversations | array | 否 | - | 左侧会话列表，不传则不显示左侧栏。项字段：`id`、`name`、`avatar`、`preview`、`time`、`unread`、`contactId`。用户级模式下 `id` 为 IM 会话 ID，`unread`、`preview`、`time` 由连接实时覆盖并按最新消息排序，在线状态按会话成员判断 |
| contacts | array | 否 | - | 左侧联系人列表，不传则不显示通讯录。项字段：`id`、`name`、`avatar`、`remark`。与 `conversations` 同时传入时，左侧可在聊天和通讯录之间切换。通讯录可按姓名、备注关键字筛选 |
| activeConversationId | string | 否 | 第一项 | 当前会话。不传时组件内部记住点击项。用户级模式下切换只更换历史和发送目标，不重连；没有当前会话时提示选择会话。收到其他会话的来电会自动切到该会话并回调 `onConversationSelect` |
| onConversationSelect | function | 否 | - | 点击会话时回调，参数为该项。可在这里切换右侧 `data` 或会话连接 |
| onContactSelect | function | 否 | - | 在联系人资料卡上点击「发消息」时回调，参数为该项。已有会话（`id` 或 `contactId` 对上）则打开；没有则新建一条与该联系人的会话并打开。父组件可在回调里补上这条会话的 `data`。回调返回 Promise 并解析为会话项（含真实 `id`）时，用该项代替临时会话打开，适用于用户级模式先创建单聊再进入 |

#### ImUnreadButton

带未读徽标的按钮。不传 `count` 时读取当前连接的未读数。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| count | number | 否 | 当前未读数 | 徽标数字。不传则使用 `useIm().unread` |
| icon | ReactNode | 否 | - | 按钮图标 |
| children | ReactNode | 否 | - | 按钮内容 |
| className | string | 否 | - | 按钮类名 |
| 其他 | - | 否 | - | 透传给 antd `Button`，如 `type`、`onClick`、`shape`、`size` |

#### ImNotice

接收一条消息后在页面右侧展示通知。默认使用内部通知。传入 `onNotify` 后改为调用外部系统，不再渲染内部通知。不传 `message` 时监听当前连接收到的消息。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| message | object | 否 | 连接中的新消息 | 要展示的消息。字段：`id`、`name`、`text`。不传则使用连接里的通知 |
| onNotify | function | 否 | - | 外部通知函数，参数为 `{ id, name, text, message }`。传入后不显示内部通知 |

#### ImConnection

页面级连接。挂载后建立会话，卸载且没有其他持有者时断开。聊天面板关闭时也应保持挂载，以便接收消息。默认在页面右侧弹出内部通知。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| sessionUrl | string | 是 | - | 与 `Im` 相同。用户级模式下页面只需挂一个连接，即可接收全部会话的消息、未读和来电 |
| devApiHost | string | 否 | - | 与 `Im` 相同 |
| wsPath | string | 否 | `/api/v1/im/ws` | 与 `Im` 相同 |
| showNotice | boolean | 否 | `true` | 是否在连接组件内展示通知 |
| onNotify | function | 否 | - | 同 `ImNotice`。传入后改用外部通知 |
| callUrl | string | 否 | - | 同 `Im`。来电界面由连接组件挂在页面上，聊天面板关闭时也能接听 |

#### useIm

读取当前连接状态。需与 `Im` 或 `ImConnection` 出现在同一页面。

##### 返回值

| 字段名 | 类型 | 说明 |
|--------|------|------|
| ready | boolean | WebSocket 是否已打开 |
| connectError | string | 失败原因。`failed` 表示连接失败，其他字符串为服务端消息 |
| messages | array | 当前消息列表 |
| memberId | string | 当前成员 ID |
| unread | number | 会议模式为面板关闭期间收到的他人消息数；用户级模式为全部会话未读之和（面板打开时不含当前会话） |
| onlineUsers | array | 在线成员。项含 `userId`、`name`、`avatar`。用户级模式下连接后会查询每个会话的在线成员并合并 |
| userMode | boolean | 是否为用户级连接 |
| userId | string | 用户级模式下当前用户的 IM `userId` |
| conversationId | string | 用户级模式下当前会话 ID |
| conversations | array | 用户级模式下服务端会话列表，项含 `id`、`members`、`unreadCount`、`lastMessage` |
| conversationUnread | object | 用户级模式下各会话未读数，键为会话 ID |
| lastMessages | object | 用户级模式下各会话最后一条消息，键为会话 ID |

#### isImPeerOnline

判断某个会话里除自己外是否有成员在线。参数为 `useIm()` 的返回值和会话 ID，返回 boolean。用户级模式下可用于在会话列表或业务卡片上显示对方在线状态。

```js
const im = useIm();
const online = isImPeerOnline(im, conversationId);
```

# RoomEvents

### 概述

房间情况展示组件，基于 TRTC 房间事件数据展示实际会议时长、成员在线摘要、设备信息、质量分析图表和事件时间线。可被会议详情或其他平台（如 unfolds）直接复用。


### 示例

#### 示例代码

- 基础用法
- 传入 mock 房间事件摘要与成员数据，展示房间概览、摘要与成员详情
- _RoomEvents(@components/RoomEvents),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: RoomEvents } = _RoomEvents;
const { default: preset, mockConferenceList, mockTrtcRoomEventsSummary } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const conference = mockConferenceList.pageData[0];

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 860, maxWidth: '100%', margin: '0 auto', padding: 16 }}>
        <RoomEvents
          id={conference.id}
          name={conference.name}
          status={conference.status}
          members={conference.members}
          data={mockTrtcRoomEventsSummary}
        />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

- 空数据
- 未传入摘要时展示空状态
- _RoomEvents(@components/RoomEvents),_mockPreset(@root/mockPreset),remoteLoader(@kne/remote-loader)

```jsx
const { default: RoomEvents } = _RoomEvents;
const { default: preset, mockConferenceList } = _mockPreset;
const { createWithRemoteLoader } = remoteLoader;

const conference = mockConferenceList.pageData[0];

const BaseExample = createWithRemoteLoader({
  modules: ['components-core:Global@PureGlobal']
})(({ remoteModules }) => {
  const [PureGlobal] = remoteModules;
  return (
    <PureGlobal preset={preset}>
      <div style={{ width: 860, maxWidth: '100%', margin: '0 auto', padding: 16 }}>
        <RoomEvents id={conference.id} name={conference.name} status={1} members={conference.members} data={null} />
      </div>
    </PureGlobal>
  );
});

render(<BaseExample />);

```

### API

#### RoomEvents

房间情况展示组件。基于后端聚合摘要（`getTrtcRoomEventsSummary` / `open-api/roomEventsSummary`）展示实际会议时长、成员摘要、设备信息、质量分析、降采样图表与离散事件时间线。组件纯展示，不请求接口。

##### 属性说明

| 属性名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| className | string | 否 | - | 自定义 CSS 类名 |
| id | string | 否 | - | 房间/会议 ID，展示在概览区 |
| name | string | 否 | - | 房间/会议名称，展示在概览区标题 |
| status | number | 否 | - | 会议状态（兼容字段，实际结束时间以 `data.overview` 为准） |
| members | array | 否 | `[]` | 成员列表，用于名称映射，字段含 `id` / `nickname` / `email` |
| data | object | 否 | - | 后端房间事件聚合摘要 |

##### data 结构（常用字段）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| overview | object | `actualStart` / `actualEnd` / `actualDurationSeconds` / `useLiveEnd` |
| summary | object | `memberCount` / `onlineCount` / `networkIssueCount` / `deviceIssueCount` |
| members | array | 按人聚合：`deviceInfo` / `analysis` / `charts` / `timeline` |

##### 远程调用示例（unfolds 等）

```jsx
import RemoteLoader from '@kne/remote-loader';

<RemoteLoader
  module="components-trtc-conference:RoomEvents"
  id={roomId}
  name={roomName}
  status={1}
  members={members}
  data={roomEventsSummary}
/>
```

<!--END_SECTION:DOC_MD-->
