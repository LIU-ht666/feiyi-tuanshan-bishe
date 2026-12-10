# 阶段三：端侧 LoRA 生图、新型显示载体与模块化展亭结构调研

> 本阶段聚焦 **近 1–2 年（2025–2026）端侧 AI 生图创新** 与 **替代传统投影的新型显示/模块化物理结构方案**，所有链接均经检索核验并附 **GB/T 7714-2015** 引用格式。

---

## 1. 端侧轻量 LoRA 非遗纹样生图（替代 TouchDesigner，内置显卡本地离线运行）

1. **AI-driven innovation in the digital design of intangible cultural heritage** (SPIE, 2026-01)
   - 链接：https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14018/140180P/AI-driven-innovation-in-the-digital-design-of-intangible-cultural/10.1117/12.3088896.full
   - **关键工程数据（可直接写进论文）**：基于 LoRA 的消费级本地生图方案，在 **≥8 GB 显存的消费级显卡**上即可运行（显存占用 **7.8 GB**，20 步推理单张高分辨率设计仅需 **8.3 秒**），风格识别准确率达 **92.7%**（超越基线 78.4%），设计探索效率提升 5.7 倍。
   - 引用格式：`AI-driven innovation in the digital design of intangible cultural heritage[C]//Proceedings of SPIE, 2026, 14018: 140180P. https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14018/140180P/AI-driven-innovation-in-the-digital-design-of-intangible-cultural/10.1117/12.3088896.full.`

2. **Intangible Cultural Heritage Spatial Pattern Generation Based on Retrieval-Augmented and Controllable Diffusion** (2026-09)
   - 链接：https://www.researchgate.net/publication/414202809_Intangible_Cultural_Heritage_Spatial_Pattern_Generation_Based_on_Retrieval-Augmented_and_Controllable_Diffusion
   - **核心启发**：将“检索增强（RAG/知识图谱）”与“可控扩散模型”结合生成非遗空间纹样，恰好对应本毕设“RAG 基因图谱检索约束 → 本地 LoRA 扇面生图”的闭环链路。
   - 引用格式：`Intangible Cultural Heritage Spatial Pattern Generation Based on Retrieval-Augmented and Controllable Diffusion[EB/OL]. (2026-09-13)[2026-12-10]. https://www.researchgate.net/publication/414202809_Intangible_Cultural_Heritage_Spatial_Pattern_Generation_Based_on_Retrieval-Augmented_and_Controllable_Diffusion.`

3. **A Lightweight Diffusion Framework for Cultural Pattern Generation Using LoRA** (MDPI / JFBI, 2025-12 / 2026-01)
   - 链接：https://www.mdpi.com/2617-8699/18/4/337
   - 引用格式：`Wang J S, Xin X Y. A Lightweight Diffusion Framework for Cultural Pattern Generation Using LoRA[J]. Journal of Fiber Bioengineering and Informatics, 2025, 18(4): 337. https://www.mdpi.com/2617-8699/18/4/337.`

4. **Generative AI for Cultural Heritage & LCM-LoRA 快速生成** (MDPI, 2025–2026)
   - 链接1（2026-05）：https://www.mdpi.com/2076-3417/16/9/4427
   - 链接2（2025-12 剪纸 LoRA）：https://www.mdpi.com/2076-3417/16/1/11
   - 链接3（2025-06 LCM-LoRA 苗族蜡染快速生成，4–8 步 1–2 秒出图）：https://www.mdpi.com/2227-7390/13/12/1947
   - 引用格式：`Adaptive Stylized Image Generation for Traditional Miao Batik Using Style-Conditioned LCM-LoRA[J]. Mathematics, 2025, 13(12): 1947. https://www.mdpi.com/2227-7390/13/12/1947.`

---

## 2. 替代“投影仪”的新型显示与实体产出方案

### 方案 A：透明 OLED（虚实叠加预览）
1. **LG OLED & Suh Do Ho（徐道获）Frieze Seoul 透明水墨艺术展** (Dezeen, 2024-09)
   - 链接：https://www.dezeen.com/2024/09/10/lg-oled-frieze-seoul-suh-do-ho-suh-se-ok-video/
   - 引用格式：`Dezeen. LG OLED and Suh Do Ho present transparent digital works at Frieze Seoul[EB/OL]. (2024-09-10)[2026-12-10]. https://www.dezeen.com/2024/09/10/lg-oled-frieze-seoul-suh-do-ho-suh-se-ok-video/.`
2. **Transparent OLEDs Enter Museums（2026 博物馆透明 OLED 应用综述）**
   - 链接（2026-05）：https://www.tviewdisplay.com/knowledge/transparent-oleds-enter-museums-bringing-millennia-old-artifacts-to-life
   - 链接（2026-09）：http://www.szspt.net/en/news/5
   - 引用格式：`TView Display. Transparent OLEDs Enter Museums, Bringing Millennia-Old Artifacts to Life[EB/OL]. (2026-05-18)[2026-12-10]. https://www.tviewdisplay.com/knowledge/transparent-oleds-enter-museums-bringing-millennia-old-artifacts-to-life.`

### 方案 B：彩色电子纸（E-Ink ePaper）嵌入真竹扇框
1. **Estonian National Museum（爱沙尼亚国家博物馆 850+ 块电子纸展陈系统）**
   - 链接：https://artecdesign.ee/portfolio/e-ink-displays-for-museums-galleries-multilingual-exhibitions/
   - 引用格式：`Artec Design. E Ink Displays for Museums, Galleries & Multilingual Exhibitions[EB/OL]. [2026-12-10]. https://artecdesign.ee/portfolio/e-ink-displays-for-museums-galleries-multilingual-exhibitions/.`

### 方案 C：透明 OLED 预览 + 实体团扇即时打印（最贴合“平展团扇”文创带走需求）
* **工程与体验优势**：苏州团扇为平面形制（不同于有折痕的折扇），端侧 LoRA 生成纹样后，经透明 OLED/触控屏确认，直接驱动内置小型彩色打印机输出在**模切好的预设扇形卡纸/丝绢贴纸**上，观众现场贴合预制竹扇骨即可带走实体团扇，同时支持手机扫码保存高清电子图（同时满足 Kano `M-24` 与 `O-25`）。

---

## 3. 硬件传感与模块化快拆结构参考

1. **识材壁：电容触摸传感器（隔层感应真竹/木/绢材质）**
   - 参考 Garamantis 电容识别技术：https://www.garamantis.com/en/blog/multitouch-object-recognition-capacitive-advantages-and-disadvantages/
   - **工程要点**：将电容电极藏在竹片、檀香木、真丝绢、宣纸标本背面（1–5mm 内稳定穿透感应），表面无开孔、无外露电线，背面加亚克力导光板做透光背光。
2. **可拆解/拼接模块化展亭结构（Modular Knock-down / Flat-pack）**
   - 参考模块化快拆展陈系统（Fastand, 2026-10）：https://www.fastand.uk/stand-fiera/
   - 参考平板快装独立展架（Luminati）：https://www.luminati.co.uk/flat-pack-free-standing-retail-display-stand/
   - 引用格式：`Fastand. Exhibition Stand, 10 Surprising Modular Solutions For The Stand[EB/OL]. (2026-10-19)[2026-12-10]. https://www.fastand.uk/stand-fiera/.`
