## v0.30.0-beta - 新手上手、想法到模型闭环、内核精度与状态加固 (2026-11-23)

- **三步模型向导**：服务商 → Key/模型（可拉取可用模型）→ 测试连接；已保存密钥掩码保留，
  可从启动页、设置中心与想法工作区直接打开，配置完成可写入本机 `.env`。
- **启动页与工作台状态**：项目检索、建模/想法筛选、测试项目折叠、归档与恢复；工作台显示
  总装过期、零件库 revision、manifest 完整性徽标；`/api/projects` 改为精简摘要。
- **想法到模型闭环**：零件确认阶段可用（标准件目录 + 外购/自制件登记），进入建模前的预检
  （未完成阶段显式勾选跳过），需求单“下一步”提示；调研证据可回填需求单。
- **内核 v2.28**：精确选边谓词、圆角/倒角试算与最大半径、实体镜像、受控 STEP 导入、
  拓扑测量；审计 profile 与审批绑定豁免；manifest 文件锁/revision/digest 与 `verify_state`。
- **Agent 视觉回路**：`render_view` 把 iso/front/top 真实 PNG 作为图片内容回传。
- **修复**：更新器压缩包条目上限（旧上限 30,000 会拒绝 8 万条目的安装包）、安装器卸载
  无法删除自身、项目库单条坏记录不再清空全部项目。
- 详细发布说明：[docs/release/v0.30.0-beta-notes.md](docs/release/v0.30.0-beta-notes.md)。

## v0.29.0-beta - 增强 Agent、联网搜索、专业 CAD 工作流 (2026-11-11)

- **Varen Agent 增强引擎**：内嵌运行时，支持联网搜索、网页读取、项目文件读取、
  researcher/dfm/verifier 子代理、技能与上下文压缩；经典引擎可选，启动失败自动回退。
- **联网搜索**：Tavily 兼容端点与 DeepSeek Search API；工具卡显示查询、结果数、
  可点击来源和真实错误；未配置时提供搜索设置直达入口。
- **多模态规划**：视觉规划模型直接接收草图/图纸图片，不再强制视觉预描述。
- **专业 CAD 工作区**：特征树、选面/选边驱动特征、装配/干涉/交付链路继续可用。
- **从想法到产品第 1–2 阶段**：需求细化、调研求证、证据审核与回填；第 3–4 阶段
  明确标注未开放。
- 详细发布说明：[docs/release/v0.29.0-beta-notes.md](docs/release/v0.29.0-beta-notes.md)。

## v0.26.1-beta - 独立窗口、标准件库、自动更新（真机实测并修复） (2026-10-22)

- **自动更新：真机端到端实测并修复 4 个缺陷**（0.26.0 因此撤回）：
  ① 启动时换文件时进程未退出 → 应用目录被占用回滚（改为交 PID 后立即退出）；
  ② 下载读超时只有 4s，211MB 一次超时即整次失败（改为 15s/60s + 3 次重试；
  实测真实下载 211.9MB/185.7s、SHA256 一致）；
  ③ 启动自动应用与用户数据恢复互相打架导致反复重装/回滚（改为只由用户点
  「立即重启并更新」触发；结果写 `update-result.json`，状态清单随应用删除）；
  ④ apply 脚本继承应用根作为工作目录 → Windows 不允许重命名进程当前目录，
  换文件连续 15 次失败（改为以系统临时目录为 cwd）。
  真机验证：点击重启 → 换文件 → 自动拉起新版本，版本变更、`work/` 保留、结果 applied。
- **桌面外壳**：独立应用窗口（Chromium `--app`，无地址栏/标签页、最大化、独立
  `user-data-dir`），关窗＝退出；`--browser` 可回退。
- **标准件库**：SQLite 目录库驱动，20 个标准（13 个可生成几何、7 个仅数据）；
  agent 工具 `standard_part` + `GET /api/standard-parts`；源表 SHA256 锁定数据漂移。
- **制造侧**：`manufacturing_audit`、DFM S1 工艺路线输入、材料权威性核查。
- **可靠性**：对话/业务门控硬化（步数预算、审批超时、少件交付、位姿警告）。

## v0.26.0-beta - 独立窗口、标准件库与制造审查 (2026-10-21)

- **桌面外壳（独立应用窗口）**：打包版不再开浏览器标签页。启动后用 Chromium（Edge 优先）
  的 `--app` 模式开一个无地址栏/标签页、最大化、独立 `user-data-dir` 的应用窗口；
  **关窗＝退出程序**（后端随窗口关闭停止）。`--browser` / `MECHCAD_SHELL=browser`
  可回退默认浏览器，无 Chromium 时自动回退。
- **一键更新重启**：更新准备完成后，桌面外壳里出现「立即重启并更新」——退出 →
  apply 脚本换文件（失败自动回滚并保留 `work/`、`.env`）→ **自动拉起新版本**。
  浏览器/开发模式仍提示手动重启。新增 `GET /api/app/info`、`POST /api/app/restart`。
- **标准件库（国标/ISO，20 个标准）**：数据来自公开尺寸表（原样 vendor）→ 构建期校验 →
  **SQLite 目录库** → 运行期只读加载并生成确定性几何脚本。其中 13 个标准可生成几何：
  GB/T 5782≈ISO 4014、GB/T 5783≈ISO 4017、DIN 933、GB/T 6170≈ISO 4032、
  GB/T 41≈ISO 4034、GB/T 6172.1≈ISO 4035、DIN 934、GB/T 97.1≈ISO 7089、
  GB/T 95≈ISO 7090、GB/T 848≈ISO 7093-1、GB/T 70.1≈ISO 4762、GB/T 1096 平键、
  GB/T 119.1≈ISO 2338；另 7 个标准仅提供尺寸数据。agent 工具 `standard_part`
  （list/lookup/insert）+ `GET /api/standard-parts`。数据库完整性由源表 sha256 锁定。
- **制造侧（并行线）**：`manufacturing_audit` 确定性可制造性审查、DFM S1 把工艺路线
  作为设计输入（brief + 计划集成）、材料权威性核查（材料族改为显式牌号表，未知材料显式标记）。
- **可靠性**：对话/业务门控硬化（步数预算、审批超时、少件交付、位姿警告）。


## v0.25.1-beta - 草图附件修复与云端模型别名回填 (2026-10-21)

- **草图参考修复**：在对话中上传草图作为参考时，过大的图片 data URL 曾被直接截断，产生非法 base64，模型 API 一律拒绝（用户侧表现为"草图附件发不出去"）。现在图片经等比缩放（长边封 1568）与 JPEG 迭代压缩进入模型预算；小图原样保留不损画质；无法解析的图片降级为纯文本消息，不阻断会话。草图在后续轮次与长会话压缩后仍然可见。
- **云端模型别名回填**：应用云端模型配置时自动从网关拉取模型别名回填，修复 model 字段为空导致的 agent 静默失败（会话里零消息零报错）。
- **质量门禁**：后端 677 项测试通过（169s），前端 193 项 + tsc 干净；对发布 exe 本体做冻结冒烟（health=0.25.1-beta、/api/cloud/apply 别名回填真实生效），组装产物复核无 .env 泄漏。

## v0.25.0-beta - 可编辑交付件与云端建模 (2026-10-21)

- **可编辑交付件（.vpart / .vasm）**：零件 `finish_part` 归档与装配 `export_assembly` 在烘焙 STEP 之外，同时产出引用式源文件——`.vpart` 是零件单文件包（几何 STEP + 特征图 + 操作历史），`.vasm` 是装配引用清单（改零件、重新载入装配即可自动跟随，相当于 SolidWorks 零件/装配关系）。打包失败不影响归档主流程。
- **STEP 导入门与单位换算**：导入几何先经过空壳 / 无效包围盒 / 无效体积检查；STEP 标注非毫米单位时按换算因子缩放并附警告。
- **云端建模**：内置云端模型端点（邀请码注册 / 登录，token 存 keyring），应用配置后本地模型角色即刻生效。
- **工程知识、子代理与材料审查**：Evidence-first 知识库、受限子代理、fact-first 材料审查与重点零件/装配审查进入 Windows 安装包（此前仅为源码预览）。
- **性能**：几何操作后的快照渲染复用内核已经算好的渲染结果，每步省约 130–280ms（实测消除，非延迟）。
- **质量门禁**：内核 566 项、后端 662+ 项测试通过。

## v0.22.5-beta - 安全加固与失败任务几何抢救 (2026-09-29)

- **安全加固**：合入外部安全审计 PR；自定义 Base URL 必须自带 API Key，连接测试、模型列表、真实 chat/tool 调用都不会隐式外发 `.env` 密钥；拒绝非 HTTP(S) 与云元数据地址（含尾点变体）；WebSocket 校验 Origin；建模脚本增加应用层安全预检；artifact 路径做白名单与根目录约束。
- **失败任务几何抢救**：Agent/模型失败但内核仍有正体积 BRep 时，原子导出 STEP/STL；失败不清空既有零件与装配，不覆盖已有可用产物，也不把 failed/partial 伪装成 success。
- **对话消息顺序修复**：审批等待中的用户插话保持 `assistant(tool_call) → tool_result → user` 顺序，避免 OpenAI-compatible API 400/10013。
- **多零件查看**：新增装配/当前零件视口切换、零件搜索、可见/干涉筛选、单件 solo 与恢复全部。
- **内核仓库路径修复**：支持嵌套源码布局自动查找 MechKernel；缺失或 incomplete 时提前返回明确的 `KERNEL_REPO_MISSING`。
- **质量门禁**：frontend 171、backend 532（3 项平台跳过）、kernel 509 全部通过；`compileall`、benchmark dry-run / flange-basic（8 步、单实体、孔契约通过）与前端 production build 通过。

