# QQ Markdown 内嵌 LaTeX/KaTeX 排版

## 可信度

- 证据等级：**部分开发者验证**（2026-11-19，QQ C2C 客户端，本 Bot 实机）。
- 已验证：`\textcolor` 前景色、`\Large`/`\Huge` 字号、`\colorbox` 背景色、称号 `\overset`、人物注释 `\underset`、价格划除 `\xcancel`、`\overline`/`\underline`、`\heartsuit` 等符号均正常渲染，且在与 keyboard 按钮同卡的场景下同样生效。
- 已确认不支持：`\rule{宽}{高}` 画不出色条（2026-11-19 实测）。客户端会把 `\r` 当成回车，最终显示成断行的 `ule{40px}{8px}`，看到这个残字就不要再试同一写法。
- 进度条替代方案：用连续的 `$\colorbox{green}{\text{ }}$` 色块，或用 emoji `▰▰▰▱▱`；不要依赖 `\rule` 或 `\hspace` 拼。
- 其余模板（等级、评分、边框徽章等）仍未逐项实测，按未验证处理。
- 来源：维护者于 2026-08-15 提供的 QQ Markdown 使用经验；2026-11-19 首次完成实机验收。
- 状态：已确认基础三件套可用；其余条目仍按未验证处理。
- 用途：生成彩色文字、彩色背景、字号、称号、NPC 对白、价格划除与装饰符号。

不得把本页描述为 QQ 官方接口承诺。开发者在当前 Bot 上确认具体命令和客户端效果后，再把对应条目标为“开发者验证成功”，并记录日期、会话场景与客户端。

## 目录

- 基础结构
- 彩色文字
- 彩色背景
- 字号
- 称号系统
- NPC 对白与人物注释
- 价格与划除
- 装饰符号
- 状态指示器
- 边框与徽章
- 上划线与下划线
- 大括号分组注释
- 流程与方向
- 进度、比例与数据
- 等级、评分与资源
- 间距控制
- 动态文字安全插入
- 组合模板
- JSON/API 转义
- 生成规则
- 开发者确认后如何记录

## 基础结构

QQ Markdown 可在行内公式中使用部分 LaTeX/KaTeX 风格命令。核心格式：

~~~text
$\textcolor{颜色}{\text{文字内容}}$
~~~

组成部分：

- `$...$`：进入行内公式模式。
- `\textcolor{red}{...}`：设置前景色。
- `\text{...}`：把中文或普通短语作为文字排版。
- `{...}`：限定命令作用范围。

必须使用英文半角的 `$`、反斜杠和花括号。中文内容优先套一层 `\text{}`：

~~~text
$\textcolor{red}{\text{签到成功}}$
~~~

不要省略 `\text{}`：

~~~text
$\textcolor{red}{签到成功}$
~~~

后一种写法可能把中文直接交给数学排版器，显示和间距更不稳定。

## 彩色文字

### 单色短语

最简单的红色提示：

~~~text
$\textcolor{red}{\text{签到成功}}$
~~~

常用基础颜色：

| 语义 | Markdown 原文 |
|---|---|
| 危险、失败 | `$\textcolor{red}{\text{危险提示}}$` |
| 成功、可用 | `$\textcolor{green}{\text{操作成功}}$` |
| 信息、说明 | `$\textcolor{blue}{\text{信息提示}}$` |
| 注意、提醒 | `$\textcolor{orange}{\text{注意事项}}$` |
| 称号、稀有 | `$\textcolor{purple}{\text{特殊称号}}$` |
| 次要信息 | `$\textcolor{gray}{\text{次要说明}}$` |
| 深色文字 | `$\textcolor{black}{\text{黑色文字}}$` |
| 浅色文字 | `$\textcolor{white}{\text{白色文字}}$` |

不同 QQ 客户端可能接受不同的颜色名称。尚未完成当前 Bot 的兼容性矩阵前，优先尝试 `red`、`blue`、`green`、`orange`、`purple`、`gray`、`black` 和 `white` 这些基础名称。

### 只给局部上色

普通句子留在公式外，只把需要强调的短语放进公式：

~~~text
恭喜 $\textcolor{red}{\text{示例用户}}$，签到成功！
~~~

更多例子：

~~~text
当前状态：$\textcolor{green}{\text{在线}}$
剩余次数：$\textcolor{orange}{\text{2 次}}$
任务结果：$\textcolor{red}{\text{未完成}}$
稀有度：$\textcolor{purple}{\text{传说}}$
~~~

