# 推荐文件名

根据以下文档命名规范，为给定的文档内容或描述推荐合适的文件名。

## 通用规则

- 全部小写字母
- 单词间使用连字符（-）分隔
- 语义明确，避免无意义缩写
- 扩展名统一使用 `.md`

## 按文档类型选择命名模式

| type        | 推荐模式                                                                 |
| ----------- | ------------------------------------------------------------------------ |
| Reference   | `xxx-standard.md` / `xxx-spec.md` / `xxx-rules.md` / `xxx-reference.md` |
| Explanation | `understanding-xxx.md` / `xxx-explained.md` / `why-xxx.md`              |
| Guide       | `how-to-xxx.md` / `xxx-guide.md` / `troubleshooting-xxx.md`             |
| Tutorial    | `xxx-tutorial.md` / `xxx-quickstart.md` / `xxx-walkthrough.md`          |
| Map         | `xxx-map.md` / `xxx-overview.md`                                         |

## 按层级选择命名模式

| layer     | 推荐模式                                                          |
| --------- | ----------------------------------------------------------------- |
| Principle | `xxx-principle.md` / `xxx-philosophy.md` / `xxx-foundation.md`   |
| Paradigm  | `xxx-paradigm.md` / `xxx-methodology.md` / `xxx-framework.md`    |
| Model     | `xxx-model.md` / `xxx-schema.md` / `xxx-standard.md`             |
| Pattern   | `xxx-pattern.md` / `xxx-template.md` / `xxx-playbook.md`         |
| Product   | `xxx-plan.md` / `xxx-case.md` / `xxx-report.md` / `xxx-log.md`   |

## 任务

根据用户提供的文档标题、描述或内容，结合上述规范：

1. 判断文档的 `type`（Reference/Explanation/Guide/Tutorial/Map）
2. 判断文档的 `layer`（Principle/Paradigm/Model/Pattern/Product）
3. 推荐 1~3 个候选文件名，并说明选择理由
4. 标注最优推荐

**输入**：[用户提供文档标题或描述]
