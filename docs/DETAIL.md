# Office 转 Markdown

模型读工作区里的 Office / PDF 文件之前，先用 Microsoft MarkItDown 把它们转成 Markdown，
然后把**只有 `.md` 路径、体积、行数、token 估算和标题结构索引**交给模型，正文由模型按需读取。

## 它解决什么

| 做法 | 上下文成本 | 结果 |
| --- | --- | --- |
| 直接读二进制 | 高 | 乱码或 XML 噪声，通常拿不到内容 |
| 用编辑类技能读 | 很高 | 全文进上下文，一份长文档就吃掉大半预算 |
| **本插件** | **低** | 只进路径与结构索引，读多少由模型决定 |

## 什么时候用

- 要读、总结、检索、对比 `.docx` `.xlsx` `.pptx` `.pdf` `.xls` `.epub` `.msg` `.ipynb`
- 文件较大、只需要其中一部分，或要一次处理多个文件 / 整个目录

## 什么时候别用

- 创建、修改、编辑文档 → 用 `office` 技能或编辑类插件
- 导出 PDF / 图片 / 其他 Office 格式 → 用 DSH 自带的 `document_convert` / `document_render`
- 纯文本、Markdown、CSV、JSON、源码 → 直接 `read`（CSV 转表格通常更费 token）

## 产物落在哪

`.md` 写在**源文件旁边**，文件名形如 `报表-3f9a2c1d.md`。
产物完整保留、绝不裁剪，除此之外不产生临时目录或缓存元数据。

## 转换引擎

按顺序尝试：`uvx markitdown` → `markitdown` 命令行 → `python -m markitdown` → 内置 Python 兜底 → 内置 Node 兜底。
前三个需要本机有 Python 与 MarkItDown；后两个不需要任何 Python 包，覆盖 `.docx` `.xlsx` `.pptx` 与其宏格式。

## 设置页

DSH 设置 → 「Office 转换」，可以：

- 查看本机每个 Python 解释器、是否装了 pip 与 markitdown
- 一键把 `markitdown[all]` 装进指定的解释器（不会自动安装；只有点了按钮才装）
- 试转一个文件，确认转换链真的可用
- 卸载本插件配置过的 Python 环境

## 安全边界

- 不会自动安装或卸载任何 Python 包
- 不修改源文件，不联网（除非允许 `uvx` 从 PyPI 拉取）
- 没有第三方 npm 依赖
- 设置页接口只监听本机回环
