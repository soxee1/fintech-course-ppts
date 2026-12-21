[English](./CONTRIBUTING.md) | **中文版**

# 上传指南

<a id="submission-files"></a>

## 选择上传目录并命名

| 提交类型 | 自己的 Fork 中的目录 | 文件名示例 |
| --- | --- | --- |
| 个人汇报 | [`presentations/`](./presentations/) | `数字人民币_李同学.pptx` |
| 小组项目 | [`group-projects/`](./group-projects/) | `数字人民币_第01组.pptx` |

小组项目由一名组员代表提交，文件名请写明项目名称和组号或组名。

- `.ppt` 格式也可以；建议另存一份同名 PDF，便于在线预览。
- 网页上传每个文件不能超过 **25 MiB**。大文件请先压缩图片或移除嵌入视频；仍然过大时，请在 Pull Request 或 Issue 中提供下载链接，联系维护者处理。
- 上传前确认资料适合公开分享。

## 通过网页提交

只需要浏览器和一个 GitHub 账号，不需要安装 Git。

1. 打开[资料库首页](https://github.com/soxee1/fintech-course-ppts)，点击右上角 **Fork → Create fork**，将仓库复制到自己的账号下。已有 Fork 的同学请先点击 **Sync fork → Update branch**，同步最新内容。
2. 在**自己账号下的副本**中进入对应目录，点击 **Add file → Upload files**，拖入 PPT 和可选的 PDF。
3. 点击 **Commit changes**，填写提交说明并保存。
4. 回到自己的仓库首页，点击 **Contribute → Open pull request**。检查目标仓库为 `soxee1/fintech-course-ppts`，目标分支为 `main`。
5. 点击 **Create pull request**。个人汇报请填写主题、汇报人、日期和文件路径。小组项目请填写项目名称、组号或组名、成员姓名或 GitHub 用户名，以及文件路径。已知汇报日期也可注明，有项目仓库则可[附上 GitHub 链接](#project-repository)。提交后等待维护者合并。需要中文填写模板时，可以复制[中文提交模板](./.github/PULL_REQUEST_TEMPLATE.zh-CN.md)中的内容。

> PPT 文件通常需要下载后用 PowerPoint、WPS 或 Keynote 打开。进入文件页面，点击 **Download raw file** 下载。PDF 可以直接在 GitHub 预览。

<a id="project-repository"></a>

## 附上项目 GitHub 链接

源码、项目文档、演示和附加文件可以放在小组自己的 GitHub 仓库。提交 Pull Request 时，在「项目 GitHub 链接（可选）」一栏粘贴仓库主页或项目所在目录的链接，并确认同学可以打开。

已经提交的同学可以直接编辑原 Pull Request 的描述，补上链接。维护者收录时会将链接和 PPT 一起列在[小组项目索引](./group-projects/README.zh-CN.md#project-index)中。

## 已有写入权限的协作者

在[个人汇报](./presentations/)或[小组项目](./group-projects/)目录中选择 **Add file → Upload files**。保存时可新建分支，再发起 Pull Request，由维护者统一收录。

## 更新个人汇报索引

欢迎在同一个 Pull Request 中更新[中文索引](./README.zh-CN.md#presentation-index)和[英文索引](./README.md#presentation-index)。也可以只上传文件并写清汇报信息，由维护者补充索引。

请将示例中的日期、主题、汇报人及文件名替换为实际信息。没有 PDF 时填 `—`。

```markdown
| YYYY-MM-DD | 汇报主题 | 李同学 | [PPT](./presentations/主题_李同学.pptx) | [PDF](./presentations/主题_李同学.pdf) |
```

路径中的空格请改为下划线，或在链接中写成 `%20`。

## 更新与求助

- 更新汇报时，替换同名文件后重新提交，GitHub 会保留历史版本。
- 如需移除或更正资料，请[新建 Issue](https://github.com/soxee1/fintech-course-ppts/issues/new)，写清文件名和需要修改的内容。
- 没有 GitHub 账号或上传遇到问题的同学，可以在课程群联系维护者协助提交。

[返回中文首页](./README.zh-CN.md)
