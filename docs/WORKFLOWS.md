# WORKFLOWS - Catalog hợp đồng CI dùng chung

Catalog từng reusable workflow và composite action trong `diepxuan/.github`:
input, secret, job, step, ai dùng. Đo tại commit `ac72607`, 2026-12-13.

Đọc kèm [ARCHITECTURE.md](ARCHITECTURE.md) để hiểu bối cảnh và
[PROGRESS-2026-12-13.md](PROGRESS-2026-12-13.md) để biết trạng thái.

**Quy ước cột "Dùng bởi"**: số repo duy nhất trong org gọi artifact đó, quét
toàn bộ workflow của 83 repo (không tính chính repo này và không tính tài liệu
nhắc tên).

---

## 0. Bảng tổng hợp

| # | File | `name:` | Job | Step | Input | Secret | Dùng bởi |
|---|---|---|---:|---:|---:|---:|---:|
| 1 | `debian-package-ppa.yml` | DiepXuan Personal Package Builder | 2 | 12 | 4 | 4 | 1 |
| 2 | `debian-package-publish.yml` | debian package publish | 1 | 5 | 4 | 4 | 8 |
| 3 | `debian-package-build.yml` | debian package publish | 1 | 3 | 4 | 4 | **0** |
| 4 | `php-package-build.yml` | Build | 1 | 11 | 3 | 0 khai báo | 24 |
| 5 | `php-package-test.yml` | Test | 1 | 9 | 3 | 0 khai báo | 23 |
| 6 | `laravel-module-update.yml` | Laravel Module update | 2 | 8 | 4 | 4 | 1 |
| 7 | `magento-module-update.yml` | Magento Module update | 2 | 8 | 4 | 4 | 2 |
| 8 | `magento-theme-update.yml` | Magento Theme package update | 2 | 8 | 4 | 4 | 2 |
| A | `actions/gpg-setup` | GPG Setup | — | 3 | 4 | — | 10 |
| B | `actions/ssh-setup` | SSH Setup | — | 1 | 1 | — | 9 |

Tổng: 8 workflow, 64 step, 16 chỗ `|| true` (nuốt lỗi).

---

## 1. `debian-package-ppa.yml` — build + publish toàn bộ PPA

**Đây là workflow quan trọng nhất của repo.** Được `diepxuan/ppa` gọi trong
`.github/workflows/main.yml` cho từng submodule thay đổi.

```yaml
uses: diepxuan/.github/.github/workflows/debian-package-ppa.yml@main
with:
  module: ${{ matrix.package }}
secrets:
  GPG_KEY: ...
  GPG_KEY_ID: ...
  GIT_COMMITTER_EMAIL: ...
  SSH_ID_RSA: ...
```

| Input | Bắt buộc | Mặc định | Thực sự dùng? |
|---|---|---|---|
| `module` | Không | `management` | **Có** — tên package và đường dẫn `src/diepxuan/<module>` |
| `branch` | Không | `github.event.release.target_commitish` | Không (rỗng ở mọi consumer) |
| `version` | Không | `github.event.release.tag_name` | Không |
| `notes` | Không | `github.event.release.body` | Không |

Secret: `GPG_KEY`, `GPG_KEY_ID`, `GIT_COMMITTER_EMAIL`, `SSH_ID_RSA` — cả 4
đều `required: true`.

Job `package-load` (dòng 58) **bị vô hiệu bằng `if: false`**; matrix package
đang hardcode `["${{ inputs.module }}"]` (dòng 105). Hệ quả: mỗi lần gọi
workflow build đúng 1 package × 10 distro = 10 job. Đây là lý do `ppa/main.yml`
phải có job `detect-changes` riêng để fan-out theo submodule.

Matrix 10 distro (`os` → `base_image` → `codename`):

| os | base_image | codename |
|---|---|---|
| debian-10 … debian-13 | `debian:10` … `debian:13` | buster, bullseye, bookworm, trixie |
| ubuntu-18.04 … ubuntu-25.04 | `ubuntu:18.04` … `ubuntu:25.04` | bionic, focal, jammy, noble, oracular, plucky |

Architecture: `[amd64]` (arm64 bị comment).

Thứ tự step có ý nghĩa:

