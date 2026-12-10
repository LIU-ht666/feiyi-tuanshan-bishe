# 阶段三：端侧 LoRA 生图、新型显示载体与模块化展亭结构调研

> 本阶段聚焦 **近 1–2 年（2025–2026）端侧 AI 生图创新** 与 **替代传统投影的新型显示/模块化物理结构方案**，所有链接均经检索核验。

---

## 1. 端侧轻量 LoRA 非遗纹样生图（替代 TouchDesigner，内置显卡本地离线运行）

1. **AI-driven innovation in the digital design of intangible cultural heritage** (SPIE Conference Proceedings, 2026-01)
   - 链接：https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14018/140180P/AI-driven-innovation-in-the-digital-design-of-intangible-cultural/10.1117/12.3088896.full
   - **关键工程数据（可直接写进论文）**：基于 LoRA 的消费级本地生图方案，在 **≥8 GB 显存的消费级显卡**上即可运行（显存占用约 **7.8 GB**，20 步推理单张高分辨率设计仅需 **8.3 秒**），风格识别准确率达 **92.7%**（超越未微调基线 78.4%），设计探索效率提升 5.7 倍。证明“展亭底座内置消费级独立显卡跑本地 LoRA”完全可行。
2. **Intangible Cultural Heritage Spatial Pattern Generation Based on Retrieval-Augmented and Controllable Diffusion** (2026-09)
   - 链接：https://www.researchgate.net/publication/414202809_Intangible_Cultural_Heritage_Spatial_Pattern_Generation_Based_on_Retrieval-Augmented_and_Controllable_Diffusion
   - **核心启发**：将“检索增强（RAG/知识图谱）”与“可控扩散模型（Controllable Diffusion）”结合生成非遗空间纹样，恰好对应本毕设“RAG 基因图谱检索约束 → 本地 LoRA 扇面生图”的闭环链路。
3. **A Lightweight Diffusion Framework for Cultural Pattern Generation Using LoRA** (MDPI / JFBI, 2025-12 / 2026-01)
   - 链接：https://www.mdpi.com/2617-8699/18/4/337
   - **核心启发**：在受限算力下使用轻量 LoRA 微调生成传统复杂纹样（epoch=100, batch_size=2），验证了小样本非遗纹样微调的高保真度（SSIM）。
4. **Generative AI for Cultural Heritage: LoRA-Fine-Tuned Diffusion Models** (MDPI Applied Sciences, 2026-05)
   - 链接：https://www.mdpi.com/2076-3417/16/9/4427
   - 链接2（2025-12 剪纸 LoRA）：https://www.mdpi.com/2076-3417/16/1/11
   - 链接3（2025-06 LCM-LoRA 苗族蜡染快速生成）：https://www.mdpi.com/2227-7390/13/12/1947 （LCM-LoRA 可进一步将端侧生图压缩至 4–8 步，实现 1–2 秒实时交互体验）。

---

## 2. 替代“投影仪”的新型显示载体：透明 OLED 与彩色电子纸（E-Ink）

### 方案 A：透明 OLED（虚实叠加，科技感与文人雅致兼具）
1. **LG OLED & Suh Do Ho（徐道获）Frieze Seoul 透明水墨艺术展** (Dezeen, 2024-09)
   - 链接：https://www.dezeen.com/2024/09/10/lg-oled-frieze-seoul-suh-do-ho-suh-se-ok-video/
   - **设计参考**：用透明 OLED（LG OLED T）叠加呈现水墨书法笔触的动态过程，同时透过屏幕看到后方真实空间/实物——非常适合在**实体素白绢宫扇前方立一块透明 OLED**，将 AI 生成的纹样与工艺解析悬浮叠印在真实团扇上。
2. **Transparent OLEDs Enter Museums（2026 博物馆透明 OLED 应用综述）**
   - 链接（2026-05）：https://www.tviewdisplay.com/knowledge/transparent-oleds-enter-museums-bringing-millennia-old-artifacts-to-life
   - 链接（2026-09 博古/书画/青铜器馆透明屏应用）：http://www.szspt.net/en/news/5

### 方案 B：彩色电子纸（E-Ink ePaper）嵌入真竹扇框（强抗环境光 + 极像真绢宣纸）
1. **Estonian National Museum（爱沙尼亚国家博物馆 850+ 块电子纸展陈系统）**
   - 链接（Artec Design）：https://artecdesign.ee/portfolio/e-ink-displays-for-museums-galleries-multilingual-exhibitions/
   - 链接（TintTech）：https://tinttech.io/multilingual-exhibition-with-epaper-signage-at-the-estonian-national-museum/
   - **设计参考**：电子纸**自身不发光、依靠环境光漫反射成像**，在商场/户外强光下不仅不反光发白，视觉质感还极度接近真实宣纸/绢面，且断电后图案依然留存。把彩色 E-Ink 屏嵌入真实苏州竹制团扇框，AI 出图后像墨迹晕染般定格在扇面上，观众可拿在手中观摩。

---

### 方案 C：透明 OLED 预览 + 实体团扇即时打印（最贴合“平展团扇”文创带走需求）
* **工程与体验优势**：苏州团扇为平面形制（不同于有折痕的折扇），端侧 LoRA 生成纹样后，经透明 OLED/触控屏确认，直接驱动内置小型彩色打印机输出在**模切好的预设扇形卡纸/丝绢贴纸**上，观众现场贴合预制竹扇骨即可带走实体团扇，成本低、获得感极强。

## 3. 硬件传感与模块化快拆结构参考

1. **识材壁：电容触摸传感器（隔层感应真竹/木/绢材质）**
   - 参考 Garamantis 电容识别技术与 *Salt Worldwide* 展：https://www.garamantis.com/en/blog/multitouch-object-recognition-capacitive-advantages-and-disadvantages/
   - **工程要点**：将电容电极（如 MPR121 / TTP223 + 铜箔/透明 ITO 膜）藏在竹片、檀香木、真丝绢、宣纸标本**背面**（非金属材质厚度 1–5mm 内均可稳定穿透感应），表面完全无开孔、无外露电子件，背面可加亚克力导光板做透光背光，同步联动定向音响与微弱扩香阀。
2. **可拆解/拼接模块化展亭结构（Modular Knock-down / Flat-pack）**
   - 参考模块化快拆展陈系统（Fastand 2026-10）：https://www.fastand.uk/stand-fiera/
   - 参考平板快装独立展架（Luminati Flat Pack）：https://www.luminati.co.uk/flat-pack-free-standing-retail-display-stand/
   - **结构建议**：将微展亭拆分为标准接口的 5 大模块——① 带万向轮与端侧显卡主机的底盘模块；② 识材壁屏风模块；③ 习艺台（磨扇骨阻尼+光影）模块；④ 成扇台（实体基因令牌+AI显示）模块；⑤ 顶部苏式格栅光影顶盖。既可围合为 1.5m×1.5m 独立雅亭，也可拆解平铺转运或一字靠墙排开。
