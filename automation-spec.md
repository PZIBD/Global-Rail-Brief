# 轨道出海日报 · 云端编纂规范 automation-spec v2.23（2026-11-10 起生效；2026-12-14 修订 v2.23（主编指令）：个人观点 Top3 子栏网页呈现精简——互动三维（转发/评论/点赞）、加权分、窗口核验、轨道词核验等内部裁定信息一律不渲染到网页，仅在台账 items.lang_note 与审计留痕；网页只展示描述性来源名、原文语言、外语原文摘录、可点击原帖链接、中文翻译三件套；裁定逻辑与留痕要求不变。上一修订 v2.22：兜底补刊任务改为与主任务同款完整执行【1.5】社媒采集与【7】社媒利用率，不再跳过社媒环节、不再写「本次未采集社媒」；2026-12-11 修订 v2.21（主编裁定）：个人媒体 Top3 加三条硬约束——①原文三件套（外语原文段落摘录＋可点击原帖链接＋中文翻译，缺一弃用，Top3 子栏为 v2.16 直链不进可见面的唯一例外）；②轨道关键词闸（正文无轨道专业词一律剔除，命中交通部/交通政策泛词不算数）；③窗口＋互动双闸门（发帖须在 D-1 窗口内，互动取抓取快照并留痕时间戳）；2026-12-09 主编裁定：社媒三平台规则统一重构——语言权重英:西:葡:俄=5:2:1:2、三大类词统一初筛＋轨道行业复检、竞品收敛为7家、新增个人媒体Top3子栏；2026-11-13 修订：社媒凭据自检、四态必写、窗口日口径、人工补录三基线同写；硬校验⑰计数对齐 v2.8 词表；2026-11-19 修订：PO 清单修订——删除 PO-08 阿根廷客车、PO-09 更名利雅得KAFD金融城单轨、PO-25 转机会跟踪，舆情跟踪 25→24 条；2026-11-20 修订：按官方项目表对齐——PO-04 复名圣保罗DRT、PO-05/06/07 转机会跟踪、PO-25 转正、新增 PO-26~31 六条；历史项目补录新增 PO-32/33，舆情跟踪 24→32 条；2026-11-23 修订：回溯补录自动重发——【2.5】⑥ 新增 state.backfill_pending 触发器，复盘落库即自动渲染重发，【0 幂等】增加对应豁免分支；2026-11-23 修订 v2.15：社媒链路重构（P-003/P-007）——【1.5】新增候选池双闸（账号闸＋事实闸），非官方账号与无事实节点内容降级 PART07，词表仍全量执行；账号扩充（P-006）——【1.5.2】请求 A 业主词 11→13、handles 12→14，【1.5.3】FB 23→24 页；硬校验⑰计数同步；同日修订 v2.16：境外社媒脱敏（主编指令）——【4 成稿】新增期面禁现需翻墙平台名条款，来源字段改写为描述性名称＋（不可访问），原链转存台账 lang_note 与审计映射表；2026-11-30 修订 v2.17：拉美西语源覆盖强化（P-009，主编 2026-11-30 批准）——【2 检索定级】拉美区固定组新增西语查询「tren OR ferrocarril proyecto <月份> 2026」（当月月份同步替换），【2.5】①头部扫描站点定向清单新增 site:valoraanalitik.com 与 site:infrapppworld.com 两项，配套台账新增拉美源 SRC-066~069（ANI 哥伦比亚、秘鲁 MTC、Valora Analitik、巴西交通部，2026-11-30 WebFetch 核验入库）纳入轮转直采；修订依据：11-30 自查哥伦比亚两条大条目（La Dorada—Chiriguaná 财务关闭、加勒比铁路重启）同周整期漏收，均西语首发；同日合并：恢复 main 分支误回退丢失的 v2.10~v2.16 修订（2026-11-30 09:01 commit 223b5a3 曾将规范整体降回 v2.9），并保留其新增的【5.5.0 推送前硬闸门】三处改动——【常量】与【4 成稿】版式来源改为上一期镜像 GitHub Pages 原始 HTML、新增【5.5.0】五项推送前机械校验；2026-12-02 修订 v2.18：付费墙佐证规则（P-008，主编 2026-11-25 13:42 授权、2026-12-02 08:46 二次确认）——【2】新增【2.7 付费墙佐证规则】：付费行业媒体墙前摘要＋业主/运营方官网招标·授标索引页双源互证可作 T2 佐证收入条目，confidence 最高记 B、金额字段写「未披露」、lang_note 必含「未取得全文，以业主公告页为准」，业主公告页不可得则维持溯源未果不入队；同次修复：main 分支再次被回退（commit b731be1 将规范整体降回 v2.9），本版已恢复 v2.10~v2.17 全部修订并保留【5.5.0】硬闸门；2026-12-02 修订 v2.19：稳定性·规范基线（P-010，主编 2026-12-02 08:56 批准）——【9 稳定性硬规则】新增⑤「规范版本单调性闸门」：写入前机械比对远端 HEAD 版本号与章节标题集合，低于远端或标题集合缺项即中止不推送，禁止旧模板整文件覆盖，commit message 必含目标版本号



> 本文件是《轨道出海日报》云端自动化的完整规范，由任务提示词在运行时拉取并严格执行。

> 凭据（social.env / .deploy.env）与社媒采集命令（YouTube / X / FB）只存在于任务提示词中，本文件不含任何密钥。

> 08:00 主任务与 08:30 兜底补刊任务均执行全部章节（含【1.5】【7】）；兜底仅指运行时间更晚、用于故障自愈，不得据此跳过社媒环节或写「本次未采集社媒」。某平台采集确实失败时按四态记 error 原因，单平台失败不中断、三平台同 0 判凭据故障明确报错。

> 2026-11-12 v2.3：新增【2】检索覆盖强化（行业权威媒体直采词、月度招标日历必查、重大节点复核词、漏抓追责）。2026-11-10 v2.2：信源优先级（T1/T2/T3）、硬校验⑭⑮、收尾「信源构成」汇报。

> 2026-11-12 修订：T3 扩展至行业聚合站（见道网、蔚蓝轨迹等）与门户转载页（同花顺/腾讯/新浪），主源禁用域名白黑名单；企业自有官方渠道首发归入 T1；硬校验⑭扩展为域名级检查；新增硬校验⑮台账完整性（防跨期重复与台账被覆写成残缺版本）。



【常量】页面节点 8HfJr5vgOgyrZUs8DQbgG1；公开链接 https://workbuddy.link/p/8HfJr5vgOgyrZUs8DQbgG1；发布=import_html.py 覆写该节点（--node-block-id 8HfJr5vgOgyrZUs8DQbgG1）+publish_page.py，严禁新链接。基线：state=bwvUwWzm4FULx4mhyoL7sS、items=5hu65Z4FRfofjuiJKWmJRQ、sentiment=uILbx3ZGazK3tsfoGI1xkl（覆写时 id 不变）。版式模板＝固定链接当前线上页面的 CSS 与类名（蓝扁平单栏版式）——**只参考其 CSS 类名与样式风格，严禁把线上页面（或页面节点下载内容）的 HTML 本体当成本期成稿或镜像底板，成稿必须基于上一期镜像 GitHub Pages 的原始 HTML 结构自建（见【5.5.0】闸门）**，结构与校验以【4 成稿】为准；rail-daily-1022.app.workbuddy.host 旧站已停用，不再作为版式来源。往期归档页=https://pzibd.github.io/Global-Rail-Brief/archive.html；检索汇总页=https://pzibd.github.io/Global-Rail-Brief/search.html（2026-11-09 起镜像仓库已由 xxuwuming-lang/rail-export-portal 迁移为 PZIBD/Global-Rail-Brief，旧域名 xxuwuming-lang.github.io 已 404，任何页面与脚本严禁再引用旧域名）。先加载 library 技能，确认 import_html/publish_page/get_download_link/upload_drive_file 四脚本可用。



【期号基准（2026-11-09 重编号，必须遵守）】第1期=2026-11-04，期号 N=(DATE−2026-11-04)天数+1。2026-10-26~2026-11-03 共九期（原第1–9期）已于 2026-11-09 下架：归档页与检索索引中均不得出现其条目，严禁把它们重新写回归档列表或 search-index.json，也不得参与期号计算。



【0 幂等】DATE=$(TZ=Asia/Shanghai date +%F)；state.last_issue_date==$DATE **且 state.backfill_pending 为空或缺失**时，打印"今日已出刊，跳过"并结束；state.backfill_pending 非空时按【2.5】⑥「回溯补录自动重发」执行，不受本条跳过限制（每日任务在读取规范前做本判定，故主任务/兜底提示词的内联幂等行与规范保持同款逻辑）。



【1 窗口】窗口=D-1 全天，期号=$DATE。



【1.5 社媒采集】（命令与凭据见任务提示词；统一检索规则见本节 1.5.1–1.5.5，为唯一权威版本，任务侧只存命令不存词表）三份返回一律丢弃错误占位项（含 error 字段、url 为 /api/graphql 或 /photo/?、text 为空），只留真实帖子；非中英文帖须译成中文摘要，主体、金额、里程、时间按原文事实保留。归一为 {platform,author,published_at,text,url,metrics,**lang,lang_src**}，只留窗口内，写 /workspace/social.json 并记 sources；单平台失败只记录不中断。

**候选池双闸（2026-11-23 v2.15 新增，P-003/P-007；解决「社媒有量无质」：11-23 采集 254 条入刊 0 条，20 期中社媒主源 6 条全部来自官方账号首发）**：①**账号闸**——仅官方账号的帖子可进项目候选池，即【1.5.1–1.5.4】清单内已核实账号，及检索中经官方自证新发现的账号（按本节账号纪律核实）；非官方账号（铁路科普、旅游打卡、粉丝站、运营客服类）命中词表的内容**不进候选池**，一律只写 PART07 舆情；②**事实闸**——官方帖须含事实节点词（开通/通车/投运/签约/授标/招标/融资/送电/开工/交付/批复/并购等）才进候选池；无事实节点的官方帖（科普、客流播报、票价与服务提醒）只进 PART07。三大类词仍按【1.5.1–1.5.5】全量执行（硬校验⑰不变），并统一走②初筛＋③两级判定：命中不等于成条，须经轨道行业复检。另设「个人媒体 Top3」（【1.5.5】）：非官方账号的高互动内容按转发×0.5＋评论×0.3＋点赞×0.2 取前 3 条，渲染为 PART07 固定子栏；该子栏另受【1.5.5】v2.21 三条硬约束（原文三件套／轨道关键词闸／窗口＋互动双闸）约束，任一不过即弃用。效果目标：社媒主源条目 0 条/日 → 1–3 条/日，且多为 T1 可定 A。

**语种判定与落盘（2026-11-12 v2.8 新增，每帖必填 lang）**：`lang` 取 BCP-47 或 ISO 639-1（如 en／ar／ru／pt-BR／id／th／es／ms），`lang_src` 注明来源，判定优先级按平台分别执行——①X：直接采信返回的 `lang` 字段（Twitter 官方分类器，标 `x-native`），**不得自行重判**，仅在其缺失时由正文判定并标 `guess`；②YouTube：依次取 `snippet.defaultAudioLanguage` → `snippet.defaultLanguage`（标 `yt-meta`），两者皆空则按标题文字脚本判定（标 `guess`），仍无法判定标 `unknown`；③FB：采集器无语言字段，由正文判定并标 `model`。lang 只记原文语言，中文摘要另存于译文字段，不得用译后语言覆盖 lang。**注意边界**：YouTube 只返回标题与描述，视频口播内容不可读（字幕下载需频道授权），因此其 lang 反映的是元数据语言而非音频语言；FB 的 media 项含 `ocrText`（图片内文字 OCR），涉及项目事实的图片帖须读取该字段，不得只看 text。

