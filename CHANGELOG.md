# CHANGELOG

## 0.9.13

- 连接器曝光优化（不改任何校验、门禁与计费逻辑）：把描述从功能罗列改为用户任务语言，并补充行业覆盖（电商、教育、企业宣传、政务、医疗、金融、房产、本地生活）。
- 示例改为 12 条口语化需求，覆盖口播、形象克隆、带货、探店、企业宣传、课程讲解、保险科普、房产带看、MV、封面、配音、图生视频。
- `SKILL.md` 触发词补充：带货短视频、探店视频、企业宣传片、课程讲解、产品演示、封面图、图生视频等。
- 插件 `keywords` 补充中文关键词，便于连接器市场检索。
- `description` / `examples` 内容同步到 WorkBuddy 插件包与开放平台连接器包；免费成片额度与 480p/720p、60 秒档位口径保持不变。

## 0.9.12

- 仅修正文档与线上实际行为不一致，不改动任何校验、门禁与计费逻辑：免费成片水印第一行改为「KiiKii数字人工具」；音色样本上限改为 10MB；电商带货商品图固定 1 张；`kiikii_list_works` 补 `miniapp` / `qwenwork` 来源并区分数字人作品字段；修正 `kiikii_retry_video_segments` 返回字段与分镜明细查询入口；补充 `voiceKind`、参考图 4 张上限、配音文案超长截断说明；补充旧客户端 `mode=continuous` 自动映射为 `studio` 的说明。
- 删除 `kiikii-open-platform` 版 SKILL.md 中重复的 `studio` 模式说明行，修正方案确认步骤的编号跳号。
- 免费成片额度与 480p/720p、60 秒档位口径保持不变。

## 0.9.11

- 免费数字人成片新增画面水印：「由 KiiKii 提供技术服务 / 充值或开通会员即可去除水印」；积分生成或已付费的成片不带水印。
- `kiikii_confirm_video` 使用免费成片时在 `note` 中提示带水印；`kiikii_get_job` 结果新增 `watermarked` / `watermarkNotice` / `watermarkRemoval`，要求 AI 主动告知用户充值积分或开通会员后可在作品页重新合成无水印成片。
- 明确水印不能下载后去除，只能付费后重新合成；分镜与配音复用，不重新生成、不额外收取去水印费用。
- 上线前已生成的免费成片不补加水印。

## 0.9.10

- AI 端（MCP / WorkBuddy 连接器 / 千问办公）停用 `continuous` 一镜到底：`kiikii_list_modes` 不再返回该模式，`kiikii_create_video` 不再接受新建；用户要求一镜到底时改用 `studio` 的 `pure_talking`（无场景图）或 `scene_cutaway`（有场景图），并返回替代原因。
- 旧客户端仍传 `mode=continuous` 时自动映射到 `studio`；已创建的 continuous 任务可继续确认、生产与重试，不受影响。
- 网页端与小程序端继续保留一镜到底模式。
- 同步更新 WorkBuddy 插件、连接器与千问办公专家包的技能文案与示例。

## 0.9.9

- 新增 `kiikii_retry_video_segments`：数字人视频生产失败后只重新生成失败分镜，已成功分镜复用、不重复生成也不重复扣费（失败段此前已自动退款）；全部成功后自动生成背景音乐并合成成片。
- `kiikii_get_job` 在数字人视频失败时返回分镜明细：`result.segments`、`failedSegments`、`succeededSegments`、`retryAvailable`、`retryTool`，并要求 AI 明确告诉用户哪几段成功、哪几段失败、失败段已退款后，再询问是否重试。
- 生产编排失败时不再中止其他已提交分镜，已成功的分镜视频会正常落库并可查看/下载。

## 0.9.8

- 新增 `kiikii_get_avatar_asset`：把已有数字人形象解析成可直接用于封面/图片/视频参考的 `assetToken`（`avatar:<id>:front|four_view`）；`kiikii_generate_cover` 的 `portraitAssetToken` 与图片/视频工具的 `referenceAssetTokens` 均可直接使用。
- 明确“用已有形象做封面/图片参考”的正确路径：先 `kiikii_get_avatar_asset` 拿 token，再传给生成工具；不要下载 `coverUrl` / `previewUrl` 后重新上传，也不要把 `coverUrl` 当成 `assetToken`。
- 形象 token 解析会校验归属：`private` 形象仅本人可用，`public` 形象可用；`front` 缺失时自动回退四视图。