## v0.22.4-beta - 自动更新、可靠导出与 Windows 启动修复 (2026-09-29)

- **用户确认后的自动更新**：更新检查发现新 Release 后仅在用户点击更新时下载 ZIP 与 SHA256；哈希校验通过才进入 staging，不覆盖运行中的程序，保留 `work/` 与本地 `.env`，支持取消与回滚，完成后提示重启，不做静默后台更新或强制重启。
- **STEP/STP/STL 导出链路修复**：`.stp` 作为 STEP 别名输出标准 `ISO-10303` 内容；顶层 STEP/STL、逐件产物、装配 STEP 与报告只在真实文件存在时启用，中文文件名 URL 编码并保留下载名。
- **专业式另存为**：支持 File System Access API 的浏览器可修改建议文件名并选择保存路径，数据流式写入；用户取消不写文件，不支持的浏览器回退普通下载。
- **Windows kernel worker 启动修复**：修正同级 MechKernel 目录解析，启动前检查内核入口，打包模式使用 `CREATE_NO_WINDOW` 替代无效的 `windowsHide` 参数，缺失时返回明确的 `KERNEL_REPO_MISSING`。
- **复杂建模诊断与壳体审计**：审计使用当前 transient 几何与 BOM pose，按 BOM 依赖过滤 internals；装配干涉结果展示逐对证据与计算错误，修复螺栓孔边距误判。
- **质量门禁**：frontend 168、backend 522（3 项平台跳过）、kernel 509 全部通过；`compileall`、benchmark dry-run 与前端 production build 通过。

## v0.22.3-beta - 装配刚体变换、决策体验与更新检查 (2026-09-24)

- **零件版本提交一致性**：修复 `finish_part` 反复读取旧缓存指纹导致的换版死锁；提交审计始终使用当前 transient shape，成功后几何、指纹、版本与元数据原子入库，失败不覆盖旧版本，装配默认使用 active revision。
- **装配最小刚体变换**：`make_gear` 支持显式 `origin` / `axis` / `reference_direction` 并在生成时应用变换；装配实例支持平移、轴角与 3×3 正交旋转矩阵，STEP 导出与干涉检查使用变换后的几何。
- **对话决策体验**：`ask_user` 与参数确认卡片统一为决策卡视觉，显示回答进度与必答缺失原因；数字、布尔、JSON 参数分别使用专用输入并阻止非法值提交，支持恢复原值。
- **模型参数输入稳健性**：温度、Token、超时、重试输入保留草稿，越界 / 非整数 / 非法数字给出内联错误，失焦恢复上一个有效值；档案切换与项目加载正确同步外部值。
- **启动更新检查**：新增 `GET /api/update/check` 与非打扰式更新提示，只链接 GitHub Release，不自动下载、解压、覆盖或重启；支持 6 小时缓存、beta/stable 通道、仓库 / 超时 / 开关环境变量，网络失败静默降级。
- **质量门禁**：frontend 158、backend 502、kernel 503 全部通过；`compileall`、benchmark dry-run 与前端 production build 通过。

## v0.22.2-beta - 模型控制台与真实沉孔 BRep 几何 (2026-09-23)

- **模型控制台体验重构**：
  - 生效模型预览明确区分 project / env / none 来源，逐字段显示 Key、Base URL、模型与协议来自哪里；
  - 支持把当前视觉或规划模型保存到本机 `.env`，同时保存为该供应商的可切换档案；
  - 每个角色可保存多个供应商档案，点击“已存”供应商一键切换；
  - 切换档案会清空该角色项目覆盖，下一条消息从 `.env` 生效，正在运行的任务保持启动时快照；
  - `.env` 写入采用合并式原子替换，保留无关变量与注释；按角色保存不会误清空另一角色。
- **密钥安全语义**：完整 API Key 不回传前端；项目密钥掩码由服务端解析并复制到 `.env`，接口只返回末 4 位；显式空值表示清空项目覆盖并走 `.env` 兜底。
- **真实沉孔几何**：MechKernel `hole` 的 counterbore 改为两段同轴圆柱切除，保留真实肩台平面；小径、大径、肩台深度与轴线可通过现有 BRep topology query / measurement 验收；盲孔深度来自几何证据而不是参数伪装。
- **阶梯孔内核支持**：新增 `stepped` hole 操作，支持两级及以上逐段变小孔段并校验非法参数；该能力当前在内核 op 层，尚未进入高层特征面板。
- **稳健性**：过期拓扑 ID 返回结构化 `topology_not_found`，不把无关几何伪装成测量成功；退化沉孔、非有限参数、切穿肩台等输入明确失败。
- **质量门禁**：frontend 143、backend 489、kernel 488 全部通过；`compileall`、benchmark dry-run 与前端 production build 通过。

## v0.22.1-beta - BRep 工程测量与测量稳健性修复 (2026-09-22)

- **工业测量真值链路**：`measure_topology` 以 OCC BRep 为唯一几何真相，支持圆柱面/圆边直径、
  两个圆柱/圆的轴距、两个平行平面的面距，以及任意两个拓扑的 OCC 最小距离；
  不再用 STL 网格点距冒充工程尺寸。
- **可审计结果**：所有测量返回 `metric`、`p1` / `p2` 证据点、算法名、`source=brep`、
  `units=mm`、`accuracy=0.001` 与 `geometry_revision`；前端分别显示 `Ø`、`A`、`F`、`L`。
- **稳健性修复**：
  - 非正交/相交轴的轴距证据点改为真实最近点对，交轴返回真实交点；
  - 平行轴起点沿轴向错开时，修正垂直偏移与证据点，避免把轴向错位算入轴距；
  - 修复 vertex 语义反查参数错误，旧拓扑 ID 继续返回结构化 miss；
  - RPC 输入拒绝 NaN/Infinity 坐标与非法 tolerance，避免异常输入进入 OCC。
- **质量门禁**：frontend 139、backend 480、kernel 481 全部通过；`compileall` 与前端 production build 通过。

## v0.22.0-beta - 项目品牌统一为 Varen CAD 与工业视口 BRep 拓扑语义交互 (2026-09-21)

- **品牌统一与工程治理**：
  - 正式将对外项目名确立为 **Varen CAD**（前端同步更名为 aren-cad-frontend）；
  - 健全顶级开源规范文件：新增 SECURITY.md, CODE_OF_CONDUCT.md, CITATION.cff, SUPPORT.md, CODEOWNERS，规范 DCO 贡献机制；
  - 新增双语引导：提供结构化 README.en.md 与《3分钟快速开始》docs/GETTING_STARTED.md。
- **BRep 拓扑语义与面选择（工业 CAD 真值基石）**：
  - 支持在视口表面直接拾取真实 OpenCascade BRep 几何面，支持视线射线消歧（优先选择朝向正面的面）；
  - 获取面分类（圆柱面、平面）、法向轴线、实测孔径、公差边界，告别纯网格猜测。
- **专业 3D 视口架构重构**：
  - 修复 Z-up 坐标系下轨道球绕错轴的历史缺陷；
  - 集成官方真实三维 ViewHelper 替换原先静态立方体，支持各视向自适应取景；
  - 剖切截面闭环，消除 z-fighting，强化碰撞零件干涉高亮。
- **质量门禁**：前端 132 项测试全部通过，后端 475 项全量通过。

## Unreleased - 工业 CAD M2：BRep 工程测量（初版）

- **内核测量 RPC**：新增 `measure_topology`。当前支持 1 个圆柱面或圆边的解析直径、2 个圆柱/圆的轴到轴距离、
  2 个平行平面的面到面距离，以及其他任意 2 个 BRep 拓扑的 OCC `BRepExtrema_DistShapeShape` 最小距离。
  返回值统一携带 `topology_ids`、`metric`、`result`、`algorithm`、`source=brep`、`units=mm`、
  `accuracy=0.001` 和 `geometry_revision`；直径 / 距离都返回 `p1` / `p2` 证据点，测量结果可审计、可复核。
  轴距按解析轴线计算，不会被两个圆柱半径加减成错误的“孔距”；面距按平面方程计算，并返回垂直于两平面的证据段。
- **语义测量 API**：backend worker 与 FastAPI 新增 `POST /api/projects/{id}/geometry/measure`。
  请求只接受 1–2 个 `face:` / `edge:` / `vertex:` 语义拓扑 ID，拒绝裸数组下标。无存活 worker 返回 409，
  kernel 异常返回 502；重建后的旧 ID 走结构化 miss，不伪装成成功测量。
- **前端测量重构**：测量模式不再用 STL raycast 的点对点距离冒充工程尺寸。点击模型先走 BRep 语义选择；
  圆柱面 / 圆边立即显示 `Ø`；两个圆柱/圆显示轴距 `A`；两个平行平面显示面距 `F`；其他组合显示最小距离 `L`。
  视口绘制 kernel 返回的证据点与连线，badge 提示第二对象等待、BRep 错误和结果；模型重建后清空过期测量状态。