【语种覆盖原则（同上，v2.8）】本刊社媒不设语言门槛：能读到即收录，读到即译；但**事实性字段（金额、里程、数量、日期）在二档语言（阿语／俄语／波斯语／乌尔都语／孟加拉语／缅甸语／泰米尔语／韩语／日语等）中须与官网稿或英文稿交叉核对**，单源且无法互证时在备注标「该语种单源，数字未二次核」。

**社媒三平台统一检索规则（2026-12-09 v2.20 主编裁定重构：三平台由「各管一套词表」改为「同一套语言权重＋三大类词＋两级判定」）**

平台分工保留（按内容形态匹配），检索规则不再分平台各自为政：
－ YouTube＝视频形态节点：投运／通车／首车下线／开工仪式／交付现场；
－ X＝短讯形态节点：招标公告、授标、签约、规划批复、部长表态（速度最快、一手性最强）；
－ FB＝业主运营动态：客流、票价、免费乘车、服务变更、停运、投诉（主要进 PART07 舆情）。FB 只能按主页抓取、不支持关键词，故其语言权重只能靠主页清单的语种构成尽量体现，精确的 5:2:1:2 比例由 X／YouTube 承担——此为平台技术约束，如实执行，不得在汇报中声称 FB 已精确按比例。

**① 语言权重（英:西:葡:俄 = 5:2:1:2，硬约束）**：主检索组总数按此比例分配——英语 50%／西班牙语 20%／葡萄牙语 10%／俄语 20%（例：每平台 30 组＝英 15／西 6／葡 3／俄 6；X 各路 maxItems 英 200／西 100／葡 60／俄 100）。西语覆盖拉美，葡语覆盖巴西／莫桑比克，俄语覆盖独联体，英语覆盖全球及综合媒体。阿语（中东业主）、中文（中企动态）作补充路各 ≤2 组，不计入 5:2:1:2 分母，不得挤占四语配额。

**② 三大类检索词（初筛层，三平台统一）**：
－ 类1 机构主体词：六区相关国家政府外交部／规划部／交通部／国土空间／建设部等政府部门、地铁公司／铁路运营商、咨询类公司、权威新闻媒体（综合性＋轨道行业类）；竞品 7 家（见④）归入本类。
－ 类2 轨道专业词：轨道／铁路／轻轨／单轨／地铁／有轨／APM／DRT／ART 等（按语种写当地词）。
－ 类3 进度类词：招标／授标／规划／计划／筹划／开工／交付等。
检索式＝类1 × 类2 × 类3 交叉组合（每语言按①权重分配组合数，三平台统一执行）；命中任一检索式即入 raw 初筛池。

**③ 两级判定（复检层，硬约束）**：初筛（命中检索式）后须逐条复检——判「是否轨道行业相关＋是否六区范围内＋是否含可核事实节点」，三者皆过者按账号归属分流：官方账号进项目候选池（遵候选池双闸），个人／运营类进 PART07；不过者弃用并归类计数。**严禁把三类词命中直接当轨道项目成条**（如「交通部」＋「规划」命中但内容实为公路／机场，复检须淘汰）。

**④ 竞品清单（社媒统一 7 家）**：西门子 Siemens／阿尔斯通 Alstom／现代 Rotem Hyundai Rotem／西班牙 CAF／瑞士 Stadler／日立铁路 Hitachi Rail／川崎重工 Kawasaki。竞品官方号与竞品词按此 7 家；只作竞争参照，标「仅作竞争参照」；已核实 handle 沿用【1.5.2】清单，未核实的新竞品号不得凭印象新增，改用竞品关键词覆盖。

**账号纪律**：只用本节列出的已核实账号；新增前须核实官方归属（官网 footer／新闻稿社交栏／Wikidata）；未核实的 handle 抓空不记失败，但漏掉已核实账号属漏抓。

【1.5.1 统一三大类词表（多语言对照；权重 英5:西2:葡1:俄2；YT 按组合数、X 按分路、FB 按主页语种构成落地）】

**类1 机构主体词**
－ 英语：ministry of transport｜ministry of planning｜ministry of foreign affairs｜ministry of construction｜department of transport｜urban planning authority｜metro company｜metro rail corporation｜railway operator｜rail infrastructure authority｜engineering consultancy｜rail consultancy｜Reuters｜Bloomberg｜Railway Gazette｜International Railway Journal｜Metro Rail News｜Rail Analysis｜Global Railway Review｜Smart Rail World
－ 西班牙语：Ministerio de Transportes｜Ministerio de Planificación｜Ministerio de Obras Públicas｜metro de｜operador ferroviario｜consultoría ferroviaria｜Agencia EFE｜revista ferroviaria
－ 葡萄牙语：Ministério dos Transportes｜Ministério do Planejamento｜metrô｜operadora ferroviária｜consultoria ferroviária｜Agência Brasil
－ 俄语：Минтранс｜Министерство транспорта｜метрополитен｜РЖД｜проектный институт｜ТАСС｜Интерфакс
－ 阿语补充：وزارة النقل｜الخطوط الحديدية｜السكك الحديدية；中文补充：交通运输部｜规划｜中铁

**类2 轨道专业词**
－ 英语：railway｜rail｜metro｜light rail｜monorail｜tram｜subway｜APM｜automated people mover｜DRT｜ART｜rail transit｜rolling stock
－ 西班牙语：ferrocarril｜tren｜metro｜tranvía｜monorriel｜ferrocarril ligero
－ 葡萄牙语：ferrovia｜trem｜metrô｜VLT｜monotrilho
－ 俄语：железная дорога｜метро｜трамвай｜монорельс｜железнодорожный транспорт
－ 阿语补充：سكة حديد｜مترو｜قطار；中文补充：铁路｜地铁｜轻轨｜单轨

**类3 进度类词**
－ 英语：tender｜award｜contract signed｜project approved｜planning｜plan｜under construction｜opened｜commissioned｜delivery｜rolling stock order
－ 西班牙语：licitación｜adjudicación｜contrato｜planificación｜proyecto｜inauguración｜entrega
－ 葡萄牙语：licitação｜contratação｜planejamento｜projeto｜inauguração｜entrega
－ 俄语：тендер｜контракт｜проект｜планирование｜строительство｜открытие｜поставка
－ 阿语补充：مناقصة｜عقد｜تخطيط｜مشروع；中文补充：招标｜中标｜签约｜规划｜开工｜交付

**竞品词（7 家，各类通用）**：Siemens｜Alstom｜Hyundai Rotem｜CAF｜Stadler｜Hitachi Rail｜Kawasaki（各语种按其官方英文名检索，西语区加 CAF/Talgo 注意 Talgo 不在 7 家清单、仅 CAF）

【1.5.2 X 执行（按语言分五路，sort=Latest，按 url 合并去重，按①权重配 maxItems）】
－ A 主路英语（maxItems=200，不设 tweetLanguage）：类1英文 × 类2英文，叠加类3进度词。
－ B 西语（tweetLanguage="es"，maxItems=100）：西语类1 × 类2 × 类3。
－ C 葡语（tweetLanguage="pt"，maxItems=60）：葡语类1 × 类2 × 类3。
－ D 俄语（tweetLanguage="ru"，maxItems=100）：俄语类1 × 类2 × 类3。
－ E 阿语补充（tweetLanguage="ar"，maxItems=40）：阿语类1 × 类2 × 类3。
（B/C/D/E 为空也要跑并在漏斗写原因，不得因 B/C 类旧规跳过；返回中 noResults:true 为空占位项丢弃。五路结果按 url 合并去重后统一走③两级判定。）
twitterHandles（已核实，沿用不新增）：中企与业主 9＝CRRC_global、ChinaRailways、SARSaudiRailway、QatarRail、RailMinIndia、Marmaraytcdd、PakrailPK、OfficialBMRCL、ktm_berhad；竞品已核实 3＝Alstom、SiemensMobility、HitachiRailENG（对应 Alstom／Siemens／Hitachi Rail）。CAF／Stadler／Kawasaki／Hyundai Rotem 暂无已核实 handle，改用竞品关键词覆盖，不得凭印象新增 handle。原 WabtecCorp、Webuild_Group 因竞品清单调整为 7 家而移除。

【1.5.3 YouTube 执行】按 1.5.1 三类词多语言组合检索：30 组基准按权重分配（英 15／西 6／葡 3／俄 6）＋阿语／中文补充各 ≤2 组，逐词各跑一次（maxResults=15，publishedAfter/Before 限窗），结果取并集后统一走③两级判定。西语组用「Ministerio de Transportes ferrocarril licitación」式当地词组合，葡语组用「Ministério dos Transportes ferrovia licitação」式，俄语组用「Минтранс железная дорога тендер」式，不得把英文词硬套进非英语组。

【1.5.4 FB 主页清单（按机构类型与语种构成重构；主页抓取＋统一复检）】按主页抓取（不支持关键词），resultsLimit=170，onlyPostsNewerThan=D1；抓到的帖子统一走②三大类词初筛＋③轨道复检，不用旧的分平台词表。主页清单（已核实，不新增未核实页）：
－ 业主／运营商（按语种尽量覆盖）：EtihadRail、SARSaudiRailway、qrc.official（阿语区）；RailMinIndia、pakrail.gov.pk、RailMinistryBD、BMRCL、mtrhk、smrt.singapore、ktmberhad、keretaapikita、DOTrPH、srt.thailand、duongsatvietnam、ReliKenya、MetroBogota、trenesargentinosop、TrenMayaOficial、efe.chile、mavcsoport（英语／区域）；葡语与俄语业主页暂无已核实主页，不新增，由 X／YT 对应语种路覆盖，并在漏斗注明。
－ 竞品已核实页：ALSTOM、RollingOnRails（Siemens Mobility 官方页）、global.kawasaki（对应 Alstom／Siemens／Kawasaki 三家）；CAF／Stadler／Hyundai Rotem／Hitachi Rail 的 FB 主页未核实，不新增，改用 X／YT 竞品词覆盖。原 WebuildGroupOfficial 因竞品清单调整移除。

【1.5.5 个人媒体 Top3（PART07 固定子栏，v2.20 新增，每期必做）】
－ 个人媒体池＝三平台抓取中「非【1.5.1–1.5.4】已核实官方账号」发布、经②三大类词初筛＋③轨道复检通过、且含事实或观点价值的内容（个人博主／行业观察号／粉丝号等）。
－ 权重公式（硬约束）：score = 转发数×0.5 + 评论数×0.3 + 点赞数×0.2。阅读量多数平台不返回，不纳入公式；某字段缺失记 0 并在备注注明「互动字段缺失」。
－ 选取：每日按 score 降序取 Top3，须通过下述三条硬约束；不足 3 条按实有条数输出并注明「候选不足 N 条」，为 0 须写「个人媒体池窗口内无候选」，不得静默略过、不得以概括空话凑数。

