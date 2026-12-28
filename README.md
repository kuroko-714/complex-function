# 复变自习室 · Complex Analysis Study Room

[中文](#中文) · [English](#english) · [下载网页 / Download HTML](https://github.com/kuroko-714/complex-function/raw/HEAD/index.html)

一份可以离线使用的《复变函数与积分变换》复习网站。  
A single-file study guide for complex analysis and Fourier transforms, with lessons and exercises in Chinese.

![复变自习室首页，展示章节、学习进度与每日一题 / Dashboard showing chapters, progress and the daily question](preview.png)

## 中文

复习闭路积分时，试着把积分圆的半径从 0.5 调到 2。第 3.3 节的图会显示奇点何时落在圆外、圆上和圆内，并解释每种情况下如何选用柯西积分公式。

### 开始使用

1. [下载 index.html](https://github.com/kuroko-714/complex-function/raw/HEAD/index.html)，用浏览器打开。也可以在仓库首页选择 **Code → Download ZIP**，解压后双击 `index.html`。
2. 在「章节学习」里选一节，先试做例题，再展开分步解答。点「标记学完」记录进度。
3. 按 **Ctrl + K** 或 **⌘ + K** 搜索知识点和公式。试试「洛朗」「留数」或「时移」。
4. 在「自测练习」里按章出题或混合练习。选择题提交后立即显示解析，答错的题会进入「错题本」，再次答对后自动移出。

### 复习内容

| 章节 | 主题 | 小节 |
| --- | --- | ---: |
| 1 | 复数与复变函数，包括辐角、方根、点集、映射和极限 | 5 |
| 2 | 解析函数、柯西–黎曼方程、共轭调和函数与复变初等函数 | 3 |
| 3 | 复积分、柯西积分定理与公式、高阶导数和估计 | 4 |
| 4 | 复数项级数、收敛半径、泰勒展开与洛朗展开 | 4 |
| 5 | 孤立奇点、留数及其在定积分中的应用 | 3 |
| 8 | 傅立叶变换、单位冲激、时移与频移、卷积定理 | 3 |

沿用课程原章节编号。全站包含 **22 道分步例题、61 条公式、66 道单选题和 8 道综合计算题**。5 个交互图解分别演示辐角、积分圆与奇点、收敛圆、留数求和及矩形脉冲频谱。综合计算题提供提示和推导，适合在纸上独立完成后核对。

公式、字体、图形和题库均内嵌在 HTML 中，下载后可断网使用。学习进度、收藏和错题保存在当前浏览器的本地存储中。换设备、移动文件、更换浏览器或清除数据可能使原记录不可见。公开版的小节末尾列出参考课件名称，原始幻灯片由课程提供方管理。

## English

What happens when a contour crosses a pole? In §3.3, move the radius slider from 0.5 to 2. The plot shows when the pole lies outside the circle, on the path, or inside the circle. The explanation changes with the geometry.

### Quick start

1. [Download index.html](https://github.com/kuroko-714/complex-function/raw/HEAD/index.html) and open it in a modern browser. You can also select **Code → Download ZIP**, extract the archive and open `index.html`.
2. Choose a lesson under **章节学习**. Try the example, expand the solution, then select **标记学完** to record your progress.
3. Press **Ctrl + K** or **⌘ + K** to search. Try `Laurent`, `Cauchy`, or `Fourier`.
4. Under **自测练习**, choose a chapter or a mixed quiz. Each answer comes with feedback. The **错题本** review list keeps missed questions until you answer them correctly.

### Coverage

The six chapters follow the course numbering. Chapters 1–5 cover complex numbers and functions, analyticity, contour integration, power and Laurent series, and residues. Chapter 8 covers Fourier transforms, impulses, shifting, scaling and convolution.

The guide includes **22 lessons with worked examples, 61 formulas, 66 multiple-choice questions and 8 longer problems**. Five interactive plots explore arguments, contours, convergence, residues and the spectrum of a rectangular pulse. The interface and course material are in Chinese. This introduction is bilingual.

The HTML file bundles the question bank, math rendering code, fonts and graphics. It works offline without a build step or a server. Progress, bookmarks and missed questions stay in browser storage. Moving the file, switching browsers or clearing site data can make earlier records unavailable. The public edition cites the slide titles and omits the original slide files.

## 许可与致谢 / License and credits

原创代码与复习内容采用 [MIT 许可证](LICENSE)。KaTeX 和 Lucide 的许可及署名保留在 [index.html](index.html) 中。

The original code and study material are released under the [MIT License](LICENSE). The bundled KaTeX and Lucide components retain their license notices in [index.html](index.html).
