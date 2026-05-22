# 发布说明

## 当前状态

本目录已经满足 Codex GitHub 插件市场基本形态：

```text
.agents/plugins/marketplace.json
plugins/<plugin-name>/.codex-plugin/plugin.json
plugins/<plugin-name>/skills/<skill-name>/SKILL.md
README.md
.gitignore
```

已通过本地校验：

```bash
python3 -m json.tool .agents/plugins/marketplace.json
python3 -m json.tool marketplace.json
python3 /Volumes/personal_folder/龙虾AI脑/爱马仕大脑/plugins/github-marketplace-assistant/scripts/marketplace_doctor.py /Volumes/personal_folder/龙虾AI脑/爱马仕大脑/publishing/github/cmo-plugin-market
```

## GitHub 发布命令

在本目录执行：

```bash
git init
git add .
git commit -m "Create OpenCMO CMO plugin market"
gh repo create owner/cmo-plugin-market --public --source=. --remote=origin --push
```

如果远端仓库已经存在：

```bash
git remote add origin https://github.com/owner/cmo-plugin-market.git
git push -u origin main
```

## Codex UI 添加方式

```text
来源:
owner/cmo-plugin-market

Git 引用:
main

稀疏路径:
留空
```

## Codex CLI 添加方式

```bash
codex plugin marketplace add owner/cmo-plugin-market --ref main
codex plugin add huchao-cmo@cmo-plugin-market
codex plugin list
```

## 发布前安全检查

发布前再次确认：

```bash
grep -RInE "(/Volumes/|/Users/|API_KEY|TOKEN|PASSWORD|SECRET)" .
```

输出应为空。