## 0.9.7

- `kiikii_get_pricing` 新增 `recharge`：按后台已上架套餐/积分包实时计算最优惠折算比例（`pointsPerYuan` / `yuanPer1000Points`），数字人方案同时返回 `estimatedYuan`；避免文档写死比例后价格变化导致 AI 报错价。
- SKILL 明确积分→人民币换算规则：只能使用 `recharge.pointsPerYuan`（人民币 ≈ 积分 ÷ pointsPerYuan），必须说明按最优档位估算、实际以官网结算页为准，禁止自行编造比例或使用旧比例。

## 0.9.6

- `kiikii_get_account` 新增 `freeDigitalHumanVideos`：免费数字人成片总额/已用/占用/剩余、过期时间、有效期与免费档位说明。
- `kiikii_create_video` 新增免费档位预检：账号还有免费次数且用户要 1080p 或 60 秒及以上时返回 `status=free_tier_conflict` 与「免费方案 / 付费方案」两个选项，不再自动降级；用户选择后传 `freeTierChoice=free/paid`。
- `kiikii_confirm_video` 支持 `freeTierChoice=paid`：方案阶段才发现超出免费档位时，用户可直接选择付费生成；选择免费需先改稿缩短方案。
- 方案返回逐段 `estimatedPoints` / `costNote`、`freeQuota.willUseFree`、`nextAction`、`freeTierConflict`，以及可选 `budgetPoints` 预算检测（`budget.over` / `difference`）。
- 新增 `kiikii_get_pricing`：查询数字人视频每秒、Web 动画每段、配音每次、BGM 每次的有效单价与免费成片档位。
- 积分不足统一返回 `failure`（`required` / `balance` / `shortfall` / `rechargeUrl` / `nextActions`），SKILL 要求必须告知差额并提供充值入口，禁止只说“积分不足”。
- 改稿返回 `costComparison`（改稿前后预估积分与差额）；视频复刻的余额不足错误补充差额与充值链接。
- 方案、任务、作品结果新增 `projectUrl`（`https://ai.kiikii.vip/digital-human/{projectId}`）：用户可点开站内任务页查看完整分镜、分镜图、参数与扣费并自行下载；成片 `resultUrl` 与分段视频 `result.segments[].videoUrl` 仍直接返回。

## 0.9.5

- 版本号统一为 `0.9.5`（0.9.3 上架后撤回，无法再次提交，功能内容与 0.9.3 一致）。

- 新增封面创作能力：`kiikii_list_cover_templates`（最多 12 个 3:4 模板 + 模板库链接）、`kiikii_open_cover_template_gallery`（完整模板库链接）、`kiikii_generate_cover`（模板同款复刻 / 从零生成，可选人物素材）。
- 封面同款复刻默认强制复刻模板人物表情与神态，用户素材只提供身份；只有用户明确指定表情时才覆盖。
- SKILL 增加封面创作决策：用户没有方向时先给 3–6 个候选 + 模板库链接；有方向时按关键词筛选；支持粘贴模板 ID 或模板库链接。
- WorkBuddy 等客户端不渲染模板图片：`kiikii_list_cover_templates` 不再返回 `coverUrl`，技能与工具说明禁止输出图片 Markdown / 图片链接，只给模板名称、模板 ID、所需素材与模板库链接。
- 视频成片后引导封面：`kiikii_get_creation` / `kiikii_get_job` 成功时返回 `coverSuggestion`，SKILL 要求用一句话提示「需要生成配套封面图的话和我说下」，同一任务只提示一次。
- 封面生成按图片模型能力档案归一画质档位（如 gpt-image-2.6 → 1K），修复默认模型下 `quality=high` 被判定为不支持而生成失败的问题。

## 0.9.2