标点、连接词和长句放在公式外，公式内只保留标签、数值或重点短语。

## 彩色背景

核心格式：

~~~text
$\colorbox{背景色}{\textcolor{文字颜色}{\text{文字内容}}}$
~~~

常见组合：

~~~text
$\colorbox{blue}{\textcolor{white}{\text{系统通知}}}$
$\colorbox{red}{\textcolor{white}{\text{重要}}}$
$\colorbox{yellow}{\textcolor{black}{\text{警告}}}$
$\colorbox{green}{\textcolor{white}{\text{成功}}}$
~~~

在普通句子中使用：

~~~text
处理结果：$\colorbox{green}{\textcolor{white}{\text{成功}}}$
安全等级：$\colorbox{red}{\textcolor{white}{\text{高风险}}}$
任务状态：$\colorbox{yellow}{\textcolor{black}{\text{等待确认}}}$
~~~

白色文字通常与深色背景配合，不单独作为浅色界面上的强调色。背景块只包裹短标签，避免把整段正文塞入 `\colorbox{}`。

## 字号

可在公式内加入字号命令。参考顺序从小到大：

~~~text
\small
\normalsize
\large
\Large
\LARGE
\huge
\Huge
~~~

字号与颜色组合：

~~~text
$\Large\textcolor{red}{\text{重要通知}}$
$\LARGE\textcolor{purple}{\text{限定称号}}$
$\Huge\textcolor{red}{\heartsuit}$
~~~

字号与背景组合：

~~~text
$\Large\colorbox{red}{\textcolor{white}{\text{紧急}}}$
~~~

将字号命令放在需要放大的内容之前，并把全部内容保留在同一对 `$...$` 中。

## 称号系统

使用 `\overset{上方内容}{主体}` 把称号放在昵称上方：

~~~text
$\overset{\text{【称号】}}{\text{昵称}}$
~~~

带颜色的称号：

~~~text
$\overset{\textcolor{purple}{\text{【星河旅人】}}}{\text{示例用户}}$
$\overset{\textcolor{red}{\text{【竞技冠军】}}}{\text{玩家昵称}}$
~~~

上方内容保持简短，主体使用 `\text{}` 包住中文昵称。

## NPC 对白与人物注释

使用 `\underset{下方内容}{主体}` 在人物名下方加入对白、状态或内心活动：

~~~text
$\underset{\text{（你好呀）}}{\text{村民}}$
~~~

组合颜色：

~~~text
$\underset{\textcolor{gray}{\text{（正在打量你）}}}{\textcolor{green}{\text{村民}}}$
$\underset{\textcolor{gray}{\text{（似乎有所隐瞒）}}}{\textcolor{purple}{\text{神秘商人}}}$
~~~

也可以用于身份补充：

~~~text
$\underset{\text{公会会长}}{\textcolor{orange}{\text{示例用户}}}$
~~~

将 `\underset{}` 用于简短对白或身份注释，不放入多句长文本。

## 价格与划除

使用 `\xcancel{}` 表示旧价格或废弃数值：

~~~text
原价 $\xcancel{9.9}$，现价 $\textcolor{red}{6.9}$
~~~

带货币单位时把普通文字放入 `\text{}`：

~~~text
原价 $\xcancel{\text{99 元}}$，限时价 $\Large\textcolor{red}{\text{69 元}}$
~~~

`\xcancel{}` 属于需要单独确认客户端支持的命令。验证时分别检查斜线是否出现、文字是否仍可读，以及与前后标点的间距。

## 装饰符号

大号彩色爱心：

~~~text
$\Huge\textcolor{red}{\heartsuit}$
~~~

较温和的装饰：

~~~text
$\Large\textcolor{purple}{\star}$
$\Large\textcolor{orange}{\diamond}$
~~~

装饰符号适合欢迎语、庆祝消息、活动标题和状态卡片。保持数量克制，避免一条消息堆叠大量大型公式元素。

## 状态指示器

用彩色符号加短文本制作在线状态、任务状态和告警等级。

### 圆点状态

~~~text
$\textcolor{green}{\bullet}\quad\text{在线}$
$\textcolor{orange}{\bullet}\quad\text{处理中}$
$\textcolor{red}{\bullet}\quad\text{离线}$
$\textcolor{gray}{\bullet}\quad\text{未知}$
~~~

### 几何状态

~~~text
$\textcolor{green}{\checkmark}\quad\text{已完成}$
$\textcolor{orange}{\blacktriangle}\quad\text{需要注意}$
$\textcolor{red}{\blacksquare}\quad\text{已阻止}$
$\textcolor{blue}{\diamond}\quad\text{新事件}$
~~~

