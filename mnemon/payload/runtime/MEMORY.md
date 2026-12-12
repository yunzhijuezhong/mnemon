多模型并发出稿的路由经验（2026-11-30 实测）：子代理可用 7 条路由＝deepseek-account/deepseek-flash、xiaomi/mimo-v2.6-pro、qiniu/qiniu-conatus-free（免费模型易 429 限流，稍候重试即通）、readoncloud(AMD)/DeepSeek-V4.1-Flash、GLM-5.3-Flash、Hy4-flash、MiMo-V2.6-Flash、spark(讯飞星辰)/spark-x2.6，全部连通实测通过。opencode-go 线已下线（密钥已删，曾有 5 小时用量上限"读完任务书即零产出"怪症）；sensenova 不可用。并行派工时按配额上限给每批编号，先派配额敏感组。直连 API 出长稿注意：reasoning 模型会把 max_tokens 烧光在推理上致 content 为空（finish=length），AMD 网关的 Hy4-flash/GLM-5.3-Flash 三种关推理参数全不可用（enable_thinking 被静默忽略、reasoning_effort/thinking:{type:disabled} 一律 400 拒收），出长稿不可用；spark-x2.6 用 enable_thinking:false 即正常（39 秒出稿）；MiMo-V2.6-Flash 直连易幻觉输出工具调用当正文，prompt 须声明"直接输出正文文本，禁止工具调用"，并校验汉字数<200 判废。
§
DSH 配置生效方式（2026-12-12 实证修正）：dsh-hmr 会监视 profile 的 cordis.patch.yml，改完数秒内自动重新组合、无需重启（新增 mcp-manager/server 连接器行实测即时挂载；.credentials.yaml 亦有 watcher，改完即热重载）。只有组合包/依赖清单变化才需 systemctl --user restart dsh-web.service。当前默认模型＝opencode-go/deepseek-v4.1-flash（agent-default-model 条目）。新增模型三处齐备才生效：llm-pi-ai 的 providers 注册＋.credentials.yaml refs 放密钥（非环境变量）＋subagent-model-selection-settings 的 allowedModels 白名单。
§
本机(UOS Desktop 20 Pro)：用户已授权在需要提权时使用 sudo 完成系统操作；sudo 密码不得写入记忆或任何文件，使用时向用户索取。
§
dsh web 局域网访问环境（2026-12-03 起 node v26.14.0，旧 v24.22.2 目录保留可回滚）：dsh 0.2.2-rc.5 拒绝 `--host 0.0.0.0`（CLI 报 unspecified (wildcard) address），必须绑具体网卡 IP；systemd 用户单元 dsh-web.service 现绑 `--host 19.121.41.140`（有线网卡 enp12s0），局域网直接可访问，无需 @studyzy/dsh-web-remote-access 插件（该插件只是把 0.0.0.0 解析成具体接口 IP、打印带 token 地址、为 http 非安全上下文 polyfill crypto.randomUUID；2026-12-03 已卸载）。认证是 dsh 自带的：启动时打印 `http://19.121.41.140:3080/?token=...`，?token= 首次打开换 dsh-auth-* Cookie（默认 30 天，签名密钥持久化于 ~/.dsh 凭据，重启不失效），无 Cookie 直接访问返回 401 "dsh web authentication required"；启动令牌每次启动生成、不可配置固定值（用户曾写的 webToken 配置是无效键）。Deepin 商店版 dsh（cn.deepseek.harness 0.1.0.7，/opt/apps/cn.deepseek.harness）已于 2026-11-12 彻底卸载清除：dpkg --purge、systemd 用户单元、~/.local/share 与 ~/.cache 数据目录全删，全盘验证无残留；机器上现仅存 nvm 版 dsh。dsh web 是前台进程，终端关闭即 SIGHUP 退出。systemd 用户单元 Environment=PATH 与 ExecStart 硬编码 node 绝对路径，换 node 版本须同步改这两处并 daemon-reload+restart。npm 11.21.3 默认拦截安装脚本，装 dsh 须加 --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,protobufjs，否则 node-pty/koffi 原生模块缺失。
§
简讯（群发信息稿）定稿范式（2026-12-07 王啸改定）：三句骨架＋一句补白。①要素句：时间＋会议名＋地点（楼层用汉字"五楼"）＋"市社科联党组成员、副主席、三级调研员×××主持，各业务主管社科团体负责人参会"——机构名不重复，主持与参会对举；②主体句："会上，7个社团负责人依次汇报工作成效和下一步计划，围绕…深入交流"——社团不逐一点名排序（座次敏感），写具体成绩时才用全称；③要求句："会议要求"＋三个动宾（围绕中心、服务大局／加强自身建设／擦亮特色品牌）＋"助力江门社科事业高质量发展"收口；④末句补"××部有关同志参加会议"（先外后内）。不写"提出需协调解决事项"等过程细节；全文200字内。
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
dsh-connect-lingxi 插件 0.0.20：详情页/胶囊三条路由硬编码 "loopback only"（仅接受 Host 为 localhost/127.x 的请求），dsh-web 只绑 19.121.41.140:3080（DSH 拒绝通配地址），故浏览器经局域网 IP 访问时灵犀卡片一律 403 空白（"—"）。2026-12-09 曾用 socat systemd 用户服务做回环转发解决，用户明确要求已删除，不换其他方案，现灵犀卡片在浏览器不可见属预期。其"每天自动签到"挂在服务端轮询 tick 里，readers=0（无页面在轮询）时定时器停转——即只有页面开着才会自动签；凭证在 ~/.dsh/lingxi-vault/accounts/（由浏览器 cookie 解密写入，wps_sid 有效期至 2027-12），状态在 ~/.dsh/dsh-connect-lingxi-state.json（autoCheckin=true，已启用账号 uid-1434329754）。
§
用户要求"派出多个模型/子代理"时，必须为每个子代理指定真正不同型号的模型（不同 provider/model），不能全部沿用当前主模型。
