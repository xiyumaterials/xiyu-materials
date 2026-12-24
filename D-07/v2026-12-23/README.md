# 细雨资料 Xiyu Materials ｜ 独立资源索引

GitHub · v2026-12-23 · 正式发布 2026-12-24 · English below

本索引收录 106 册独立资源包和 1 份整库公开版。107 个 ZIP 均已通过匿名下载及校验。

[下载离线索引](https://raw.githubusercontent.com/xiyumaterials/xiyu-materials/main/D-07/v2026-12-23/index.html) · [下载整库（1.18 GB）](https://github.com/xiyumaterials/xiyu-materials/releases/download/v2026-12-23/Xiyu-Materials-Complete-v2026-12-23.zip) · [校验清单](https://raw.githubusercontent.com/xiyumaterials/xiyu-materials/main/D-07/v2026-12-23/SHA256SUMS.txt)

## 找书和阅读

单独保存 index.html，用浏览器打开即可按书名、代码或系列检索。可跨系列勾选书册，保存所选文件名清单。检索、选书、保存书目和校验清单可离线完成，下载 ZIP 需要联网。

单册文件名由书册代码、原书版本和封装日期组成。例如 Y5-1-v1.1-20261223.zip。整库公开版 Xiyu-Materials-Complete-v2026-12-23.zip 是本次快照，后续单册修订不会自动更新快照。按需选择单册或整库即可。

解压后，按下载类型打开说明文件。

- 单册：`00-请先阅读.txt`。按文件中列出的名称找到正文。
- 整库：`00-请先阅读-整库说明.txt`。按整库说明找到需要的单册，再查看该册的 `00-请先阅读.txt`。

普通文本编辑器可以阅读 .md 文件。保留图片文件夹及相对位置。阅读地图、导读、AI 和文件校验都可自行选择。组合、分享或再利用前请查看各册权利说明，尤其留意译文、引文和第三方图片。

## 索引文件

- catalog.csv 收录 106 册。snapshot.csv 单列整库，避免把快照算作第 107 册书。
- catalog.json 中 records 为单册，snapshot 为整库。zip_name 是 GitHub 附件名称，zip_bytes 为字节数，zip_sha256 为完整文件的校验值。version_date 是所据版本日期，first_edition 为首版日期，zip_date 为封装日期。空白表示无可用的已核实数据。
- expected_url 按仓库、标签和实测附件名生成。zip_url 和 verified_at 分别为匿名下载核验通过的地址及核验时间（UTC）。book_url 与 ia_url 是书目或馆藏入口。concept_url 查找跨版本记录，doi_url 指向馆藏版本，引用前核对 archive_version。
- catalog.ris 和 catalog.bib 为相同的 106 条书目。在 Zotero 选择「文件 → 导入」，任选一种即可。重复导入可能产生重复条目。
- SHA256SUMS.txt 以 GitHub 文件名列出 107 个 ZIP 的散列，采用 UTF-8。第一行为版本及发布状态说明。可单独保存供日后核验。

## 可选校验

使用本地校验工具计算已下载文件的 SHA-256，与可信来源保存的清单比较。已下载全部 107 个文件时，在同一目录可用 sha256sum -c SHA256SUMS.txt 检查。只下载部分时，未下载文件会报缺失，可直接核对自己所选的条目。哈希相符说明字节一致，不能单独证明来源。

项目标识 xiyumaterials · https://github.com/xiyumaterials/xiyu-materials

---

# Xiyu Materials | Independent resource index

GitHub · v2026-12-23 · Published 2026-12-24

This index covers 106 individual book packages and one complete collection. All 107 ZIP files passed anonymous download and checksum verification.

[Download offline index](https://raw.githubusercontent.com/xiyumaterials/xiyu-materials/main/D-07/v2026-12-23/index.html) · [Complete collection (1.18 GB)](https://github.com/xiyumaterials/xiyu-materials/releases/download/v2026-12-23/Xiyu-Materials-Complete-v2026-12-23.zip) · [Checksums](https://raw.githubusercontent.com/xiyumaterials/xiyu-materials/main/D-07/v2026-12-23/SHA256SUMS.txt)

## Find and read a book

Save the offline index link as `index.html` and open it in a web browser. Search by Chinese title, book code or series. Select books across series and save a list of their filenames. You can search, select books and save bibliographic records and checksums offline. Downloading a ZIP requires an internet connection.

Each book filename contains the book code, edition version and packaging date in YYYYMMDD order. For example, `Y5-1-v1.1-20261223.zip` is a single book. The complete collection, `Xiyu-Materials-Complete-v2026-12-23.zip`, is a snapshot. Later revisions to individual books do not automatically change that snapshot. Choose individual books or the whole collection as needed.

After extracting the ZIP, open the appropriate guide. The filenames below are exactly as they appear in Chinese.

- **Single book** — Open `00-请先阅读.txt` and look for the filename of the main text.
- **Complete collection** — Open `00-请先阅读-整库说明.txt`. Follow its instructions to find a book, then open that book’s `00-请先阅读.txt`.

Any plain text editor can open the Markdown (`.md`) files. Keep the images folder in its original location relative to the text. The reading map, introductory guides, AI tools and checksum verification are all optional. Before combining, sharing or reusing material, check the rights statement for each book, especially for translations, quotations and third-party images.

## Index files and fields

- `catalog.csv` lists 106 books. `snapshot.csv` describes the complete collection separately.
- In `catalog.json`, `records` contains the books and `snapshot` describes the collection. The GitHub filename, size in bytes and SHA-256 checksum of each ZIP are in `zip_name`, `zip_bytes` and `zip_sha256`. The edition date is `version_date`, the first publication date is `first_edition` and the packaging date is `zip_date`. Fields are left blank where confirmed data is unavailable.
- `expected_url` comes from the repository, release tag and confirmed filename. The verified download URL (`zip_url`) and verification time (`verified_at`) record the successful anonymous download check in UTC. `book_url` and `ia_url` lead to book and archive pages. Use `concept_url` to look up the work across versions. The DOI in `doi_url` identifies an archived version. Check `archive_version` before citing it.
- `catalog.ris` and `catalog.bib` contain the same 106 bibliographic records. In Zotero, select File → Import and choose one format. Importing both or repeating an import may create duplicates.
- `SHA256SUMS.txt` lists all 107 ZIP checksums by GitHub filename. It uses UTF-8. The first line gives the version and release status. Save a trusted copy for later use.

## Optional verification

Calculate the SHA-256 checksum of the downloaded ZIP with a local utility and compare it with the entry in your trusted copy. If you have all 107 files and the checksum list in one folder, run `sha256sum -c SHA256SUMS.txt` there. If you downloaded only some files, the command will flag the others as missing. You can compare just the entries you need. A match confirms that the bytes agree with the list. It does not establish who supplied the file.

Project identifier: `xiyumaterials` · https://github.com/xiyumaterials/xiyu-materials