### 一行多状态

~~~text
$\textcolor{green}{\bullet}\ \text{网关正常}\qquad
\textcolor{green}{\bullet}\ \text{QQ 在线}\qquad
\textcolor{orange}{\bullet}\ \text{等待任务}$
~~~

一行多状态适合简短健康检查。先控制在 2–4 项，避免公式过宽。

## 边框与徽章

### 单线边框

使用 `\boxed{}` 制作无背景的简洁标签：

~~~text
$\boxed{\text{VIP}}$
$\boxed{\textcolor{red}{\text{紧急}}}$
$\boxed{\Large\textcolor{purple}{\text{限定}}}$
~~~

### 指定边框和背景

使用 `\fcolorbox{边框色}{背景色}{内容}`：

~~~text
$\fcolorbox{red}{white}{\textcolor{red}{\text{维护中}}}$
$\fcolorbox{blue}{white}{\textcolor{blue}{\text{系统消息}}}$
$\fcolorbox{purple}{yellow}{\textcolor{purple}{\text{稀有奖励}}}$
~~~

### 徽章组合

~~~text
$\fcolorbox{green}{white}{\textcolor{green}{\text{已认证}}}\quad
\fcolorbox{orange}{white}{\textcolor{orange}{\text{Lv.27}}}$
~~~

`\boxed{}` 与 `\fcolorbox{}` 都属于候选命令。确认时检查边框是否完整、内边距是否合适，以及背景色在深浅主题中的效果。

## 上划线与下划线

### 下划线强调

~~~text
$\underline{\text{重点内容}}$
$\underline{\textcolor{red}{\text{必须确认}}}$
~~~

### 上划线标记

~~~text
$\overline{\text{限时活动}}$
$\overline{\textcolor{purple}{\text{隐藏称号}}}$
~~~

### 与普通句子组合

~~~text
请先阅读 $\underline{\textcolor{red}{\text{操作风险}}}$，确认后再继续。
~~~

上下划线用于短语或标签，不用于整段文本。

## 大括号分组注释

`\underbrace{}` 和 `\overbrace{}` 可把几个项目视觉上归为一组，并补充分组说明。

### 下方分组说明

~~~text
$\underbrace{\text{基础奖励}+\text{连续奖励}}_{\text{今日总收益}}$
~~~

### 上方分组说明

~~~text
$\overbrace{\text{签到}+\text{任务}+\text{活动}}^{\text{每日进度}}$
~~~

### 游戏属性拆分

~~~text
$\underbrace{120+35+20}_{\text{总攻击 }175}$
~~~

### 奖励构成

~~~text
$\overbrace{\textcolor{orange}{100}+\textcolor{purple}{20}}^{\text{金币与宝石}}$
~~~

分组内容应保持短而对称。中文说明使用 `\text{}`，数字和运算符可直接保留在数学模式中。

## 流程与方向

使用箭头表达审核流程、任务阶段、状态迁移和因果关系。

### 简单步骤

~~~text
$\text{提交}\rightarrow\text{审核}\rightarrow\textcolor{green}{\text{通过}}$
~~~

### 带箭头说明

~~~text
$\text{提交}\xrightarrow{\text{自动审核}}\textcolor{green}{\text{完成}}$
$\text{申请}\xrightarrow{\text{管理员确认}}\textcolor{blue}{\text{生效}}$
~~~

### 退回流程

~~~text
$\textcolor{orange}{\text{待修改}}\xleftarrow{\text{退回}}\textcolor{red}{\text{审核失败}}$
~~~

### 双向状态

~~~text
$\text{启用}\rightleftarrows\text{停用}$
~~~

带说明的长箭头比普通箭头更占横向空间，一条公式内优先只使用一到两个阶段。

## 进度、比例与数据

### 简单进度

~~~text
任务进度：$\textcolor{green}{7}\,/\,10$
签到进度：$\textcolor{orange}{23}\,/\,30\ \text{天}$
~~~

### 分数样式

~~~text
完成比例：$\frac{7}{10}$
活动完成度：$\dfrac{\textcolor{green}{23}}{30}$
~~~

`\dfrac{}` 通常比 `\frac{}` 更高，适合独立展示，不适合塞进紧凑句子。

### 百分比和变化

~~~text
完成度：$\Large\textcolor{green}{85\%}$
经验加成：$\textcolor{green}{+25\%}$
价格变化：$\textcolor{red}{-30\%}$
~~~

