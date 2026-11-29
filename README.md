# v2 插件市场产物

由 `scripts/build-plugins-v2.ps1` 生成，请勿手改。

- `index.json`：v2 市场索引（`abi: 2` / `kind` / `category` / `sha256` / `mirrors`）。
- `packages/<category>/<id>-2.0.0.zip`：可直接被市场安装管线安装的插件包。

## 包清单

| id | 版本 | 类型 | 分类 | 依赖条数 | sha256 |
| --- | --- | --- | --- | --- | --- |
| ocr | 2.0.0 | asset-pack | ocr | 1 | `47585c522bb7fdb77265b3052606a6bef0287a9918454de46bef0916a772363f` |
| pet | 2.0.0 | asset-pack | pet | 1 | `c82aa2e4de7346a09be37422889384f590b64b07a6db894f080f229b091cd69f` |
| convert | 2.0.0 | asset-pack | productivity | 1 | `51db47b7725802c92121c0f048d890ea4f5c5be6c25dce580c1b554c504da8e2` |
| local-model | 2.0.0 | sidecar | ai | 2 | `c12face2be5c9b11142c51d9b396de76538c50e629957f8b7a13149788f6a94f` |
| resource-hub | 2.0.0 | webview | reading | 0 | `1b96f00b45e6eab02acd031d44f919755439f2ec2c8303c1f5ad652f04fa0622` |

## 依赖校验和

`deps.sha256` 里有 5 条**实测**校验和，打包时已写进清单。

## 发布

把 `index.json` 与 `packages/` 整体推到 `LythrumMoon/lunac-plugins` 的 `main` 分支即可；
本脚本不联网、不推送。发布后索引地址为 `https://raw.githubusercontent.com/LythrumMoon/lunac-plugins/main/index.json`。
