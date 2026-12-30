# AnsibleLabs

## Release Notes

**Date** - **30 December 2026**

Modular Ansible Role & Documentation Sync
- Added modular `nginx_web` role under `ansible-roles/` with `inventory/hosts.ini`, `site.yml`, `tasks/main.yml`, `handlers/main.yml`, `templates/index.html.j2`, and `defaults/main.yml`.
- Synced `README.md` repository structure with actual paths (`ansible-httpd.yaml`, `ansible-project`, `ansible-roles/`, and `docs/AnsibleLabs-commands.txt`).

---
**Date** - **24 December 2026**

- Renamed `ansible-imp-commands.yaml` to `ansible-commands.txt`.
- Updated `README.md` with a clean point-wise repository structure, branch strategy, and quick start guide.
- Fixed YAML syntax and indentation errors in `ansible-httpd.yaml` to resolve `yamllint` CI failures.

---
**Date** - **21 December 2026**

- Initialized repository with standardized template files and documentation.
- Configured standard branches (`master`, `release`) and automated GitHub Pages deployment.
- Pre-configured centralized, reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.

---
For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)