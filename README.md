# 《催化裂化化学与工艺》知识图谱

这是《催化裂化化学与工艺》知识图谱的静态交互式 Web 界面。

## GitHub Pages 发布

推荐把本文件夹的**全部内容**作为一个独立 GitHub repository 的根目录上传。

目录必须保持：

```text
/
├─ index.html
├─ graph.json
├─ interface_config.json
├─ evidence.json
├─ m01_case_graph_v0_7.json
├─ story_context_v1_6.json
├─ .nojekyll
└─ pages/
   ├─ page_0001.png
   ├─ ...
   └─ page_xxxx.png
```

不要把 `pages/` 里的 PNG 改名，也不要把 JSON 移到其他文件夹。

### 开启 GitHub Pages

GitHub repository:

`Settings → Pages → Build and deployment`

选择：

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/ (root)`

保存。

项目站点通常会变成：

`https://<your-github-name>.github.io/<repository-name>/`

## 本地测试

不要双击 `index.html` 直接用 `file://` 打开，因为界面需要 fetch JSON。

在本目录运行：

```powershell
python -m http.server 8000
```

然后浏览器打开：

`http://localhost:8000/`

## 说明

- 所有知识图谱数据均为静态 JSON。
- 原书证据页 PNG 位于 `pages/`。
- 点击节点/关系时，页面图片通过相对路径 `pages/page_xxxx.png` 加载。
- M01 CASE、M02-M07 story views 都由浏览器端直接读取静态数据。
