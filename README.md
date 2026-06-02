# DeepSeek 超级工具箱

DeepSeek 超级工具箱是一个用于 DeepSeek 聊天页面的用户脚本，为网页端增加一些常用辅助功能。所有功能都可以单独开关，互不干扰。

制作这个脚本的初衷，是把商店里一些常见的 DeepSeek 辅助功能整合到一个工具箱里。经过实际使用后，保留了目前这些相对稳定、实用的功能；其他不适用或体验不够好的功能已经移除。

## 安装

请通过 GreasyFork 安装和获取更新：

[DeepSeek Super Toolbox / DeepSeek 超级工具箱](https://greasyfork.org/zh-CN/scripts/578512-deepseek-super-toolbox-deepseek%E8%B6%85%E7%BA%A7%E5%B7%A5%E5%85%B7%E7%AE%B1)

## 功能列表

| 功能 | 说明 | 默认 |
| --- | --- | --- |
| 防撤回 | 拦截被屏蔽或撤回的消息，自动本地缓存并尝试恢复；被恢复的内容也可以正常导出。 | 开启 |
| 导出 Markdown | 将对话导出为 Markdown 文件，保留回答内容、思考片段等信息。 | 开启 |
| 导出 JSON | 将对话原始数据导出为 JSON 文件，包含片段和元数据。 | 开启 |
| 导出截图 | 将选定对话内容导出为 PNG 图片；长对话可自行选择要生成图片的消息。 | 关闭 |
| 提示词注入 | 注入自定义系统指令，并通过顶部按钮控制是否对当前发送内容生效。 | 关闭 |

## 使用方法

1. 安装脚本后，打开 [chat.deepseek.com](https://chat.deepseek.com)。
2. 页面顶部会出现功能按钮，例如 JSON、MD、截图、提示词开关。
3. 点击齿轮按钮打开设置面板，按需开启或关闭各项功能。
4. 点击对应按钮即可导出对话或切换功能状态。

## 提示词注入

1. 在设置面板中开启“提示词注入”。
2. 点击浏览器工具栏中的 Tampermonkey 或 ScriptCat 图标。
3. 选择“设置系统提示词”。
4. 输入提示词内容并保存。
5. 回到 DeepSeek 页面，通过顶部提示词按钮切换开启或关闭。

开启后，每次发送消息时，脚本会自动把设置好的提示词注入到请求内容中。

## 兼容性

- 浏览器：Chrome、Edge、Firefox
- 脚本管理器：Tampermonkey、ScriptCat
- 适用页面：[chat.deepseek.com](https://chat.deepseek.com)

## 说明

本仓库作为项目说明页和发布入口使用。脚本的安装、更新与版本发布以 GreasyFork 页面为准。

## License

MIT