- **测量格式化**：`MeasureResult` 增加 `metric`，`formatMeasureText` 区分 `L:` 与 `Ø:`，避免直径被误读为长度。
- 测试：kernel 478（新增 topology query / measurement / server RPC 覆盖），backend API + worker 52，
  frontend 139（新增直径 / 轴距 / 面距格式化），`compileall` 与前端 build 通过。

## Unreleased - 工业 CAD M1：BRep 语义选择（内核真值链路）

- **内核拓扑查询**：新增 `mech_kernel/topology_query.py`，把前端点击的世界坐标映射到 OCC BRep 最近拓扑。
  面返回类型（plane/cylinder/other）、面积、半径、法向/轴线；边返回 line/circle/ellipse/spline、长度、端点、
  圆心、半径、轴线/方向；顶点返回坐标。全部带命中点、公差、所属 feature 与 `source=brep`。
  超出公差返回结构化未命中，不用网格猜测。选择直接使用 OCC whole-shape support（VERTEX/EDGE/FACE），
  避免复杂零件每次点击全量扫描边/顶点。
- **相机射线消歧**：`direction` 不再只是保留字段。内核会枚举公差内的多个候选 BRep 面，用真实 BRep 面法向与前端相机射线
  做点积，优先选择用户视线实际可见的正面；边线/ seam /重叠面不再因“最近距离平票”而随机选到背面。
- **稳定拓扑标识**：面 ID 不再暴露数组下标（重建后可能重排），改用语义指纹派生 `face:<sha256>`；相同解析面/边界语义稳定，
  面尺寸或裁剪变化时指纹变化。
- **RPC/API 链路**：kernel server 新增 `select_topology_at_point`；backend worker 与 FastAPI 新增
  `POST /api/projects/{id}/geometry/select`。未命中是成功查询（`matched=false`），无存活 worker 返回 409，
  内核异常返回 502，不再把空选择伪装成传输失败。
- **语义 ID 反查**：新增 `query_topology` RPC 和
  `POST /api/projects/{id}/geometry/topology/{topologyId}`。输入只接受 `face:/edge:/vertex:` 语义 ID，
  拒绝裸数组下标；返回当前 BRep 的几何、display mesh、所属 feature 和 `geometry_revision`。重建后旧 ID
  变为结构化 miss（`topology_not_found`），为工程测量、参数编辑和工程图引用提供可审计基础。补齐 vertex
  反查参数错误，新增两顶点通用最小距离测试锁定该链路。
- **特征树单向联动**：Shift+点击面/边/顶点后，若 BRep 返回 `feature_id`，前端会同步定位结构面板中的
  对应特征节点；语义面板也显示几何版本，便于判断选择是否来自当前模型状态。
- **视口交互**：单零件模型支持 **Shift+点击模型面 / 边 / 顶点** 查询 BRep 拓扑语义，面板按拓扑类型显示
  feature、拓扑 ID、面积、圆柱直径、法向/轴线、边长、圆心、方向、顶点坐标、数据源与精度。装配模式暂不启用，
  避免把“当前单零件内核几何”错误映射到多个零件。
- **BRep 拓扑级高亮**：内核为被选中的 OCC face 返回真实 triangulation，为 edge 返回按 BRep 曲线采样的 polyline，
  为 vertex 返回精确点；前端分别渲染半透明青色面覆盖层/边线/顶点球。不是整零件 emissive，也不是从 STL 三角形里
  猜一个“近似拓扑”。高亮层遵守剖切裁剪，不参与拾取。
- **坐标一致性修复**：单零件 STL 加载不再 `geometry.center()`，保留内核世界坐标；否则前端点击点与 OCC BRep
  坐标错位，语义查询会系统性偏差。
- **防串态**：语义选择随项目/几何版本（live mesh rev / committed run id）自动清空；请求序号防止慢响应覆盖新点击。
- 测试：内核 468（新增面/边/顶点拓扑选择、射线消歧与 display mesh），前端 133（API 覆盖 face/edge display 透传），
  backend API + kernel worker 47，`compileall` 通过。

## Unreleased - 视口 P1 批次：点选 / ViewHelper / 干涉可视化 / Z-up 轨道

- **Z-up 相机 up 向量（结构性缺陷）**：数据（内核 `renderer.py` 的 front/top/side、后端 BOM 位姿）
  是 Z 向上，但两台相机都留着 three 默认的 `up=(0,1,0)`。后果不是画面错，而是**轨道球绕错轴**：
  环绕时模型绕竖直数据的横轴打转，且正视视角正好落在轨道极点上。两台相机与 ViewHelper 现统一
  为 `up=(0,0,1)`。
- **真 ViewHelper 替代假 ViewCube**：删除原来那个 86px 静态按钮格（以及左下角同信息的静态
  "X Y Z" 徽章），改用 three 官方 `ViewHelper`——真三维坐标轴 + 可点击标签 + 转向动画。点击时
  旋转中心取当前观察目标，用户平移过视角后不会跳回原点。渲染侧配套把 `autoClear` 关掉改手动
  `clear()`（否则 ViewHelper 内部那次叠加 render 会清掉整个主场景）。
- **逐视向取景**：`setPreset` 过去按包围盒对径一刀切（`size.length()*0.9`），细长轴在正视图里
  小得看不清。新增 `viewMath.ts`：把包围盒八角投影到相机基底求真实覆盖半径，透视/正交各自换算，
  前/俯/右/等轴各按自己的视向取景。「适配」保持沿当前视向、不改变观察角度。
- **左键点选零件**：视口此前左键什么都不做，选中只能从装配面板列表点。现支持左键拾取（含
  ViewHelper 优先吃事件）、点空白取消、Esc 取消（设置弹窗内不抢按键）。**拖拽旋转不误选**——
  按下位置位移超过 6px 视为拖拽。
- **干涉可视化**：装配报告的 `pairs` 早已含零件名与 center 并已在前端类型里，但只被用于计数——
  「硬碰撞 N」在视口里指不出是哪里。现按 pairs 推出干涉件集合：视口内以告警色标出（优先级
  选中 > 悬停 > 干涉），左下角读条给出件数，装配面板列出干涉零件并可点击在视口中选中。
- **光标锚定缩放**：`zoomToCursor = true`，滚轮朝指针下的位置放大而不是永远朝屏幕中心。
- **剖切回归**：`autoClear=false` 后以真实 11 件装配体复验模板封盖——截面仍实心、通孔仍通、
  滑块拖动时封盖跟平面走、无 z-fighting。
- 测试：前端 121（新增 viewMath 12）。**视觉验收以真实 11 件装配体（`work/project_parts/` 的
  三级减速器）在浏览器中逐项确认**：ViewHelper 点击转向、左键点选（命中最近实体）、拖拽不误选、
  空白/Esc 取消、前视逐视向取景、剖切封盖、透视切换。

## Unreleased - 视口 P0 批次：剖切封盖 + 坐标约定/视角/加载修复

视口审查（见 `docs/`）确认它目前是"只读网格查看器"而非 CAD 视口。本批先清 P0 缺陷并补上剖切封盖，
**未触碰 artifact 契约**——面 ID / 内核特征边（真正解锁点选与测量的那一步）留待单独设计。

- **剖切封盖（模板缓冲）**：裁剪后零件只剩开口壳、视口读起来是"空心"。现按 CAD 惯例把切面填实：
  正面 +1 / 背面 −1 计数，沿视线的「进入次数 − 离开次数」不为 0 即该像素落在材料截面上，据此绘制
  一块平面（暖调"新切金属"色 `0xb0a693`，与冷色零件区分）。全程 GPU 侧，与零件复杂度无关；
  通孔正确保留为通孔，掠射角无 z-fighting。**关键前提**：three 的 `WebGLRenderer` 默认
  `stencil: false`，不显式开启封盖会静默失效。半透明件与线框模式不参与计数（否则模板计数错乱），
  OBJ 路径无配对背面 pass 也不写模板。
- **网格朝向修正（P0 缺陷）**：`GridHelper` 默认铺在 XZ 平面（Y 向上），而内核渲染器
  （`mech_kernel/renderer.py` 的 front/top/side）与视口相机预设都是 **Z 向上**——俯视图下网格会
  塌成一条线、等轴下竖直穿过模型。现绕 X 转 90° 落到 XY 平面，并随模型自适应尺寸（1/2/5×10ⁿ 取
  步长，格数落在 12–60）与落位（衬在模型底面、跟随其水平中心）。
- **每帧 localStorage 读取（P0 缺陷）**：`activeCamera()` 在 `requestAnimationFrame` 循环里每帧同步读
  `localStorage.getItem`。改为 ref 缓存投影模式。
- **悬停高亮失效（P0 缺陷）**：悬停过去是命令式改 `emissive`、选中是声明式，两者互相覆盖；一旦被
  覆盖，`hovered` ref 短路了重设，该零件的悬停高亮再也不出现。现悬停收归声明式状态，所有
  `emissive`/`opacity`/模板写入统一由一个 effect 负责。
- **隐藏状态统一（P0 缺陷）**：视口右键隐藏与装配面板勾选是两份独立状态，视口的"全部显示"只清本地，
  面板里勾掉的零件无法恢复。新增 `onHiddenChange` 回传，隐藏/显示两边同写；新增纯函数
  `isPartHidden` / `mergeHiddenNames`（含单测）。
