---
name: code-understanding-top-stars-maintainer
description: 维护 GitHub 代码理解工具精选列表。当用户提到「更新 code-understanding-top-stars」、「维护代码理解列表」、「检查 code-understanding 星数变化」时触发。NOT for 代码分析本身。
---

# code-understanding-top-stars-maintainer

维护 [wind8ai/code-understanding-top-stars](https://github.com/wind8ai/code-understanding-top-stars) 排行榜。

**完整规范见 top-stars-ops，本文件仅类目入口与路径。**

## 必读（执行前）

1. [docs/top-stars-ops-spec.md](https://github.com/wind8ai/top-stars-ops/blob/main/docs/top-stars-ops-spec.md)
2. [registry/categories.yaml](https://github.com/wind8ai/top-stars-ops/blob/main/registry/categories.yaml) — 类目 `code-understanding`

## Monorepo 路径

| 路径 | 远程 |
|------|------|
| `lists/code-understanding-top-stars/` | `git@github.com:wind8ai/code-understanding-top-stars.git` |
| `maintainers/code-understanding-top-stars-maintainer/` | `git@github.com:wind8ai/code-understanding-top-stars-maintainer.git` |

## 维护命令

```bash
git clone --recurse-submodules git@github.com:wind8ai/top-stars-ops.git
cd top-stars-ops

./scripts/export-star-list.sh code-understanding
./scripts/diff-registry.sh code-understanding
./scripts/render-readme.py code-understanding

cd lists/code-understanding-top-stars
git add README.md README.en.md
git commit -m "chore: update code-understanding-top-stars $(date +%F)"
git push

cd ../..
git add lists/code-understanding-top-stars registry/code-understanding.json
git commit -m "chore: bump code-understanding submodule and registry"
git push
```

## 确认门

批量改描述 / 新增收录 / 剔除 → **等八风确认后再写文件**。

## Git 身份

列表仓提交使用 wind8ai（`~/.gitconfig-wind8ai`）。
