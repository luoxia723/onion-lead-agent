---
name: onion-voiceover-video-mix
description: 当用户已经选定并确认一条 APP 或线索正式口播文案，需要用Mossland新配音和素材库画面制作无字幕纯配音混剪视频时使用；正式素材检索必须为hybrid，配音、ASR和渲染统一由OAuth MCP封装，可接收零或一条已存在前贴。不要用于写文案、生成前贴、保留真人原声主轴、素材入库或投放发布。
---

# 纯配音混剪视频

## 产物

把一条确认文案制作成以Mossland新旁白为唯一正文音轨的无字幕MP4，同时交付配音、时间轴、素材终选、混剪计划和质检结果。

## 运行前读取

- [统一任务产物目录与命名合同](../../references/artifact-layout.md)
- 使用素材库时读取[HTTP MCP适配](../../references/http-mcp-adapter.md)；
- [输入、输出与授权合同](references/input-output-contract.md)
- [配音、配画与渲染规则](references/mix-rules.md)
- [混剪计划合同](references/plan-contract.md)

## 必需输入

- 一条用户已选定的正式口播文案，或用户直接提供并明确确认的完整口播；
- APP/线索业务身份和文案事实边界；
- 已确认音色与配音参数；
- 零或一条已存在前贴，或明确不使用；
- 素材候选、稳定身份、SHA-256、源时间范围和可回查媒体事实；
- 用户对 TTS、ASR、媒体处理、上传暂存等付费/外部动作的当前授权。

素材搜索、稳定ID回查、TTS、ASR和渲染都使用统一 HTTP `onion-agent` OAuth MCP；库内素材的短时取源由生成工具在服务器内按稳定SHA-256完成，业务Agent不得读取、复制或拼接签名URL。不得读取旧本地索引、腾讯 COS 或直接对象存储，不要求下游配置Mossland、Qwen或媒体服务Key。

## 固定流程

1. 冻结一条确认文案及其逐句内容；不修改正文，不从多条文案中替用户选择。
2. 确认业务线、音色、语速、前贴状态和所有外部/付费授权。
3. 使用用户已确认的`voice_id`、冻结正文和当前任务授权调`generation_moss_tts`；传`approved_in_current_task=true`、绑定“任务＋文案哈希＋voice_id＋版本”的幂等Key，以及[统一OAuth MCP适配](../../references/http-mcp-adapter.md)要求的任务/版本/阶段批次`generation_context`。最终旁白是正文唯一音轨，后续不改写正文或更换音色。
4. 将Mossland返回的`output_id`传给`generation_qwen_asr`，取得真实词级/句级时间轴并人工听审；不能按字数估时生成正式计划。ASR使用独立幂等Key和独立阶段`generation_context`，网络重试仍复用原Key；明确失败只重试当前音频，状态不明时回查`generation_get_operation`。
5. 按句子作用形成画面需求，固定调用`materials_search_segments(retrieval_mode=hybrid)`，不读取需求报告或创意报告。按[混合素材检索就绪校验](../../references/http-mcp-adapter.md#混合素材检索就绪校验)核对同次响应，再从真实候选中选择配画并回查稳定身份。校验阻塞时保留已确认的配音、ASR 时间轴和听审结果，恢复后用原画面需求取得带就绪证明的批次。
6. 明确产品主张的句组至少有一处同名`product_feature`且画面确实展示该功能的证据镜头，其余可以使用相关学习情境。产品证据不死卡素材大类：`04_产品演示`优先，带同名功能标签并明确展示真实产品界面的`06_空镜`也可使用；不能用其他功能冒充。
7. 生成并校验混剪计划；正文配画全部静音，前贴如有则完整播放并保留原声。
8. 将连续镜头计划的`source_sha256＋source_start_ms＋source_end_ms＋timeline_start_ms＋timeline_end_ms`、Mossland `output_id`和可选前贴身份映射给`generation_render_voiceover_video`；库内前贴只传稳定SHA-256，用户当前上传前贴传`output_id`，不传或复制`source_url`。生成工具在服务器内一次性取源并校验身份、HTTPS与等长区间。渲染幂等Key绑定计划哈希与版本，并传当前视频版本批次的`generation_context`。服务只保留Mossland正文旁白，正文不生成、烧录或内嵌字幕；前贴完整播放且保留原声。画面不足时返回素材选择，不用黑屏、冻结帧或末帧补时；渲染状态不明时只回查原requestId，不新建火山任务。
9. 完成自动技术检查和人工听看；人工未通过时不得标记为正式交付。
10. 交付本地成片和留痕，不上传广告平台、不发布。

## 中断恢复

暂时网络错误只重试当前阶段的原工具调用，沿用原输入、幂等Key和`generation_context`；从任务记录中最后一个已校验的阶段输出继续，复用已有上传、时间轴、素材选择及成功产物，不重跑整个 Skill。超时或状态不明时用原工具名和原Key调用`generation_get_operation`；该工具只读查询，不会恢复执行。恢复时只推进原来已授权的逻辑项。下载地址过期时用`generation_get_output`按原`output_id`取新地址后下载，不重新生成；查询确认产物数据已清理时如实停止。细节见[统一 OAuth MCP 适配](../../references/http-mcp-adapter.md)。

## 核心边界

- 混剪只消费最终文案，不重新判断购买动因或创意。
- 候选素材中可以有人物，但持续对镜讲话且需要保留原声的母片必须改用口播主轴混剪。
- 一条最终视频最多一条前贴；前贴必须已经存在，本 Skill 不现场生成。
- 每个最终画面只能从当前句子的真实候选中选择，不能手写不存在的素材身份。
- 前贴与正文旁白、画面时间轴不得重叠。
- 自动 QA 通过不等于内容通过，必须完整人工听看。
- 纯配音混剪使用通过就绪校验的 `hybrid` 候选；就绪校验失败时停在素材检索。
- 正式合成由统一MCP的火山VOD异步剪辑Adapter执行；素材在服务端等队前导入为Vid，业务Agent不下载素材或运行本地ffmpeg。旁白仍只来自Mossland。系统本地TTS产物不得进入正式或试验混剪交付。
- 最终MP4不得包含字幕流；同时不额外交付SRT、ASS或其他字幕源。