1. `checkout` với `submodules: true`
2. `gpg-setup` (composite, `@main`)
3. `ssh-setup` (composite, `@main`)
4. `docker/setup-buildx-action@v3`
5. `docker/setup-qemu-action@v3` — chỉ khi `architecture != 'amd64'` (hiện luôn skip)
6. `docker run <base_image> bash /src/<module>/src/build.sh` — sinh `.deb` vào `src/diepxuan/<module>/dists/`
7. `Installing build dependencies` — `reprepro`, `gnupg` trên runner
8. `Add .deb files to APT repository` — `reprepro includedeb <codename>`
9. `Pull Microsoft packages` — import key Microsoft, `reprepro update`, `clearvanished`, `deleteunreferenced`
10. `Push changes to GitHub` — commit `db/ conf/ pool/ dists/ lists/`, push có retry

Điểm yếu đã biết (chi tiết trong PROGRESS):
- Bước 7 chạy `sudo apt-get build-dep` trên **runner**, không phải trong
  container — không ảnh hưởng `.deb` nhưng tốn thời gian và có thể fail.
- Bước 8 nằm **ngoài** Docker, dùng `reprepro` của runner.
- `reprepro --ignore=forbiddenchar --noskipold update || true` ở dòng 226 nuốt
  lỗi cập nhật index Microsoft → index có thể cũ mà job vẫn xanh.
- Bước 10 (`git add lists/`) chỉ chạy khi `reprepro update` thành công thật.

---

## 2. `debian-package-publish.yml` — cập nhật submodule trong PPA

Dùng bởi 8 repo Debian: `management`, `diepxuan-archive-keyring`, `ductn-lar`,
`ductn-m2`, `php-ext`, `php-pdo_sqlsrv`, `php-runkit7`, `php-sqlsrv`.

| Input | Mặc định | Dùng? |
|---|---|---|
| `message` | `github.event.head_commit.message` | **Có** — commit message khi bump submodule |
| `branch`, `version`, `notes` | như trên | Không |

Secret: 4, đều required.

Luồng: checkout repo package → `gpg-setup` → `ssh-setup` → checkout
`diepxuan/ppa` vào `./ppa` → `git submodule update --remote src/diepxuan/<repo>`
→ commit + push.

Điểm đáng chú ý:
- `git submodule update --remote` **luôn** lấy `main` của repo package, không
  phải đúng ref vừa build. Nếu build từ tag, PPA vẫn nhận `main`.
- Không `permissions:` khai báo; push dựa vào credential của `actions/checkout`.
- Push có fallback: `git pull --rebase && git push || true` — lần push thứ hai
  cũng bị nuốt lỗi.

---

## 3. `debian-package-build.yml` — **dead workflow**

| | |
|---|---|
| `name:` | `debian package publish` — **trùng** với file publish |
| Job | `build` chỉ có 3 step: checkout, `gpg-setup`, `ssh-setup` |
| Input | 4 khai báo, **0** dùng |
| Dùng bởi | **0 repo** |

Không làm gì ngoài setup. Nên xoá hoặc đổi tên để tránh nhầm với
`debian-package-publish.yml`. Đã tồn tại từ 2025-01-07, lần sửa cuối cùng ngày
đó.

---

## 4. `php-package-build.yml` — build/gắn tag PHP package

Dùng bởi **24 repo** — artifact được dùng nhiều nhất org.

```yaml
uses: diepxuan/.github/.github/workflows/php-package-build.yml@main
```

| Input | Mặc định | Dùng? |
|---|---|---|
| `branch`, `version`, `notes` | như trên | Không |

`workflow_call.secrets` **không khai báo secret nào**, nhưng workflow vẫn đọc
`secrets.GPG_KEY`, `secrets.GPG_KEY_ID`, `secrets.GIT_COMMITTER_EMAIL` (dòng
46–60) và đẩy chúng vào env của step. Consumer không truyền secret → **các giá
trị này rỗng khi chạy**; log thật xác nhận `GPG_KEY:` và `GPG_KEY_ID:` trống,
`gpg: no valid OpenPGP data found`.

Matrix: `operating-system: [ubuntu-22.04, ubuntu-20.04]` × `php-versions:
[8.1, 8.2, 8.3]` = 6 job.

Step thực sự chạy:

1. checkout
2. import GPG (dòng 41–47) — không có key nên không import được gì
3. `shivammathur/setup-php@v2`
4. `Install dependencies` — **hardcode** `composer require diepxuan/module-autologin`
   (dòng 73), không dùng `composer.json` của repo gọi
5. `Version update` — tự tăng tag, `git tag` + `git push --tags`, xoá tag cũ