- **视角不再被夺走（P0 缺陷）**：`loaderKey` 一变就整场拆重建、`fitCamera` 复位相机——agent 每产出
  一版几何就夺走一次视角（53 步就是 53 次）。现视角跨场景重建显式带过去，只在首次加载、切项目
  （新增 `fitKey`）或用户点「适配」时才重新取景。「适配」也不再顺手把视角转到等轴。
- **几何缓存**：按 URL 缓存已 crease 平滑的几何与特征棱线，重载时跳过下载与三角化；缓存内的几何
  不随场景销毁。装配件改版只重载变化的那几件。
- **逐件加载进度 + 单件失败不再整场清空**：过去整条顺序加载循环只有一个 `loading_stl`，且
  `statusLabel` 覆盖视口自身状态 → 加载 26 件时用户看到的是项目状态。现给出「加载零件 N/M」进度条；
  单件失败只记入失败清单，其余零件照常显示（此前一件失败即整场清空）。
- **WebGL 上下文丢失处理**：混合显卡切换/驱动重置会让上下文丢失且**不 preventDefault 浏览器永不
  恢复**。现监听 `webglcontextlost`/`webglcontextrestored`，丢失时提示、恢复时重申尺寸与像素比。
- **缩放限位**：补 `minDistance/maxDistance/minZoom/maxZoom`（此前可一路飞进无穷远）。
- **剖切数学抽成纯模块 `section.ts`**（`sectionPlane` / `capPlacement` / `gridSpec`）+ 13 项单测，
  把原先内联在组件里的平面与封盖位姿计算变成可回归的纯函数。
- 测试：前端 112（新增 section 13 + partVisual 3）。视觉验收：封盖开/关对比、掠射角、俯视图网格
  朝向均以真实浏览器截图确认。

## v0.21.0-beta - 发布基础设施 + 视口透明度交互（本次公开前的 P0 批次）

- **版本单一来源**：仓库根 `VERSION`（0.21.0-beta）+ `backend/version.py`；FastAPI `/api/health` 输出真实版本；打包脚本自动读 VERSION 并生成 `.sha256`；spec 随包分发 VERSION/LICENSE。终结 0.6.0/0.1.0/0.14 三处漂移。
- **许可证落地**：主仓补 `LICENSE`（AGPL-3.0-or-later，与内核一致），采用「社区 AGPL + 商业双许可」（决策备忘录 `docs/license-strategy.md`）；`CONTRIBUTING.md` 确立 DCO + 再许可授权。
- **定位表述修正**：对外主张从"可制造"改为"可审计的机械设计 Agent / 可验证、可编辑的参数化装配原型"；README 与落地页同步（含禁用词纪律）。
- **发布基础设施**：GitHub Issue 模板（bug / 任务失败报告 / 设计伙伴申请 / 功能建议）+ PR 模板；`KNOWN_ISSUES.md`；封闭 Beta 计划 `docs/beta.md`；发布检查清单 `docs/release/release-checklist.md`；落地页新增设计伙伴招募区块。
- **可观测性**：应用内一键诊断导出（设置中心 → 支持；日志尾部 + 掩码配置 + 版本 + 环境，不含 API key）；反馈入口直达 Issue 模板。
- **可复现证据**：公开 benchmark 骨架——`benchmark/tasks.yaml`（10 个分层任务）+ `scripts/run_benchmark.py`（记录 prompt/模型/版本/耗时/步数/结果/失败类型，产出可发布运行记录）。
- **视口交互（原 v0.21 提交）**：SolidWorks 风格右键零件透明度设置。

## v0.20.0-alpha - 模型配置控制台（harness 级）

- 设置中心模型配置升级：多角色（planner/vision）端点、掩码回显、连接测试与模型列表（`/api/model/test`、`/api/model/list`）。

## v0.19.0-alpha - 零件专业渲染

- 视口改为专业 CAD 渲染观感（零件材质着色、边缘样式对齐工程审图习惯）。

## v0.18.0-alpha - 壳体设计工具 + 强制审计门

- `housing_design` 工具：按内部件包络反推箱体腔体/轴颈/壁厚；**逐项程序审计**（旋转件间隙、轴承座同轴、法兰螺栓边距、可拆性、单实体、卧式布局一致），审计 FAIL 阻断交付。
- worker 超时修复：超时不再无限挂起（`43d07cc`）。

## v0.17.0-alpha - 5 挡手动变速器链路

- 变速器提示词指引 + 5 挡变速器 runner（`scripts/real_llm_transmission.py`）；26 件总成（含壳体）/ 325 对干涉全查 / 硬碰撞 0；真渐开线斜齿 β=15°；材质着色可视化。

## v0.15.1-alpha - 装配交付报告 404 修复 + 补齐 kernelNarrative 模块

- **零件库白名单修复（`backend/storage.py`）**：`_LIB_KIND` 漏了 `assembly_NNN_report.json` / `assembly_NNN_render.png` 两种 `export_assembly` 实际生成的文件名——装配面板"交付报告"链接一直 404（预览图字段同样不可达）。现放行 `_report`/`_render` 后缀与 `.png`；穿越防护不变（`assembly_001_x.json`、`.exe`、错误位数仍 404）。回归测试 `test_report_and_render_filenames_are_served`（aicad 413/413）。
- **补提交 `frontend/src/kernelNarrative.ts`**：`3dfa379` 提交了引用它的 `ChatColumn.tsx` 却漏提交模块本身，克隆树上前端无法构建（工作区因文件存在而未暴露）。

## v0.14.0-alpha - F2a 装配视图：项目零件库 + 位姿 manifest + 装配 STEP/干涉/预览（对标设计文档 ASSEMBLY_F2_DESIGN）

装配 = 已归档零件 + 位姿 manifest 之上的**视图**（设计 D1）：内核单几何契约零改动，零件改参走"单会话重做 + 重新归档"，manifest 更新即装配更新。

- **项目零件库**（`backend/storage.py`）：`work/project_parts/{project}/`——`vNNN_名.step/.stl` 版本化归档 + `parts_manifest.json` 原子写（tmp+replace）+ 文件名白名单防穿越；`finish_part` 在 run 归档之外同步写库（版本递增、upsert 不重复），`part_rec` 加 `library_*`/`pose` 字段。
- **BOM 位姿**：`propose_plan.bom[].pose`（position/rotation_deg，数值来自 design_calculate 调研：中心距/轴长/凸台位）；`_normalize_pose` 严格校验（非法丢字段不整体拒）。`depends_on` 从死数据转为装配顺序/报告分组。
- **内核 v2.14 三命令**（`mech_kernel/assembly_scene.py` + server dispatch，**无状态**：不读写 kernel 实例、不进事务）：`export_assembly`（逐件 import+位姿 → 带 label 的 Compound 树 → build123d XCAF 装配 STEP；中文产品名经 reader→TDataStd_Name→writer 回写修正 pyOCP UTF-8 逐字节 mojibake）、`assembly_interference`（bbox 预过滤 + collision 全对求交 + expected_overlaps 豁免，重合体 boolean 已知坑透传）、`render_assembly`（分件着色四视角证据网格）。
- **agent 收尾工具 `export_assembly`**：全部零件归档后一键交付（装配 STEP + 干涉 + 预览图 + `assembly_NNN_report.json`），结果写 manifest + `ArtifactSet.assembly` 投影 + `artifact_ready{kind:"assembly"}`；门控：计划批准 + 无 pending 零件 + 库非空。**发现并修复两个集成 bug**：server 脚本模式下相对导入 ImportError（测试包导入发现不了）；库路径未 resolve 导致 worker 在内核仓解析失败。
- **前端**：Viewport `models[]` 多件按位姿叠加（**不 center()**）+ 显隐/点选高亮；App 装配模式自动切换 + 装配面板（STEP/报告链接、干涉计数、零件位姿列表）；`assemblyArtifactUrl`；零件库 REST（manifest + 库文件下载）。
- **修复**：`_commit_kernel_state_snapshot` 手动改参/undo 后丢 parts 清单（现存 bug）→ 现 carry-over parts+assembly。
- 测试：aicad 392+（pose 规范化、库写/版本 upsert、export 门控与成功、RPC echo、URL、carry-over 回归）、内核 391（assembly_scene 5 + 既有）、前端 61；E2E `scripts/e2e_assembly_flow.py` 13/13（真实 worker：3 件带位姿入库 → 装配 STEP 回读 3 具名产品 → 故意插入的凸台×底板干涉命中 → 预览/报告落盘）。

## v0.13.2-alpha - 标准平面轴系契约修复 + 计划收尾门控（真实 LLM 全流程二次验收驱动）

