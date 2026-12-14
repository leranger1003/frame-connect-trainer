# 车架连线训练器 · Frame Connect Trainer

**▶ 在线试玩：https://leranger1003.github.io/frame-connect-trainer/** — 打开后点一下进入（自动识别手机/电脑，给出推荐版本），不用安装、不用部署。

也可以直接开 [桌面版](https://leranger1003.github.io/frame-connect-trainer/desktop.html) ｜ [移动版](https://leranger1003.github.io/frame-connect-trainer/mobile.html)。

屏幕上散落着车架的 32 个端点，点两个点就连一根管，试着把整副钢管车架拼出来——标准答案 52 根。连完提交，看正确率和一场像素烟花。

Thirty-two frame nodes float in 3D. Click two of them to weld a tube, and try to rebuild the whole steel space frame — 52 tubes in the reference. Submit to see your score.

这是毕设做「悬架硬点驱动的钢管车架参数化建模」时顺手写的小插曲：本来只是核对车架拓扑用，后来发现拿来训练新队员认车架挺合适，就留了下来。

## 怎么玩

- **电脑**：左键依次点两个端点连管，双击管线删除；中键平移、中键 + 左键旋转、滚轮缩放（同 CATIA 习惯）。
- **手机**：轻点两个端点连管；单指旋转、双指平移与缩放。
- 连完点「提交连线」，对照标准答案与正确率，可反复重连重提交。

## 文件

`index.html` 入口（识别设备，推荐对应版本；点按钮进入）、`desktop.html`、`mobile.html`、`mark.png` / `mark_rev.png` 队徽（已内联）、`LICENSE`。纯 HTML + 原生 JS，单文件零依赖。

页面坐标为等比缩放后的示意尺寸，不含真实赛车几何。

---

Powered by Conception Baja · 吉林大学肯赛巴哈越野车队。代码 MIT 授权，队徽与 “CONCEPTION” 字样不在此列。
