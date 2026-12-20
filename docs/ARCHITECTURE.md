# ARCHITECTURE - `diepxuan/.github`

Tài liệu này mô tả repo `diepxuan/.github` là gì, ai dùng nó, và hợp đồng
(contract) mà nó phải giữ với các repo tiêu thụ. Số liệu đo tại commit
`ac72607` ngày 2026-12-13.

Tài liệu liên quan:
- [WORKFLOWS.md](WORKFLOWS.md) — catalog từng workflow/action, input, secret.
- [PROGRESS-2026-12-13.md](PROGRESS-2026-12-13.md) — báo cáo tiến độ đo cùng ngày.

---

## 1. Tổng quan

Repo này là **thư viện CI/CD dùng chung** của org `diepxuan`. Nó không build
package, không chạy dịch vụ — nó chứa các **reusable workflow** và
**composite action** để các repo khác `uses:` lại.

```
┌──────────────────────────────────────────────────────────────────┐
│  repo diepxuan/.github (repo này) — thư viện CI dùng chung         │
│                                                                  │
│  .github/workflows/   8 reusable workflow (workflow_call)          │
│  .github/actions/     2 composite action (gpg-setup, ssh-setup)   │
│  profile/README.md    README hiển thị trên trang org GitHub       │
│  docs/                tài liệu này                                │
│  LICENSE              MIT                                         │
└───────────────────────────┬──────────────────────────────────────┘
                            │ uses:
                            ▼
        ┌───────────────────────────────────────────────┐
        │ 36 repo tiêu thụ (ngoài repo này)              │
        │ (24 PHP, 8 Debian, 3 mirror module, 1 PPA)     │
        └───────────────────────────────────────────────┘
```

Quy mô tại thời điểm đo:

| Chỉ số | Giá trị |
|---|---:|
| File trong repo | **13** (+ tài liệu) |
| Workflow | **8** (976 dòng YAML) |
| Composite action | **2** (76 dòng YAML) |
| Tổng số step trên mọi workflow | **64** |
| Commit trên `main` | **112** (2024-05-30 → 2026-11-26) |
| Repo tiêu thụ (ngoài) | **36** |
| Tag / release | **0** |

Vì **không có tag**, mọi repo tiêu thụ đang trỏ `@main`. Đây là quyết định
kiến trúc có chủ ý (mọi repo nhận bản mới ngay) nhưng cũng là rủi ro lớn nhất
của repo — xem §5.

---

## 2. Ranh giới nguồn và tiêu thụ

| Đường dẫn | Sửa tay? | Vai trò |
|---|---|---|
| `.github/workflows/*.yml` | Có | Nguồn sự thật cho CI của org |
| `.github/actions/*/action.yml` | Có | Composite action dùng chung |
| `profile/README.md` | Có | Nội dung trang org, không phải CI |
| `docs/` | Có | Tài liệu |
| `README.md` | Có | README của repo |
| Bất kỳ `db/`, `pool/`… | — | **Không tồn tại** — repo này không chứa artifact |

Quy tắc: repo này **chỉ chứa định nghĩa CI**. Mọi thứ sinh ra trong lúc chạy
(`.deb`, database reprepro, `key.gpg`) thuộc repo `diepxuan/ppa`.

---

## 3. Mô hình dùng lại

Hai loại được dùng lại, khác nhau về cách gọi:

| Loại | Đường dẫn dùng | Gọi bằng | Tại thời điểm đo |
|---|---|---|---|
| Reusable workflow | `.github/workflows/<name>.yml` | `uses: diepxuan/.github/.github/workflows/<name>.yml@main` trong **job** | 8 file, 64 step |
| Composite action | `.github/actions/<name>` | `uses: diepxuan/.github/.github/actions/<name>@main` trong **step** | 2 action |

Đường dẫn có `.github` hai lần (`diepxuan/.github` + `/.github/workflows/…`)
là đúng theo quy ước GitHub, không phải lỗi.

Composite action không có `@@version`, mọi repo tiêu thụ đều gọi `@main`.

---

## 4. Bản đồ 36 repo tiêu thụ

Quét toàn bộ 83 repo của org, 9/10 artifact được dùng lại. Số repo duy nhất
gọi mỗi artifact:

| Artifact | Repo tiêu thụ | Loại tải |
|---|---:|---|
| `workflows/php-package-build.yml` | **24** | Nặng nhất |
| `workflows/php-package-test.yml` | **23** | Nặng (trừ `laravel-gmail`) |
| `actions/gpg-setup` | 10 | Mọi luồng ký |
| `actions/ssh-setup` | 9 | Mọi luồng có git push |
| `workflows/debian-package-publish.yml` | 8 | Debian |
| `workflows/magento-module-update.yml` | 2 | Magento mirror |
| `workflows/magento-theme-update.yml` | 2 | Magento mirror |
| `workflows/laravel-module-update.yml` | 1 | Laravel mirror |
| `workflows/debian-package-ppa.yml` | 1 | PPA duy nhất |
| `workflows/debian-package-build.yml` | **0** | **Dead code** |