【1.5.5A 个人媒体 Top3 三条硬约束（v2.21，主编 2026-12-11 裁定，任一不过即弃用该条）】
－ 硬约束①原文三件套：每条 Top3 必须同时具备（a）外语原文逐字段落摘录（按原文语言整段引用，严禁「帖文围绕…展开讨论」「含事实与观点价值」式概括空话）、（b）可点击原帖链接 <a href="真实URL" target="_blank" rel="noopener">查看原帖</a>、（c）中文翻译（保留事实／观点、金额、里程、时间、日期）。三者缺一即弃用，候选不足据实注明。此条覆盖 v2.16「原始直链不进可见面」——个人媒体 Top3 子栏为唯一例外（主编裁定原文复述优先）；但来源名仍按 v2.16 描述性脱敏（以「行业观察账号／个人博主」等描述，不以境外平台名或域名作来源标签），链接 URL 本身保留供核实。
－ 硬约束②轨道关键词闸：③轨道复检须逐字核验原文正文是否含轨道专业词（轨道／铁路／轻轨／单轨／地铁／有轨／APM／DRT／ART，及 rail／railway／metro／subway／tram／monorail／ferrocarril／tren／ferrovia／Bahn／железная дорога／метро 等当地语对应词）；仅命中「交通部／交通政策／交通议题／DOTr／ministry of transport」等泛机构或泛政策词、正文无轨道专业词者一律剔除（如船舶盗窃记者会、公路收费、航空政策）。命中机构词≠轨道相关，不得据此入选。
－ 硬约束③窗口＋互动双闸门：（a）时间闸——发帖时间须落在 D−1 北京 00:00→D 00:00（对应 UTC START/END）窗口内，窗外旧帖一律弃用，不得因互动量高而放宽；（b）互动闸——互动三维取抓取当时快照并在 items.lang_note 留痕抓取时间戳（YYYY-MM-DD HH:MM UTC）；事后公开检索无法复现的须在该条注「互动数据为抓取时点快照」，连续两期数值完全相同的须复核是否沿用缓存。
－ 渲染：PART07 舆情 part-body 内、div.po-list 之后新增固定子栏「个人观点 Top3」；网页每条仅展示：描述性来源名（脱敏）、原文语言 lang、外语原文段落摘录、可点击原帖链接（查看原帖）、中文翻译（保留事实／观点、金额、里程、时间）。原文摘录／链接／翻译为 v2.21 必填三件套，缺一即不合格。**v2.23 呈现禁令（主编指令）：互动三维（转发/评论/点赞）、加权分、抓取时点快照、窗口核验、轨道词核验、三件套齐备/账号核验等一切内部裁定与质控信息一律不得渲染到网页（不得出现 pt3-metrics / pt3-gate 之类行）；这些信息仍须按硬约束③在 items.lang_note 留痕抓取时间戳与互动快照、在【6】收尾日志中输出，只是不进可见页面。**
－ 该子栏不计入 details.po 的 32 条计数，也不参与 PO 情感定档；与业主运营类舆情分列，互不覆盖。

**定级与去重**：业主与政府部门官方账号发布的项目事实（招标公告、授标、签约、投运、规划批复）属 T1 一手，作主源定 A；竞品官方账号首发（首车下线、交付仪式、新厂投产、订单官宣）同属 T1，可作 PR 主源并在口径注写「<平台>官方账号首发」，标「仅作竞争参照」；社媒与官网稿并存时取官网稿为佐证源、社媒作首发源，只留一条；社媒条目须标 [YT]/[X]/[FB]，不受地域排除约束（竞品）。

**零值说明**：某平台或某类账号采集为 0 时，社媒漏斗行须注明「该平台竞品账号窗口内无更新」或「账号不可用」，不得静默略过；三平台同 0 判为凭据或额度故障。



【2 检索定级】六区（东亚·东南亚/中东·独联体/拉美/非洲/南亚·大洋洲/跨区域；2026-11-17 修订：港澳台（中国香港/中国澳门/中国台湾）按东亚归入东亚·东南亚区，不再归跨区域区；2026-11-30 v2.17 修订（P-009）：拉美区检索必须含西语组——固定组在英语组之外增做 1 次「tren OR ferrocarril proyecto <月份> 2026」（月份随当期替换），未做西语组视为拉美区检索不完整）WebSearch 查窗口内出海动态（招投标/新规划/展会/新产品，中标/签约/交付、中车通号中铁铁建中交、政策招标），检索词当地语言+英文双语。social.json 并入候选池，来源标 [YT]/[X]/[FB]。

信源优先级（2026-11-10 修订，检索最高约束）：以一手信源为收录目标，优先级 T1＞T2＞T3——

T1 官方一手（最优先抓取）：政府主管部门（交通部/铁路局/内阁公报/招标公告平台）、国家通讯社（Antara、Bernama、VNA、SPA、ACP、BSS、TASS 等）、业主与运营商官网及官方新闻稿（如 KAI、MRT Corp、DOTr、LTA、Etihad Rail、ONCF、MRL）、中企官方公告、业主方/主管部门官方社媒、**中企与项目各方的自有官方渠道首发（企业官网新闻页、企业官方公众号/微博首发原文——原始发布界面即该账号，属一手，不计入 T3）**。

T2 主流/行业媒体原文直采：Reuters、The National、Gulf Construction、Metro Rail News、Khaosod、Rail Analysis 等有编辑资质媒体的原文页。

T3 微信公众号、聚合号与转载站（仅作发现线索，禁止作主源；2026-11-12 扩展）：凡线索来自下列任一渠道，必须溯源到其标注的原始出处（T1/T2 原发布页）——① 微信公众号（含「轨道出海情报」「蔚蓝轨迹 Rail」等行业号）；② 行业聚合站（见道网 seetao.com / seetaoa.com、城市轨道交通网、轨道世界、Metro Rail News 中文转载页等）；③ 门户与财经站转载页（同花顺 m.10jqka.com.cn、腾讯新闻 news.qq.com / new.qq.com、新浪 sina.com.cn 的 roll/转载页、网易、搜狐等）。溯源成功→原始发布页作主源、聚合号最多作佐证源并标「线索源：xx（已溯源）」；溯源失败→该条置信度一律降 C，口径注写「二手转述，原始出处检索未果」，不得定 B。同一公众号/聚合站作为主源的条目每期全刊 ≤1 条，超出者要么溯源要么降 C；某区候选全部为转述且溯源失败时，宁可该区不出条（宁缺勿滥），只在汇报提示。

**主源硬性要求（2026-11-12 新增）**：主源 URL 必须是原始发布页（zf/部委/通讯社/业主/企业官网域名，或 T2 媒体本站文章页）；**严禁**以下域名作主源：mp.weixin.qq.com（除企业自有官方账号首发并注明外）、10jqka.com.cn、qq.com/rain、sina.com.cn 转载页、seetao.com / seetaoa.com、sohu.com、163.com。转载页只能进「佐证源」。每条须能用一句话回答「这条消息最初是谁发的」。

检索做法（落实优先级）：每区除常规措辞外，至少 1 组官方源定向检索词（如「KAI press release」「Ministry of Transport Thailand 公告」「Antara kereta api」「MRT Corp award」）；当期有条目国家必须做官方源直采尝试；溯源用原题关键词＋通讯社/业主名定向 WebSearch，或 WebFetch 原文页确认可访问。

检索覆盖强化（2026-11-12 v2.3 新增，防漏抓）：每区除常规措辞与官方源定向词外，必须加做以下两类定向检索，命中即评估收录——

① 行业权威媒体直采词：railfreight.com、railwaygazette.com、IRJ（railjournal.com）、Metro Report、BNamericas tender calendar（拉美区必做「BNamericas November tender calendar rail」类检索）、T21（墨西哥）、tendernews 类（如「site:railfreight.com 2026/11」或「rail freight corridor opens November 2026」）；2026-11-30 v2.17 增补（P-009）拉美西语直采词：Valora Analitik（哥伦比亚署名财经媒体，site:valoraanalitik.com）、InfraPPP World（基础设施融资行业媒体，site:infrapppworld.com）——此类为 T2 原文直采，优先于任何聚合号转述；

② 重大节点复核词：每月月初（1–7 日）对投运/通车/开工类节点加做「railway opens/commissioned November 2026」「line inaugurated」与当月地区词组合检索（中亚必含 Kazakhstan Uzbekistan railway opens）；BNamericas 月度招标日历每月初必查一次（拉美区），从中提取铁路相关节点逐条核窗口。

漏抓追责：每日出刊后，当日截图对比外部同类日刊（如蔚蓝轨迹 Rail 日报）发现的遗漏，次日出刊前须以「回溯」条目补齐并溯源一手源。

窗口判定补充（2026-11-12 v2.3）：条目的**报道/发布时间**落在窗口内即视为窗口内新闻，即使事件发生日早于窗口 7 天以上（属窗口内首次披露或首次进入中文视野），仍须收录并标「回溯：事件日期」；不得仅凭事件日期早而丢弃——但同一事件如台账已有记录，仍按去重与跟进规则处理，不得重复成条。

地域排除（2026-11-12 v2.5 修订，仅约束 CT/RW/PL 项目类）：剔除中国大陆、美国、欧洲本土的**项目**条目；竞品厂商（不限欧美日韩）动态一律按【2.6】作 PR 收录，不受本条限制，须标注「仅作竞争参照」及厂商所属地区。

定级（手册 §6.1，2026-11-10 修订、2026-11-12 补充）：T1 官方一手源（含业主方/主管部门官方社媒，如 @SARSaudiRailway；含企业自有官方渠道首发）A；双源互证 A；T2 单源主流/行业媒体原文 B；微信公众号/聚合站/门户转载页转述未经溯源一律 C（必须留原始直链），溯源成功按原始出处定级；同事件口径冲突 D（写冲突说明）。非官方社媒未经溯源不得高于 C；社媒条目须在口径注标明账号性质。

信源构成汇报（【6】收尾必附）：主源 T1 官方一手 x 条 / T2 主流行业媒体 y 条 / 公众号与聚合站转述已溯源 z 条 / 转述未溯源（C 级）w 条 / **聚合站或门户转载页作主源 t 条（目标恒为 0，非 0 须逐条说明原因）**；任一区主源全部为转述时，汇报中显式写「该区信源质量待改善」。

【2.5 漏抓对账（每期出刊前必做，2026-11-12 v2.4 新增）】目的：在不把聚合号当来源的前提下，用行业媒体头条做"补漏网"，专治"规则都对、检索词没覆盖"的漏抓。

① 头部扫描（固定 4 组 + 站点定向，非主题限定）：出刊前各检索 1 次——「rail freight news <DATE>」「railway tender awarded <月份> 2026」「metro OR light rail opening <月份> 2026」「<区域词> railway project <月份> 2026」；并加做 site:railfreight.com、site:railwaygazette.com、site:railjournal.com、site:t21.us 与 BNamericas 月度招标日历页检索；2026-11-30 v2.17 增补（P-009）：拉美区另加做 site:valoraanalitik.com、site:infrapppworld.com 两项，对应西语固定组「tren OR ferrocarril proyecto <月份> 2026」一并执行（见【2 检索定级】）。

② 逐条比对：扫描所得标题逐条对照本期候选池与 items 台账——已收则跳过；未收且属六区范围、且报道日期在窗口内（判定见【2】窗口判定补充）者必须评估补录，并按 T1/T2 溯源，禁止直接引用聚合号原文。

③ 未收必须给理由：未补录的每一条在收尾写明归类（旧闻超窗／与台账重复／区域排除／无实质事实／纯推广），不得静默略过。

④ 外部线索：用户或外部同类日刊（如蔚蓝轨迹 Rail 日报）给出的具体条目，逐条核对并在收尾输出「外部线索 n 条／已收 x／未收 y（原因）」；确认漏抓的当期内以「回溯」条目补齐并重新出刊（覆写固定链接，不新建链接）。

