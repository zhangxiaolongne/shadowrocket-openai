# OpenAI 与 Claude 分流 · Shadowrocket

将 ChatGPT、OpenAI API、Codex、Claude 和 Anthropic API 的核心域名转到名为 `🏠住宅出口` 的节点。其他流量继续使用原有配置。

## 使用

1. 将住宅节点备注设为 `🏠住宅出口`，保留原来的「代理通过」设置。
2. 在「配置 → 模块 → ＋」中导入 [OpenAI.module](https://raw.githubusercontent.com/zhangxiaolongne/shadowrocket-openai/main/OpenAI.module) 的原始文件链接，下载并启用。
3. 全局路由选择「配置」，首页选择日常使用的机场节点。
4. 打开 ChatGPT，在连接记录中确认 chatgpt.com 或其子域名命中住宅节点。

停用时关闭本模块即可。若另有同域名规则，请检查实际匹配顺序。

## 范围

依据 [OpenAI 网络说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) 及 [HomePort](https://github.com/0xkaka/homeport) 选取十二条域名后缀和一条精确域名。第三方共享服务、语音 UDP 直连 IP 和外部工具请求不在覆盖范围内。