- 连接器显示名称由「kiikii」调整为「数字人视频创作 · KiiKii」，简介同步更新为全能数字人创作能力说明。
- 明确 `studio` 常规模式支持 0–4 张 `sceneImages`：实物、室内、空间、场地实拍等图片可作为讲解素材参与分镜，避免被误判为电商带货或探店宣传。
- `kiikii_create_video` 的 `sceneImages` 参数说明补充 `studio` 与 `continuous` 支持 0–4 张。
- 调整 `studio` 创作风格定义：`pure_talking` 改为「人物纯口播」（全片仅数字人口播，不插入图生视频等其他画面）；新增 `scene_cutaway`「实景口播」（数字人口播 + 图生视频展示实物/空间/环境/产品细节，禁止文生空镜/动画/图片轮播/长镜头）。同步更新 SKILL、MCP 工具说明与前端文案。
- 实景口播必须至少提供 1 张参考图，且至少 1 段图生视频要引用该参考图；没有参考图时创建接口与 MCP 工具直接报错，避免退化成人物纯口播。
- `kiikii_list_modes` 新增 `selectionGuide`，明确 5 种模式与 `studio` 6 种风格的决策顺序；`recommendDigitalHumanMode` 改为结构性判定（图片 + 数字人讲解 → `studio`），删除按行业关键词推荐，避免 AI 随机选型。

## 0.9.1

- `kiikii_create_video` 新增可选 `stylePreset`（仅 `studio` 常规模式）：`auto` / `science` / `emotional` / `pure_talking` / `launch`，用于选择智能推荐、科普讲解、情感口播、纯口播、产品发布五种创作风格；情感口播与纯口播必须有数字人形象。
- `kiikii_list_modes` 的 studio 模式新增 `styles` 清单，便于模型先让用户选择创作风格。
- SKILL.md 补充 `stylePreset` 参数说明：用户明确说“科普 / 情感口播 / 纯口播 / 发布片”时传对应值，不要把风格词拼进需求。

## 0.9.0

- 明确发布边界：GitHub 只发布 AI 插件包；backend/frontend 项目源码只推送 GitCode，禁止上传 GitHub。
- 新增 `scripts/kiikii-mcp-call.mjs`：可执行本地命令的客户端拿到 API Key 后可直接调用 MCP 工具，无需手工配置 MCP 或重启客户端。
- 插件图标替换为新的 kiikii logo（`icon.svg` 内嵌 PNG，同时提供 `icon.png`）。
- 新增「MCP 未连接」引导：当客户端检测不到 kiikii 工具时，不再只回复“环境没有工具”，而是说明连接问题、给出 API Key 创建链接（`/profile?section=apiKeys`）、MCP 配置模板和各客户端配置步骤。
- 明确授权边界：OAuth 仅适用于已接入连接器体系且支持 MCP OAuth 的场景；Trae/Cursor/Claude Desktop 及未上架开放平台的直装场景默认使用 API Key。
- 插件显示名称统一为「kiikii」，简介同步优化。
- SKILL.md 的「当前版本能力」章节改为英文描述，便于英文客户端展示。
- 新增 GitHub/插件仓库所需的标准文件：README、安装指南、发布指南、安全说明、Claude Code 插件与市场清单。
- 新增 API Key 兼容配置模板 `mcp.api-key.example.json`；OAuth 仅用于已接入连接器体系的场景，通用客户端默认使用 API Key。
- SKILL.md 更新：
  - 明确 MCP 的 `referenceAssetTokens` 当前只接受图片，不接受参考视频；
  - 明确任务提交后没有取消工具，停止不会终止上游任务或按取消退款；
  - 补充 `wan-3.0` 仅由用户显式点名时使用、时长 3–30 秒、成本高于默认模型；
  - 修正图片模型 2K/4K 能力说明；
  - 授权失效提示不再限定 WorkBuddy。
- 新增 `docs/install.md`、`docs/github-publish.md` 和示例提示词。

## 0.8.0

- WorkBuddy / CodeBuddy 插件与连接器版本。
- 支持数字人五种模式、形象/音色克隆、通用图片/视频/音频生成、任务与作品查询。
- 使用 OAuth 连接。