Danh sách repo theo nhóm:

- **24 PHP package**: `laravel-*` (13), `module-*` (9), `php-charset`,
  `theme-frontend-default`. 23 repo trong đó cũng gọi `php-package-test.yml`;
  riêng `laravel-gmail` chỉ gọi build, không gọi test.
- **8 Debian package** (gọi `debian-package-publish.yml`): `management`,
  `diepxuan-archive-keyring`, `ductn-lar`, `ductn-m2`, `php-ext`,
  `php-pdo_sqlsrv`, `php-runkit7`, `php-sqlsrv`.
- **3 module mirror**: `portal` (laravel), `diepxuan.com.old` và
  `diepxuan.com.old2` (magento module + theme, mỗi repo gọi 2 workflow).
- `ppa` gọi `debian-package-ppa.yml` — **đây là repo điều phối toàn bộ PPA**.

---

## 5. Rủi ro kiến trúc

| # | Rủi ro | Bằng chứng | Ảnh hưởng |
|---|---|---|---|
| 1 | **Không có version pin** — mọi repo `@main` | 1 commit là đổi CI của 36 repo | Sự cố lan rộng tức thời |
| 2 | **Không có tag/rollback** | `git tag` rỗng | Không có điểm quay lui |
| 3 | **Không dùng `concurrency:`** (bị comment) | `debian-package-ppa.yml:52` | Nhiều run cùng ghi `ppa/main`, push đua nhau |
| 4 | **Không khai báo `permissions:` toàn workflow** | 0/8 workflow có khối `permissions:` top-level; chỉ 1 job-level | Quyền GITHUB_TOKEN mặc định rộng |
| 5 | **Workflow chết vẫn nằm trong repo** | `debian-package-build.yml` 0 tiêu thụ, trùng `name` với publish | Gây nhầm lẫn khi đọc/soát |
| 6 | **Logic trùng lặp 3 bản** | `laravel-module-update`, `magento-module-update`, `magento-theme-update` giống nhau 96% | Sửa 1 chỗ phải sửa 3 |
| 7 | **Secret dùng nhưng không khai báo** | `php-package-build/test` đọc `secrets.*` nhưng `workflow_call.secrets` rỗng | Hợp đồng ngầm, dễ vỡ |

---

## 6. Luồng Debian/PPA (quan trọng nhất)

Đây là luồng repo này tồn tại vì nó, chi tiết package xem `diepxuan/ppa`.

```
repo package (management, ductn-lar, php-sqlsrv...)
  │ push/release → build.sh trong Docker (matrix 10 distro)
  ├─► debian-package-publish.yml   (8 repo dùng)
  │     └─ checkout diepxuan/ppa, submodule update --remote, commit
  │
diepxuan/ppa
  │ .github/workflows/main.yml   phát hiện submodule thay đổi
  └─► debian-package-ppa.yml    (@main, 1 repo dùng)
        ├─ docker run build.sh → .deb
        ├─ reprepro includedeb <codename>
        ├─ reprepro update + clearvanished + deleteunreferenced
        └─ git add db/ conf/ pool/ dists/ lists/ → commit "Auto-commit..."
                                  │
                                  ▼
                        https://ppa.diepxuan.com
```

Điểm cần nhớ: **repo này không chạy được luồng PPA một mình.** Nó cần
`diepxuan/ppa` (checkout repo, submodule, reprepro state) và submodule
`src/diepxuan/*` đã build xong.

---

## 7. Bản đồ hai composite action

| Action | Input | Tác dụng phụ | Dùng bởi |
|---|---|---|---|
| `gpg-setup` | `gpg_key`, `gpg_key_id`, `committer_email`, `committer_name` | Import key, **gia hạn key vĩnh viễn** (`expire 0`) tại mốc binding cố định, trust 5, set `git config --global` | 10 repo |
| `ssh-setup` | `ssh_key_id` | Ghi `~/.ssh`, `chmod`, `ssh-add` | 9 repo |

Cả hai ghi `--global`, nên thứ tự step có ý nghĩa: `ssh-setup` phải chạy
**trước** bất kỳ step nào cần push, và `gpg-setup` trước bất kỳ commit nào.

---

## 8. Nguyên tắc sửa repo này

1. **Không đổi tên file workflow** đã có tiêu thụ — 36 repo trỏ theo đường dẫn.
2. **Không đổi tên/ý nghĩa input** mà không cập nhật đồng loạt repo tiêu thụ
   (xem `WORKFLOWS.md` để biết input nào thực sự được dùng).
3. **Thêm `permissions:`** cho workflow/job mới, đừng dựa vào mặc định.
4. **Không `|| true`** để nuốt lỗi mới; hiện có 16 chỗ, đừng tăng thêm.
5. **Không đặt secret mới** mà không khai báo trong `workflow_call.secrets`.
6. Sửa xong phải chạy thử trên một repo tiêu thụ ít rủi ro trước khi merge.