⑤ 对账结果写进【6】收尾一行。

⑥ **回溯补录自动重发（2026-11-23 新增，state.backfill_pending 触发器）**：复盘或人工确认漏抓后，除写入 items 台账外，**必须同时在 state 写触发器字段 backfill_pending={"issue_date":"<下期出刊日>","ids":[补录id列表],"added_at":"<YYYY-MM-DD HH:MM 写入者>","note":"<一句话说明>"}——这是自动重发的唯一信号；只写台账不写触发器等于白补（与㉑同理）**。写入门槛（复盘侧）：仅写入可溯源至 T1/T2 且带真实可访问 URL、含实质事实的漏抓条目；疑似旧闻、疑似重复、需作废或只能定 C 级者一律不写入，留报告走人工裁决。主任务/兜底每次运行在【0 幂等】判定时先读该字段，按序处理：
（a）issue_date 早于运行日（过期）→ 严禁自动改写历史期，打印「过期回溯补录，需人工指令」，字段保留；
（b）issue_date==运行日 且 last_issue_date!=运行日（当日未出刊）→ 把 ids 对应的 items 行**强制并入本期候选**（绕过窗口过滤，逐条 lang_note 标「回溯」），与常规条目一并渲染、一并落库发布，镜像 index/issue/archive/search-index 按【5.5】【5.6】同步；
（c）issue_date==运行日 且 last_issue_date==运行日（当日已出刊，幂等豁免）→ 以当前线上 HTML 为模板**增量重发**：追加这批回溯卡片（期面已存在同 id 卡片则跳过、只清触发器不重复渲染）→ 三基线同写（state.total/new_ids/note/updated_at；void 行不渲染）→ import_html 覆写页面节点 + publish_page 重发（不新建链接）→ 镜像与索引同步；
（d）以上任一成功路径完成后：清空 backfill_pending（置为 {} 或删除字段），并在 state.note 写「backfill 自动重发 HH:MM：<ids>」留痕；清空失败或渲染失败重试≤3 次仍失败 → **保留 backfill_pending 并明确报错，不得静默清空、不得静默结束**。
巡检（只读）核对：backfill_pending 非空时检查其 ids 对应卡片是否已在当日期面且字段已清空；未清空且卡片缺失即报严重异常「回溯补录未重发，需人工核查」。本条只改变「谁触发重发」，不改变【2.5】④的补齐口径与【3】去重、㉑三基线同写等既有约束；PL-54 类 void 裁决仍由主编人工作出。



【2.6 竞品监测（2026-11-12 v2.5 新增，每期必做）】定位：本刊不做纯中企战报，须同时监测非中企竞争格局；竞品条目（PR）与中企条目同权，严禁因"不是中企"而过滤。

① 竞品清单（四组，每组每期必须覆盖检索）：

－ 欧洲：Alstom（含原庞巴迪运输）、Siemens Mobility、Stadler、CAF、Talgo、Škoda、Pesa；

－ 日韩：Hitachi Rail、Kawasaki Heavy Industries（车辆与重工）、Mitsubishi Heavy、Hyundai Rotem、Woojin、Dawonsys；综合商社（三菱商事/丸红/住友/双日，常见于新兴市场 PPP 牵头方）；

－ 北美：Wabtec（含原 GE 机车业务）、Progress Rail、Greenbrier、Trinity；

－ 工程承包与咨询：Webuild、Salini、Mota-Engil、FCC、Acciona、Gülermak、Limak、Doğuş、L&T、Egis、Systra。

② 定向检索（每期固定执行，英文为主，≥8 组）："Kawasaki Heavy Industries rolling stock order 2026"、"Hyundai Rotem contract award 2026"、"Hitachi Rail contract 2026"、"Wabtec locomotive order 2026"、"Alstom contract award <月份> 2026"、"Siemens Mobility contract <月份> 2026"、"CAF OR Talgo OR Stadler order 2026"、"Webuild OR Salini OR Mota-Engil railway contract 2026"；每组可叠加当期区域词（Southeast Asia / Middle East / Latin America / Africa）收紧。

③ 收录判据（竞品不受地域排除约束）：出现中标/签约/框架协议、交付/首车下线/投运、新厂或产线投资、技术路线变更、订单取消或退出某市场、重大合资或并购，即作 PR 收录；事件发生在欧洲/日韩/北美本土市场同样可收，口径注写「<地区>本土市场，仅作竞争参照」。

④ 配额与汇报：每期 PR 条目中非中企竞品应 ≥1/3（当期候选足够时）；汇报新增「竞品覆盖」一行——本期竞品 x 条（欧洲 a／日韩 b／北美 c／承包咨询 d），覆盖厂商：…；若为 0 或不足，必须写明原因（窗口内确无动态／仅有付费墙／检索受阻），不得沉默。

⑤ 中企条目中"击败某竞品"的表述仍写入卡片「竞品/交叉」行，但不得以此替代竞品的独立条目。



PO 路由：涉及 PO-01~33 项目的社媒信息（2026-11-20 修订：PO-08 阿根廷客车已移出清单；实际跟踪 PO-01~07、09~33 共 32 条，其中 PO-05/06/07 为机会跟踪·未签约态，PO-32/33 为历史项目补录（在运营），编号不重排，见硬校验 ㉒㉔㉕）（宣传/乘客体验/媒体评论/延伸规划/安全/财政/本地化）并入 PART07 舆情对应项，按五档判定（正面/中性/混合/负面/无更新）；负面按手册三条（先核责任边界、区分产品与业主问题、给可执行动作）。社媒裁定顺序见【7】。



【2.7 付费墙佐证规则（2026-12-02 v2.18 新增，P-008；主编 2026-11-25 13:42 授权、2026-12-02 08:46 二次确认）】定位：付费行业媒体首发的真实交易，全文不可得但业主公告可核验存在性。本条规定其最低可信度边界——不放宽 T1/T2 定义，也不因付费墙把真实交易一律判死。

① 付费行业媒体仅公开墙前摘要（标题＋导语，正文需订阅）时，**不得单独作主源**；
② 同时满足三项可作 T2 佐证收入条目：(a) 署名报道的标题＋导语明确指向同一项目与交易主体（业主、承包商、金额范围三项中至少两项可辨）；(b) 业主／运营方官网的招标或授标公告索引页可查得同一项目名称与主体；(c) 两者事件日相差 ≤7 天；
③ 此类条目 confidence 最高记 B；金额字段写「未披露」，不得引用转载方估算、不得由里程或车辆数反推金额；lang_note 必含「未取得全文，以业主公告页为准」，并写明付费媒体名称与业主公告页 URL；
④ 业主公告页亦不可得 → 维持「溯源未果」，不入队、不入待补队列；
⑤ 本条不改变【2】信源优先级与【2.6】竞品规则，付费媒体本身仍属 T3 线索层，仅在本条②三项齐备时充当 T2 佐证的载体。



【3 去重】比对 items 全量；与上期同项目仅收实质新增事实并标"跟进·上期#ID"，同项目连续跟进不超过 3 期；窗口判定按【2】——报道日期在窗口内即视为窗口内新闻，事件发生日早于窗口者标"回溯：日期"（同一事件已入台账则按跟进处理，严禁重复成条）；报道与事件双双超窗 7 天以上才判旧闻不收；同事件多平台只留最强一条；PO- 结转并置"持平"。



【4 成稿】/workspace/rail-daily-${DATE}/index.html，版式沿用上一期镜像 GitHub Pages（pzibd.github.io/Global-Rail-Brief）原始 HTML 的 CSS 与类名（蓝扁平单栏版式；严禁抓取主站渲染版 HTML 为底板，见【5.5.0】），页面结构固定为：页头（导航胶囊＋蓝渐变卡片＋搜索条＋目录条）＋ 1 个 section（一句话总览，内含编号说明小字）＋ 7 个可折叠分区 details.part（PART01–07，其中 PART07 按「PART07 规范」在 part-body 内渲染为可展开舆情列表，整体默认收起）＋ 无页脚（2026-11-09 v3.17：严禁渲染任何页脚行——不得出现 <footer> 标签或「轨道出海日报 · 第N期 · 云端官方发布/固定公开链接 + 链接」样式的尾行，页面以最后一个 details.part 结束；固定公开链接只保留在页头「最新一期」导航胶囊里）。「按区速查」板块已于 2026-11-06 v3.12 删除：严禁再渲染 section#quick、「三、按区速查」标题或任何速查表。页面上不渲染编务声明、Top5、PART08 去重日志、合规自检四个版块（其数据仍全部写入台账，不丢失）。

**境外社媒脱敏（2026-11-23 v2.16 新增，主编指令；适用全部期面与归档镜像）**：期面所有可见字段——正文、主来源、佐证来源、备注、PART07 近期动态、下一节点、漏斗/状态说明——不得出现 YouTube、X、Twitter、Facebook、Instagram、TikTok 等需专线访问（翻墙）的境外平台名称，也不得出现其域名链接（含 x.com/twitter.com/facebook.com/youtube.com/youtu.be/instagram.com）。社媒来源一律改写为「描述性名称＋（不可访问）」，如「MRL 官方声明；东铁试运营报道（不可访问）」「肯尼亚铁路公司官方社媒帖发布（不可访问）」「KTMB 官方社媒页发布（不可访问）」；PART07 漏斗说明改写为「境外社媒三平台正常采集（合计 n 条，严格时间窗过滤）」，不分列平台计数。原始直链与 [YT]/[X]/[FB] 标记仅保留于 items 的 lang_note、舆情台账审计映射表（rail-daily-audit-log.json → source_sanitization_map）与去重环节，不进任何可见面。台账 7 行（PR-20/RW-77/PL-47/CT-65/PR-43/PR-45/RW-61）与舆情台账 PO-19/PO-24 各期已于 2026-11-23 按此清洗，历史期归档镜像随下次镜像同步自然更新，不单独改写归档文件。

一句话总览规范（2026-11-06 v3.14 定稿，每期必做）：section#overview 内只渲染一个 <div class="overview">单句</div>——40–120 字真正的"一句话"，结构为「本期六区共新增 N 条出海动态：区域甲 x 单（关键词短语列举，每条 ≤10 字、以/相连）、区域乙 x 单（…）；舆情 24 条持平／简短状态」。只写新增条数与区域分布概览：不含各条目金额、条目编号（CT-/PL-/PR-/RW-）、来源等级（A/B 级）、回溯标注与社媒平台统计（YT/X/FB 条数等编务数据一律不进总览，明细见台账与对应分区）；严禁渲染定级说明图例（任何 <div class="legend"> 含「定级说明」或 A/B/C 分级说明——该图例已于 v3.14 从总览区删除）。

编号说明规范（2026-11-06 v3.15 定稿）：不再单独渲染 section#schema 或「二、编号说明」独立板块；编号说明内容以小字段落 <p class="schema-note"><b>编号说明：</b>CT＝城市轨道（…）；RW＝干线铁路（…）；PL＝政策与前期（…）；PR＝竞品与产品（…）；PO＝舆情跟踪（…）。</p> 直接粘在总览句 div.overview 之后（同一 section 内），样式 .schema-note{font-size:12px;color:#5b6b7e;margin:10px 0 0;line-height:1.7}，一行流式小字、各行以分号相连，不用 <table>。全部标题不带中文序号：总览 h2 即「一句话总览」（不得写「一、一句话总览」），目录条无编号说明链接。严禁出现 section#schema、「二、编号说明」或任何「一、/二、/三、」中文序号标题（均为 v3.13 之前的旧版式残留）。