### 当前值与上限

~~~text
体力：$\textcolor{green}{80}\,/\,100$
背包：$\textcolor{orange}{28}\,/\,30$
~~~

百分号在公式内写作 `\%`。使用 `\,` 添加细间距，避免斜杠和数字贴得太紧。

## 等级、评分与资源

### 等级牌

~~~text
$\boxed{\textcolor{purple}{\text{Lv.27}}}\quad\text{星河旅人}$
$\fcolorbox{orange}{white}{\textcolor{orange}{\text{SSR}}}\quad\text{限定角色}$
~~~

### 星级评分

~~~text
$\textcolor{orange}{\star\star\star\star}\textcolor{gray}{\star}$
$\textcolor{purple}{\star\star\star\star\star}\quad\text{满级评价}$
~~~

### 资源行

~~~text
$\textcolor{orange}{\diamond}\ 128\qquad
\textcolor{purple}{\star}\ 5\qquad
\textcolor{green}{\heartsuit}\ 20$
~~~

### 属性行

~~~text
$\textcolor{red}{\text{攻击 }175}\quad
\textcolor{blue}{\text{防御 }96}\quad
\textcolor{green}{\text{生命 }1280}$
~~~

### 排名

~~~text
$\boxed{\textcolor{orange}{\text{TOP 1}}}\quad
\textcolor{purple}{\text{示例用户}}\quad
\text{积分 }12860$
~~~

同一资源或属性始终使用一致的颜色和符号，形成稳定的视觉语义。

## 间距控制

数学模式会自行安排间距。需要微调标签、符号和数据时，使用：

| 命令 | 用途 |
|---|---|
| `\,` | 很小的正间距 |
| `\:` | 小间距 |
| `\;` | 稍大间距 |
| `\quad` | 一个明显间隔 |
| `\qquad` | 两倍明显间隔 |
| `\!` | 缩小间距 |
| `\hspace{1em}` | 指定间距 |

例子：

~~~text
$\text{金币}\,128\qquad\text{宝石}\,20$
$\textcolor{green}{\bullet}\quad\text{服务正常}$
$\text{加载中}\ldots\qquad\textcolor{orange}{85\%}$
~~~

优先使用 `\,`、`\quad` 和 `\qquad`。只有明确需要精细调整时才使用负间距或指定长度。

## 动态文字安全插入

把昵称、称号、任务名或用户输入放进 `\text{}` 前，处理可能改变公式结构的字符：

