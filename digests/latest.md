# Daily Tech News | 2026-12-10

2026年12月10日科技要点：英伟达创始人黄仁勋将年薪降至1美元，彰显高管薪酬新风向；小米与OPPO同日发布新品，分别在旗舰手机与独立相机领域拓展版图；欧洲央行加强对银行AI风险的监管聚焦。以下是今日精选的科技新闻与深度解读。

## 1. 今日必读

- [英伟达将黄仁勋年薪降至1美元](https://36kr.com/p/4105648910255619) (36kr)
  英伟达创始人黄仁勋宣布将个人年薪降至1美元，并承诺在2028财年结束前不再发放额外奖励。此举被视为科技高管薪酬结构的一次标志性调整，旨在聚焦长期股东利益与公司战略，同时在资本市场对高管薪酬日益审视的背景下树立新标杆，反映出硅谷在人才激励与治理透明度之间的平衡探索。
- [小米18正式发布，5499元起售](https://36kr.com/newsflashes/4106383399651076) (36kr)
  小米正式发布小米18，搭载第六代骁龙8至尊版，GPU性能提升35%，功耗降低40%，NPU推理性能提升80%，综合算力提升15%。配备7250mAh金沙江电池，定位高性能旗舰，以具 competitive 价格挑战高端机市场，彰显小米在芯片优化与成本控制上的持续实力。
- [小米AI眼镜Pro正式发布，2799元](https://36kr.com/newsflashes/4106379679172104) (36kr)
  小米发布AI眼镜Pro，定位首个人称Vlog相机，支持4K全场景创作。产品将虚拟巨幕与拍摄功能结合，定价2799元试图打开AI眼镜大众市场，或将重塑移动创作生态，但也面临续航、热控与内容生态等实际落地挑战。
- [OPPO将推出独立相机，刘作虎透露部分配置](https://36kr.com/newsflashes/4106367033951747) (36kr)
  OPPO首席产品官刘作虎确认公司正在开发独立相机产品，新相机将配备双摄、1英寸大底、超大光圈和17档动态范围。此举标志着OPPO进军摄像头硬件市场，或旨在突破手机摄影瓶颈，同时也体现了传统手机厂商在影像领域的深化布局与差异化竞争策略。
- [欧洲央行加码AI风险审查，聚焦银行信贷敞口](https://36kr.com/newsflashes/4106357734426372) (36kr)
  欧洲央行启动加强版人工智能风险评估，重点审视银行在人工智能业务中的金融及运营风险，包括数据中心贷款信贷敞口及网络安全应对能力。监管意图是填补现有数据覆盖不足的空白，应对AI快速增长带来的系统性风险，为欧元区银行业的合规与风险管理设定新基准。

## 2. 趋势与解读

- [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) (Hacker News)
  Qwen-SVG 是一个基于 Qwen 模型的开源项目，能够通过文本提示生成 SVG 矢量图形。该项目展现了大模型在创意设计领域的潜力，打破了传统矢量绘图对专业技能的依赖，为设计师和开发者提供了快速原型制作的新工具，同时也提示了 AI 生成图形版权与质量可控性的新思考。
- [Raspberry Pi 5 finally sees suspend to RAM support](https://blog.adafruit.com/2026/12/07/raspberry-pi-5-finally-sees-suspend-to-ram-support/) (Hacker News)
  Adafruit 博客报道树莓派 5 正式获得 suspend-to-RAM 支持，这是多年用户请求的功能实现。新固件让设备进入低功耗休眠状态并快速恢复，显著提升了便携式和物联网项目的能效与响应速度，标志着树莓派平台在硬件电源管理上的重要进展。
- [GitHub Sponsors took a $1k fee on a $1k donation](https://hyperknot.com/blog/github-sponsors-fee-bug/) (Hacker News)
  GitHub Sponsors 平台出现计费 bug，导致 1 美元的捐赠被错误收取 1000 美元的平台费。事件暴露了支付处理流程中的系统漏洞，引发了开源社区对平台费透明度与争议的广泛讨论，同时也提醒了捐赠者在使用众筹工具时需谨慎核对交易记录。
- [Meta's Universal Brain Model: one encoder for five brain devices, 113k hours](https://github.com/facebookresearch/universal-brain) (Hacker News)
  Meta 研究团队发布通用大脑模型，单一编码器可同时处理五种不同脑设备的 113,000 小时数据。该项目旨在推动脑机接口与神经科学研究的标准化，为跨平台的脑数据分析提供统一框架，同时也引发了关于神经数据隐私与伦理使用的深层讨论。
- [Fortinet confirms FortiManager auth bypass exploited in the wild (CVSS 9.6)](https://www.fortiguard.com/psirt/FG-IR-26-290) (Hacker News)
  Fortinet 确认 FortiManager 存在严重身份验证绕过漏洞，CVSS 评分 9.6，已在野外被利用。该漏洞允许未经认证的攻击者远程执行代码，对企业网络安全构成直接威胁。Fortinet 已发布安全补丁，用户建议尽快升级固件以防止被利用。

## 3. 工具与深读

- [一日一技｜借 ESP8266 实现 NAS 远程开机](https://sspai.com/post/117393) (SSPAI)
  本文介绍使用 Cloudflare Worker 作为外网按钮和状态机，结合 ESP8266 作为信使实现 Wake-on-LAN 远程开机。通过 Worker 处理网络请求，ESP8266 发送魔术包唤醒局域网内的 NAS，提供了一种低成本、无需公网服务器的家庭网络远程重启方案，适合 NAS 爱好者与极客实验。
- [Surviving the RAMpocalypse: swap, zram and zswap on Linux](https://blog.bosscher.ch/posts/linux_memory_hierarchy/) (Hacker News)
  文章深入探讨 Linux 内存层级中的 swap、zram 与 zswap 机制，分析在内存受压情况下如何通过压缩与交换空间优化性能。作者提供了实测数据与调优建议，帮助系统管理员在不同硬件负载下平衡内存效率与系统响应速度，是 Linux 系统深度调优的必读长文。
- [Programming Vehicles in Games](https://wassimulator.com/blog/programming-vehicles-in-games) (Hacker News)
  博客文章探讨游戏中车辆物理模拟的编程实现，涵盖刚体动力学、轮胎牵引力计算与轨迹规划等核心概念。作者通过代码示例与案例分析，为游戏开发者提供了从基础到进阶的车辆系统设计思路，是对游戏引擎物理引擎自定义的有益参考。
- [Olo – A whole desktop for Linux, in the spirit of BeOS](https://olo-desktop.com/) (Hacker News)
  Olo 是一个开源桌面环境项目，致力于还原 BeOS 的轻量、流畅与模块化设计理念。项目提供了自定义窗口管理器、应用框架与主题系统，旨在为寻求传统桌面体验的 Linux 用户提供轻量级替代方案，同时也作为研究极简操作系统设计的实验平台。
- [Unbricking six Google WiFi pucks for $7, by rubberducking Claude past every wall](https://ollyconn.com/2026/05/27/unbricking-six-google-wifi-pucks/) (Hacker News)
  作者花费 7 美元通过“橡皮鸭子”技术，即用 Claude 大模型逐步绕过 Google WiFi  puck 的固件限制，成功恢复六台设备功能。文章详细记录了提示工程与固件逆向的结合过程，为嵌入式设备救援与大模型在硬件调试中的应用提供了有趣的实践案例。