- **内核 v2.13.2 平面契约修复（mechcad-kernel）**：真实 LLM 建箱体时**反复试探平面映射、撤销重来约 30 步**，定位到两处根因：
  - `XZ` 声明为 `(x_dir=+x, y_dir=+z, normal=+y)` 是**左手系**（x×y=−y≠normal），build123d 按右手系重算 → 草图 v 轴变 −z、拉伸方向翻转。现改为 `normal=−y`（保留"横 x 纵 z"直觉且右手系）。
  - `_sketch_plane` 把**所有过原点标准平面**一律短路成 `None`，于是回退到 `direction="Z"` → Plane.XY，XZ/YZ 的声明轴从未生效。现仅当声明轴与 direction 等价时才走快路径；否则按 `x_dir+y_dir` 构造真实平面（v 严格等于声明的 y_dir，左手系声明自动翻转 y_dir）。
  - 顺带修复 custom/face 平面 `y_dir` 未推导（默认 (0,1,0)，法向为 Y 时与 x_dir 平行 → `x_dir and y_dir must not be parallel` 崩溃）。
  - 回归测试：`test_standard_plane_axes_match_declaration` + `test_standard_planes_are_right_handed`（内核 386/386）。
  - **实测效果**：同一任务平面试探从 ~30 次降到 **0 次**。
- **计划未完成不得收工**：模型归档第一件就写总结（真实 LLM 曾只建 1 件就 PASS）。提示词明确"finish_part 是中途动作"，harness 加门控——模型停止时若批准计划仍有 pending 步骤，注入提醒一次并继续（`_plan_has_pending`）。
- **防重复归档**：真实 LLM 把 11 件归档成 24 次（修改零件时旧版本也归档）。`finish_part` 对同名零件二次归档返回 `DUPLICATE_PART` 拒绝。
- **真实 LLM 全流程二次验收（deepseek-v4.1-flash）PASS**：**BOM 11 项全部建成**（6 齿轮 + 4 轴 + 1 箱体），箱体独立核验单实体 196×596×243mm、4 底脚安装孔 + 8 组轴承孔（r13.5~50）、带法兰与加强筋。测试：aicad 385、内核 386 全绿。

## v0.13.1-alpha - 重推理模型适配 + 调研防打转（真实 LLM 全流程验收驱动）

换用 `deepseek-v4.1-flash-expires-on-0910`（重推理模型）跑"1:100 变速箱"全流程时暴露两处适配缺口，均已修复：

- **输出预算不足**：重推理模型 reasoning token 挤占 `max_tokens`，原 8192 在"出 BOM 计划"这类长输出时被 reasoning 吃光（`finish_reason=length`、正文为空、agent 静默结束）。planner `max_tokens` 改为可配置（`MECHCAD_PLANNER_MAX_TOKENS`，默认 32768）；实测该模型支持至 65536。
- **调研打转硬门控**：模型可能反复调用 `design_calculate` 同类计算而不推进。提示词加"调研 ≤6 次、必须一轮内合并、凑齐即停"，harness 层加 `RESEARCH_BUDGET_EXCEEDED` 硬门（计划批准前累计超 8 次即拒绝并强制推进到提问/计划）——不只靠提示词。

**真实 LLM 全流程验收（deepseek-v4.1-flash，670s/85 步）PASS**：7 步调研 → `ask_user` → **BOM 计划（11 项零件 / 15 步）** → 批准 → 逐件建模归档 **11 件全部成功**（6 齿轮 via=ops 真渐开线 + 4 阶梯轴 via=script + 1 箱体 via=script）。独立核验箱体 STEP：单实体、473×230×162mm、8 种半径圆柱面各 2 个（4 轴两端轴承孔）。36 张四视角快照。脚本 `scripts/real_llm_gearbox.py` 可复跑。

## v0.13.0-alpha - 代码通道 run_build_script：模型写脚本、几何走内核（对标 DSH）

同一模型在真实 coding harness 里能建复杂壳体、在 varen 里却打转——根因是表达力：op 菜单逐调用、坐标全手算、无循环变量。本版给 agent 开**建模脚本通道**（借鉴 DeepSeek Harness：原始 traceback 反馈、跑前检查点/跑败回滚、提交后自动复检），同时守住"几何主权归内核"：**脚本命名空间不提供裸 build123d，只注入 `k`（kernel 公开 op 门面）+ `math`**，脚本里每个 op 照常进 `_op_history`/`feature_graph` → 代码件与 op 件一样可参数重放、可特征树编辑。

