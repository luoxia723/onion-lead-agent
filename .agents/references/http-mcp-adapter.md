# 统一 OAuth MCP 适配 v3

本文件是正式 Skill 与生产 v3 工具之间的可替换适配层。v3 已随主仓 revision `0147ed18316cbf388710edda2d2c741eed627182` 部署并完成真实生成、两类火山 VOD 渲染与公网回源验收。Skill 的输入事实、业务判断和停止条件仍是权威；工具名、运输和返回字段以后变化时修改本适配，不反向降低 Skill 要求。机器清单见 [HTTP MCP 适配合同](http-mcp-adapter.json)。

## 唯一连接

- 服务名：`onion-agent`；
- Streamable HTTP MCP：`https://intel-mcp.guanghexinzhi.cn/agent/mcp`；
- 认证：OAuth 2.1 授权码＋PKCE；
- 权限：`intelligence:external:read`、`intelligence:internal-performance:read`、`materials:read`、`generation:use`；
- 下游只在首次连接时输入管理员一对一签发的一次性激活 Token；OAuth 凭据由 Codex 保存，不进入项目仓库；
- 不再要求下游配置情报、素材、Kimi、KIE、Mossland、Qwen ASR、TOS、数据库或 SSH 密钥。

家庭网络仍通过团队代理命中正式 HTTPS 白名单。业务 Skill 不直连数据库、SSH、腾讯 COS 或火山 TOS，不改走旧本地网关。`materials_prepare_sources`仍可为明确下载任务返回火山 TOS 短时读取地址；两类视频渲染不再要求业务 Agent 调用它或复制 URL，而是把稳定 SHA-256 交给生成工具，由统一 Agent MCP 内部一次性签发新源。历史字段名 `cos_object_key` 只是稳定对象键的兼容名，不表示再调腾讯 COS。

## 工具范围

统一入口原合同代理 12 个 `intelligence_*` 和 5 个 `materials_*` 只读工具，另提供：

- `intelligence_freeze_report_input`；
- `generation_upload_media`；
- `generation_kimi_generate`；
- `generation_kie_image`；
- `generation_prepare_image_delivery`；
- `generation_moss_tts`；
- `generation_qwen_asr`；
- `generation_render_voiceover_video`；
- `generation_render_talking_head_video`；
- `generation_get_operation`；
- `generation_get_output`。

数据响应仍分别符合 `intelligence_mcp_v3` 和 `materials_mcp_v2`。工具集可以新增，当前 Skill 所需工具、字段、分页、scope 和回源语义不能缺失。

## 通用门禁