Step bị tắt bằng `if: false`: `Setup Node.js`, `Install NPM dependencies`,
`Compile assets for production`, `Push to repository`, `log Version update`
(6 chỗ). Tức là workflow này hiện **chỉ còn tạo tag**, không build/không push
gì.

Vấn đề đã quan sát: step `Version update` (dòng 115) fail khi tag đã tồn tại:
`! [remote rejected] 1.1.1 -> 1.1.1 (cannot lock ref 'refs/tags/1.1.1':
reference already exists)`. Xảy ra ở `laravel-core`, `laravel-catalog`,
`laravel-support`, `module-autologin`.

---

## 5. `php-package-test.yml` — test PHP package

Dùng bởi 23 repo (gần trùng tập với build, thiếu `laravel-gmail`).

Cùng matrix 2 OS × 3 PHP = 6 job. Khác build ở step `Install dependencies`:
đọc `composer.json` của chính repo (dòng 71: `packageName=$(cat composer.json
| jq -r '.name')`) rồi `composer require $packageName` — **tốt hơn build** vì
không hardcode.

5 step bị `if: false`, trong đó có `Push to repository` chứa
`secrets.GITHUB_TOKEN` (chỉ trong comment). `|| true` xuất hiện 3 lần.

---

## 6–8. Ba workflow mirror module

| File | Repo gọi | Thư mục quét |
|---|---|---|
| `laravel-module-update.yml` | `portal` | `diepxuan/` |
| `magento-module-update.yml` | `diepxuan.com.old`, `diepxuan.com.old2` | `app/code/Diepxuan/` |
| `magento-theme-update.yml` | `diepxuan.com.old`, `diepxuan.com.old2` | `app/design/frontend/Diepxuan/` |

Ba file này **giống nhau 108/112 dòng (96%)**; khác biệt chỉ ở `name`, tên job,
thư mục quét và `working-directory`. Sửa một lỗi phải sửa cả ba.

Cấu trúc: job `*-module-load` sinh matrix bằng
`ls -l <dir> | grep '^d' | awk '{print $NF}'`, rồi job build fan-out.

| Input | Dùng? |
|---|---|
| `message` | **Có** — `git commit -m "$GIT_COMMITT_MESSAGE"` |
| `branch`, `version`, `notes` | Không |

Secret: 4 required, consumer (`portal`, `diepxuan.com.old`) đều truyền đủ.

Vấn đề đã biết:
- **Dòng 59–60 echo `$GPG_KEY` và `$GPG_KEY_ID`** trong step `Check` — in
  secret-private-key ra log dạng plain text (GitHub không mask giá trị đã bị
  user khai báo là secret, nhưng đây vẫn là rò rỉ chủ động). Áp dụng cho cả ba
  file.
- Tên biến ở dòng 104 là `GIT_COMMITT_MESSAGE` (hai chữ T) trong khi input là
  `message`; nếu env không được set thì commit message rỗng.
- Step `SSH configuration` được **viết lại inline** thay vì gọi
  `actions/ssh-setup`, nên bản inline này không nhận các sửa sau này của action.
- `|| true` ở cuối mỗi nhánh push.

---

## A. `actions/gpg-setup` — import + cấu hình ký

10 repo dùng = 1 repo này + 9 repo ngoài. Phân bố 19 lần `uses:`:
- 6 lần từ workflow trong chính repo này (`debian-package-ppa`,
  `debian-package-publish`, `debian-package-build`, `laravel-module-update`,
  `magento-module-update`, `magento-theme-update` — mỗi file 1 lần);
- 8 lần từ 4 repo `php-*` (`php-ext`, `php-pdo_sqlsrv`, `php-runkit7`,
  `php-sqlsrv` — mỗi repo gọi 2 lần trong cùng `main.yml`);
- 5 lần từ `management`, `ppa`, `ductn-lar`, `ductn-m2`,
  `diepxuan-archive-keyring` — mỗi repo 1 lần.

| Input | Dùng cho |
|---|---|
| `gpg_key` | base64 của secret key, decode rồi `gpg --import` |
| `gpg_key_id` | `git config --global user.signingkey`, `gpg --export` |
| `committer_email` | `git config --global user.email` |
| `committer_name` | `git config --global user.name` |

3 step: Import (dòng 19), **GPG expire** (dòng 24), Configure Git (dòng 51).

