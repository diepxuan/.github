# Community Health Files

This repository contains the default [community health files](https://help.github.com/en/github/building-a-strong-community/creating-a-default-community-health-file) for the [`diepxuan`](https://github.com/diepxuan) organization.

It is also the organization's **shared CI library**: 36 repositories call the
reusable workflows and composite actions defined here, always at `@main`.

## Documentation

| File | Nội dung |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Kiến trúc, ranh giới, mô hình dùng lại, rủi ro |
| [docs/WORKFLOWS.md](docs/WORKFLOWS.md) | Catalog từng workflow/action: input, secret, job, ai dùng |
| [docs/PROGRESS-2026-12-13.md](docs/PROGRESS-2026-12-13.md) | Báo cáo tiến độ, số liệu đo, việc cần làm |

## Reusable workflows

| Workflow | Dùng bởi |
|---|---:|
| `.github/workflows/debian-package-ppa.yml` | 1 (chỉ `diepxuan/ppa`) |
| `.github/workflows/debian-package-publish.yml` | 8 |
| `.github/workflows/debian-package-build.yml` | 0 — **unused** |
| `.github/workflows/php-package-build.yml` | 24 |
| `.github/workflows/php-package-test.yml` | 23 |
| `.github/workflows/laravel-module-update.yml` | 1 |
| `.github/workflows/magento-module-update.yml` | 2 |
| `.github/workflows/magento-theme-update.yml` | 2 |

Composite actions: `.github/actions/gpg-setup` (10 repos),
`.github/actions/ssh-setup` (9 repos).

> **Lưu ý:** repo này không có tag. Mọi thay đổi trên `main` có hiệu lực ngay
> với cả 36 repo tiêu thụ ở lần chạy workflow kế tiếp. Xem
> [docs/ARCHITECTURE.md §5](docs/ARCHITECTURE.md) trước khi sửa workflow đang
> được dùng.
