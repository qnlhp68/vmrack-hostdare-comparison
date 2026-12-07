# VMRack 对比 HostDare：同价位 2核2G 差在哪？建站和代理该各买哪家？（附套餐对照与退款政策）

同样 2 核 2G、同样洛杉矶机房，VMRack 的 L2 套餐给 5Gbps 端口和 3TB 月流量，月付 $7.88；HostDare 的 SSD2 是 2TB 流量，官网标价年付 $70.99，第三方比价站记录的季付价 $23.97 折下来约 $7.99/月。端口和流量 VMRack 给得更大方，硬盘 HostDare 多 20G。

两家真正分开的地方在另一条产品线。HostDare 的招牌是 CN2 GIA 回程，这条线路只出现在 CSSD 和 CKVM 系列里，SSD2 走的还是普通线路。想买 HostDare 那条线，得往上加钱，同时接受 30–100Mbps 的端口。

下面把三件事讲清楚：同价位两家各给了什么、VMRack 现在到底能不能买到、退款和线路上分别有哪些坑。

> **选购速览**
> 要大端口、大流量、自己挑线路，预算压在 $10/月上下：VMRack 的 L2 系列，2核2G 那款 $7.88/月，库存不稳，下单前先看有没有货。
> 要电信 CN2 GIA 的稳定回程，能接受 30–100Mbps：HostDare CSSD1（$55.99/年，1核1G/25G NVMe/600GB/50Mbps）或 CKVM1（$55.99/年，1核756M/35G HDD/500GB/50Mbps）。
> 预算压到 $30/年以内：HostDare SSD0（$25.99/年，1核512M/10G/500GB/300Mbps）；VMRack 的低价档要看当天库存。

