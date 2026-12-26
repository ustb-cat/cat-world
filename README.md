# 贝壳小猫 · 云端共享猫猫表情包库

单文件网页 + Supabase 云端共享。把这个仓库发布成 GitHub Pages，就得到一条可分享的链接。

## 发布步骤（全网页操作，不用命令行）

1. 登录 github.com → 右上角 `+` → `New repository`
2. Repository name 填 `cat-world`（小写、无空格），选 **Public** → `Create repository`
3. 在新仓库首页点 `uploading an existing file` → 把本目录里的 `index.html` 和 `README.md` 拖进去 → `Commit changes`
4. 左下 `Settings` → 左侧 `Pages` → Branch 选 `main`、文件夹选 `/ (root)` → `Save`
5. 等约 1 分钟，刷新 Pages 页面，出现 `Your site is live at https://<你的用户名>.github.io/cat-world/`，这条链接就是入口

## 想再加一个自动保活（可选）

免费 Supabase 项目连续 7 天没有请求会被暂停。仓库里再建一个文件
`.github/workflows/keep-alive.yml`（Add file → Create new file → 文件名直接输入这个带斜杠的路径），
把 `.github/workflows/keep-alive.yml` 的内容粘进去提交；
然后在 `Settings → Secrets and variables → Actions` 里加两个 Secret：
`SUPABASE_URL`、`SUPABASE_ANON_KEY`（只填公开密钥，不要填 secret key）。

## 换域名 / 换云端

页面顶部状态灯变红时，打开「用户界面 → 云端连接」，粘贴新的 Project URL 与 publishable key 保存即可，只影响你自己这台设备。
要永久换成另一个 Supabase 项目，直接改 `index.html` 顶部 `CFG_DEFAULT` 里的 url 和 key。

## 注意

- 仓库和页面都是公开的，任何人拿到链接都能读写这个猫猫库，不要放隐私照片。
- 云端图片桶 `catpic` 是公开可读的。
- 若 GitHub Pages 在某个网络下打不开，可改用 Netlify Drop（app.netlify.com/drop 把整个文件夹拖上去，1 分钟出链接）。
