# 测试用例生成器 (Test Case Generator)

从软件需求文档中精准提炼测试点并设计测试用例的 skill。

## 功能特性

- 支持处理 PDF、Word、Markdown、图片等多种格式的需求文档
- 自动识别流程图、UI 截图、状态图、架构图中的测试信息
- 生成覆盖正常、边界、异常场景的结构化测试点
- 支持输出 Excel（禅道导入格式）、XMind Markdown、.xmind 文件

## 使用方法

### 基础用法

```
/test-case-generator 请为这个需求文档生成测试用例：[上传文件]
```

### 指定输出格式

```
生成 Excel 格式的测试用例
导出 XMind 格式的测试点
```

### 支持的文件类型

| 类型 | 扩展名 | 说明 |
|-----|--------|------|
| PDF | .pdf | 支持文字和图片 |
| Word | .docx | 支持图文混排 |
| Markdown | .md | 支持图片引用 |
| 图片 | .png/.jpg | 自动 OCR 识别 |

## 输出格式说明

### Excel/禅道格式
- 符合禅道标准导入模板
- 包含字段：所属模块、用例标题、前置条件、操作步骤、预期结果、优先级、用例类型、标签

### XMind Markdown 格式
- 使用缩进表示层级
- 可直接导入 XMind 生成思维导图

## 依赖脚本

如需要使用文件生成功能，请确保以下脚本可用：

```bash
# 文档分析
python scripts/analyze_document.py <file> -o <output_dir>

# XMind 生成
python scripts/generate_xmind.py <input.md> <output.xmind>

# Excel 生成
python scripts/generate_excel.py <input.md> <output.xlsx>
```