👉 [查看 VMRack 当前在售套餐与库存状态](https://vmrack.net/pricing?ref_code=5whBVvrNuhh)

## 同价位硬碰硬：$7.88 和 $7.99 买到的东西不一样

先把两家的 2核2G 档摆在一起，这是唯一一组配置和价位都对齐、可以直接逐项比的组合。

| 维度 | VMRack L2.VPS.DC2.2C2G.Base | HostDare SSD2 |
| --- | --- | --- |
| 价格 | $7.88/月（月付） | $23.97/季（约 $7.99/月）；官网 $70.99/年 |
| CPU / 内存 | 2核 / 2G | 2核 / 2G |
| 存储 | 30G | 50G NVMe |
| 带宽 | 5Gbps | 300Mbps（官网标价）/ 1Gbps（比价站记录） |
| 月流量 | 3TB | 2TB |
| 线路 | L2 普通线路（163、CMI 一类） | SSD 系列普通线路，非 CN2 GIA |
| 退款 | 无公开政策 | 3 天内，仅限 GIA 系列，SSD2 不适用 |
| 机房 | 洛杉矶 | 洛杉矶 |

表里最容易被跳过的一行是"线路"。这个价位两家卖的都是能用但不优化的机器，谁也没把精品回程放进来。VMRack 的 L2 走 163、CMI 这类普通回程；HostDare 的 SSD2 也不是它家宣传里的 CN2 GIA。想在这两个价位上找 CN2 GIA，两边都没有。

差别在资源怎么分配。VMRack 把端口拉到 5Gbps、流量给 3TB，明显是冲着跑量去的；HostDare 硬盘多 20G，端口按官网标价表是 300Mbps，流量 2TB。挂下载站、做图床、跑同步，VMRack 这档更宽松；需要 50G 硬盘装东西，HostDare 更合适。

计费周期也得算进去。VMRack 这款月付 $7.88，随时可以停；HostDare 官网是年付 $70.99，比价站记录的季付 $23.97 折下来约 $7.99/月。一次性掏 70 美元和每月掏 8 美元，对只是想试一个月的人不是一回事。

## VMRack 现在到底能买到什么

vpsclub 在 7 月的测评里写 VMRack 有 36 款在售、最低 $5.66/月起。这个数字到 12 月不能直接用了。VMRack 的 SKU 按批次放库存，低价档经常整档售罄。

11 月初的一份实测记录显示，云服务器那几档页面标着"已售罄"，当时能下单的最便宜一款是 $286/月的无限流量机型。11 月下旬的比价站记录里，L2.VPS.DC2.2C2G.Base 又显示有货，$7.88/月，90 天内只补过 1 次。12 月初的补货监控里，挂着库存的是 DC1 的三款不限流量机型，$66/月起。

三份记录说的是同一件事。低价档不是随时买得到，你点进去看到"售罄"不奇怪，看到有货也别拖太久。

VMRack 官网定价页当前完整公示的是裸金属六款，云服务器和不限流量机型按线路分档，价格随库存调整。下表按已核验到的方案整理，两款流量计费型的最低档能不能下单，取决于当天库存。

| 套餐 | CPU / 内存 / 存储 | 流量与带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| L2.VPS.DC2.2C2G.Base | 2核 / 2G / 30G | 3TB / 5Gbps | $7.88/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC1.2C2G.Base | 2核 / 2G / 20G | 不限 / 100Mbps | $66/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC1.2C4G.Plus | 2核 / 4G / 40G | 不限 / 200Mbps | $129/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC1.4C4G.Pro | 4核 / 4G / 50G | 不限 / 500Mbps | $309/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.BVPS.DC2.2C2G.Base | 2核 / 2G / 20G | 不限 / 50Mbps | $286/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.BVPS.DC2.2C4G.Plus | 2核 / 4G / 40G | 不限 / 100Mbps | $569/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.BVPS.DC2.4C4G.Pro | 4核 / 4G / 50G | 不限 / 200Mbps | $1,129/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| bms.s1g.xlarge | 18C/36T / 64G DDR4 / 1.6TB NVMe | 100Mbps，最高 1Gbps | $860/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| bms.s1g.2xlarge（售罄） | 36C/72T / 64G DDR4 / 1.6TB NVMe | 100Mbps，最高 1Gbps | $879/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| bms.i1g.2xlarge | 20C/40T / 64G DDR4 / 3.2TB NVMe | 100Mbps，最高 1Gbps | $919/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| bms.s1c.4xlarge | 36C/72T / 256G DDR4 / 3.2TB NVMe | 100Mbps，最高 1Gbps | $969/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| bms.i1c.4xlarge | 36C/72T / 128G DDR4 / 6.4TB NVMe | 100Mbps，最高 1Gbps | $979/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| bms.i1c.8xlarge | 40C/80T / 128G DDR4 / 6.4TB NVMe | 100Mbps，最高 1Gbps | $999/月 | [查看](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |

VMRack 官网把回程分成三档：Premium 走 CN2、9929、CMIN2，Platinum 走 163、10099、CMI，Global BGP 走 Cogent、Arelion。第三方测评里说的 L3 对应精品线路，L1、L2 对应普通线路，DC1 那三款 BVPS 就标着"无优化"。官网宣传中国大陆延迟低至 120ms，这是商家给出的下限数字，实际多少取决于你所在城市和走哪条回程。

👉 [按线路和库存筛选 VMRack 在售方案](https://vmrack.net/pricing?ref_code=5whBVvrNuhh)

## VMRack 的 L1/L2/L3 怎么选

选线的规则可以压成一句：建站选 L1 或 L2，代理选 L3。

依据是磁盘 IO。9 月那份第三方实测里，L1 和 L2 的磁盘读写能到 2000+/1000+ MB/s，L3 只有 324/324 MB/s。跑 WordPress、数据库、频繁读写文件的应用，324MB/s 会明显拖后腿；跑代理主要吃网络，磁盘慢一点感知不强。

CPU 那边三个套餐的单核跑分都在 1400 多，属于中下水平。两核跑个小站或轻量 API 够用，别指望扛高并发。同一份测评给的编辑评分是 6.3/10，实测评级 E4/6.0/10，来源单一，当参考就好。

这批数据测的是 9 月在售的套餐，现在货架上的 SKU 已经换过一轮，BVPS 系列和当时不是同一批机器。数值可以看趋势，别当成现在每一款的确切性能。

还有一个坑写在测评原文里：商家标的线路是 Cogent、Arelion、163、AS4837，但不同套餐的实际组合不同，下单前务必确认你买的这款走哪条线。代理用途尤其要看这一条，L3 之所以贵，贵的全在回程上。

## HostDare 的四条产品线：买错系列等于白花钱

HostDare 的产品线分得比 VMRack 清楚，坑在名字像、线路不一样。

SSD 和 HDD 系列是普通线路，便宜，适合对国内访问没特殊要求的建站和跑程序。CSSD 和 CKVM 才是 CN2 GIA，前者 NVMe、后者 HDD，同线路不同硬盘。QSSD 和 QKVM 走 CN2 GT 加联通、移动，价格比 GIA 低一截，算折中。日本有两个系列，JSSD 走大阪 SoftBank 上行，NKVM 走大阪 NTT。

CN2 GIA 只出现在 CSSD 和 CKVM 里。冲着"HostDare 的 CN2 GIA"去买 SSD 系列或促销款，拿到的是普通线路，钱花了但没买到想要的东西。

下表是官网标价，不含优惠码：

| 系列 / 套餐 | CPU / 内存 / 存储 | 带宽 / 月流量 | 年付价格 |
| --- | --- | --- | --- |
| SSD0（普通） | 1核 / 512M / 10G NVMe | 300Mbps / 500GB | $25.99 |
| SSD1（普通） | 1核 / 1G / 25G NVMe | 300Mbps / 1TB | $39.99 |
| SSD2（普通） | 2核 / 2G / 50G NVMe | 300Mbps / 2TB | $70.99 |
| CSSD0（CN2 GIA） | 1核 / 512M / 10G NVMe | 30Mbps / 250GB | $32.39 |
| CSSD1（CN2 GIA） | 1核 / 1G / 25G NVMe | 50Mbps / 600GB | $55.99 |
| CSSD2（CN2 GIA） | 2核 / 2G / 50G NVMe | 60Mbps / 1TB | $85.99 |
| CKVM1（CN2 GIA + HDD） | 1核 / 756M / 35G HDD | 50Mbps / 500GB | $55.99 |
| QKVM1（亚洲优化） | 1核 / 756M / 35G HDD | 50Mbps / 600GB | $39.99 |
| HDD1（大硬盘） | 1核 / 1G / 50G HDD | 500Mbps / 1TB | $39.99 |
| JSSD0（日本 SoftBank） | 1核 / 768M / 10G NVMe | 30Mbps / 250GB | $45.99 |
| NKVM0（日本 NTT） | 1核 / 768M / 10G NVMe | 300Mbps / 500GB | $35.99 |

延迟方面，多个测评口径都在 180ms 上下，一个写 182ms，一个写 180ms 左右。电信段表现最好，在 130–165ms；联通 200–315ms；移动波动较大。带宽是硬伤，CN2 GIA 系列只给 30–100Mbps，跑大文件下载会明显慢。

联通和移动的回程是否也走精品线路，各来源说法不一致，能确认的只有电信方向是 CN2 GIA。你主要用联通或移动的话，下单前自己 traceroute 一遍更稳妥。

## 退款、换 IP、续费：下单前要确认的三件事

HostDare 支持 3 天内退款，只限 CN2 GIA 系列。CN2 GT 和促销款不享受退款，退款会扣 $0.5–1 手续费。换 IP 也是 3 天内免费，超过 3 天收费，必须发工单走人工，没有自助按钮。

VMRack 这边，退款政策查不到公开说明。第三方比价站对这款的退款政策标的是 Unknown，也没有试用和换 IP 政策的公开记录。这不等于它一定不给退，只是目前没有可核验的答案。买月付两三百美元的 BVPS 或八百多美元的裸金属之前，先开工单问清退款条件再付款。

续费同价这件事，VMRack 在无限流量档位的页面上逐档写了"续费每月 X 美元"，意思是月付续费不涨。HostDare 的年付套餐续费是否同价，公开页面没有明确承诺，买之前问一句。

## 按场景给结论

只建站、对国内延迟不敏感：VMRack 的 L1 或 L2。磁盘 IO 2000+ 是这两条线最实在的优点，价格也压得住。买不到低价档就换 HostDare 的 SSD1（$39.99/年）或 HDD1（$39.99/年，50G HDD/500Mbps）。

要国内回程稳、访问者以电信为主：HostDare 的 CSSD1 或 CKVM1，都是 $55.99/年。CSSD1 是 25G NVMe，CKVM1 是 35G HDD，同价同线路，看你更在意硬盘速度还是容量。

跑代理、要三网优化回程：VMRack 的 L3 系列。现在能核验到的 L3 机型是不限流量那三款，$286/月起，磁盘 IO 参考 9 月实测的 324MB/s。预算没到那个量级，HostDare 的 QKVM1（$39.99/年，CN2 GT 折中线路）更现实。

预算 $30/年以内：HostDare SSD0，$25.99/年，1核512M/10G/500GB，够跑一个静态站或轻量服务。VMRack 的 $5.66 那档现在不一定买得到。

面向日本或亚太：HostDare NKVM0，$35.99/年，768M/10G/500GB/300Mbps，大阪 NTT 上行。

下单前最后确认两件事。一是你要买的这款具体走哪条回程，两家的线路标注都有同名不同线的情况；二是退款条件，HostDare 只退 GIA 系列，VMRack 目前没有公开政策。

👉 [去 VMRack 看今天的库存和线路标注](https://vmrack.net/pricing?ref_code=5whBVvrNuhh)
