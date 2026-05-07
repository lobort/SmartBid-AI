标书框架生成（需求1）与章节详述生成（需求2）开发 Spec
1. 概述
   本规格定义了AI辅助标书系统的两个核心功能：
- 需求1：上传招标文件，识别评分标准，自动生成结构化的标书目录框架，支持人工调整。
- 需求2：基于确认后的框架节点，逐章生成符合得分点要求的专业文字详述。
  MVP阶段采用同步调用大模型，单次处理时间控制在10秒内；支持前端展示加载状态，不实现复杂异步任务队列。
2. 数据模型
   使用关系型数据库，核心表为 projects 和 chapters。
   2.1 projects 表
   暂时无法在飞书文档外展示此内容
   状态流转：
- uploaded → parsed （文件解析成功）
- parsed → framework_generated （框架生成完成）
- framework_generated → framework_confirmed （用户确认框架）
- framework_confirmed → generating （开始逐章生成内容）
- generating → completed （所有章节生成结束）
  2.2 chapters 表
  存储框架树和每章生成的内容。使用父子结构表达层级。
  暂时无法在飞书文档外展示此内容
  generation_instruction 在框架生成时即填充，是需求2的输入。
3. API 接口
   Base URL: /api/v1
   3.1 上传招标文件
   POST /projects/upload
- 请求：multipart/form-data，字段 file (PDF/Word)。
- 响应：201 Created
  json
  {  "project_id": "uuid",  "name": "xxx招标文件.pdf",  "status": "uploaded"}
- 逻辑：文件存储到指定目录，创建 projects 记录，状态=uploaded。后台立即调用文档解析服务（如Docling）提取纯文本，存入 parsed_text，更新状态为 parsed。若解析异常，状态=failed 并记录错误。
  3.2 生成标书框架
  POST /projects/{project_id}/generate-framework
- 请求：无Body（或可携带用户自定义的提示词调整参数，MVP忽略）。
- 响应：200 OK
  json
  {  "project_id": "uuid",  "status": "framework_generated"}
- 逻辑：
    1. 校验项目状态必须为 parsed 或 framework_generated（允许重新生成覆盖）。
    2. 取出 parsed_text，调用大模型API，使用 框架生成提示词（见附件），期望返回JSON树。
    3. 解析JSON，清空该项目原有 chapters 数据，插入新树：
    - 递归遍历JSON，每一节点在 chapters 表创建记录，建立父子关系，填充 scoring_points, generation_instruction，状态=pending。
    - 若 max_score 可从节点汇总推算，则填充。
    4. 更新项目状态为 framework_generated。
    5. 如LLM返回格式错误，重试一次；仍失败则项目置为 failed。
       3.3 获取框架树
       GET /projects/{project_id}/framework
- 响应：
  json
  {  "project_id": "uuid",  "framework": [    {      "id": "chapter_uuid1",      "parent_id": null,      "sort_order": 0,      "level": 1,      "section_title": "项目实施方案",      "max_score": 30,      "scoring_points": ["..."],      "generation_instruction": "...",      "status": "pending",      "children": [        {          "id": "chapter_uuid2",          "parent_id": "chapter_uuid1",          ...        }      ]    }  ]}
  后端需递归构建嵌套结构。状态为 pending 表示可生成内容或已确认。
  3.4 编辑框架
  PUT /projects/{project_id}/framework
- 请求：完整的框架JSON（结构与GET返回一致）。允许用户增删改节点，移动顺序。
- 逻辑：解析JSON，全量替换 chapters 表中该项目所有记录（保留已生成内容的节点？一定要处理冲突）。策略：清空所有 pending 状态节点，按新JSON重新插入，但若某节点已有 content（状态 completed 或 edited）且在新JSON中仍存在（通过原ID匹配），则保留其内容与状态，只更新标题、得分点等元数据。若无ID（新增节点），则新增。若旧节点不在新JSON中，则删除。
- 响应：200 OK。
  3.5 确认框架
  POST /projects/{project_id}/confirm-framework
- 逻辑：校验框架至少含有一个节点，将项目状态改为 framework_confirmed。此后框架不可再通过PUT整体替换（可锁死，或仅允许微调标题，视产品设计而定），章节可进入生成流程。
- 响应：200 OK。
  3.6 生成单个章节详述
  POST /projects/{project_id}/chapters/{chapter_id}/generate
- 逻辑：
    1. 校验项目状态为 framework_confirmed 或更高。
    2. 获取该章节记录，确保存在且 status 不为 generating。
    3. 将此章节状态更新为 generating。
    4. 构建 章节生成提示词（见附件），传入：section_title，generation_instruction，项目背景（从项目名称/解析文本中抽取简易客户信息），以及预留的空知识库检索结果（目前可传一条占位信息：“暂无历史数据”）。
    5. 调用LLM，解析返回文本，写入 content 字段，状态=completed。
    6. 异常时状态=failed，记录错误。
