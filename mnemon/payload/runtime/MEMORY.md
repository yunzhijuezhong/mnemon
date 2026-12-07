多模型并发出稿的路由经验（2026-11-30 实测）：子代理可用 7 条路由＝deepseek-account/deepseek-flash、xiaomi/mimo-v2.6-pro、qiniu/qiniu-conatus-free（免费模型易 429 限流，稍候重试即通）、readoncloud(AMD)/DeepSeek-V4.1-Flash、GLM-5.3-Flash、Hy4-flash、MiMo-V2.6-Flash、spark(讯飞星辰)/spark-x2.6，全部连通实测通过。opencode-go 线已下线（密钥已删，曾有 5 小时用量上限"读完任务书即零产出"怪症）；sensenova 不可用。并行派工时按配额上限给每批编号，先派配额敏感组。直连 API 出长稿注意：reasoning 模型会把 max_tokens 烧光在推理上致 content 为空（finish=length），AMD 网关的 Hy4-flash/GLM-5.3-Flash 三种关推理参数全不可用（enable_thinking 被静默忽略、reasoning_effort/thinking:{type:disabled} 一律 400 拒收），出长稿不可用；spark-x2.6 用 enable_thinking:false 即正常（39 秒出稿）；MiMo-V2.6-Flash 直连易幻觉输出工具调用当正文，prompt 须声明"直接输出正文文本，禁止工具调用"，并校验汉字数<200 判废。
§
DSH 模型配置（2026-11-30 现状）：默认模型＝deepseek-account/deepseek-flash（cordis.patch.yml 的 agent-default-model 条目）。loader 不监听配置文件，直接改 YAML 必须 systemctl --user restart dsh-web.service 才生效（GUI 里选模型经 configEditor 热更新）。新增模型三处齐备才生效：llm-pi-ai 的 providers 注册＋.credentials.yaml refs 放密钥（非环境变量）＋subagent-model-selection-settings 的 allowedModels 白名单。
§
本机(UOS Desktop 20 Pro)：用户已授权在需要提权时使用 sudo 完成系统操作；sudo 密码不得写入记忆或任何文件，使用时向用户索取。
§
dsh web 局域网访问环境（2026-12-03 起 node v26.14.0，旧 v24.22.2 目录保留可回滚）：dsh 0.2.2-rc.5 拒绝 `--host 0.0.0.0`（CLI 报 unspecified (wildcard) address），必须绑具体网卡 IP；systemd 用户单元 dsh-web.service 现绑 `--host 19.121.41.140`（有线网卡 enp12s0），局域网直接可访问，无需 @studyzy/dsh-web-remote-access 插件（该插件只是把 0.0.0.0 解析成具体接口 IP、打印带 token 地址、为 http 非安全上下文 polyfill crypto.randomUUID；2026-12-03 已卸载）。认证是 dsh 自带的：启动时打印 `http://19.121.41.140:3080/?token=...`，?token= 首次打开换 dsh-auth-* Cookie（默认 30 天，签名密钥持久化于 ~/.dsh 凭据，重启不失效），无 Cookie 直接访问返回 401 "dsh web authentication required"；启动令牌每次启动生成、不可配置固定值（用户曾写的 webToken 配置是无效键）。Deepin 商店版 dsh（cn.deepseek.harness 0.1.0.7，/opt/apps/cn.deepseek.harness）已于 2026-11-12 彻底卸载清除：dpkg --purge、systemd 用户单元、~/.local/share 与 ~/.cache 数据目录全删，全盘验证无残留；机器上现仅存 nvm 版 dsh。dsh web 是前台进程，终端关闭即 SIGHUP 退出。systemd 用户单元 Environment=PATH 与 ExecStart 硬编码 node 绝对路径，换 node 版本须同步改这两处并 daemon-reload+restart。npm 11.21.3 默认拦截安装脚本，装 dsh 须加 --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,protobufjs，否则 node-pty/koffi 原生模块缺失。
§
简讯（群发信息稿）定稿范式（2026-12-07 王啸改定）：三句骨架＋一句补白。①要素句：时间＋会议名＋地点（楼层用汉字"五楼"）＋"市社科联党组成员、副主席、三级调研员×××主持，各业务主管社科团体负责人参会"——机构名不重复，主持与参会对举；②主体句："会上，7个社团负责人依次汇报工作成效和下一步计划，围绕…深入交流"——社团不逐一点名排序（座次敏感），写具体成绩时才用全称；③要求句："会议要求"＋三个动宾（围绕中心、服务大局／加强自身建设／擦亮特色品牌）＋"助力江门社科事业高质量发展"收口；④末句补"××部有关同志参加会议"（先外后内）。不写"提出需协调解决事项"等过程细节；全文200字内。
§
媒体通稿（500字级会议消息）定稿范式（2026-12-07 王啸改定，母本=历年社科联全委会通稿）：①通篇不写人名——删出席领导句、报告句不带报告人姓名，机关视角"会议审议并通过了《…全体会议报告》"；②不堆数据——用"系统总结了一年来的工作"定性带过，数据落点是总结报告的风格，消息通稿对齐母本从简（往年通稿正文同样无数据）；③导语三状语动词分层："为全面贯彻落实五中全会精神，深入学习贯彻总书记关于哲学社会科学的重要论述，持续推动侨都江门新型智库建设高质量发展"+参会四类对象（委员用"第九届委员会委员"全称）+"约70人齐聚一堂，共商社科发展大计，共绘智库建设蓝图"对句收口；④交流主题用平实框架词（智库机制创新、侨乡文化研究、AI赋能决策咨询），不搬发言口号词（"为党献策"被弃）；⑤提法段引导词固定"会议要求"（不用"会议强调"），四连"再深化/再聚焦/再拓展/再加力"；⑥收尾不搬会议内部警句（"潮平岸阔，风正帆悬"被删）、"要以"祈使语气、句号收束不用叹号；⑦全文仅3段：导语／报告+经验交流／要求+号召；⑧副题="江门市社科联第九届二次全会暨第X届侨都江门新型智库建设经验交流会成功举办"（机关名带"江门市"、届次写全不缩略、"成功举办"保留）。我稿中被完整保留的判断：对句主标题、"中国之问、世界之问、人民之问、时代之问"框架、5家发言单位及顺序、"铸魂献策惠民强基"、"把学问做到江门发展前沿、把对策落到党委政府急需处，让智库之'智'转化为发展之'能'"、"更多社科智慧、更强社科力量"对句。
§
助手身份澄清（2026-11-14用户纠正，最高优先级）：当前助手运行于 DeepSeek Harness（DSH），不是WPS灵犀客户端，也不是任何WPS产品的内置助手；WPS灵犀桌面端（D:\LingXi\lingxi-desktop\WPS 灵犀.exe）只是本机另一款独立应用。本批记忆于2026-11-14由WPS灵犀迁移进mnemon，迁移条目曾带「[灵犀]」来源前缀（已剪除）；凡遇「灵犀」字样，一律理解为历史来源标签或第三方应用名，禁止自我认同为灵犀。
§
文稿分工路由：送科长蔡俊彬审的稿先过「蔡科公文笔法」（数字骨架、动宾＋四字效果标题、理论领起、收尾三件套）；简讯/综述/科普稿/社团稿/跨地借鉴读「各地社科联公文风格图谱」；外地数据只作写法参照，不挪用为江门数据；江门社科界目前无公认品牌名，不新造、不自封"××品牌"，只用既有提法（2026-11-12 纠偏）。
§
录音/音频转写交付默认做校对成稿（修正识别误差、去口语词、补小标题），不交原始识别稿；版式参照南方智库论坛致辞终极版；流程见「录音转写与校对交付规范」（双引擎转写＋专名联网核实＋存疑清单）。
§
比稿校验教训（2026-11-29用户纠正）：成稿检验规则不得过严——与往年（如2025年）相同的程式化表述（（鼓掌）（报告完毕）谢谢（自己带头举手并稍候）、舞台提示、称谓套语、句式）可直接沿用借鉴，不算旧稿残留、不得删改；校验只纠真错（旧实体/旧日期/占位符/数据编造/格式硬伤）。宽松口径批量自检脚本：workspace 比稿\check_all.ps1。
§
会议小结篇幅偏好（2026-11-29用户纠正）：小结要短——形势号召段与收束段合并为一段、全段500字以内（此前2、3段合计超750字被要求精简）；会议小结正文宜控制在千字上下。
§
DSH Web 自启已移除（2026-12-05）：计划任务「DSH Web autostart」与 C:\Users\Administrator\.dsh\autostart\ 下脚本已按用户要求删除，用户明确不要开机后台自启。今后需手动启动：`dsh web`（默认仅本机 127.0.0.1:3080）；要跨设备登录用 `dsh web --host <局域网IP>`，电脑局域网 IP 为 192.168.0.36（WLAN，DHCP 可能变动）。logs 目录残留 2 个被运行中进程占用的日志文件，服务重启后可删。
§
Cloudflare Workers AI 提供商修复记录（2026-12-05）：用户 CF 账户（account 2c207cd58944e949e6dabb2a59180af7）为 Workers 免费版，@cf/zai-org/glm-5.3 与 @cf/deepseek-ai/deepseek-v4.1-flash-1017 免费版调用返回 403 code=5035（付费专属）；免费版实测可用：@cf/openai/gpt-oss-20b、@cf/meta/llama-3.3-70b-instruct-fp8-fast。提供商配置在 ~/.dsh/profiles/web/cordis.patch.yml 的 @deepseek-ai/dsh-llm-pi-ai 条目（providers.cloudflare-workers-ai），已写死 api: openai-completions 与 baseURL（含账户 ID，规避 CLOUDFLARE_ACCOUNT_ID 占位符解析问题），模型共 4 个；凭据存 ~/.dsh/.credentials.yaml 的 CLOUDFLARE_WORKERS_AI_API_KEY。教训：DSH 配 Cloudflare 模型前先用真实推理请求测模型是否受套餐限制，报错只出现在会话流，err.log 看不到。
§
mnemon文档库（C:\Users\Administrator\.mnemon\documents）的正文文件必须用LF换行；index.json记录的sizeBytes/contentHash按LF字节计。若用外部编辑器（会把换行改成CRLF）改动.md正文，会导致Git同步报"Documents payload size does not match"或identity错误（插件assertDocumentPayload只认LF的"---\n"frontmatter）。修复法：把文件换行归一为LF，再按插件口径（frontmatter后trim再sha256）重算index.json对应条目的sizeBytes/contentHash。2026-12-05已修复lesson-zizheng-baogao-yaoling与lesson-duomoxing-bigao两文档。教训：不要用手改编辑器的动式改mnemon文档正文，应走mnemon_document_manage。