- **内核 v2.13（mechcad-kernel）**：`script_sandbox.py` AST 白名单（import 只许 math；禁危险模块/`eval` 等反射名/**一切 `_` 开头属性访问**；`__import__` 换守卫版双保险）+ `ScriptKernel` 门面（34 公开 op 同名直调 + 守卫 `execute()`，黑名单 `export/save_project/load_project/run_script`）+ `MechKernel.run_script`（`_snapshot` 检查点 → 受限 namespace exec + stdout/stderr 捕获 → 异常 `_restore` 整体回滚并回传原始 traceback；成功返回 solids/volume/bbox/ops_executed + iso 渲染）；`query` 新增 `what="solid_count"`。新测试 `test_v12_script_channel.py` 7 项（核心断言：**代码件 rebuild/update_feature 照常重放**）。
- **aicad 后端**：`kernel_worker.run_script()` RPC；loop 合成工具 `run_build_script`（计划门控期不可用，同 finish_part；成功后手动触发 STL 导出+快照；回喂 compact JSON：solids/volume/bbox/stdout(2000)/traceback(4000)）；**finish_part 设计复检门**（DSH L1 review 的 CAD 化）：导出前 `solid_count==1` 契约检查，多实体（悬浮特征）拒绝归档——v0.12 渲染复检抓出的"浮齿"类缺陷从此机器拦截；`part_rec.built_via: ops|script` 进 `PartArtifact`/execution_report。
- **特征契约校验（真实 LLM 验收发现的第二个缺口）**：Qwen 首轮验收 `undo` 回滚掉 4 个螺栓孔+1 个轴承孔后，最终总结仍声称全部存在（STEP 实测仅 3 个圆柱面）——单实体门拦得住"多体"，拦不住"少特征+谎报"。新增 `finish_part.feature_contract`（[{radius_mm, count}]）：归档前用 `select cylinder` 实测圆柱面半径计数，断言不符返回 `FEATURE_CONTRACT_MISMATCH` 拒绝归档；提示词补"undo 后必须 select/measure 重验、总结只写实测存在的特征"。E2E 增正/负例（错契约被真实内核拦截）。
- **四视角快照**：`render_snapshot` 默认 `views=[iso,front,top,side]`（内核自动 compose_grid 拼图），会话流与 GLM 截图同风格。
- **提示词 zh/en**：复杂零件（箱体/阶梯轴/筋/孔阵列）用 run_build_script 一次成型；脚本失败自动回滚按 traceback 改完重跑；复检门说明。
- 测试：aicad 后端 381+（run_build_script 成功/失败回传/门控/built_via 流转、复检门拒绝多实体、RPC echo）；内核 384+。E2E `scripts/e2e_housing_script.py`（真实 worker 零 token）12/12：脚本建"底板+4 螺栓孔+双轴承凸台+通孔+三角筋"壳体 7.3s、单实体、体积对账、rebuild 可重放、复检门正确识别双实体拒绝。

## v0.12.0-alpha - 变速箱级多零件流程：设计调研 + BOM 计划 + 逐件交付

落地 `docs/PRODUCT_FLOW_GEARBOX.md` 的 F1：用户输入"设计个 1:100 的变速箱"即可走完 **自动计划模式 → 调研计算 → 提问澄清 → BOM 计划批准 → 逐件建模归档 → 零件级交付**。

- **设计调研 `design_calculate` 合成工具**（`backend/agent/designcalc.py`，纯算术、无 CAD import，对齐 D2）：
  - 内置 kind：`gear_ratio_split`（总传动比多级拆分：1:100 给出精确的 85/17×85/17×68/17=100.0 等方案，含根切下限 z1≥17、单级 3~8、z2≤140 工程约束）、`gear_pair`（ISO 6336 齿轮副全几何 + 中心距 + 端面重合度 + 根切警告）、`nearest_standard_module`、`shaft_diameter`（扭转初估 + 键槽削弱 + 标准径圆整）、`housing_wall`（铸造箱体经验壁厚）；经验公式输出一律 `method="empirical"` 不冒充校核。
  - `kind="custom"` 沙箱（`backend/agent/calc_sandbox.py`）：模型可自行编写纯算术调研代码，`python -I` 子进程 + AST 白名单（禁 import/属性/下标/lambda/推导式）、`__builtins__` 清空、5s 超时、结果 JSON 限 4000 字符；`MECHCAD_AGENT_CALC_SANDBOX=off` 可关。内置计算与内核 `gear.py` 公式由对拍测试锁一致。
  - 计划门控期间可用（归入 `_SYNTHETIC_TOOLS`），每次调用出 `agent_step` 卡片、转录进 execution_report。
- **BOM 形态计划**：`propose_plan` 增加顶层 `bom`（part/role/quantity/key_params/depends_on，key_params 应来自调研数值），steps 支持 `part` 归属；session.plan / `plan_updated` / `plan_review` 审批卡全链路透传，旧计划无 bom 完全兼容。前端 `PlanReviewCard` 渲染零件清单表 + 按零件分组步骤；`ChatColumn` 进度清单升级为"零件（n/m）→ 步骤"两级打勾。
- **逐件交付 `finish_part` 合成工具**：一个零件建模完成 → 导出 `part_NN_名称.step/.stl` 归档 + `artifact_ready{kind:"part"}` + 计划该件步骤自动打勾 → 调 kernel `reset` 清空会话 → 下一件从空会话开始（禁止零件互相融合）。reset 失败时报 WORKER_ERROR 并命令模型停止建模（防融合）。execution_report 增 `parts` 表；`ArtifactSet.parts`（`PartArtifact`）+ `/api/artifacts/{run}/{part文件}` 下载（storage 正则防目录穿越）；前端产物区列零件级 STEP/STL 链接。
- **复杂任务自动进计划模式**：`/agent/message` 对命中多零件关键词（变速箱/减速器/装配/gearbox/…）的任务把 auto 提升为 plan（只升不降），响应带生效 `mode`；用户显式 plan 不受影响。默认 `max_steps` 30→60（调研/提问/归档同样计步）。
- **内核配套（mechcad-kernel v2.12，本仓依赖）**：`make_gear` 注册为公开 op（真渐开线齿轮坯，`involute_teeth_threshold` 可控齿形回退，new_body/add/cut 语义 + confirm_replace 守护，可 update_feature 参数化重放）；worker RPC 新增 `reset` 命令。公开 op 33→34。顺带修复工作区遗留的 revolve 半重构缺陷（弧/折线剖面 wire 成功时 `new_solid` 未绑定，4 个内核测试恢复通过）。
- 测试：后端 374（+37：designcalc 分级/几何/对拍、沙箱放行与逃逸、BOM 计划流、finish_part 成功与三类失败、自动 plan 启发式、parts 契约）；前端 58（+3：审批卡 BOM、分组清单进度、无 bom 回退）。内核仓 374（+14：make_gear op、reset RPC）。质量门 compileall + `git diff --check` 全绿。

## v0.11.0-alpha - Harness 能力升级：提问卡片 + 计划模式 + 进度清单

参考 deepagents / Claude Code plan mode / LangGraph HITL，复用现有 `ApprovalBroker` + `pendingApprovals` + `/agent/resolve` + `options` 广播通道。

- **结构化提问卡片（`ask_user` 升级）**：工具 schema 改为 `questions[]`（1–4 问，每问 `single|multi|text` + `options[{label,description}]` + `required` + `allowFreeText`）；UI 渲染单选/多选/文本并自动追加"其他"（模型不得自建 Other）；答案以 **Q/A 转录**回喂模型。修复了 v0.10 中 ask_user 回答链路实际断裂的问题（旧 edit 表单无 answer 字段）。
- **计划模式（开关式，聊天框可开）**：`propose_plan` 合成工具产出分步计划 → `plan_review` 审批卡（批准 / 要求修改并反馈）；harness 层门控——计划获批前模型只看到只读 op + `ask_user/propose_plan/update_plan`，建模 op 被拦（`PLAN_REQUIRED`）；批准后解锁全量工具表。
- **实时进度清单**：`update_plan`（write_todos 式，整表替换、每轮至多一次）更新步骤状态 `pending/in_progress/completed`，经 `plan_updated` WS 事件推前端会话流清单；计划持久化进 `session.plan`，重开可恢复。
- **HITL 加固**：破坏性操作/修复的 reject 回喂统一加"除非用户明确要求否则不要重试"；timeout 不再静默 SKIPPED，而是回喂为"视为拒绝、不要重试、可换方案"，让模型知情。
- 测试：后端 337（+提问转录/多问/跳过、计划门控/批准/拒绝/每轮一次 update_plan）、前端 55（+问题卡片 single/multi/Other/skip、计划清单渲染）。

## v0.10.0-alpha - 对话式 Agent 会话（真 harness 交互形态）

- **每项目一条持久会话（`backend/agent/session.py`）**：对话历史落盘 `work/agent_sessions/{id}.json`，
  重开项目可回看；`SessionRegistry` 惰性恢复。
- **统一对话入口 `POST /agent/message`**：agent 空闲 → 开新任务（消息自动携带最新特征上下文，可带草图图片）；
  运行中 → 插话进入 pending 队列，loop 在轮间与审批结束后注入，下一轮模型可见（WS `agent_queued` 提示）。
  `GET /agent/session`（展示视图）、`POST /agent/session/clear`；`/agent/start` 保留为兼容薄壳。
- **审批契约修复（实锤 bug）**：`approval_required` WS 事件此前在 `approval_id` 生成前发出，前端永远无法渲染
  审批卡。`ApprovalBroker` 拆 `create()`（生成 id）+ `wait()`（阻塞），事件先带 id 再等待。
- **token 级流式（`backend/mechcad_ai/client.py`）**：`chat_completion_with_tools` 增 `on_text_delta`；
  OpenAI（`delta.tool_calls` 按 index 拼装）与 Anthropic（`content_block_delta`/`input_json_delta`）双协议 SSE
  聚合为同一 `ToolCallRound`，循环逻辑不变；流开始后不再重试。模型文字经 WS `agent_text_delta` 打字机显示。
- **前端会话流（TaskPane AI 助手 tab）**：user/assistant 气泡 + 内嵌工具卡（op/参数预览/结果/自修复标记）+
  流式光标 + 自动贴底；生成按钮/Ctrl+G/聊天框全部收敛为同一条发送路径；legacy `/chat` 从 UI 摘除（API 保留）。
- **vision 进 agent**：任务消息支持草图图片（OpenAI `image_url` blocks；Anthropic 分支请求时转换为
  `source.base64`）。UI 在会话首条消息自动携带左侧上传的草图。
- **可视化快照**：几何变化时自动调 kernel `render`（iso 证据图，480px）落盘
  `snapshot_s{步号}.png`，WS `agent_snapshot` 推送 URL，会话流内嵌缩略图（点击看原图）；
  base64 不进 LLM 上下文。`/api/artifacts/{run}/snapshot_s{n}` 新 artifact 种类。
- 测试：后端 330/330（+18：会话流、插话注入、审批 id、SSE 双协议、端点、快照）、前端 72/72（+8：会话流渲染、store 动作、快照）。

## v0.9.0-alpha - Harness 主链路化 + P2 人机协作（弱化 FeaturePlanV3）

- **主路径全面切 MechKernel harness**：前端主按钮/Ctrl+G、特征树、属性面板、undo/redo 全部走 kernel
  worker RPC；FeaturePlanV3 → 受控 build123d worker 链路**冻结保留**（代码/测试/端点不动，
  UI 不再展示旧入口，README 标注 frozen，git 可随时切回）。
- **人机协作确认点（P2，`backend/agent/approvals.py`）**：
  - `ApprovalBroker`：agent 线程 `request()` 阻塞等待，`POST /agent/resolve` 由前端答复（approve/reject/edit+args_override）。
  - 三类暂停：破坏性操作（delete_feature / confirm_replace / shell）、破坏性修复（RECOVERABLE 且 fix 含 confirm_replace）、`ask_user` 合成工具。
  - 超时由 `MECHCAD_AGENT_APPROVAL_TIMEOUT`（默认 600s）控制，超时自动跳过并告知模型。
  - WS 事件 `approval_required`；前端新 `ApprovalPanel`（批准/改参/拒绝）。
- **kernel 直连 REST**：`/kernel/feature_tree`、`/kernel/update_feature`、`/kernel/delete_feature`、
  `/kernel/undo`、`/kernel/redo`（参数化重放，完成后重导 STL/STEP + 提交快照）。`/undo` `/redo`
  在 kernel worker 存活时走内核，否则回退 legacy 快照。
- **前端**：agent 状态入 store；`KernelFeatureTree`（op_history + nodes + 状态徽标 + 删除）、
  `KernelFeatureForm`（改参数→update_feature）、`ApprovalPanel`；hasModel 只看 stl（agent 无 obj）。
  旧 FeatureTree/FeatureForm/ClarificationPanel 保留但不再默认路径。
- **agent 开局上下文**：首条用户消息含当前 feature_graph 摘要 + 可用 op 列表，支撑"暂停→手动接管→交还继续"的连续性。
- 测试：后端 315/315（新增 test_approvals + loop/agent_api/kernel_worker 扩展）、前端 64/64（新增 16）。
- **冻结说明**：ai.py / geometry / generic_engine / validation / evidence_gate / cad_worker 等 legacy 模块及
  旧测试全部保留；网络环境下 MECHCAD_KERNEL_REPO / MECHCAD_KERNEL_PYTHON / MECHCAD_KERNEL_TIMEOUT 配置内核。

- 新增 MechKernel worker RPC：`mechcad-kernel` 仓的 `mech_kernel/server.py`（stdio JSON-lines，见其 HANDOFF）。
  aicad 侧 `backend/kernel_worker.py` 提供会话级 client 与 manager（一会话一内核实例，崩溃自动重启；历史重放恢复留 P4）。
- 新增 agent loop（`backend/agent/`）：LLM 通过原生 function calling 直接驱动 33 个公开 kernel op，
  逐步建模 + StepResult 结构化反馈 + RECOVERABLE 自修复（按 schema 过滤 suggestion.fix 自动重试一次）。
  提示词集中在 `prompts/prompts.yaml` 的 `agent_modeling`（中英）。
- 新增 REST：`POST /api/projects/{id}/agent/start`、`POST /api/projects/{id}/agent/stop`；
  WebSocket 新事件 `agent_step` / `agent_done`。前端视口上方新增 Agent 运行条（开始/停止/步数）。
- 快照契约：agent 运行把 feature_graph / op_history / 最终文字总结写入 `ExecutionReport` 扩展字段
  （`feature_graph`、`agent_steps`、`agent_final_text` 等），`feature_plan` 仅存占位 —— FeaturePlanV3 不再承担 agent 路径的执行语义（D1）。
- 冻结说明：既有 FeaturePlanV3 → 受控 build123d worker 链路（/generate、/chat、PATCH features）保持原样可切换，
  agent 是叠加路径而非替换。
- 环境变量：`MECHCAD_KERNEL_REPO`、`MECHCAD_KERNEL_PYTHON`、`MECHCAD_KERNEL_TIMEOUT`（见 .env.example）。
- 环境修复：`tests/test_geometry_measurement.py`、`tests/test_geometry_verification.py` 先安装 font guard
  再导入 build123d（损坏 Windows 字体会让导入崩溃）；`tests/test_evidence_gate.py` 的 `_plan` fixture
  补显式 X/Y（v0.7.3 校验收紧后的过期测试修复）。

## v0.7.3-B - Generic Groove Verification

- `annular_groove` and `internal_annular_groove` use the same GeometryEvidence types as holes and bosses.
- Groove identity is axial: bind the root cylinder by `z_start` / occupancy, not XY. Width is V-span; depth is derived from host vs root diameters.
- Host outer/inner cylinders stay reserved. Two unlabeled same-Ø grooves are `AMBIGUOUS`. A groove and a hole cannot both PASS one cylinder.

## v0.7.3-A.1 - General execution and envelope rules

- Worker no longer treats a centered datum name as an executable XY. Features that need position require explicit X and Y, matching the evidence-layer contract.
- Validation blocks child holes and circular patterns that fall outside the host in-plane envelope for both boxes and cylinders.
- Smart fill no longer invents a circular pitch radius or hole diameter without a clue. Missing values stay unresolved instead of becoming out-of-host geometry.

## v0.7.3-A - Generic Boss Verification

- `boss_cylinder` now uses the same GeometryEvidence pipeline as holes: signature, resolver, exclusive assignment, property verifiers.
- Boss checks: existence, diameter, height, axis, position, host. No new evidence types.
- Host cylinder primitives stay reserved. A hole and a boss cannot both PASS the same cylinder.
- Two unpositioned identical bosses remain `AMBIGUOUS` with no PASS.

## v0.7.2.1 - Hole Verification Adversarial Gate

- Position-first identity: Ø6 plan at a located XY against an Ø5 cylinder is `diameter=FAIL`, not `existence=FAIL`.
- Host inner/outer cylinders cannot MATCH a child hole (no hollow-bore False PASS).
- Exclusive candidate assignment: two FeaturePlan holes cannot both PASS one BRep cylinder.
- Added `tests/test_geometry_hole_adversarial.py` as the False-PASS gate.

## v0.7.2 Phase 1D-2.2 - Complete Hole Verification

- Hole verification now consumes `GeometryEvidence`. `through_hole` and `blind_hole` report existence, diameter, position, axis, depth, and through-span.
- A property may be `PASS` only against a `MATCHED` evidence row. `AMBIGUOUS` never auto-selects and never becomes `PASS`.
- Depth and through-ness compare cylindrical V-span with host AABB size or specified blind depth. This is software span evidence, not a topological both-ends-open proof.
- Unique leftover cylinders keep identity when position/axis disagree, so those properties can `FAIL` instead of pretending the hole was not found.
- Worker writes additive `geometry_evidence` beside measurement/verification. CAD execution, Evidence Gate, FeaturePlan, UI, and export are unchanged.
- Isolated box/cylinder base verification verdicts are unchanged. Boss remains evidence-only.

## v0.7.1 Phase 1D-2.1 - Feature Geometry Evidence Resolver

- Added a pure Feature-to-BRep evidence layer: `FeatureGeometrySignature`, `ReferenceContext`, `GeometryCandidate`, `CorrespondenceResult`, and `GeometryEvidence`.
- Correspondence uses `MATCHED` / `AMBIGUOUS` / `NOT_FOUND` / `UNAVAILABLE`. `AMBIGUOUS` never auto-selects a candidate.
- First bindable types: `box_base`, `cylinder_base`, `hollow_cylinder`, `through_hole`, `blind_hole`, and `boss_cylinder`.
- Position evidence is axis ∩ host AABB plane, never raw `CylinderFact.center` as feature XY.
- Verification verdicts, Worker CAD execution, FeaturePlan, Evidence Gate, UI, and export are unchanged. Worker persistence of `geometry_evidence` is deferred.
- Added `docs/rfc-1d-2.1-feature-geometry-evidence-resolver.md` and `docs/geometry_evidence.md`.

## v0.7-R1 - Repository Stabilization

- Audited the repository and established a KEEP / MIGRATE / DEPRECATE / DELETE baseline without deleting uncertain code.
- Added `ARCHITECTURE.md`, `FEATURE_SUPPORT.md`, `DEVELOPMENT.md`, and `docs/v0.7-r1-repository-audit.md`.
- Removed duplicated required-dimension and feature-group tables from `backend/validation.py` and `backend/ai.py`; both now derive from the canonical `FEATURE_DEFINITIONS` registry.
- Preserved the root `mechcad/` compatibility shim and unused frontend layout components with explicit DEPRECATE status.
- Updated README documentation links and corrected the virtualenv command path.
- Validation baseline after R1: 199 backend tests, 48 frontend tests, and a successful production build.

## v0.7.0 Phase 1D-2 - Geometry Semantic Verification Engine

- Added a pure, extensible semantic verification framework over `FeaturePlanV3` intent and 1D-1 BRep measurement facts.
- Added property-level `PASS` / `FAIL` / `UNKNOWN` / `UNSUPPORTED` / `SKIPPED` results, ephemeral candidate correspondence, centralized software verification tolerances, feature aggregation, and model aggregation.
- Added a registry covering every canonical feature definition. Level-A implementations currently verify isolated box/cylinder/hollow-cylinder bases using BRep bounding dimensions, derived base volume, and unique cylindrical-surface diameter/axis evidence.
- Added explicit global bounding-box and volume verification through `VerificationContext`; tolerances are software comparison tolerances, not manufacturing or GD&T tolerances.
- Cylindrical correspondence is report-local and conservative: duplicate candidates are `UNKNOWN`, missing candidates are `FAIL` only when measurement succeeded, and unavailable measurement remains `UNKNOWN`.
- Holes, bosses, grooves, patterns, fillets, chamfers, ribs, sketches, and feature relations remain registered but `UNSUPPORTED`; no semantic class is inferred from a cylindrical face.
- Worker reports now contain additive `geometry_verification` evidence beside `geometry_measurement`, without changing CAD execution, Evidence Gate, `geometry_valid`, `production_ready`, UI, or export behavior.
- Added focused deterministic, purity, adversarial, aggregation, and Worker integration coverage plus `docs/geometry_verification.md`.

## v0.7.0 Phase 1D-1 - Geometry Measurement Foundation

- Added a deterministic, read-only Build123d/OpenCascade BRep measurement layer for final-shape bounding boxes, solid volume, and observable cylindrical surfaces.
- Added explicit `MEASUREMENT_SUCCESS`, `MEASUREMENT_UNAVAILABLE`, and `MEASUREMENT_ERROR` states; unavailable measurements are reported instead of inferred.
- Worker execution reports now include an additive `geometry_measurement` object captured from the final BRep before export, independently of STEP/STL/OBJ export success.
- Cylindrical observations deliberately remain non-semantic: `measurement_index` is report-local ordering, not a feature reference or topology ID.
- Added focused geometry tests for boxes, cylinders, cylindrical cuts, multiple cylinders, repeatability, and read-only behavior, plus Worker report integration coverage.
- Added `docs/geometry_measurement.md` documenting the measurement/verification boundary and current API limitations. No semantic verification, tolerance policy, UI, or production-ready behavior changed.

## v0.7.0 Phase 1C - Evidence Conflict Gate

- Added structured evidence conflict models (`EvidenceConflict`, `EvidenceConflictSource`, `EvidenceResolution`, `EvidenceGateResult`) to the schema layer.
- `EvidenceSet` now persists `conflict_details` alongside the legacy `conflicts` strings, so existing consumers stay compatible.
- `build_evidence_set()` records numeric conflicts with a deterministic `0.01mm` tolerance and fills `EvidenceItem.conflict_with`.
- Added `backend/evidence_gate.py` with a pure `evaluate_evidence_gate()` that classifies material vs non-material conflicts against the current FeaturePlan.
- Strict and Smart modes both block unresolved material evidence conflicts; Smart mode returns `REQUIRE_RESOLUTION` instead of silently guessing.
- Added `apply_evidence_resolutions()` and `GenerateRequest.evidence_resolutions` for explicit, auditable user resolution without deleting original evidence.
- `_execution_gate` now runs before every CAD entry (generate, chat, property patch, restored snapshots) and records a `blocked` validation step with the structured gate result.
- Clarification questions now surface unresolved material conflicts; plain-language answers such as hole diameter selection still resolve them as a compatibility fallback.
- Added 12 regression tests including the mandatory CAD Worker invocation count `== 0` negative test and gate idempotence checks.
- Frontend API types now include the additive conflict and resolution shapes; no UI behavior changed.

## v0.7.0 Phase 1B - Pure Validation

- Added explicit `backend/normalization.py` with idempotent `normalize_feature_plan()`; auto IDs, duplicate/missing dependency bookkeeping, non-positive dimensions, assumption aggregation, and `requires_confirmation` are no longer hidden inside Pydantic model validation.
- Removed `FeaturePlanV3.validate_engineering_contract` and `model_validator`; model construction now only performs shape validation.
- `validate_feature_plan()` is now a pure function: it no longer writes `self_checks`, rewrites `design_review`, or reorders features.
- Added `compute_feature_order()` (read-only ordering) and explicit `order_feature_plan()`; validation uses the read-only form.
- Added `apply_validation_result()` so orchestration layers explicitly write validation checks into `self_checks` and `[validation]`-prefixed design review entries.
- All plan-producing paths now call `normalize_feature_plan()` before validation/execution: initial AI planning, local fallback, chat edits, property patches, clarification answers, template plans, restored snapshots, and CAD Worker loading.
- Existing API return keys (`checks / blocking / warnings / order / base_ready`) and strict/smart semantics are unchanged.
- Added explicit mutation-regression, double-validation stability, and normalized/validated snapshot undo/redo tests; repaired previously hidden SessionStore tests caused by a misplaced `_snapshot` helper.

## v0.7.0 Phase 1A - Canonical Feature Semantics

- Added `FeatureDefinition`, `ConstraintSpec`, and `VerificationContractSpec` to the schema layer as stateless feature metadata.
- Added `backend/feature_definitions.py` with `FeatureDefinitionRegistry`, `get_feature_definition()`, and canonical definitions for all 16 supported feature types plus 6 known unsupported types.
- `CapabilityRegistry` now derives `CAPABILITIES` from the canonical registry; `feature_semantics()` preserves the legacy `/api/capabilities` shape while reading from the registry.
- Legacy validation/AI/normalization dimension tables are marked with `TODO(v0.7)` migration notes and regression tests now assert they match the canonical registry.
- Fixed drift where AI required-dimension tables were missing internal annular grooves, link plates, and linear patterns.
- Fixed a latent missing `CapabilityRegistry.all()` method used by `GET /api/capabilities`.
- Added 11 backend tests for registry coverage, invalid type rejection, duplicate registration, derived capability/semantic equivalence, and legacy-table consistency.

## v0.6.0 - Generic Modeling Core and UI Acceptance Layer

- Added a generic input/evidence layer: `InputRouter` distinguishes text-only, image-only, and mixed inputs; pure text generation no longer needs a vision model.
- Added `EvidenceSet`, `DesignIntent`, `FeatureSemantics`, and `FamilyTemplate` models with deterministic clue extraction for Chinese/English dimensions.
- Added a data-driven `FamilyTemplateRegistry` covering flange, tube with internal groove, link/rocker plate, phone stand, and spur-gear blank templates.
- Spur gear teeth are explicitly unsupported; the template and capability registry mark `spur_gear_teeth` as unsupported instead of producing a fake gear.
- The planning fallback now builds template plans with evidence, intent, assumptions, and completeness; Smart mode fills auditable defaults and Strict mode keeps missing values unresolved.
- CAD Worker reports per-feature `modeled`, `skipped`, and `failed` statuses, including a real geometry acceptance check based on solid volume change.
- Non-intersecting cuts are now marked `failed` with a "geometry did not change" warning instead of being reported as modeled.
- Added `ExecutionReport` with four independent statuses: `execution_ok`, `plan_complete`, `geometry_valid`, and `production_ready`, plus fallback, assumptions, completeness score, skipped/failed features, and worker details.
- Added `GET /api/capabilities` exposing registered capabilities and feature semantics for UI and audit reuse.
- Frontend adds execution acceptance report, dimension evidence strip, design intent summary, and a feature-tree pipeline header (evidence -> intent -> features -> acceptance).
- Worker messages and validation messages were cleaned to UTF-8 Chinese/English pairs.
## v0.5.0 Phase 1 - Capability & Generic Edit Runtime Foundation

- Added static capability metadata (`ParameterSpec`, `FeatureCapability`, `CapabilityIssue`) to `backend/schemas.py`.
- Added `CapabilityRegistry` and a module-level `CAPABILITIES` singleton with 14 real feature types: 3 bases, 3 holes, 2 slots/pockets, 1 annular groove, 3 additive features, and 2 patterns.
- Chat edits, LLM edits, and property-panel patches now share one structural validation gate before the existing FeaturePlan checks.
- Invalid operations fail individually as blocked ProcessSteps; valid operations in the same edit set still execute.
- Property-panel patches that violate capability rules return HTTP 422 with structured `CapabilityIssue` data.
- Unknown features, disallowed operations, unknown/read-only parameters, negative values, and wrong value types use fixed error codes.
- `fillet`, `chamfer`, `thread`, `gear`, and `sheet_metal` are intentionally unregistered and are reported as unsupported instead of being silently accepted.
- Added `docs/capability_runtime.md` describing the registry, error codes, edit flow, responsibility boundary, and how to register new capabilities.
- Stabilized stub-quality AI tests so they stay deterministic when `.env` has real model credentials configured.

## v0.4.3 - Complex Part Validation and UTF-8 Regression Guard

- Added realistic complex part validation through the controlled Build123d Worker:
  - motor mounting plate with a pilot boss, central bore, and four mounting holes;
  - shaft with a center bore and two seal grooves;
  - flanged end cap with a center bore, face O-ring groove, and eight-hole bolt circle;
  - support bracket with a reinforcing rib and two bossed mounting bores.
- Every case passed deterministic self-checks and exported STEP/STL/OBJ with per-feature execution reports.
- Verified the Chinese description path end to end: Chinese tube/pipe and bracket descriptions were recognized and modeled without source-level encoding changes.
- Added an encoding regression test that guards key Chinese source strings and rejects `U+FFFD` replacement characters.

## v0.4.2 - Reliability, Validation, and Feature Tree

- Restored `gpt-5.5` planner, cleaned `.env` to `MECHCAD_*`, and added per-role timeout/retry settings.
- API retries recover from transient ReadTimeout/connection/5xx failures and report the final attempt count in the process timeline.
- CAD Worker writes `feature_statuses` back into the FeaturePlan; API and feature tree no longer show stale `unresolved` statuses.
- Flange center holes now use the independent `hole_diameter` dimension instead of misreading the outer diameter.
- Added deterministic engineering self-checks (`validate_feature_plan`) and staged dependency ordering (base -> remove -> add -> pattern -> modify).
- Strict mode blocks missing dimensions, unconfirmed assumptions, and blocking checks; smart mode keeps auditable assumptions while still blocking geometry contradictions and invalid dependencies.
- Missing X/Y placement is rejected in strict mode and skipped by the CAD Worker instead of silently defaulting to the origin.
- CAD Worker reorders features before execution; chat, property edits, generation, and undo/redo all refresh validation consistently.
- Frontend feature tree is now a read-only grouped view with status badges, missing/assumption markers, dependency indentation, and summary counts.
- Validation messages are bilingual (Chinese/English) and exported into `self_checks` and design review.

## v0.4.1 - Stability and Config Fixes

- Switched the planner back to `gpt-5.5`; `.env` now exposes only authoritative `MECHCAD_*` variables.
- Added per-role API timeouts and retries with real error propagation into process steps before local fallback.
- Fixed CAD execution status write-back for cylinder/hollow-cylinder bases.

# MechCAD IDE Changelog

## v0.4.0 - Process-First Timeline + Feature-Level Editing

- Added `ProcessStep` and `ProcessRecorder`; every run now records `upload -> vision -> planning -> validation -> chat_edit/cad -> export`.
- Chat edits now produce an auditable `FeatureEditSet` with `add`, `update`, `delete`, and `change_type` operations instead of replacing the whole `FeaturePlanV3`.
- Local deterministic editing covers center-hole diameter changes, hole moves, groove deletion, and M6 hole pattern creation.
- Strict mode blocks unconfirmed inferred dimensions; deleting a parent with children asks for confirmation instead of silently breaking dependencies.
- CAD Worker reports per-feature `running/completed/skipped/failed` steps through JSONL and WebSocket, with real error details in the execution report.
- Property-panel edits also generate an `update` process step with before/after snapshots.
- Process timelines persist with snapshots and are restored by undo/redo.
- Frontend adds a Process tab with grouped statuses, feature IDs, warnings, and failure reasons.
- Fixed duplicate Worker progress events and unawaited coroutine warnings in the event bridge.

## v0.3.0 - Productized UI

- SolidWorks-style three-panel layout with full-screen 3D viewport and drawer panels.
- Startup page, recent projects, settings center, and Chinese/English switching.
- Single-port production mode plus Windows tray launcher and desktop shortcut.
- API/model configuration moved into Settings.

## v0.2.0 - New Architecture Baseline

- React + TypeScript + Vite + Three.js frontend.
- FastAPI REST + WebSocket backend.
- Controlled CAD Worker subprocess with Build123d.
- FeaturePlanV3 validation, design review, clarification questions, and session persistence.

## v0.1.0 - Initial MVP

- Hand-drawn sketch to 3D model pipeline.
- OpenCV preprocessing, vision analysis, AI planning, sandboxed CAD execution.
- STEP/STL/OBJ export and Gradio UI.
