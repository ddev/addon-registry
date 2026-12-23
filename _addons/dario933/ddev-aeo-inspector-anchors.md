---
title: "dario933/ddev-aeo-inspector-anchors"
github_url: "https://github.com/dario933/ddev-aeo-inspector-anchors"
description: "Check deep links to FAQs, tuition and pricing against local HTML snapshots before migration. AEO Inspector community add-on for DDEV."
user: "dario933"
repo: "ddev-aeo-inspector-anchors"
repo_id: 1506682924
default_branch: "main"
tag_name: "v1.0.0"
ddev_version_constraint: ">= v1.24.10"
dependencies: []
type: "contrib"
created_at: "2026-12-22"
updated_at: "2026-12-22"
workflow_status: "unknown"
stars: 0
---

# AEO Inspector for DDEV · Keep answer links working

A university moved its financial aid section. The tuition page still loads, but a citation to `/tuition/#financial-aid` drops readers at the top. Check saved links against **exported HTML** before a relaunch. The example is fictional.

## Install and check

Use DDEV 1.24.10+ and a PHP 8+ web container with DOM. From your project root, place a static HTML export in `snapshot/` and a UTF-8 list of root-relative links in `citations.txt`. No origin, credentials, URLs with tokens or customer data are needed.

```sh
ddev add-on get dario933/ddev-aeo-inspector-anchors
ddev restart
ddev aeo-anchors snapshot citations.txt
ddev aeo-anchors snapshot citations.txt --json
```

Copy [the example files](https://github.com/dario933/ddev-aeo-inspector-anchors/blob/main/examples) into a test project. Expect two findings. Restore the old ID on the financial aid heading and give the second grant heading a unique ID. Re-export and check again. Confirm both destinations in a browser before launch.

| Result | Next step |
| --- | --- |
| found | Verify the text still answers the original question. |
| missing | Restore the target or update links you control. |
| duplicate | Make the destination unambiguous. |
| page-unavailable, unreadable | Check your export path, format and file size. |
| invalid-link | Use a path such as `/tuition/#fees` with an ordinary fragment. |

The command reads local files, ignores query strings and matches case-sensitive IDs or named anchors. Direct HTML, directory index.html and extensionless paths with a .html counterpart are supported. No requests, rendering, redirects, visibility checks or text fragments. A match cannot establish that a search engine cites the page. Keep paths and fragments free of personal data. Limit 5,000 links, 1 MB list and 5 MB per page. Exit 0 means all targets were found. The PHP checker returns 1 for review and 2 for invalid inputs. DDEV can map both to exit 1. For automation, require a valid JSON report and inspect its issues field.

Remove with `ddev add-on remove aeo-inspector-anchors`. Report issues with a synthetic example. Contributors can run `bash tests/check.sh` in a disposable checkout with PHP and DOM. The manual workflow also exercises installation and removal.

[Prepare a client assessment with AEO Inspector](https://aeoinspector.com/for-agencies?utm_source=placement-2019) · Optional external link with a referral label. The checker sends no data.