- 执行前确认当前任务真实发现了所需工具；只有配置文件而工具未进入任务时停止并要求刷新客户端。
- 生成工具必须传 `approved_in_current_task=true` 和本次唯一 `idempotency_key`。用户在当前任务明确要求生成、配音、ASR 或渲染即可视为当前授权；只是预览计划或 dry-run 时不得传真。
- 新任务同时传 `generation_context`：`task_id`、`task_version`、`batch_id`、`logical_item_id`、`authorized_item_count`和1起始`item_index`。同一批次的批准数量必须固定，服务器拒绝重复序号、身份漂移和超量逻辑项。旧角色版本暂由服务器按单项legacy身份兼容，不获得跨Key批次数量额度。
- `idempotency_key` 绑定逻辑产物、工具、输入指纹和用户意图，不绑定供应商attempt。明确终态失败只由服务器重试当前逻辑项，最多3个attempt；成功项不重跑。已知taskId只续查原任务；状态不明时停止新建。用户明确修改输入或要求新版才创建新逻辑身份。
- 队列或上传字节预算在供应商调用前拒绝时，复用原Key和原`generation_context`稍后重试；不得为队列满更换Key。
- 失败或长任务可用`generation_get_operation(tool_name,idempotency_key)`回查当前逻辑状态、attempt、供应商taskId和可执行下一步；该工具不发起供应商调用。
- 生成产物返回高熵 `output_id`、`byte_count`、SHA-256、MIME 类型和短时下载地址。把工具响应中的`download_url`原值交给角色项目公共脚本`python scripts/download_agent_output.py --url <download_url> --output <目标文件> --sha256 <sha256> --byte-count <byte_count> --mime-type <mime_type>`，立即下载到当前任务约定目录；不得从`output_id`手工重建或转写 URL，也不得改用浏览器/Web抓取、MCP OAuth请求或自行编写下载命令。脚本只接受已登记的`https://intel-mcp.guanghexinzhi.cn/agent/outputs/<高熵ID>`，普通GET不携带OAuth，原子落盘并校验大小、类型和哈希；目标已存在时停止而不覆盖。短时 URL 不写入任务清单、回执或长期产物引用。
- 公共下载脚本返回`output_not_found_or_expired`时，保留原`output_id`和原幂等Key，先用`generation_get_output`回查；不得直接创建新Key重复付费生成。返回`download_access_denied`不代表MCP OAuth失效，不重新Authenticate；保留错误码交给维护者检查公开产物路由。`invalid_download_url`、`invalid_download_redirect`、`byte_count_mismatch`、`sha256_mismatch`或`mime_type_mismatch`均失败关闭，不继续ASR、渲染、人工审核或正式交付。
- 视频渲染中的库内母片、前贴和镜头只传稳定 SHA-256 与真实源/目标时间范围。`master_source_url`、`front_hook_source_url`和镜头`source_url`只为旧客户端保留，服务器会忽略这些值；统一 Agent MCP 在operation登记前校验身份/真实时长，取得执行槽位后按attempt复核，并在每个未缓存素材真正取得VOD import slot时按单一稳定哈希签发最终URL。业务 Agent 不读取、复制、拼接或持久化签名 URL。
- 素材哈希、取源返回身份、HTTPS、素材真实时长和区间长度错误在生成operation登记前停止，不创建attempt；素材 MCP 临时失败时复用原幂等 Key和相同参数重试。`rejected_before_provider`仍只表示队列、数量或预算门禁拒绝。
- 模型、生图、配音、ASR 和自动 QA 成功不代表人工审核通过。

## 调用端恢复

- 对网络中断、HTTP 429/5xx 等暂时错误，只重试刚才失败的工具调用，保持完整参数、原`idempotency_key`和原`generation_context`不变；尊重服务端`Retry-After`，并采用有限退避。业务资料缺失、权限拒绝、输入校验、完整性校验和其他永久错误不得循环重试。
- 恢复时从本地任务记录中最后一个已验证的阶段输出继续，只运行后续缺失阶段；已有文件、上传`output_id`、冻结快照、ASR时间轴、素材选择、报告映射和已完成生成结果都作为阶段检查点复用。不得因某一阶段失败重做整个 Skill 流程。
- 生成调用超时或连接中断后，状态可能未知。先用原工具名和原Key调用`generation_get_operation`；它只读查询状态，不会恢复执行。若返回可重试步骤，使用同Key、同输入恢复原逻辑项；已知供应商taskId只继续查询该任务。不得用新Key或新任务ID代替状态查询，也不得重建已存在的逻辑项。
- 下载地址返回`output_not_found_or_expired`时，保留`output_id`及原Key，调用`generation_get_output(output_id)`取得可用地址后重新下载，不重新生成。下载器只对暂时网络错误及429/5xx做有限重试，并遵守`Retry-After`；大小、MIME或SHA-256不符时删除临时文件并失败关闭。若查询确认产物数据已过期或清理，明确告知不可恢复并停止，不能用新Key自动重复付费生成。
- 工具查询、重试和阶段续接只恢复用户已授权的原操作，不扩大批次、改变输入、绕过人工审核或启动新的付费逻辑项。客户端退出期间不承诺重新启动整段对话；回来后依据持久化检查点继续。

## 报告路由

四份报告必须按 [四份报告上下文与 Token 合同](report-context-efficiency.md) 调用一次`intelligence_freeze_report_input`，由服务器消费全部页面、验证版本与守恒并返回私有快照ZIP。外层模型只读紧凑manifest；ZIP下载到`.runtime`并校验哈希后才由确定性脚本展开，不得逐页将MCP正文插入对话。

### `onion-demand-report`

`intelligence_list_report_availability` 选择 demand 采集批次 → `intelligence_get_report_scope` 冻结 → 完整分页 `intelligence_list_demand_evidence` → 按需用 `intelligence_get_analysis_evidence`、`intelligence_get_material_detail` 回查。

