# 上传到 GitHub 的步骤

仓库内容已准备好，请按以下步骤完成上传：

## 方式一：使用 GitHub 网页上传（最简单）

1. 打开 https://github.com/HUGEOLab/Causal_Med
2. 若仓库为空，点击 **"uploading an existing file"** 或 **"Add file" → "Upload files"**
3. 将 `Causal_Med_upload` 文件夹内的以下文件拖拽上传：
   - `index.html`
   - `fig2.png`
   - `README.md`
   - `.nojekyll`（重要：使 GitHub Pages 正确渲染）

## 方式二：使用 Git 命令行（需有 push 权限）

```bash
cd /home/vscode/D241411/Causal_Med_upload
git remote -v   # 确认 origin 已指向 https://github.com/HUGEOLab/Causal_Med.git
git push -u origin main
```

若需要认证，可使用：
- **Personal Access Token**: `git push https://<你的用户名>:<PAT>@github.com/HUGEOLab/Causal_Med.git main`
- 或配置 SSH key 后使用：`git remote set-url origin git@github.com:HUGEOLab/Causal_Med.git`

## 启用 GitHub Pages

上传完成后：
1. 进入仓库 **Settings** → **Pages**
2. **Source** 选择 **Deploy from a branch**
3. **Branch** 选 `main`，文件夹选 `/ (root)`，点 **Save**

## 访问地址

启用 Pages 后，报告可在这里直接访问：

**https://hugeolab.github.io/Causal_Med/**

部署可能需要 1–2 分钟生效。