| 原字符 | 公式中的写法 |
|---|---|
| `#` | `\#` |
| `%` | `\%` |
| `&` | `\&` |
| `_` | `\_` |
| `$` | 不直接拼入；移除或转义后再生成 |
| `{`、`}` | 不直接拼入；转义或替换 |
| `\` | 不直接作为用户内容保留 |

安全组合示例：

~~~text
$\textcolor{purple}{\text{用户\#1}}$
$\boxed{\text{完成度 85\%}}$
$\textcolor{blue}{\text{A\&B 小队}}$
~~~

生成动态公式时：

1. 先把用户文字限制为合理长度。
2. 再处理 LaTeX 特殊字符。
3. 然后包入 `\text{}`。
4. 最后组合颜色、背景、边框或字号。
5. 如果还要经过 JSON，再交给 JSON 序列化器处理反斜杠和引号。

## 组合模板

### 签到成功

~~~text
$\colorbox{green}{\textcolor{white}{\text{签到成功}}}$ 恭喜 $\textcolor{purple}{\text{示例用户}}$，连续签到 $\textcolor{orange}{7}$ 天！
~~~

### 系统警告

~~~text
$\Large\colorbox{red}{\textcolor{white}{\text{危险提示}}}$ 检测到异常登录，请及时检查账号。
~~~

### 玩家称号

~~~text
本周之星：$\overset{\textcolor{purple}{\text{【星河旅人】}}}{\text{示例用户}}$
~~~

### NPC 场景

~~~text
$\underset{\textcolor{gray}{\text{（压低声音）}}}{\textcolor{green}{\text{村民}}}$：今晚不要靠近森林。
~~~

### 限时折扣

~~~text
$\colorbox{red}{\textcolor{white}{\text{限时}}}$ 原价 $\xcancel{\text{99 元}}$，现价 $\Large\textcolor{red}{\text{69 元}}$
~~~

### 庆祝消息

~~~text
$\Huge\textcolor{red}{\heartsuit}$ 恭喜达成 $\textcolor{purple}{\text{全服首通}}$！
~~~

### 服务状态总览

~~~text
$\boxed{\textcolor{blue}{\text{服务状态}}}$  
$\textcolor{green}{\bullet}\quad\text{OpenClaw 网关正常}\qquad
\textcolor{green}{\bullet}\quad\text{QQBot 在线}$  
$\textcolor{orange}{\bullet}\quad\text{待处理任务 }3$
~~~

### 审批状态

~~~text
$\text{提交}\xrightarrow{\text{自动检查}}\text{人工审核}
\xrightarrow{\text{开发者确认}}\textcolor{green}{\text{已生效}}$
~~~

### 角色面板

~~~text
$\overset{\textcolor{purple}{\text{【星河旅人】}}}{\text{示例用户}}$  
$\boxed{\textcolor{orange}{\text{Lv.27}}}\qquad
\textcolor{red}{\text{攻击 }175}\qquad
\textcolor{blue}{\text{防御 }96}$  
$\textcolor{green}{\heartsuit}\ 1280\qquad
\textcolor{orange}{\diamond}\ 128\qquad
\textcolor{purple}{\star}\ 5$
~~~

### 活动进度

~~~text
$\fcolorbox{purple}{white}{\textcolor{purple}{\text{夏日活动}}}$  
完成度：$\Large\textcolor{green}{85\%}$  
$\underbrace{\text{签到 }7+\text{任务 }12+\text{探索 }6}_{\text{总进度 }25}$
~~~

### 排行榜条目

~~~text
$\boxed{\textcolor{orange}{\text{TOP 1}}}\quad
\overset{\textcolor{purple}{\text{【冠军】}}}{\text{示例用户}}
\qquad\text{积分 }12860$
~~~

### 限时商店

~~~text
$\colorbox{red}{\textcolor{white}{\text{限时折扣}}}$  
$\text{高级礼包}\qquad
\xcancel{\text{99 元}}\quad
\Large\textcolor{red}{\text{69 元}}$  
剩余：$\textcolor{orange}{23}\,/\,100$
~~~

## JSON/API 转义

直接编写 QQ Markdown 原文时，每个 LaTeX 命令使用一个反斜杠：

~~~text
$\textcolor{red}{\text{成功}}$
~~~

把同一内容写进 JSON 字符串源码时，一个逻辑反斜杠要写成两个：

~~~json
{
  "content": "$\\textcolor{red}{\\text{成功}}$"
}
~~~

包含普通句子的 Markdown payload：

~~~json
{
  "markdown": {
    "content": "恭喜 $\\textcolor{red}{\\text{示例用户}}$，签到成功！"
  },
  "msg_type": 2
}
~~~

区分“JSON 源码”和“解析后的字符串”：JSON 中看到 `\\`，解析后交给 QQ 的实际 Markdown 应只包含 `\`。如果代码已经使用 JSON 序列化器，先构造普通字符串，再让序列化器自动处理转义，不要手工重复转义第二次。

## 生成规则

1. 使用英文半角 `$`、`\`、`{`、`}`。
2. 用一对 `$...$` 包住一个连续的公式片段，不遗漏结尾 `$`。
3. 中文、空格和普通短语优先放进 `\text{}`。
4. 只把需要特殊效果的短片段放进公式，普通正文保持在公式外。
5. 将句号、逗号、冒号等自然语言标点放在公式外，除非标点确实属于彩色标签。
6. 嵌套时从外到内保持“字号 → 背景 → 前景色 → 文字内容”的清晰顺序。
7. 白色文字配合深色背景使用；黄色背景优先搭配黑色文字。
8. 不把未经处理的用户输入直接插入公式。至少处理反斜杠、美元符号和花括号，避免破坏公式边界。
9. 经 JSON/API 发送时检查转义层数，确保 QQ 最终收到的是单反斜杠命令。
10. 未经开发者客户端确认，不把某个颜色、命令或组合记录为“开发者验证成功”。

## 开发者确认后如何记录

完成实测后，在本页相应条目旁记录：

- 验证日期。
- 场景：C2C、群聊或文字子频道。
- 客户端：Android、iOS、Windows 或 macOS，以及版本。
- 实际可用的颜色名和命令。
- 字号、上下标、背景块、划除与组合嵌套的显示结果。
- JSON 转义层数和实际发送路径。
- 已知差异或限制。

只有开发者明确确认显示结果符合预期，才把对应条目标记为“开发者验证成功”。
