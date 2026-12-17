**English** | [中文版](./CONTRIBUTING.zh-CN.md)

# Upload Guide

<a id="submission-files"></a>

## Choose the upload folder and filename

| Submission | Folder in your fork | Example filename |
| --- | --- | --- |
| Individual presentation | [`presentations/`](./presentations/) | `Digital-RMB_Alex-Li.pptx` |
| Group project | [`group-projects/`](./group-projects/) | `Digital-RMB_Group01.pptx` |

For a group project, have one member submit on behalf of the team. Include the project title and group number or name in the filename. Chinese filenames are welcome.

- `.ppt` files are also accepted. An optional PDF with the same filename stem makes online preview easier.
- Browser uploads are limited to **25 MiB per file**. Compress images or remove embedded videos first. If the file is still too large, provide a download link in a pull request or issue for the maintainer to handle.
- Confirm that your materials are suitable for public sharing before uploading.

## Submit through the website

You only need a browser and a GitHub account. Installing Git is not required.

1. Open the [repository homepage](https://github.com/soxee1/fintech-course-ppts) and click **Fork → Create fork** to create a copy under your own account. If you already have a fork, use **Sync fork → Update branch** before uploading.
2. In **your own fork**, open the folder for your submission, choose **Add file → Upload files**, and drag in your slides and optional PDF.
3. Click **Commit changes**, enter a description, and save your upload.
4. Return to your fork's homepage and choose **Contribute → Open pull request**. Check that the base repository is `soxee1/fintech-course-ppts` and the base branch is `main`.
5. Click **Create pull request**. For an individual presentation, include the topic, presenter, date, and file path. For a group project, include the project title, group number or name, members' names or GitHub usernames, and file path. Add the presentation date if known and include your [project GitHub URL](#project-repository) if you want to share it. Then submit for the maintainer to merge.

> Slides generally need to be downloaded and opened in PowerPoint, WPS, or Keynote. Open the file page and click **Download raw file**. PDFs can be previewed directly on GitHub.

<a id="project-repository"></a>

## Share your project's GitHub repository

You can keep source code, documentation, demos, and supporting files in your own GitHub repository. Paste the URL into the optional **Project GitHub URL** field in your pull request. Use a repository or project folder link that classmates can open.

If your submission is already open, edit its description to add the URL. The maintainer will list the link next to your slides in the [group project index](./group-projects/README.md#project-index).

## Collaborators with write access

Choose **Add file → Upload files** in the appropriate folder, [individual presentations](./presentations/) or [group projects](./group-projects/). You can create a branch and submit a pull request for the maintainer to review.

## Update the individual presentation index

You are welcome to update the [English index](./README.md#presentation-index) and [Chinese index](./README.zh-CN.md#presentation-index) in the same pull request. Alternatively, upload the files and provide the presentation details so the maintainer can add the entries.

Replace the date, topic, presenter, and filenames in the example with your details. Use `—` if no PDF is available.

```markdown
| YYYY-MM-DD | Topic | Alex Li | [PPT](./presentations/Topic_Alex-Li.pptx) | [PDF](./presentations/Topic_Alex-Li.pdf) |
```

Replace spaces in paths with underscores, or encode them as `%20` in links.

## Updates and help

- To update a presentation, replace the existing file and submit the change. GitHub keeps previous versions in its history.
- To request a correction or removal, [open an issue](https://github.com/soxee1/fintech-course-ppts/issues/new) with the filename and details.
- If you do not have a GitHub account or need help uploading, contact the maintainer in the course group chat.

[Back to the homepage](./README.md)
