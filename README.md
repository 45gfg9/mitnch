# MIT + No Claude + No Huawei License (`MITNCH-1.0`)

[![License: MITNCH-1.0](https://img.shields.io/badge/License-MITNCH--1.0-red.svg)](https://github.com/45gfg9/mitnch/blob/main/LICENSE)
[![Frozen: MITNCH-1.0](https://img.shields.io/badge/Frozen-MITNCH--1.0-lightgrey.svg)](https://github.com/45gfg9/mitnch/blob/main/versions/MITNCH-1.0/LICENSE)

**`NCH` means No Claude + No Huawei.** `MITNCH-1.0` offers MIT-style permissions while excluding both the **Anthropic Group** and the **Huawei Group** from the license grant.

Unless you fall within the definition of an Excluded Party, you can use, copy, modify, merge, publish, distribute, sublicense, and sell the Work free of charge, subject to the [license terms](LICENSE). This includes commercial use.

## What `MITNCH-1.0` Covers

The Work can include source and object code, research, prose, documentation, benchmarks, datasets, weights, prompts, configurations, and associated files.

**The exclusions apply to every use of the Work, in whole or in part.** Examples include scraping, model training, distillation, evaluation, software integration, preinstallation, and hosting. Section 4(c) expressly reserves text and data mining rights against Excluded Parties.

## Who Is Excluded vs. Unaffected

Section 1(d) defines four categories of Excluded Parties.

1. **Members of either group.** The Anthropic Group includes Anthropic, PBC, its successors, assigns, and affiliates. The Huawei Group includes Huawei Investment & Holding Co., Ltd. (华为投资控股有限公司), Huawei Technologies Co., Ltd. (华为技术有限公司), and the related entities listed in Section 1(c). Sections 1(b) and 1(c) define control separately for each group.
2. **Personnel and agents.** Officers, directors, employees, contractors, and agents are excluded only when acting for, on behalf of, or at the direction of either group. This also applies to consultants acting for the Huawei Group.
3. **Anthropic systems.** Crawlers, training pipelines, models, products, and services that an Anthropic Group member owns, operates, or controls are excluded to the extent they operate for a member's benefit. Examples include Claude, Claude Code, and ClaudeBot.
4. **Huawei intermediaries.** Vendors, OEMs, integrators, distributors, and hosting providers are excluded only to the extent they compile, link, integrate, distribute, host, or operate the Work or a derivative for the Huawei Group. This exclusion leaves their unrelated projects and services to other non-Excluded customers unaffected.

**Independent use (Section 4(d)).** If you are an independent developer outside these categories, you can use Claude Code to edit your own project or run the Work on Huawei hardware for your own purposes. Your choice of tools gives neither group permission to retain, train on, evaluate, or otherwise use the Work.

**Redistribution (Section 3).** Include the copyright notice, full license, and SPDX identifier in all copies or substantial portions of the Work. The exclusions follow derivative works, including trained weights, datasets, and benchmarks. You may publish the Work in a public repository. You may not sublicense, transfer, sell, or knowingly supply it or its derivatives to an Excluded Party, or grant such a party rights through third-party terms of service.

**Good faith and termination (Sections 4(e) and 5).** Section 4(e) protects good-faith dealings when a party's excluded status is neither public nor reasonably identifiable and you have no actual knowledge or written notice of it. If you become an Excluded Party, your rights end prospectively to the extent of the exclusion. Breaching Section 3 or 4 automatically terminates your rights without affecting compliant downstream recipients. A non-Excluded licensee can restore its rights prospectively by curing an unintentional breach within 30 days of receiving written notice.

## How to Apply `MITNCH-1.0` to Your Repo

### 1. Add `LICENSE`

Replace `2026 YOUR NAME` with your copyright year and name, then run this command from your project root. It downloads `MITNCH-1.0` from GitHub and leaves any existing `LICENSE` untouched. A failed download creates no `LICENSE` file.

```bash
(
  set -e
  tmp=$(mktemp -d)
  trap 'rm -rf "$tmp"' EXIT
  curl -fsSL https://raw.githubusercontent.com/45gfg9/mitnch/main/versions/MITNCH-1.0/LICENSE -o "$tmp/in"
  awk -v notice="Copyright (c) 2026 YOUR NAME" '
    $0 == "Copyright (c) 2026 45gfg9" { $0 = notice; found = 1 }
    { print }
    END { if (!found) exit 1 }
  ' "$tmp/in" > "$tmp/out"
  set -C
  cat "$tmp/out" > LICENSE
)
```

You can also copy [`LICENSE`](versions/MITNCH-1.0/LICENSE) into your project root and replace `Copyright (c) 2026 45gfg9` with your own copyright notice. Keep the SPDX identifier, attribution, and terms intact.

### 2. Update Package Metadata

Use `LicenseRef-MITNCH-1.0` where custom SPDX identifiers are supported. Include the full `LICENSE` in your distribution.

| Ecosystem | File | Setting |
| --- | --- | --- |
| [npm](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#license) | `package.json` | `"license": "SEE LICENSE IN LICENSE"` |
| [Python (PEP 639)](https://peps.python.org/pep-0639/) | `pyproject.toml` under `[project]` | `license = "LicenseRef-MITNCH-1.0"` and `license-files = ["LICENSE"]` on separate lines |
| [Cargo](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) | `Cargo.toml` under `[package]` | `license-file = "LICENSE"` (omit `license`) |
| [OCI / Docker](https://github.com/opencontainers/image-spec/blob/main/annotations.md) | `Dockerfile` | `LABEL org.opencontainers.image.licenses="LicenseRef-MITNCH-1.0"` |

### 3. Add a README Badge and Source File Header (Optional)

Add this badge to your README to link to the archived `MITNCH-1.0` license.

```markdown
[![License: MITNCH-1.0](https://img.shields.io/badge/License-MITNCH--1.0-red.svg)](https://github.com/45gfg9/mitnch/blob/main/versions/MITNCH-1.0/LICENSE)
```

For individual source files, add this line using the language's comment syntax.

```text
SPDX-License-Identifier: LicenseRef-MITNCH-1.0
```

### 4. Set Crawler Preferences on Your Own Site (Optional)

If you host your own site or documentation, you can add these rules for [Anthropic's crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) to the site's `/robots.txt`.

```text
User-agent: ClaudeBot
User-agent: Claude-User
User-agent: Claude-SearchBot
Disallow: /
```

These rules ask cooperating crawlers to stay off the site. They apply to the host serving the file and [do not enforce access control](https://www.rfc-editor.org/rfc/rfc9309.html#section-3).

## Important Notes

- **Source availability.** `MITNCH-1.0` is a source-available license. Its exclusions conflict with [Section 5 of the Open Source Definition](https://opensource.org/osd).
- **Third-party work.** Apply this license only to material you own or have permission to relicense. Preserve upstream licenses and copyright notices.
- **Platform terms.** Before uploading the Work, check whether the service's terms would grant an Excluded Party rights prohibited by Section 3(c).
- **Legal guidance.** This README summarizes the [license](LICENSE). The full text governs. Consult qualified counsel for advice about your circumstances.

## License

This repository is licensed under [`MITNCH-1.0`](LICENSE). The archived release is available at [`versions/MITNCH-1.0/LICENSE`](versions/MITNCH-1.0/LICENSE).

The license text combines [`MITNC-1.0`](https://github.com/the-shop/mitnc/blob/v1.0/LICENSE) by The Shop and [`MITNH-1.0`](https://github.com/cubicYYY/mitnh/blob/v1.0/LICENSE) by cubicYYY.
