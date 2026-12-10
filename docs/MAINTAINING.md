**English** | [中文版](./维护说明.md)

# Maintainer Guide

## Review and archive submissions

1. Open **Pull requests** and check that individual presentations are in `presentations/` and group projects are in `group-projects/`.
2. Check that the files can be downloaded, are clearly named, and are suitable for public sharing, then merge the submission.
3. For individual presentations, update the indexes in `README.md` and `README.zh-CN.md` with the date, topic, presenter, and file links. Use `—` when no PDF is available. Group project files appear in the `group-projects/` directory listing after merge.

## Common tasks

- **Update files**: Replace the existing file and commit the change instead of adding multiple files named “final”.
- **Invite collaborators**: Invite users through **Settings → Collaborators**. Other students can contribute through forks and pull requests without an invitation.
- **Handle large files**: Compress images or remove embedded videos first. If an external download link is necessary, record the link and its expiration date in both homepage indexes for individual presentations or both `group-projects/` README files for group projects.
- **Maintain language versions**: English is the default. Keep each page's Chinese counterpart and the language links at the top in sync when editing navigation or guidance.

## Message for the course group

```text
Our FinTech course presentation repository is ready:
https://github.com/soxee1/fintech-course-ppts

The homepage is in English by default. Use the language link at the top to switch to Chinese.

Upload individual presentations to presentations/ using Topic_Name.pptx. For group projects, have one group member upload the slides to group-projects/ using Project-Title_Group01.pptx as a naming example. An accompanying PDF is welcome.

Follow the Upload guide linked on the homepage to submit through your browser. No Git installation is needed. If you need help uploading, contact me in the course group chat.
```

[Back to the course wiki](./Home.md)
