# Curriculum DAG Showcase｜培养方案多维透视与重构 DAG 展示门户

本仓库集中托管基于 [Teaching-Works-Lab/curriculum-dag-kit](https://github.com/Teaching-Works-Lab/curriculum-dag-kit) 标准模板引擎编译生成的**高校工科专业培养方案多维透视与版本重构工作台**，并通过 GitHub Pages 对外发布在线可交互版本。

- **在线互动门户（GitHub Pages）**：https://teaching-works-lab.github.io/curriculum-dag-showcase/
- **模板引擎与 Skill**：https://github.com/Teaching-Works-Lab/curriculum-dag-kit

---

## 已上线专业

### 1. 智能制造工程（080213T）
- **2025 现状多维透视图**：[在线打开](https://teaching-works-lab.github.io/curriculum-dag-showcase/majors/intelligent-manufacturing/2025-perspective.html)｜[文件](docs/majors/intelligent-manufacturing/2025-perspective.html)
- **2027 模拟重构与 DAG 沙盒（v2）**：[在线打开](https://teaching-works-lab.github.io/curriculum-dag-showcase/majors/intelligent-manufacturing/2027-workbench.html)｜[文件](docs/majors/intelligent-manufacturing/2027-workbench.html)
- **结构化数据与文档**：[专业目录](majors/intelligent-manufacturing/README.md)｜[JSON 数据集](majors/intelligent-manufacturing/data)｜[2027 v2 Obsidian 双链文档（16 份）](majors/intelligent-manufacturing/docs-2027)

---

## 本地重新编译与校验

若修改了某专业的数据 JSON，可结合 `curriculum-dag-kit` 一键校验并重新生成 `docs/` 下的成品 HTML：

```bash
python3 ../curriculum-dag-kit/scripts/validate.py --mode baseline \
  --data majors/intelligent-manufacturing/data/2025-baseline.json

python3 ../curriculum-dag-kit/scripts/validate.py --mode revision \
  --data majors/intelligent-manufacturing/data/2027-revision.json

python3 ../curriculum-dag-kit/scripts/build_workbench.py baseline \
  --data majors/intelligent-manufacturing/data/2025-baseline.json \
  --out docs/majors/intelligent-manufacturing/2025-perspective.html --verify-js

python3 ../curriculum-dag-kit/scripts/build_workbench.py revision \
  --data majors/intelligent-manufacturing/data/2027-revision.json \
  --out docs/majors/intelligent-manufacturing/2027-workbench.html --verify-js
```
