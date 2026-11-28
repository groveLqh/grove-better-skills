# wuming-ontology

悟鸣AI 的本体建模 Skill，适合手上已有系统文档、需要整理业务对象和关系的团队。它提供 Palantir Foundry 中文文档的本地检索、TTL 示例和离线 HTML 查看器。仓库的 `skill-recommender` 可以通过第三方索引推荐它。[上游源码与本次核对版本](https://github.com/chujianyun/wuming-ontology/tree/2f89faf8df75de2b83a825803e938d3a43d20c64)

## 在 Codex 中安装

将上游完整仓库克隆到 skills 目录，让入口文件与脚本、参考资料和模板保持相对路径。

```bash
git clone https://github.com/chujianyun/wuming-ontology.git ~/.codex/skills/wuming-ontology
```

文档检索可直接使用 Python 标准库。运行本体产物脚本需要 Python 3.10 或更高版本，以及 RDFLib 7.x。[上游产物说明](https://github.com/chujianyun/wuming-ontology/blob/2f89faf8df75de2b83a825803e938d3a43d20c64/references/ontology-artifacts.md)

## 用老系统文档生成本体

先用 Qoder RepoWiki 从代码生成文档。在项目中调用：

> 使用 $wuming-ontology 阅读 .qoder/repowiki，提取业务对象、属性、关系和约束。交付同一模型的 .ttl 文件与离线 HTML，把需要业务人员确认的问题单独列出。

用 HTML 和熟悉系统的人核对模型，例如某条关系在哪些状态允许为空；修订时可用 Protégé 打开 TTL。脚本能检查文件结构，业务约束仍需结合实际流程验证。[作者的实践文章](https://mp.weixin.qq.com/s/RP5HeH5c7h-MTKjKryy_7A)
