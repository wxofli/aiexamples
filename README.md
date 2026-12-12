# AI 作品实测

记录我用生成式 AI 做的交互作品。每个例子都保留可运行文件、实际截图和实现拆解。

## 01 · VX-01 VEGA

[打开 3D 查看器](https://wxofli.github.io/aiexamples/gundam.html) · [下载单文件](https://raw.githubusercontent.com/wxofli/aiexamples/main/gundam.html)

用 MiniMax M4 生成的高达风格机甲，非官方作品。文件共 966,335 字节，内含 Three.js r165。下载后用支持 WebGL 2 的浏览器打开，无需安装依赖。

<img src="previews/01.jpg" width="31%" alt="标准三色半身"><img src="previews/03.jpg" width="31%" alt="零件拆解"><img src="previews/04.jpg" width="31%" alt="赤红涂装">

### 试着拆一次

拖动旋转，滚轮缩放。按 E 展开零件，再按 E 合拢。按 C 比较涂装，数字 1–6 切换姿态，H 隐藏界面，P 截图。

### 为什么不到 1 MB？

查看器统计出 83 个零件、50,124 个三角面。文件里保存了生成几何体的代码，浏览器打开后才构建模型。可以在 [gundam.html](gundam.html) 里搜索以下函数，观察同一套模型怎样变化。

- **拆解** — `R.setExplode` 把每个零件预设的位移向量乘以展开比例。滑块拉到 70% 时，肩甲和手臂各自走完对应路径的七成。它展示的是预设分离效果，不能据此判断实体能否装配。
- **换色** — `G.applyScheme` 更新着色器的调色板。对照左右两张半身图，胸口和外甲换了颜色，刻线仍在原位。

本次归档的是生成好的 HTML，未包含独立构建工程。[Three.js MIT 许可](THREE-LICENSE.txt)
