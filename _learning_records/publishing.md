# Publishing Notes

目标仓库：`https://github.com/T3L000/LLM_Learning`

当前工作区默认不提交原始课程素材，只提交学习记录和必要项目说明。

## 首次发布前

```powershell
git init
git remote add origin https://github.com/T3L000/LLM_Learning.git
git status --short
```

确认 `git status --short` 只出现这些范围：

- `README.md`
- `.gitignore`
- `_learning_records/`

## 每次学习任务完成后

```powershell
git status --short
git add README.md .gitignore _learning_records
git commit -m "docs: add learning record"
git push origin main
```

如果 `git status --short` 出现课程 PDF、数据集、模型文件、压缩包或缓存，先停止提交并检查 `.gitignore`。
