## 自构建

oss:kiro-ha
- What:
  - kiro-ha 插件 fork 为 [laaaaaaaaaxxxx/kiro-cpa-plugin](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin)，上游为 [nguyenha935/kiro-cpa-plugin](https://github.com/nguyenha935/kiro-cpa-plugin)；`custom` 初始基线为 [v0.9.12](https://github.com/nguyenha935/kiro-cpa-plugin/tree/f2aab02a3b2eae60779d02a65f98233889b3e76f)，当前基线为 [v0.9.22](https://github.com/nguyenha935/kiro-cpa-plugin/tree/a36143d848235f21073ea1b5a09840ded54f0219)。
- Rules:
  - 修改与分发保留上游版权及许可声明，见 [MIT 许可证](https://github.com/nguyenha935/kiro-cpa-plugin/blob/f2aab02a3b2eae60779d02a65f98233889b3e76f/LICENSE)。
- How:
  - 分支与部署规则见 CLIProxyAPI 仓库的 `mirai.md`。

---

## kiro-ha 补丁

patch:Social 额度账户误合并（[v0.9.12-mirai.1](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/releases/tag/v0.9.12-mirai.1)）
- What:
  - 从 usageCredentialKey 移除 profileArn 分支；无 OIDC 客户端标识时沿用 authIndex 隔离账户、额度缓存与刷新节流，见 [补丁提交](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/3e2fdd57c91928b7dba8d731ae9997de1e53ff5b)。
- Why:
  - Social 登录可使用公共固定 profileArn，它不是用户唯一标识，见 [Social profile 常量](https://github.com/chaogei/Kiro-account-manager/blob/e81e7511ca4d68ca1c3ea4e17900807860e88da2/Kiro-account-manager/src/main/kiroAuthSync.ts#L39-L40)。
- Rules:
  - profileArn 相同不能作为合并 Social 账户的充分条件。
- status:
  - 2026-11-19 上游 v0.9.21 仍按 profileArn 合并，变基时无冲突重放为 [1f55ef9](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/1f55ef948537ce5f0a27be6d6631129e9b0b3019)。

patch:Thinking 保真转发、历史回放与显示兼容（EPY-934）
- What:
  - 签名原样保留，未签名的 thinking 保留为无签名块；按模型能力将不支持的 `updates` 映射为 `summarized`，见 [EPY-934 提交](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/da36e7578801d72114c47f398a83433b6ae84345)。
  - 多个已签名／redacted thinking 块分别编码为原生 assistant 历史条目；非流式响应按序保留多个 thinking 块，见 [EPY-934 提交](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/da36e7578801d72114c47f398a83433b6ae84345)。
- Why:
  - 已部署版的单块限制会拒绝多块历史；真实双 thinking 回包也暴露了非流式解析限制，见 [[epy934_thinking_refactor_result.json]]。
- Rules:
  - 保留 thinking 与原有 xhigh effort；显示兼容不等同于实现原生 updates。
  - 每个已签名／redacted 块的正文、签名或不透明数据分别保留，不拼接、覆盖或以关闭 thinking 绕过历史回放。
- status:
  - 2026-10-23 本地实现及真实 API 验证完成；尚未发布、部署。
  - 2026-10-24 已部署到 sgtx02，构建 `0.9.12-mirai.1-epy934.20261024.941ce618`；CLI 流式与工具续接验收通过，见 [[epy934_deployment_result.json]]。
  - 2026-10-24 后续线上请求仍出现多块历史 400；已用原始失败请求在线上复现，见 [[epy934_thinking_refactor_result.json]]。
  - 2026-10-24 已重构 kiro-ha 历史转换与非流式解析；Linux 构建、全量测试、真实失败请求的新旧版本对照及重复回放、桥接／原生 CLI 工具续接复测通过，见 [[epy934_thinking_refactor_result.json]]。候选构建尚未部署，线上仍为前述旧版。
  - 2026-10-24 已启用线上文件日志与 debug，保持请求日志开启；重新回放失败请求并下载其完整请求日志核验，见 [[epy934_logging_enabled_result.json]]。此次仅调整日志开关，未替换线上插件。
  - 2026-10-24 已部署重构版 `0.9.12-mirai.1-epy934.refactor.20261024.cfdf7c18`；两份原始失败请求各成功回放 2 次，桥接 CLI thinking 流、签名保真与工具续接验收通过；线上日志保持开启，见 [[epy934_thinking_refactor_rollout_result.json]]。
  - 2026-10-25 已完成持续使用与日志核验；可核查记录中未见同类问题复发，见 [[epy934_sustained_use_observation.json]]。
  - 2026-11-19 上游 v0.9.21 已含 thinking 先发后签（[4d2f84e](https://github.com/nguyenha935/kiro-cpa-plugin/commit/4d2f84efb5fe3d30b14b63ebb0f0e8849a77f997)），变基时删去本补丁的同类改动；上游仍把多块 thinking 拼成一块配最后一个签名，其余改动保留。线上相邻两签名块回放 200，见 [[upstream_sync_20261119_result.json]]。

patch:历史工具按失效调用 ID 局部退出回放（STI-968）
- What:
  - 未声明的历史调用及其匹配结果渲染成 `Historical unavailable` 说明加 JSON，不用 `<tool_use>`／`<tool_result>` 标签；已转换的调用 ID 只在用户轮次之后清空，EPY-934 拆出的相邻 assistant 条目共用；Claude 与 OpenAI 转换器同步，见 [STI-968 提交](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/9c566a532568c2f6dafb5a00b23f9963b4f804c1)。
- Why:
  - 旧实现遇到一个未声明工具就将整段工具历史转成 XML 文本，诱发后续响应模仿工具调用而不执行，见 [[sti_968_evidence_20261104.json]]、[STI-968](https://linear.app/stillx/issue/STI-968)。
- Rules:
  - 不通过执行 XML 文本、修补模型参数、额外重试、关闭 thinking 或修改客户端来绕过问题。
- status:
  - 2026-11-04 Linux 构建、两份原始失败请求的旁路重复回放、OpenAI 兼容入口与独立 Bridge 工具及签名续接验收通过，见 [[sti_968_candidate_replay_result.json]]、[[sti_968_candidate_openai_result.json]]、[[sti_968_candidate_cli_roundtrip_result.json]]；正式入口切换中。
  - 2026-11-04 已部署新加坡工作树构建 `0.9.12-mirai.1-sti968.20261104.a652dc38`；正式入口原始请求重复回放及 Bridge 工具、签名续接验收通过，核心镜像和运行配置未改，见 [[sti_968_rollout_result.json]]。
  - 2026-11-19 上游 v0.9.21 已含只转换未声明调用对（[d658759](https://github.com/nguyenha935/kiro-cpa-plugin/commit/d65875930ceeb37584e986bb6190c129fbd462f5)），变基时取上游实现；上游按每条 assistant 清空已转换 ID，碰上 EPY-934 拆分会留下无对应调用的结构化结果，本补丁只保留渲染格式与清空时机。线上未声明工具历史为原生调用、无 XML，见 [[upstream_sync_20261119_result.json]]。

patch:Builder ID 模型目录改走控制面（EPY-1141）
- What:
  - 无 profileArn 的 builder-id 列模型目录时改用 Builder ID 固定 ARN 走控制面 `listAvailableModels`，用法查询与生成路径不变，见 [补丁提交](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/779047129edde8aa488703668ae9b61284ab8dff)。
- Why:
  - Amazon Q `ListAvailableModels` 对无 profile 凭据回 403 `FEATURE_NOT_SUPPORTED`，换客户端版本、origin 均无效；同一 token 带固定 ARN 在控制面回 200，见 [[epy1141_catalog_403.json]]、[上游 #45](https://github.com/nguyenha935/kiro-cpa-plugin/issues/45)。
- Rules:
  - 固定 ARN 是 Kiro 客户端共用的占位值，不作为账户标识。
- status:
  - 2026-12-03 本地实现、全量测试及真实 API 列目录（23 个模型）通过。
  - 2026-12-03 已部署 `0.9.22-mirai.1-sync.20261203.77904712`；候选上 3 个 builder-id 重新列目录各 23 个模型、无失败，见 [[upstream_sync_20261203_result.json]]。
  - 2026-12-04 线上 15 个 builder-id 目录均由新插件刷新，换插件后 relist 403 为 0、偶发 500 一次，见 [[upstream_sync_20261203_result.json]]。

patch:IDC 刷新遇 access_denied 不改报 401（EPY-1197）
- What:
  - IDC 刷新失败交给宿主的状态码由 `idcRefreshFailureStatus` 决定：OIDC 400／403 仍改报 401，`access_denied` 保留原状态码，见 [补丁提交](https://github.com/laaaaaaaaaxxxx/kiro-cpa-plugin/commit/911d907dc9dbb8e2862d0c76bf2352f80c4b2c24)。
- Why:
  - AWS 对 2 个 builder-id 各回一次 400 `access_denied`，改报 401 后宿主判为终止，access token 过期即永久停用；三天后同一 refresh token 刷新回 200，见 [[epy1197_access_denied.json]]。
- Rules:
  - 只豁免 `access_denied`，`invalid_grant` 等仍改报 401，由宿主判为终止。
- status:
  - 2026-12-07 已部署 `0.9.22-mirai.1-epy1197.20261207.911d907d`；候选与线上两号刷新成功并承接真实请求，见 [[epy1197_rollout_result.json]]。

## kiro-ha skills

kiro-ha:Json 包体 转换至 中心池
- How:
  - 账号管理器导出包 → 每账号提取为根级凭证，补 `type=kiro`；毫秒 expiresAt 转 RFC3339。
  - GitHub Social 缺 profileArn → 补本档已引用的公共 Social ARN。
  - 入池 → 通过现有管理 API 上传，由中心刷新令牌。
  - 验收 → 用临时唯一模型前缀定向调用，核对该账号成功计数增长，再恢复原前缀。
