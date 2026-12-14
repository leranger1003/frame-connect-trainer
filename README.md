# 车架连线训练器 · Frame Connect Trainer

**▶ 在线试玩 / Play online：https://leranger1003.github.io/frame-connect-trainer/**
打开后点一下进入，自动识别手机或电脑给出推荐版本。
Click to enter — mobile or desktop is detected for you.

直接开 / Direct links：[桌面版 Desktop](https://leranger1003.github.io/frame-connect-trainer/desktop.html) ｜ [移动版 Mobile](https://leranger1003.github.io/frame-connect-trainer/mobile.html)

32 个端点，连成 52 根管，把一副巴哈钢管车架的拓扑自己拼一遍。
Connect 32 nodes into the 52 tubes of a Baja tubular space frame, and rebuild its topology by hand.

来历：毕设「悬架硬点驱动的钢管车架参数化建模」的副产品——先给自己核对拓扑，后来发现训练新队员认车架更合适。
Origin: a side product of my thesis on hardpoint-driven parametric modelling of tubular space frames — first a topology check for myself, then a trainer for new team members.

## 怎么玩 / How to play

- **电脑 Desktop**：左键依次点两个端点连一根管，双击管线删除；中键平移、中键 + 左键旋转、滚轮缩放（同 CATIA 习惯）。
  *Left-click two nodes to weld a tube, double-click a tube to delete it. Middle-drag to pan, middle + left to orbit, wheel to zoom (CATIA-style).*
- **手机 Mobile**：轻点两个端点连管；单指旋转、双指平移与缩放。
  *Tap two nodes to weld a tube; one finger orbits, two fingers pan and zoom.*
- 连完点「提交连线」，对着标准答案（52 根）看正确率，可反复重连重提交。
  *Hit Submit to score against the 52-tube reference, and re-submit as often as you like.*

## 文件 / Files

`index.html` 入口（识别设备，推荐版本；点按钮进入）· entry page, device-aware ·
`desktop.html` · `mobile.html` · `mark.png` / `mark_rev.png` 队徽（已内联 · inlined）· `LICENSE`.
纯 HTML + 原生 JS，单文件零依赖 / plain HTML + vanilla JS, single file, no dependencies.

页面坐标为等比缩放的示意尺寸，不含真实赛车几何。
Coordinates are scaled for illustration only — not real vehicle geometry.

---

Powered by Conception Baja · 吉林大学肯赛巴哈越野车队
代码 MIT 授权，队徽与 “CONCEPTION” 字样不在此列 / Code under MIT; the team crest and “CONCEPTION” wordmark are excluded.
