# 巴哈车架连线训练器 · Baja Frame Connect Trainer

> 屏幕上散落着车架的 32 个端点，点两个点就连一根管。看看你能不能把整副钢管车架还原出来——标准答案 52 根。连完提交，会看到正确率和一场像素烟花。
>
> 它就是毕设做车架参数化建模时顺手写的一个小插曲：本来只是给自己核对车架拓扑用的，后来发现拿来训练新队员认车架挺合适，就留了下来。

Thirty-two frame nodes float in 3D. Click two of them to weld a tube, and try to rebuild the whole steel space frame — 52 tubes in the reference. Submit to see your score and a pixel fireworks show.

It began as a side project during my thesis on parametric frame modelling: first a quick way to check my own frame topology, then a handy little trainer for new team members learning the layout.

纯 HTML + 原生 JS（SVG + Canvas），**单文件、零依赖、无需安装**，双击即玩，也能直接部署到 GitHub Pages。

---

## 两个版本

| 版本 | 文件 | 适用 | 操作方式 |
|---|---|---|---|
| 桌面版 | `desktop.html` | 电脑 / 鼠标 | 中键拖动＝平移　·　中键＋左键拖动＝旋转　·　滚轮缩放　·　左键点两个端点＝连一根管　·　双击线＝删除 |
| 移动版 | `mobile.html` | 手机 / 平板 / 触屏 | 单指拖动＝旋转　·　双指拖动＝平移　·　双指捏合＝缩放　·　轻点两个端点＝连一根管 |

桌面版沿用 CATIA 的鼠标习惯；移动版按触屏重新设计，工具栏在底部、按钮适合拇指点按。

---

## 玩法

1. 依次点两个端点，连成一根管；
2. 尽量还原整个车架结构（共 52 根标准管）；
3. 连完点「提交」——**提交后才能看标准答案对照**；
4. 首次提交后，车架视图上方会放一场**像素风烟花**（在视图区域内播放，不遮挡画面）；烟花落定后，右上角**盖下完成印章**（细环 + 红色弧线扫过 + 队徽），随后底部浮出成绩卡：正确率环形进度 + 正确 / 多余 / 漏连三项统计。

正确率越高，烟花的爆点越多。提交过之后按钮变为「重新提交」，改完线可以随时再评一次。

辅助功能：撤销一根、清空、显示端点编号、隐藏地面/坐标、四个标准视角（等轴测 / 俯视 / 侧视 / 正视）。

---

## 品牌与配色

本项目由 **吉林大学肯赛巴哈越野车队（Conception Baja）** 制作，界面细节使用车队队徽：

- 全页只在**完成印章**内出现一次队徽（深底反白版），不重复铺陈；
- 页面图标（favicon）使用队徽原色版；
- 顶栏只保留中文标题，不放英文副标与徽章。

配色以深灰蓝界面 + 暖金/薄荷绿功能色为主，**红色只作为队徽与印章弧线的点缀**，不参与大面积界面着色，保证长时间观看不刺眼。

`mark.png`（原色）与 `mark_rev.png`（反白）为**裁去横杠与中文队名的图形部分**，已内联进两个 HTML，单文件打开也不会缺图。

---

## 说明

- 32 个端点是真实车架拓扑中参与管件的端点；52 根是标准答案（简化自一个巴哈钢管车架模型）。
- 圆点＝L 侧（左），三角＝R 侧（右）。
- 灰网格是地面 Z=0；左下角红/绿/蓝三色箭头是 X/Y/Z 坐标轴（X 向后、Y 向右、Z 向上）。
- 坐标为缩放后的示意尺寸，不含真实赛车几何与实验数据。

---

## 部署到 GitHub Pages

1. 新建仓库，上传 `index.html`、`desktop.html`、`mobile.html`、`mark.png`、`mark_rev.png`、`README.md`、`LICENSE`；
2. Settings → Pages → Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存；
3. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` —— 入口页会**按设备自动进入**手机版或桌面版。

`index.html` 是入口页：手机（含微信内置浏览器）自动进 `mobile.html`，电脑进 `desktop.html`，页面上也保留手动切换按钮。

---

## 许可

代码本体为 **MIT License**，可自由使用、修改、二次发布。

**队徽与 "CONCEPTION" 字样不在 MIT 授权内**：`mark.png`、`mark_rev.png` 为吉林大学肯赛巴哈越野车队
所有，仅用于标识项目来源，不可复制、修改、再分发或商用。详见 `LICENSE` 末尾声明。

## 数据说明

页面中的端点坐标为**等比缩放后的示意尺寸**（相对拓扑与比例保留，绝对尺度不可反推），
不代表任何实车几何；仅用于结构认知练习。