Step `GPG expire` gia hạn key **vĩnh viễn** bằng `expire` / `0` với hai lần
gọi `--edit-key` khác nhau (một lần `key 1` + `expire 0`, một lần `expire 0`
trần), rồi `trust 5`. Tác dụng phụ: mọi job dùng action này đều **reset hạn
của key về không hạn** trên runner — không ảnh hưởng key gốc, nhưng nghĩa là
"key hết hạn" không bao giờ được phát hiện trong CI.

Action ghi `--global`, nên nó ảnh hưởng mọi bước sau trong job, kể cả bước của
action khác.

---

## B. `actions/ssh-setup` — cài SSH key cho git push

9 repo dùng = 1 repo này + 8 repo ngoài. Phân bố 15 lần `uses:`:
- 3 lần từ workflow trong chính repo này (`debian-package-ppa`,
  `debian-package-publish`, `debian-package-build`);
- 8 lần từ 4 repo `php-*` — mỗi repo gọi 2 lần trong cùng `main.yml`;
- 4 lần từ `management`, `ductn-lar`, `ductn-m2`, `diepxuan-archive-keyring`
  — mỗi repo 1 lần.

| Input | Dùng cho |
|---|---|
| `ssh_key_id` | nội dung private key, ghi vào `~/.ssh` |

Chỉ 1 step, 5 dòng shell (dòng 15–18). Hai điểm cần biết:

1. Chuỗi `"~/.ssh/id_rsa"` **có nháy** nên bash không expand `~`; `[[ ! -f
   "~/.ssh/id_rsa" ]]` luôn đúng (không có file tên literal `~`), nên luôn đi
   nhánh 1 và ghi key vào `~/.ssh/id_rsa` — tình cờ đúng.
2. `chmod 600 ~/.ssh/*` sẽ fail nếu thư mục rỗng, và ghi đè quyền của cả
   `known_hosts`/`config` có sẵn.

Nhánh `|| (… && ssh-add …)` gần như không bao giờ chạy; nếu chạy thì `ssh-add`
sẽ fail khi runner không có agent. Không fail job vì nằm trong `||`, nhưng key
sẽ không được nạp.

---

## C. Bảng input: khai báo vs thực dùng

| Workflow | Input khai báo | Input thực dùng |
|---|---|---|
| `debian-package-ppa.yml` | module, branch, version, notes | `module` |
| `debian-package-publish.yml` | branch, version, notes, message | `message` |
| `debian-package-build.yml` | branch, version, notes, message | — |
| `laravel-module-update.yml` | branch, version, notes, message | `message` |
| `magento-module-update.yml` | branch, version, notes, message | `message` |
| `magento-theme-update.yml` | branch, version, notes, message | `message` |
| `php-package-build.yml` | branch, version, notes | — |
| `php-package-test.yml` | branch, version, notes | — |

**30 input được khai báo, chỉ 5 được dùng.** Ba input `branch`, `version`,
`notes` xuất hiện ở cả 8 file và **không file nào dùng** (24 khai báo chết);
thêm `message` khai báo ở `debian-package-build.yml` cũng không dùng. Nghĩa là
**25/30 input là nợ kỹ thuật**. Chúng được giữ để consumer hiện tại không phải
sửa, nhưng người viết mới sẽ tưởng chúng có tác dụng.

---

## D. Bảng secret

| Workflow | `GPG_KEY` | `GPG_KEY_ID` | `GIT_COMMITTER_EMAIL` | `SSH_ID_RSA` | `GITHUB_TOKEN` |
|---|:-:|:-:|:-:|:-:|:-:|
| `debian-package-ppa.yml` | ✓ | ✓ | ✓ | ✓ | |
| `debian-package-publish.yml` | ✓ | ✓ | ✓ | ✓ | |
| `debian-package-build.yml` | ✓ | ✓ | ✓ | ✓ | |
| `laravel-module-update.yml` | ✓ | ✓ | ✓ | ✓ | |
| `magento-module-update.yml` | ✓ | ✓ | ✓ | ✓ | |
| `magento-theme-update.yml` | ✓ | ✓ | ✓ | ✓ | |
| `php-package-build.yml` | ⚠ | ⚠ | ⚠ | | |
| `php-package-test.yml` | ⚠ | ⚠ | ⚠ | | comment |

⚠ = dùng nhưng **không khai báo** trong `workflow_call.secrets`, consumer
không truyền → rỗng khi chạy.