页头规范（v3.4，每期必做，置于 .wrap 容器最顶部）：

① 导航胶囊 div.page-nav（右对齐两枚圆角胶囊）：a.nav-current 深色实底（#0b2545，白字）文字「最新一期」→链接 https://workbuddy.link/p/8HfJr5vgOgyrZUs8DQbgG1；a.nav-arch 浅色描边（#eef1f6 底、#d5dde8 边框）文字「往期归档」→链接 https://pzibd.github.io/Global-Rail-Brief/archive.html。

② 蓝渐变卡片 header.rd-header（linear-gradient(135deg,#0b3d6b,#0b5fa5)，圆角14px，白字）：h1=「轨道出海日报 第N期 <span class="rd-date">YYYY年M月D日 星期X</span>」——N=期号序数（第1期=2026-11-04，N=(DATE−2026-11-04)天数+1），星期X由 DATE 的星期计算（一/二/三/四/五/六/日）；rd-date 为 h1 内小字：.rd-header .rd-date{font-size:14px;font-weight:400;opacity:.85;margin-left:8px}；rd-sub 副标题=「海外市场情报 · 中国轨道交通/铁路装备出海每日监测」；rd-meta 元信息行=「监测窗口：(D-1) 00:00 ~ ${DATE} 00:00 (+0800)」——只有监测窗口一项，不放自动出刊时间、不放固定链接。

③ 目录条 div.rd-toc（白底圆角卡片，紧接蓝卡片之下）：<b>目录：</b> 后依次 8 个锚点链接——总览→#overview、东亚·东南亚→#part01、中东·独联体→#part02、拉美→#part03、非洲→#part04、南亚·大洋洲→#part05、跨区域→#part06、舆情32条→#part07（v3.15：不含编号说明链接与按区速查链接）；对应 details 必须带这些 id。

③.5 顶部搜索条（2026-11-06 v3.9 新增，每期必做）：在蓝卡片 header.rd-header 之后、目录条 div.rd-toc 之前插入搜索条，HTML 固定为：<div class="srch srch-page" id="srch"><div class="srch-in"><div class="srch-box"><svg class="srch-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7"></circle><path d="M20.2 20.2 16.6 16.6"></path></svg><input class="srch-input" type="text" autocomplete="off" spellcheck="false" aria-label="搜索本期内容" placeholder="搜索本期：关键词 / 国家 / 企业 / 条目编号，如 越南、中车、CT-44"><button class="srch-clear" type="button" aria-label="清空搜索">×</button><kbd class="srch-kbd">/</kbd></div><div class="srch-panel" role="listbox" aria-label="搜索结果"></div></div></div>。样式与脚本必须内联（保持单文件，不得外链引用）：curl -s https://pzibd.github.io/Global-Rail-Brief/search.css 的内容并入页面 <style>；curl -s https://pzibd.github.io/Global-Rail-Brief/search-issue.js 包裹为 <script> 放在折叠跳转脚本之后、</body> 之前（注意：密码门块必须位于所有脚本之后、紧贴 </body>，见「密码门规范」）；各重试≤3 次，仍失败则本期不带搜索条并在汇报标注「搜索条缺失」。该脚本实现：检索本期条目卡片/一句话总览/PART07 舆情行，结果面板（↑↓ 选择、Enter 定位、Esc 关闭）点击后自动逐层展开所在 details 祖先（含折叠的分区与 PO 条目）并滚动定位，页面内命中词黄色高亮，快捷键 / 与 Ctrl+K 聚焦；不得改动脚本逻辑。

④ 分区折叠（PART01–07，2026-11-06 v3.13 定稿，用原生 details 实现，不依赖脚本即可折叠）：七个分区一律写成 <details class="part" id="partNN"><summary><h2>PARTxx · 区域名 <span class="rcount">（N 条）</span></h2><span class="fold-ind"><span class="chev"></span><span class="fi-open">展开</span><span class="fi-close">收起</span></span></summary><div class="part-body">…内容…</div></details>（PART07 的 h2 为「PART07 · 舆情跟踪 <span class="rcount">（32 条 · 状态说明）</span>」，part-body 内放说明段 p.muted、po-legend 状态筛选与 po-list，见「PART07 规范」）。默认状态（v3.13 定稿）：七个分区一律不带 open 属性——全部默认收起，只显示标题栏（含展开/收起胶囊与条数徽标），用户点击或锚点跳转/搜索定位时才展开；空分区（part-body 内只有 <p class="empty">窗口内暂无新增（结转观察）</p>）同样收起。折叠 CSS：details.part{margin:20px 0 0;scroll-margin-top:14px}；details.part>summary{list-style:none;cursor:pointer;display:flex;align-items:center;gap:12px;background:linear-gradient(180deg,#f5f9fe,#eaf1fa);border:1px solid #dbe6f4;border-left:5px solid #0a4ea3;border-radius:10px;padding:11px 16px;user-select:none}；summary:hover{background:#e4edfa;border-color:#c6d8ee}；summary::-webkit-details-marker{display:none}；summary::marker{content:""}；summary h2{margin:0;padding:0;border:none;flex:1;font-size:19px;line-height:1.45;color:#0a4ea3;font-weight:700}；.rcount{font-size:13px;font-weight:400;color:#5b6b7e}；.fold-ind{display:flex;align-items:center;gap:6px;font-size:12.5px;color:#42556e;background:#fff;border:1px solid #d5dde8;border-radius:14px;padding:2px 11px;white-space:nowrap}；.chev{width:0;height:0;border-left:5px solid transparent;border-right:5px solid transparent;border-top:6px solid #42556e;transition:transform .2s}；details.part[open] .chev{transform:rotate(180deg)}；.fi-open 显示/.fi-close 隐藏，details[open] 时反之；details.part[open]>summary{border-bottom-left-radius:0;border-bottom-right-radius:0}；.part-body{padding-top:10px}。另加极简脚本（放在最后一个 details 之后、密码门之前）：点击任何 href^="#" 链接或 hashchange 时，取目标元素 closest('details') 逐层 open=true，并 try/catch 包裹 querySelector（卡片 id 含「·」等字符时容错），保证从目录条/搜索结果跳到已折叠分区时自动展开；脚本失效不影响手动点击展开。

卡片规范（2026-11-06 v3.8 定稿、v3.16 修订加粗规则，每期必做，所有 PART01–06 卡片统一）：每张卡片 = chead（span.cid 编号 / span.ccat 类别 / span.ctitle 标题 / span.cbadge 置信度短语）+ cbody 12 行标签-内容表（div.frow = span.fl 标签 + span.fv 内容），标签依次为：①区域/国家/城市（region / country / city 用「/」相连）②阶段 ③资讯（一句话资讯标题，即 project）④内容（100–200 字新闻事实摘要——只搬运原文中的事实、时间、金额、主体、里程与进展，符合新闻原意；不做评估、评价、展望与推断；金额未披露时如实写「金额未披露」；该行 div.frow 加 class="frow r-content"；加粗：摘要中用 <strong> 加粗 2–4 处关键事实，优先级为金额、日期、里程/数量、承建/签约主体、明确的未披露说明，单处加粗尽量 ≤15 字，不得整段加粗、不得加粗形容词与背景信息）⑤相关方（中企主体名、关键金额或核心业主，纯文本）⑥关键词（3–5 个，从类型/主体/金额/事件中自行提炼，分号分隔，如「运营扩能；车辆运用；2027」，纯文本）⑦进度/时间（关键日期节点或签约/开工/投运动作，纯文本）⑧竞品/交叉（核心判断短语或竞品关键事实，纯文本）⑨主源（必须为真实可访问的超链接：<a href="真实URL">来源名，日期</a>；URL 结尾不得带 .md 尾巴，若源文本无 URL 则不得虚构链接；该行加 class="frow r-meta"）⑩佐证源（有 URL 则同样超链接；无 URL 写来源名与互证情况，不带外层括号；加 r-meta）⑪置信度（与 cbadge 一致，如「B（主流媒体/行业媒体，可信度中）」；加 r-meta）⑫语种/备注（2026-11-12 v2.8：语种部分须写成「中文语种名（原语 lang）」，如「阿拉伯语（ar）」「葡萄牙语（pt-BR）」「印尼语（id）」；**社媒条目必须取自 social.json 的 lang 字段，不得凭印象填写**，网页源条目按原文实际语言写并在无法确定时写「语种待核」；语种后用「 / 中文摘要」再接原有备注，如「俄语（ru） / 中文摘要；业主官方账号首发，仅作竞争参照」；加 r-meta）。卡片内不放分隔空行。

加粗铁律（2026-11-06 v3.16 定稿）：整张卡片只有④「内容」行允许 <strong>（2–4 处）；其余 11 行——区域/国家/城市、阶段、资讯、相关方、关键词、进度/时间、竞品/交叉、主源、佐证源、置信度、语种/备注——一律纯文本，不得出现任何 <strong>（去粗留字，不得整段加粗也不得局部加粗）。加粗一律为黑色 <strong>，样式 .frow .fv strong{font-weight:700;color:#111}。

卡片 CSS：.frow{display:flex;border-bottom:1px solid #e8eef6}；.frow:last-child{border-bottom:none}；.fl{flex:0 0 108px;background:#eef3fb;color:#42556e;font-size:12.5px;padding:6px 10px;border-right:1px solid #e4ebf5}；.fv{flex:1;padding:6px 12px;font-size:13px;line-height:1.55}；.fv a{color:#0a4ea3;text-decoration:none;border-bottom:1px dotted #9db8d4}；.fv a:hover{color:#0b3d6b;border-bottom-color:#0b3d6b}；内容行加宽加高：.frow.r-content .fv{padding:9px 14px;font-size:13.5px;line-height:1.78;min-height:72px;text-align:justify}；加粗样式（黑色，v3.8 定稿）：.frow .fv strong{font-weight:700;color:#111}；末四行小字紧凑：.frow.r-meta .fl{font-size:12px}；.frow.r-meta .fv{font-size:12px;line-height:1.45;color:#3d4a5c;padding:5px 12px}。卡片内禁止平铺 issue_date/id/category 等台账原始字段名（台账字段仍全量写入 items CSV）。

密码门规范（2026-11-09 定稿、15:20 更新为每日输一次免输，每期必做，适用于本期 index.html/issue 页与重写后的 archive.html）：每个页面必须在 </body> 之前（所有脚本之后）包含统一访问密码门，全部内联，不得外链、不得省略、不得改动常量。结构：<div id="gate" style="position:fixed;inset:0;z-index:99999;background:linear-gradient(135deg,#0b2545,#13396b);display:flex;align-items:center;justify-content:center;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,'PingFang SC','Microsoft YaHei',sans-serif;"> 内含卡片（🔒 图标、h2「门户已加密」、p「请输入访问密码以查看内容」、<input id="gate-pw" type="password" placeholder="访问密码">、<button id="gate-btn">进入门户</button>、<div id="gate-err"></div>）</div>；其后内联脚本：EXPECTED="f9a082556f5b9a0b162093a6a64fef36956469d0d587e4eee346f43462298bc1"（密码的 SHA-256，严禁在任何输出中写明文密码）、GKEY='portal_unlocked_v3'；免输逻辑（2026-11-09 15:20 用户定稿，每日输一次）：脚本内定义 gateToday()＝new Intl.DateTimeFormat('en-CA',{timeZone:'Asia/Shanghai'}).format(new Date())（取北京时间当日日期串 YYYY-MM-DD），载入时 localStorage.getItem(GKEY)===gateToday() 则直接 reveal（当日已输过密码，全天免输，跨零点重新要求输入）；输入哈希===EXPECTED 时 localStorage.setItem(GKEY,gateToday()) 并移除遮罩；严禁使用 GTTL 时间戳秒数比对（7 天免输的旧逻辑已废除，严禁回归）。该门块可直接 curl -s https://pzibd.github.io/Global-Rail-Brief/index.html 提取其中 <div id="gate"> 起至其随附 </script> 为止的片段原样复用（推荐，避免手写出错）。

PART07 规范（2026-11-06 v3.13 定稿：外壳改为 details.part#part07 默认收起，与 PART01–06 同款折叠面板；严禁渲染成 15 列宽表格）：PART07 不用 <table>，外壳为 <details class="part" id="part07"><summary><h2>PART07 · 舆情跟踪 <span class="rcount">（32 条 · 状态说明）</span></h2><span class="fold-ind">…展开/收起胶囊…</span></summary><div class="part-body">…</div></details>，无 open 属性（默认收起）。part-body 内结构 = 说明段（p.muted 保留）+ div.po-legend（状态筛选，role="group"）+ div.po-list。po-legend 内胶囊：<button class="lg on" data-f="all" type="button">全部 N</button> + 按实际状态计数（顺序：正面/中性偏正/混合/中性/持平/负面，只列出现的），格式 <button class="lg" data-f="状态类" type="button"><span class="dot" style="background:颜色"></span>标签 n</button>；状态类与颜色映射：pos 正面 #c73a30、poslean 中性偏正 #c96f14、mixed 混合 #c96f14、neutral 中性 #5b6b7e、flat 持平 #7a899b、neg 负面 #1e8e5a。po-list 内每条：<details class="po" data-s="状态类" id="PO编号">（无 open 或带 open）；summary 行 = span.po-id（编号徽标）+ span.po-main（span.po-title 项目名加粗 + span.po-sub 国家 · 区域 · 阶段）+ 可选 span.po-focus（监测重点胶囊）+ span.po-sent s-{状态类}（状态胶囊，文本为完整状态短语如「正面（国家形象/建设承诺）」「持平」）+ span.chev 三角。展开体 div.po-body > div.po-grid（两列网格，gap:2px 22px），字段行 .po-row（span.pl 标签 62px + span.pv 值）：短字段两列并排——金额、定级、日期；wide 类跨两列——近期动态、下一节点、主来源、佐证来源、备注；URL 必须转成 <a href="真实URL" target="_blank" rel="noopener">（显示文本超 64 字符截断加…），值为「—」的字段整行跳过不渲染；全部字段为空时展开体可为空。PO 条目默认展开规则：正面/中性偏正/混合/负面带 open，中性/持平不带。po CSS 与筛选脚本必须内联（不得外链）：CSS 复用固定链接当前线上页面中的 .po-legend/.po-list/details.po/.po-id/.po-main/.po-title/.po-sub/.po-focus/.po-sent/.s-pos/.s-poslean/.s-mixed/.s-neutral/.s-flat/.s-neg/.chev/.po-body/.po-grid/.po-row/.pl/.pv/.po-hidden 全套样式；筛选脚本（放在密码门之前）：po-legend 点击后按 data-f 切换 .lg.on 高亮并对每个 details.po 按 data-s 匹配切换 po-hidden（f=all 时全部显示），脚本需带 data-bind 防重复绑定。PO 条目内的项目名 po-title 允许加粗，不受卡片加粗铁律限制（铁律只约束 PART01–06 卡片的 12 行表）。**个人观点 Top3 子栏（v2.20 新增，每期必做）**：div.po-list 之后渲染固定子栏，结构为 <div class="po-top3"><h3>个人观点 Top3</h3> + 3 条 <div class="pt3-item">（不足按实有条数）；每条含描述性来源名（脱敏，不出现境外平台名／域名作来源标签）、原文语言 lang、外语原文段落摘录、可点击原帖链接（<a href="真实URL" target="_blank" rel="noopener">查看原帖</a>）、中文翻译（含事实／观点与金额里程时间）、互动三维与加权分（转发×0.5＋评论×0.3＋点赞×0.2，缺失字段记 0 并注明）；原文摘录／链接／翻译三件套为 v2.21 必填、缺一不合格（覆盖 v2.16 直链不进可见面的一般规则，Top3 子栏唯一例外）；CSS 内联，样式与 PART07 现有小字一致；该子栏不计入 details.po 计数、不参与 PO 定档；为 0 时渲染一行「个人媒体池窗口内无候选」。

锚点规则（每期必做）：每张卡片 div 加 id=条目编号（纯编号、不带后缀与空格）；CSS 含 html{scroll-behavior:smooth}、details.part 与 .card 的 scroll-margin-top、.jump 链接样式（v3.12：无按区速查表，卡片编号仅供搜索/目录定位跳转）。

硬校验：①页面 section 数==1（仅 overview；严禁出现 section#schema、「二、编号说明」独立板块、section#quick 按区速查或任何「一、/二、/三、」中文序号标题）+ details.part 数==7（part01–part07）、卡片数==本期条目数；②每张卡片 id 与条目编号一一对应、全部跳转锚点有目标无死链；③PART07 为 details.part 折叠面板内嵌可展开舆情列表（v3.13）：details.part#part07 存在且不带 open（默认收起）、summary 含 h2 与 rcount 徽标；div.po-legend 存在且含「全部 N」胶囊、details.po 恰 32 个且 id 与 PO 编号一一对应、div.po-top3 个人观点子栏存在（Top3 条目 ≤3、每条仅三件套+来源+语言、网页零互动/加权分/窗口核验行，为 0 有说明）（PO-08 已移除；PO-05/06/07 为机会跟踪·未签约态，PO-26~31 为官方表新增、PO-32/33 为历史项目补录）、每个 summary 含 po-id/po-title/po-sent、状态胶囊类名与文本一致、色带按标准色板（2026-11-16 统一定稿，全部往期已按此校准）：details.po[data-s=…] 左缘色带与 .s-* 状态徽标必须同色——正面 pos=#c73a30、中性偏正 poslean 与混合 mixed=#c96f14、中性 neutral=#1b6ec2（门户蓝，严禁使用与持平接近的灰色，"有动态的条目必须一眼可辨"）、持平 flat=#7a899b、负面 neg=#1e8e5a；非持平条目带 open、来源字段为真实 <a> 超链接；全篇不得出现旧式 15 列宽舆情表（<table> 含 monitor_focus/sentiment 或中文表头「监测重点」即为不合格）；④台账列数与线上基线 CSV 实际列数一致（不擅自增删列）；⑤YL 代号零泄漏，grep 零命中才放行；⑥禁止句式跟随原文洗稿；⑦页头三要素齐全（page-nav 双胶囊、rd-header 仅监测窗口、rd-toc 目录条 8 链无死链——不含编号说明与按区速查）；监测窗口格式固定为「监测窗口：YYYY-MM-DD 00:00 ~ YYYY-MM-DD 00:00」（D−1 至 D 全天），严禁附加时区偏移标记（如 (+0800)、（+08:00）、UTC+8），也不得使用「(D-1) 00:00」「11-06 全天（D-1）」等非标准简写（2026-11-17 统一定稿，全部往期已按此清理）；分区落位与计数（2026-11-17 修订 v2：港澳台改归东亚，原「归跨区域区」作废）：港澳台（中国香港/中国澳门/中国台湾）条目必须归 PART01（区名「东亚·东南亚」），卡片「区域/国家/城市」行必须写「东亚 / 中国香港|中国澳门|中国台湾 / …」，严禁写「跨区域 / …」或「东南亚 / …」等矛盾区域行；PART01 的 h2 标题必须为「PART01 · 东亚·东南亚」，rd-toc 目录链接文字同步为「东亚·东南亚」；各分区 summary 的 rcount 徽标数必须等于该分区实际卡片数，总览句的区域分布必须与实际一致；巡检/补录在既有页面上增删卡片后，同样必须重算 rcount、总览句并保持落区正确；容器完整性（2026-11-17 新增）：严禁把页面包裹容器 div.wrap 提前闭合（当日事故：wrap 在 PART01 后被截断，PART02 起全部脱离容器失去白卡样式变成通栏扁条），成稿后必须校验 wrap 的闭合点位于 PART07 的 </details> 之后、且各 details.part 内 div 净额为 0；⑧无页脚（2026-11-09 v3.17）：全篇零 <footer> 标签、零「云端官方发布」「固定公开链接」字样页脚行（出现即为旧版式残留，不合格）；每张卡片 12 行标签齐全、行序正确、无分隔空行，「内容」为 100–200 字事实摘要（只搬运不评价）且该行带 r-content、内含 2–4 个 <strong>；除该行外其余 11 行（区域/阶段/资讯/相关方/关键词/进度·时间/竞品·交叉/主源/佐证源/置信度/语种备注）必须零 <strong>（非内容行出现任何加粗即不合格，v3.16 定稿；统计时用 <strong[ >] 宽松匹配，精确 <strong> 会漏判），加粗样式为黑色（.frow .fv strong{font-weight:700;color:#111}，不得用深蓝 #0b3f7d），主源/佐证源/置信度/语种备注四行带 r-meta 小字样式，「主源」必须含至少 1 个真实超链接、「关键词」3–5 个；⑨七个分区均为 details.part、summary 内 h2 与条数徽标完整、全部默认收起（标签不带 open 属性，v3.13）且点击/锚点跳转/搜索定位可正常展开、卡片与 po-list 全部在对应 part-body 内且折叠后布局不错乱、无锚点死链；⑩顶部搜索条（v3.9）：id="srch" 存在且位于 rd-header 与 rd-toc 之间，.srch-input/.srch-panel/.srch-box/.srch-ico 齐全，页面内联搜索 CSS（.srch-box 样式）与内联搜索脚本（含 getElementById('srch')），CSS/JS 均不得以外链 <link>/<script src> 引用，搜索条缺失或外链引用报异常；⑪一句话总览（v3.14）与编号说明（v3.15）：div.overview 为 40–120 字单句、只含新增条数与区域分布（不含条目编号/金额/来源等级/回溯标注/社媒统计），总览区无「定级说明」图例；p.schema-note 小字存在于 div.overview 之后（12px 灰字、CT/RW/PL/PR/PO 五条以分号相连、无 <table>），section#schema 与「二、编号说明」残留即不合格；⑫期号（2026-11-09 重编号）：h1 期号必须按第1期=2026-11-04 计算，归档页与检索索引中的历史期号必须与本条一致，不得出现 2026-10-26 起算的期号（如第10–16期）；⑬密码门（2026-11-09，含 15:20 每日免输更新）：成稿页面含 id="gate"、input#gate-pw、button#gate-btn、EXPECTED="f9a082556f5b9a0b162093a6a64fef36956469d0d587e4eee346f43462298bc1"、GKEY='portal_unlocked_v3'、每日免输逻辑（脚本含 gateToday 与 'Asia/Shanghai' 当日日期比对）六要素，缺失任一或常量被改动（尤其不得出现 GTTL=7*24*3600*1000 的 7 天免输旧逻辑）即不合格；全篇不得出现旧密码哈希 4033ee5a 开头的值，不得出现明文密码；⑭信源合规（2026-11-10 新增、2026-11-12 扩展）：逐张卡片检查主源 URL 域名——出现 mp.weixin.qq.com（企业自有官方账号首发且备注注明者除外）、10jqka.com.cn、qq.com/rain、sina.com.cn 转载页、seetao.com / seetaoa.com、sohu.com、163.com 的，即为不合格，必须溯源至原发布页或降 C；聚合站/公众号仅可出现在「佐证源/语种备注」并标「线索源：xx（已溯源）」。复核方法：grep 全篇统计上述域名在主源行中的命中数，应为 0（企业自有官方账号 ≤1 条且备注「企业官方首发」）。

⑮台账完整性（2026-11-12 新增，防重复与丢数）：出刊前必须校验 items 台账覆盖全部在架期——按 issue_date 分组，上一期（DATE−1 且当期有出刊）必须存在记录、且组数 ≥ 归档页期数；若历史期整段缺失（如仅剩早期旧期 + 当日），判定台账被覆写成残缺版本，须先用 search-index.json 与归档期面重建历史记录、合并后再出刊，否则去重失效会导致跨期重复条目。每期写入后校验：总条数 == 上期总条数 + 本期新增数，且本期条目 id 不与任何历史 id 复用。

⑯漏抓对账（2026-11-12 v2.4）：收尾必须含「对账」行（扫描 M 条／补录 k 条／未收 j 条及原因分类）；用户或外部日刊给出的具体线索必须逐条给出已收/未收结论，确认漏抓未在当期补齐即不合格。

⑰竞品监测（2026-11-12 v2.5，v2.6 扩展至社媒，v2.7 改为业主视角配比）：收尾必须含「竞品覆盖」行；每期须能出示【2.6①】四组竞品至少各 1 组定向检索的执行痕迹（检索词+结果），PR 条目为 0 且未说明原因即不合格；竞品条目被标注为「仅作竞争参照」后方可入刊；**社媒须出示三平台统一规则完整执行痕迹——语言权重英:西:葡:俄=5:2:1:2（出示各语种检索组数／X 各路 maxItems，比例不符即不合格）；三大类词（类1机构／类2轨道／类3进度）多语言词表完整执行，YouTube 跑满 30 组基准＋阿中补充、X 跑满五路（英/西/葡/俄/阿）＋已核实 handles、FB 按重构主页清单抓取（resultsLimit=170）并注明语种覆盖缺口；竞品按 7 家（Siemens/Alstom/Hyundai Rotem/CAF/Stadler/Hitachi Rail/Kawasaki）覆盖；个人媒体 Top3 子栏存在且按转发×0.5＋评论×0.3＋点赞×0.2 取前 3（不足或为 0 须写明原因）；逐条核验 v2.21 三条硬约束——①原文三件套（外语原文段落摘录＋可点击原帖链接＋中文翻译缺一不合格，仅概括空话即不合格）、②轨道关键词闸（正文无轨道专业词、仅命中交通部/交通政策泛词者须剔除）、③窗口＋互动双闸（发帖须在 D-1 窗口内、窗外旧帖弃用，互动快照时间戳已留痕）；任一平台缺跑、某语种路未执行、初筛后未做轨道复检、或采集为 0 且未按零值说明给出原因，均判不合格**。

⑱**凭据自检（2026-11-13 新增，防社媒静默断供）**：进入【1.5】前先验凭据——`curl -s -o /dev/null -w "%{http_code}" "https://api.apify.com/v2/users/me?token=$APIFY_TOKEN"` 必须为 200；返回 401/403 即判凭据失效，立即在 state 写 `social_states.X=error(401)`、note 声明「社媒数据缺失」，并中止出刊或按降级声明出刊，**严禁把采集失败写成 X=0／窗口内无帖**。YouTube 同理：search.list 返回 error 时记 `error(原因)`，只有 HTTP 200 且结构合法才可记 noResults。提示词中的凭据段是唯一写入点，任何提示词重写都必须原样保留 APIFY_TOKEN／YT_API_KEY，不得回退旧值。

⑲**四态必写（2026-11-13）**：state.social_states 与 note 必须写入当期三平台实测四态（ok(n)／error(原因)／noResults／skipped）与当期漏斗（采集/采用/弃用），不得沿用上期值；同时 state.updated_at 必须改为当期出刊时间（若 updated_at 仍是上期，说明 state 未被当期覆盖，判不合格）。

⑳**窗口日口径（2026-11-13）**：PART07「近期动态」与状态说明的括注一律写窗口日（D-1 全天，如窗口 11-12 即写「窗口内（11-12）」），不得写期号日（如 11-13）。

㉑**人工补录三基线同写（2026-11-13）**：任何人工补录、回溯或事后修订，必须同时覆写 state、items、sentiment 三节点（页面与镜像同步）；只改 state 会导致次日按 sentiment 结转时把补录内容覆盖成「持平／无新增」，等于白补。
㉒**PO 清单修订（2026-11-19，用户裁定）**：①PO-08 阿根廷客车（CRRC 唐山 43 列 DMU 项目，非浦镇）移出舆情跟踪——sentiment 基线中 PO-08 历史行保留只读、不再结转，成稿与巡检严禁再渲染 PO-08，details.po 计数按 24 校验；②PO-09 更名「利雅得KAFD金融城单轨」——原「利雅得跨座式单轨」为误标，项目实体为浦镇牵头的 KAFD 单轨联合体（KAFD DMC＋中车香港/中车浦镇＋Hassan Allam，3.6km/6 列/6 站，2027 试运营），与 Alstom 利雅得地铁 7 号线无关，严禁再把 7 号线或 Alstom 相关动态挂到 PO-09；③PO-25 秘鲁双H铁路（Tren Macho）转为机会跟踪态——机车车辆采购未正式授标，stage 写「机会跟踪·未授标」，每日仅结转、不参与舆情定档（状态恒持平），po-focus 胶囊写「机会跟踪」，授标且浦镇中标后转正；④PO 编号一律不重排，新增项目用 PO-26 起编。
㉓**PO-04 复名（2026-11-20 两次裁定，后者为准）**：官方项目表确认「巴西圣保罗DRT项目」（对外贸易）为独立在执项目，PO-04 项目名定稿**「圣保罗DRT」**（实体=Bonde SP 数字轨道交通：2026-11-13 市长签署批准，28 亿雷亚尔/约 5.2 亿美元，2 线 37 站约 17.4km，21 列车辆由中国中车制造，首段 2027-12、全部 2029-03 完工）；当日早间曾误改「圣保罗15号线银线单轨」，该实体已拆出另立 PO-26。历史基线中混入的 BYD 圣保罗 17 号线云轨动态为竞品信息，严禁挂到 PO-04 或 PO-26，采集到按竞品 PR 处理。
㉔**官方项目表对齐（2026-11-20，用户裁定，以公司内部在执/历史项目两张表为准）**：①PO-05 库里提巴DRT、PO-06 马坦萨DRT、PO-07 罗萨里奥DRT 两表均无，转「机会跟踪·未签约」态——每日仅结转、不参与舆情定档（恒持平），po-focus 胶囊写「机会跟踪」，签约后转正；②PO-25 秘鲁两万铁路官方表列为在执（对外贸易），转正恢复参与舆情定档，此前「机会跟踪·未授标」作废；③新增六条：PO-26 圣保罗地铁15号线银线单轨(增购)（巴西，PATS S 车队 19 列 133 辆，首列预计 2026-12 商业运营）、PO-27 开罗Monorail 300单轨（埃及，280 辆，新首都线 2026-05 载客运营/十月六日城线在建）、PO-28 新加坡东北线C751A翻新及CdM加装（25 列 150 辆翻新 2026-03 收官，CdM 向二三代车推广）、PO-29 新加坡武吉班让APM300R（19 辆，首两列 2024-08 投运）、PO-30 吉隆坡国际机场APM300R（3 列 9 辆，2025-07-01 载客运营）、PO-31 多米尼加圣地亚哥Monorail 300单轨（13+2 列 4 编组，12.8km/14 站，2027-28 完工）；④PO-12 定名「澳门轻轨车贯通道改造」（官方表口径），澳门东线行车系统（三菱）与本条无关；⑤PO-10 并入香港机场 APM 车辆增购、PO-17 并入两组格鲁吉亚 EMU 大修、PO-19 并入蒙内 20 辆客车与发电车增购、PO-22 并入西芒杜马西客车与卧铺车、PO-23 并入突尼斯 TGM；⑥details.po 计数按 30 校验。
㉕**历史项目补录（2026-11-20，用户裁定）**：新增两条——①PO-32 沙巴州内燃动车组（马来西亚，在运营）：浦镇历史供货、JKNS 自营维保，中车体系 2026-05 有「马来西亚 DMU 动车组检修项目」工序委外招标（大修售后持续），13MP 在办增购 2 节无动力拖车＋1 台机车、2026 年拟再购 4 节无动力车，跟踪增购授标与售后动态，po-focus 写「售后与增购」；②PO-33 曼谷黄线/粉线单轨（泰国，在运营）：PATS 制造 72 列 288 辆 Innovia Monorail 300，黄线 2023-07、粉线 2024 年初投运，Alstom 持 20 年维保（至 2038），浦镇无维保合同角色，跟踪产品运营表现与备件/大修合作，po-focus 写「运营表现」；③经核查不入清单：喀麦隆客车（无维保角色，PQ2 客车采购仅机会线索）、苏丹 DMU 一二期（战乱中断无动态）、巴生谷地铁车体（纯部件分供）、曼谷金线（3 列体量过小）；④details.po 计数按 32 校验。



【5 落库发布】累加 items/sentiment 覆写三节点（id 不变）→ import_html 覆写页面节点（--node-block-id 8HfJr5vgOgyrZUs8DQbgG1）→ publish_page 发布。



【5.5 门户镜像】有部署脚本则推送 GITHUB_REPO（PZIBD/Global-Rail-Brief）。
**【5.5.0 推送前硬闸门（2026-11-30 定稿，最高优先级——任一项不过严禁推送，报错中止，不得降级、不得静默跳过）】**
镜像唯一合法 HTML 源＝本期【4 成稿】产出的 /workspace/rail-daily-${DATE}/index.html（纯模板手写版）。**严禁**把 get_download_link.py 从页面节点下载的内容、workbuddy.link 页面源码、或任何含平台渲染标记的 HTML 当作镜像成稿或成稿底板（主站页面经平台渲染后含数千个 pnid 注释与 data-page-* 属性、外链 inject.js、<summary> 标题条被截断成 "<summary d"——2026-11-30 第27期曾因错用渲染版整体污染镜像 index.html 与 issue 页，分区标题全部消失、期号沿用上期）。推送前必须对即将上传的每个文件逐项机械校验：
① **平台标记零命中**：`grep -c "pnid"` 与 `grep -c "data-page-"` 均必须为 0；非 0 即判定错用主站渲染版，必须弃用该文件、改由本地成稿重建，严禁继续推送；
② **分区标题条完整**：`grep -c '<summary><h2>PART'` 必须 == 7，且 7 个 details.part 均含 `<div class="part-body">` 开标签与对应闭合（孤行闭合复用，不许多补第二层）；
③ **期号一致性**：h1、rd-date、期号 N=(DATE−2026-11-04)+1 三者均与 $DATE 一致，严禁沿用上期期号/日期/总览；总览句新增条数与实际卡片数一致；
④ **容器完整**：div.wrap 闭合点位于 PART07 的 </details> 之后，各 details.part 内 div 净额为 0；
⑤ **密码门**位于 </body> 之前且为最后一个脚本块。
推送后必须从 raw.githubusercontent.com（或 Pages CDN）回读本期 issue-${DATE}.html 重跑①②③，任一不过立即修复重推；【6】收尾汇报必须写明「闸门①–⑤已过」。
（同时更新镜像 archive.html）：镜像的 index.html 与 issue-${DATE}.html 必须直接使用本期成稿的同一份 HTML（统一版式、含页头导航胶囊/搜索条/目录条 8 链/一句话总览单句+编号说明小字/卡片 12 行表（仅内容行加粗）/七分区默认收起/PART07 舆情列表/锚点跳转/密码门（每日输一次免输）/无页脚行），不得为镜像单独排版或改写；同时更新镜像 archive.html：**插入锚点（2026-11-16 定稿，严禁偏离）——归档页有两个 <div class="wrap">：第一个在 <nav class="topbar"> 导航栏内（绝对禁入），第二个在 <!--/SRCH-HTML--> 检索条之后、class="head" 标题区之下，才是归档卡片网格。新卡片必须插入到 <!--/SRCH-HTML--> 之后的 <div class="wrap"> 内、现有第一条 <a class="card" 之前（即整页第 2 个 <div class="wrap"> 内的第一个卡片位置），插入前先找到 <div class="head"><h1>往期归档</h1> 作为定位参照；严禁匹配整页第一个 <div class="wrap">，严禁在 <nav class="topbar"> 与 </nav> 之间增删任何内容**（2026-11-10~11-16 曾因锚点写错把新卡片插进导航栏，导致页面顶部撑出深色大块、导航变形，已修复）。卡片格式与既有条目一致：<a class="card" href="issue-${DATE}.html"> 内含期数序号（第N期）、日期、一句总览标题与摘要、"阅读此期 →"。并把归档页顶部"共 N 期"计数加一（以实际卡片数为准，插入后卡片数=插入前+1）。插入后自检（硬性）：① <nav class="topbar">…</nav> 之间不得出现任何 class="card"，出现即为插错位置，必须回退重插；② 卡片总数=="共 N 期"的 N（注意：归档页"共 N 期"计数行由 archCal 脚本动态改写为"共 N 期 · 上方为最新 6 期…"，如页面原文计数行仍是旧句式则手动同步加一）；③ 归档页顶部导航与跨期搜索条必须原样保留；④ 归档页自 2026-11-16 起为「最新 6 期卡片 + 日历索引」结构：卡片网格 <div class="wrap" id="cards">、日历区块 id="archCal"、样式与脚本由 /*ARCH-CAL*/…/*/ARCH-CAL*/ 与 <!--ARCH-CAL-JS-->…<!--/ARCH-CAL-JS--> 标记包裹——日历由脚本读取全部卡片自动生成，出刊任务只需照常把新卡片插入卡片网格顶部即可，日历无需手动更新；严禁删除 id="cards"、id="archCal" 及上述标记块，严禁改动 RECENT 常量（如需调整最新期数只改脚本内 var RECENT = 6 的数字）；归档页同时遵守 ⑧ 无页脚（任何 <footer> 均须移除）。（含 .srch-stat、search.css 与 search-archive.js 内联），重写时不得丢失；归档页密码门块必须原样保留（见密码门规范）；归档页顶部导航含「检索汇总」链接（href="search.html"）；归档页搜索为「汇总页」模式：结果面板首行为深色按钮 .srch-open（文字「打开汇总页：「检索词」共 N 条命中，一页看完 →」）+ 前 8 条预览条目，点击/Enter 均跳转 search.html?q=检索词（可带 #条目编号 锚点），该行为由 search-archive.js 实现，不得改动脚本逻辑；失败或缺失标注"门户镜像未更新"，不阻断发布。



【5.6 检索索引（每期必做，失败标注"检索索引未更新"，不阻断发布）】归档页搜索与检索汇总页 search.html 依赖仓库根目录的 search-index.json（全部在架期数的统一索引）。本期镜像发布完成后重建：① mkdir -p /workspace/issues，解析 https://pzibd.github.io/Global-Rail-Brief/archive.html 提取全部 issue-*.html 链接（含本期；2026-10-26~11-03 九期已不在归档，严禁手动补回），逐个 curl -sL 下载到 /workspace/issues/（密码门只是遮罩，不影响 HTML 解析）；② curl -s https://pzibd.github.io/Global-Rail-Brief/build_index.py -o /workspace/build_index.py && python /workspace/build_index.py /workspace/issues /workspace/search-index.json（脚本自动兼容三代版式 A/B/C、期次内按 id/标题去重、对早期版式按国家/城市关键词反查六大区域，期号 no=第N期，N=(日期−2026-11-04)天数+1，与页面 h1 一致）；③ 校验：JSON 可解析、issues 数==归档页卡片数（以当日归档页实际卡片数为准，出刊后=出刊前+1）、items 数>0、latest issue date==$DATE、最大期号 no 与页面 h1 一致；④ 用 .deploy.env 凭据按 contents API 覆写上传 search-index.json 到仓库根目录（与镜像推送同一方式）。search.html 本身为静态单文件，仅当仓库中缺失时才需重传。



【6 收尾】打印期号/窗口/新增id/社媒各源条数（含 FB 各主页条数、X 各官方号条数）/固定链接 + "ok":true；并按【2】输出「信源构成」一行；再按【2.5】输出「对账」一行：扫描 M 条／补录 k 条／未收 j 条（旧闻 a、重复 b、区域 c、无实质 d）。再按【2.6】输出「竞品覆盖」一行：本期竞品 x 条（欧洲 a／日韩 b／北美 c／承包咨询 d），覆盖厂商名单（社媒侧按【1.5】7 家：Siemens/Alstom/Hyundai Rotem/CAF/Stadler/Hitachi Rail/Kawasaki）；其中社媒一手来源 s 条（YT y1／X x1／FB f1），业主或政府部门官方账号来源 b 条；为 0 须写原因。再按【1.5.5】输出「个人观点 Top3」一行：入选 n 条（按加权分降序，列转发/评论/点赞与得分、发帖时间窗口核验、原文三件套齐备数），为 0 须写原因。失败重试≤3，仍失败必须明确报错。发布管线为云端明文页面节点，不采用加密标准。



【7 社媒利用率（2026-11-09 新增，每期必做；2026-12-14 v2.22 起兜底补刊任务同样必做，不再跳过）】

社媒裁定顺序（替代"不够成条就丢"）：每条 FB/X/YT 内容依次判——① 能否作舆情：服务变更/停运/事故/客流里程碑/票价与免费乘车/乘客投诉/工期表态/延伸规划 → 能则并入 PART07 对应 PO 项，按五档判定；② 有无实质项目事实：中标/签约/交付/开工/投运/金额/里程/数量/主体 → 有则成 CT 或 RW 条目；③ 两者皆无（节日贺帖、招聘、企业形象、旅游推广、纯活动宣传）才弃用。业主方官方号的运营类帖（如新时刻表、免费乘车、客流里程碑）虽不构成项目条目，但属有效舆情，必须按①归入 PART07，不得因"没项目事实"整条丢弃。

弃用必须归类计数，严禁静默丢弃。在【6】收尾输出末尾追加一段「社媒漏斗」：

社媒漏斗：采集 FB n1 / X n2 / YT n3 条（X 五路拆分：英 m1／西 m2／葡 m3／俄 m4／阿 m5；语言权重 5:2:1:2 须核对实际组数）；语种分布 en a1、es a2、pt a3、ru a4（四语为主）、ar a5、zh a6、id a7、th a8、ms a9、vi a10、其他 a11；采用 舆情 aa 条、条目 bb 条、个人观点 Top3 cc1 条；弃用 cc 条（节日贺帖 x、企业形象与招聘 y、旅游与活动推广 z、非轨道行业复检淘汰 r、无实质事实 w、重复 v）；采用编号：CT-xx、RW-xx、PO-xx。

（语种分布按 social.json 的 lang 字段统计，不得凭印象填；阿语、俄语两路产出为 0 时须注明「该语种窗口内无业主帖」，不得省略该字段。）

若某平台采集 0 条，在漏斗后追加一句判断：三平台同为 0 → 怀疑凭据或额度失效；单平台为 0 且另两个正常 → 窗口内无帖。

漏斗行须并入竞品维度（v2.6）：在同段末尾追加「竞品账号采集 n 条（YT a／X b／FB c），采用 PR x 条、并入舆情 y 条、弃用 z 条（原因）」；竞品账号采集为 0 时按【1.5】零值说明写明原因（账号窗口内无更新／账号不可用），不得因「竞品不是中企」而不采。



【8 已废止（2026-11-12）】原「临时回溯核查」条款仅对 11-10/11-11 两期有效，现已到期整段删除，任何期次不得再执行或引用。




---

【9 稳定性硬规则（2026-11-24 增补；每期出刊第一步执行 preflight.sh，与本节同权）】
① 规范拉取（防悬挂）：主地址 raw.githubusercontent.com 与备用地址 pzibd.github.io **双通道并发**拉取，一律 `--connect-timeout 10 --max-time 30`，禁止无超时 curl 悬挂串行重试；任一成功即校验完整性（≥50000 字节且含锚点：期号基准／社媒采集／检索定级／漏抓对账／竞品监测／硬校验／落库发布／门户镜像），通过后留存 `automation-spec_lastgood.md` 快照；双通道均失败→按【0】中止报错，快照仅作人工指令后的降级依据，**不得自动凭旧版出版**。
② 远端基线强制重下载（防本地缓存过期）：每期出刊第一步必须下载远端 state/items/sentiment 三基线作为底稿，本地缓存文件（items_out_* 等）一律只读参考；编号一律自远端基线 max+1 分配；上传三基线后**回读校验**（total、各前缀最大编号、last_issue_date 与预期一致）方可判落库成功，校验不过重试≤3 次仍失败即明确报错保留现场。严禁以本地缓存为底稿出刊（11-23 回溯补录曾致本地基线落后 9 条）。
③ GitHub 通道（防 API 超时）：镜像页、检索索引、规范补丁的推送一律走 git over HTTPS（clone→commit→push），禁用 api.github.com contents API（沙箱环境超时）；push 前执行断言自检（archive 卡片计数=期数、导航栏不含卡片锚点、search-index 期数与条目数、最新期含当期新条目 id），任一断言失败即中止不推送。
④ 凭据探测抖动容忍：预检对 Apify/YT 凭据探测失败重试≤4 次（退避 2/4/6/8s），仍失败降级为 WARN 不阻断出刊（采集环节本就逐查询错误留痕兜底）；规范拉取与远端基线检查失败保持**硬中止**。诊断提示：googleapis 在沙箱经加速代理访问，存在间歇性 http=000 抖动，属瞬时网络而非配额/凭据失效。

⑤ **规范版本单调性闸门（2026-12-02 v2.19 新增，P-010；主编 2026-12-02 08:56 批准）**：对 automation-spec.md 的任何写入——含镜像部署脚本、外部编辑器、人工修订、版式（layout）类改动——在 commit 前必须执行两项机械断言：(a) 取 `git show origin/main:automation-spec.md | head -1` 解析远端版本号 vX.Y，目标内容版本号必须**严格大于**远端（相等即视为无变更，不得整文件重写）；(b) 目标文件的章节标题集合（【0】～【9】及【n.n】）必须是远端集合的**超集**，缺失任一标题即判为回退。两项任一不通过 → 中止、保留现场、不推送，并在汇报首行提示「规范基线回退，已阻断」。禁止用旧模板或旧快照整文件覆盖；commit message 必须含目标版本号（如「spec: v2.19 …」）。依据：2026-11-30 08:41/09:01 两次、2026-12-02 08:21（b731be1，整文件替换为 v2.9，commit message 仅写 layout）共三次同型回退，均因缺此断言。
