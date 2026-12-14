# VolVis

**[在线查看 / Open the gallery](https://s-yuan137.github.io/volvis/)** · **[渲染器源码 / Renderer source](https://github.com/S-Yuan137/interactive_volume_renderer)**

| 数据集 / Dataset | 查看 / View | 文件大小 / File size |
| --- | --- | --- |
| Clump | [打开 / Open](https://s-yuan137.github.io/volvis/Clump.html) | 41.7 MiB |
| Core | [打开 / Open](https://s-yuan137.github.io/volvis/2890cluster3Core.html) | 45.8 MiB |
| PPV · NGC 2264 | [打开 / Open](https://s-yuan137.github.io/volvis/PPV.html) | 1.4 MiB (FITS sample) |

## 中文

在浏览器中交互查看和旋转三维体积渲染。首页和模型查看器均提供中英语言切换，并记住你的选择。

1. 打开在线查看器，选择数据集。
2. 等待数据加载；文件较大，首次打开可能需要一些时间。
3. 拖动鼠标旋转，滚轮缩放，按空格暂停或继续播放。Clump 和 Core 的控件默认隐藏，按 H 或点击“显示控件”即可展开；按 H 或点击“隐藏控件”可再次隐藏。

Clump 和 Core 需要 WebGL 2 和 WebM 视频解码。Core 还需从 jsDelivr 加载渲染组件。

### 查看 PPV

打开 PPV 页面后，选择 **查看示例** 可载入 `NGC2264_L_acorns_idx_32463_maksed_cube.fits` 的 NGC 2264 观测数据及预设显示配置。也可以拖入或选择自己的未压缩 FITS 数据立方体。浏览器使用本机算力与存储生成分辨率节点，所选文件留在本机。PPV 控件默认可见，可以切换速度分箱、编辑不透明度、导出 PNG 或离线 HTML。浏览器需支持 WebGL 2、Web Workers 和 OffscreenCanvas。

感谢 Mr. Zhuangzi 提供 FITS 示例数据立方体 `NGC2264_L_acorns_idx_32463_maksed_cube.fits`。

较大的数据立方体适合先用 IVR 烘焙再打包成 HTML，可调整仪器光谱分辨率、强度范围等更多参数。

渲染器已按 Apache-2.0 开源。源码仓库提供安装说明、输入格式和真实 CoreFinder 样本，可用自己的数据生成交互式查看器。[Interactive Volume Renderer](https://github.com/S-Yuan137/interactive_volume_renderer)

## English

Explore and rotate interactive 3D volume renderings in your browser. The gallery and model viewers offer Chinese and English, and remember your language preference.

1. Open the gallery and choose a dataset.
2. Wait for the data to load. These are large files, so the first visit may take a little time.
3. Drag to rotate, scroll to zoom, and press Space to pause or resume. Clump and Core start with controls hidden. Press H or click "Show controls" to reveal them; press H or click "Hide controls" to hide them again.

Clump and Core require WebGL 2 and WebM video decoding. Core also loads rendering components from jsDelivr.

### View PPV

Choose **View example** on the PPV page to open the observed NGC 2264 cube `NGC2264_L_acorns_idx_32463_maksed_cube.fits` with its preset display settings. You can also select or drop your own uncompressed FITS cube. The browser prepares the resolution nodes using your device's compute and storage. Your selected files stay on your device. PPV controls start visible. Use them to change velocity bins and opacity, and export a PNG or offline HTML. The browser needs WebGL 2, Web Workers and OffscreenCanvas.

Thank you to Mr. Zhuangzi for providing the example FITS cube `NGC2264_L_acorns_idx_32463_maksed_cube.fits`.

For large cubes, bake and package with IVR to control more settings, including the instrumental spectral resolution and intensity range.

The renderer is open source under Apache-2.0. Find installation instructions, the input format, and real CoreFinder samples in the source repository to build a viewer for your own data. [Interactive Volume Renderer](https://github.com/S-Yuan137/interactive_volume_renderer)

## 重建 PPV 页面 / Rebuild the PPV page

在已安装 IVR 的源码仓库根目录运行命令，将生成的 `dist/PPV.html` 复制到 VolVis 仓库根目录。

Run this from the IVR checkout with IVR installed, then copy the generated `dist/PPV.html` to the VolVis repository root.

```sh
python -m interactive_volume_renderer fits-viewer --example-fits examples/NGC2264_L_acorns_idx_32463_maksed_cube.fits --example-settings examples/NGC2264_L_acorns_idx_32463_viewer_settings.json --output dist/PPV.html
```
