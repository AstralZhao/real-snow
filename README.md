# Real Snow Add-on

Real Snow 可以在选中网格朝上的表面生成积雪。这份扩展取自上游 PR #2 的提交 `47e02c8`，扩展版本为 `1.3.2`，已在 Windows 版 Blender **5.2.5 LTS** 验证。[上游合并请求](https://projects.blender.org/extensions/real_snow/pulls/2)

**[下载可直接安装的 ZIP](https://github.com/AstralZhao/real-snow/releases/download/v1.3.2-blender-5.2.5/real_snow-pr2-47e02c8.zip)**

## 安装和使用

1. 在 Blender 的 **编辑 → 偏好设置 → 获取扩展** 中，打开右上角菜单，选择 **从磁盘安装**。
2. 选择下载的 `real_snow-pr2-47e02c8.zip`，安装并启用 **Real Snow**。
3. 在物体模式选中一个或多个网格，在 3D 视图按 **N** 打开侧栏。在 **Real Snow** 中调整覆盖率和高度，点击 **Add Snow**。

要限制积雪范围，可以在编辑模式选好面，再回到物体模式勾选 **Selected Faces**。覆盖率为零或输入面全部朝下时，插件会生成空的雪层对象。

下图是默认参数生成的雪层。保存并重新打开场景后，使用 Blender 5.2.5 LTS 的 Cycles 渲染。多物体生成和仅在选中面生成也已实测。

![在默认立方体上生成积雪的 Cycles 渲染](docs/preview.png)

## 来源与许可

扩展清单列出的作者为 Marco Pavanello 和 Drew Perttula。Spencer Magnusson 提交了 Blender 5.0 兼容改动，并在 PR 中注明示例修复来自 byBiblen。安装包内的代码和清单与该提交一致。扩展采用 GPL-2.0-or-later 许可。[上游提交](https://projects.blender.org/SMagnusson/real_snow/commit/47e02c8f437f1358db54a68db3630e16dd220b1a) · [许可证](COPYING)

## Upstream build instructions

This add-on was part of [Blender 4.1 bundled add-ons](https://docs.blender.org/manual/en/4.1/addons/). This is now available as an extension on the [Extensions platform](https://extensions.blender.org/add-ons/real-snow).

To build a new version of the extension:
* `<path_to_blender> -c extension build --source-dir=./source`

For more information about building extensions refer to the [documentation](https://docs.blender.org/manual/en/4.4/advanced/extensions/getting_started.html).

---

This add-on is offered as it is and maintaned by the community, no support expected.