### `onion-creative-report`

`intelligence_list_report_availability` 盘点 creative 批次 → `intelligence_get_report_scope` 冻结 → 完整分页 `intelligence_list_creative_evidence` → 按 `material_context_id` 归并案例 → `intelligence_get_material_detail` 批量回查必需详情。

### 两份内部报告

先用 `intelligence_list_report_availability` 确认共同周期，再共用一份完整分页 `intelligence_list_internal_complete_material_pool` 冻结快照。第一页冻结 `dataset_version`，后续页必须一致；版本变化时从第一页重取。`intelligence_list_internal_material_evidence` 只复核高表现交集，不替代完整池。

`dashboard_path` 必须解析为 `https://toufang-ai.guanghexinzhi.cn/content-dashboard?...` 绝对地址并通过详情 API 回查。外部详情规范参数为`content_id`；统一Agent冻结层会把上游历史`material_context_id`改写为`content_id`，工作台仍兼容旧报告。内部详情固定为`business=app|lead＋internal_snapshot_id＋view=analysis`。分页中断、数据版本变化、稳定总数不守恒或 `coverage_status=partial` 时，保留真实缺口并按各 Skill 规则停止或降级。

## 素材与生成路由

### 混合素材检索就绪校验

对每个 `materials_search_segments(retrieval_mode=hybrid)` 批次，在同一响应核对 `retrieval_mode=hybrid`、`readiness.status=ready`、`readiness.query_embedding_model_version` 与 `readiness.segment_embedding_model_version` 非空且相同，以及 `readiness.embedding_dimensions` 为正整数。该证明来自查询向量生成成功和服务端对片段向量的同模型、同维度校验。

证明缺失、版本不一致或工具报错时，暂停使用该批候选，保留原工具错误和已完成的任务阶段。通过校验后，按当前 Skill 检查候选的语义分、关键词分、命中词和融合分，再回查入选素材的稳定身份和源时间范围。

### 纯配音混剪

`generation_moss_tts` 生成最终旁白 → `generation_qwen_asr` 取真实时间轴 → `materials_search_segments(retrieval_mode=hybrid)` 批量建立候选 → `materials_get_segments` 回查稳定 ID、SHA-256和源区间 → `generation_render_voiceover_video` 以稳定哈希在服务器内取源并渲染。正文不生成、烧录或内嵌字幕；一条库内前贴传稳定哈希，任务上传前贴传`output_id`。

### 口播主轴混剪

`materials_search_speech_masters(business_line=app|lead)` → `materials_get_speech_master(expected_business_line=同一值)` 回查母片稳定 SHA-256、业务事实与时间轴；静音配画按与纯配音相同的 `hybrid` 路由选择和回查。完整计划通过 `generation_render_talking_head_video` 传母片/配画稳定哈希，由服务器内部取源后渲染；用户上传母片或前贴仍传`output_id`。工具返回 MP4 和 ASS 字幕产物。对应业务线母片为 0 时停止素材库流程，不跨业务线借母片。

### APP 图片

配置卡、Prompt、参考图顺序和 `--validate-only` 仍由 Skill 本地确定。参考图按SHA-256去重后先通过`generation_upload_media`各上传一次；付费生成调`generation_kie_image`并按清单顺序传`reference_output_ids`，不在每个job重复传base64。每个渲染job使用绑定`task_id＋job_id＋清单指纹`的独立幂等Key；无参考图时省略参考字段走文生图。KIE候选立即下载并校验SHA-256；用户提交选择后，尺寸和体积处理由Skill本地Pillow脚本只对采纳图片批量执行，不调用MCP交付处理。

### APP/线索口播文案

GPT/Codex 只编排归一化上下文；使用对应 Skill 的 Kimi 系统提示词和编排后用户消息调 `generation_kimi_generate`。完整 Markdown 输出仍按原校验器检查，校验失败时复用原任务上下文发起一次明确修复，不由外层模型静默改写正文。

## 证据边界

`hybrid` 分数只表示检索相关性，不表示需求强度、创意质量或表现因果。外部互动、内部消耗、转化和模型生成成功都不能变成新广告承诺。