- 响应：200 OK
  json
  {  "chapter_id": "uuid",  "status": "completed",  "content": "生成的内容..."}
  3.7 批量生成所有章节
  POST /projects/{project_id}/generate-all-chapters
- 逻辑：将项目状态改为 generating，获取该项目所有状态为 pending 的叶子章节（或所有章节，由策略决定；建议从叶子开始），依次调用单节生成（可串行可并发，MVP串行避免LLM并发限制），全部完成后项目状态=completed；任一失败记录并继续。
- 响应：200 OK，同时可采用 SSE 推送进度（可选）。
  3.8 获取章节内容（含状态）
  GET /projects/{project_id}/chapters
- 返回平铺列表或嵌套树，包含 content 和 status。
  3.9 编辑/保存章节内容
  PUT /chapters/{chapter_id}
- 请求：{"content": "用户修改后的文本"}
- 逻辑：更新 content，状态=edited（如之前为完成）。edited状态下，再次自动生成会提示需确认覆盖（通过 regenerate 接口处理）。
  3.10 重新生成章节
  POST /chapters/{chapter_id}/regenerate
- 逻辑：同单节生成，但会覆盖现有 content（无论状态），状态重置为 generating → completed。
4. 核心流程
   4.1 框架生成流程（需求1）
1. 用户上传招标文件 → 后端解析并展示解析文本（可预览）。
2. 用户点击“生成框架” → 后端提取评分点，构建树 → 返回可编辑大纲。
3. 用户拖拽调整章节结构、修改标题、增删节点，并可手动编辑某个节点的 generation_instruction（前端需提供入口）。
4. 确认框架 → 锁定结构，进入撰写阶段。
   4.2 章节生成流程（需求2）
1. 框架确认后，用户可点击某个章节旁的“生成”按钮，或点“一键生成全部”。
2. 系统按节点依次调用大模型，展示生成进度（逐节刷新）。
3. 用户查看初稿，可在线编辑、重新生成、或接受。
4. 所有章节生成完毕，项目标记为完成。
5. 提示词设计（核心资产）
   5.1 框架生成系统提示词
   text
   你是一个资深投标架构师。从以下招标文件的“评审办法”章节中，提取完整评分体系，生成标书目录框架。规则：1. 每个评分项都应对应一个或多个章节节点，确保全面覆盖。2. 输出严格遵循JSON结构，不要包含任何其他解释。3. JSON结构示例：{  “framework”: [    {      “section_title”: “...”，      “max_score”: 30,      “children”: [        {          “section_title”: “...”,          “max_score”: 10,          “scoring_points”: [“原文得分点”],          “generation_instruction”: “依据得分点...，请写出包含...等要点的详细方案”        }      ]    }  ]}4. generation_instruction字段必须根据得分点提炼出具体的写作要求，以便后续AI能直接据此撰写。5. 如果原文没有明确满分值，可填0；无得分点可空数组。
   将此提示词与解析后的招标文本（或仅评审办法相关片段）一并发送。
   5.2 章节生成系统提示词
   text
   你是投标文件撰写专家。请撰写“{section_title}”章节。要求：1. 必须满足以下指令：{generation_instruction}2. 项目背景：{project_context}3. 参考资料：{retrieved_material}4. 文风专业、客观，结合指令要点分小节展开，勿遗漏任何得分点。5. 只输出正文，无需章节标题。
   参数说明：
- project_context：暂取项目名称，后续可自动从解析文本抽取“项目名称、业主、建设内容”等。
- retrieved_material：暂写“暂无历史知识库参考”，为需求3预留。
6. 异常处理与边界条件
- PDF解析失败：项目状态=failed，提示用户检查文件或手动粘贴文本。
- LLM返回非JSON：重试1次，仍失败则回退提示用户调整提示词策略，项目状态=框架生成失败，但仍可手动输入框架。
- 生成超时：设置大模型API超时30秒，超时则章节状态=failed，提示稍后重试。
- 并发冲突：同一章节不可同时生成，后端通过状态机校验。
- 空框架：确认框架时，若无任何节点，返回错误。
- 大文件：招标文件超过10MB或解析后文本超过10万字符，提示可能结果不完整，建议删减无关章节。
7. 测试要点
- 用2-3份真实招标文件（不同行业）测试框架抽取的覆盖率和树形结构正确性。
- 验证用户编辑后框架的保存与还原。
- 单章生成结果必须显式响应每个评分点，可设计自动校验脚本（用另一个LLM检查）。
- 测试重新生成、编辑后再生成的状态切换。
- 测试项目状态流转是否符合预期，非法操作是否被拦截。
8. 下一步扩展预留
- generation_instruction 字段支持富文本模板。
- 章节生成时，集成向量检索历史标书片段，填入 retrieved_material。
- 实现SSE进度推送。
- 引入版本控制，每次重新生成保留历史快照。

---
此 Spec 可直接作为开发团队的实现依据，后端使用 Python/FastAPI，大模型接入 DeepSeek 或 Qwen-Long，前端使用 Vue3+TS 构建大纲树编辑器与章节撰写面板。