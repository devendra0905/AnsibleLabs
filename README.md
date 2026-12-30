# AnsibleLabs

Ansible automation and configuration management repository covering playbooks, modular roles, Jinja2 templates, handlers, and inventory management under `devendra0905`.

## Repository Structure

* `.github/` — Centralized configuration and reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.
* `ansible-httpd.yaml` — Standalone Apache HTTPD playbook
* `ansible-project` — Legacy Ansible project notes/file
* `ansible-roles/` — Modular Ansible role-based project
  * `inventory/hosts.ini` — Sample static inventory (`webservers`, `appservers`)
  * `site.yml` — Main playbook invoking the `nginx_web` role
  * `roles/nginx_web/` — Modular Nginx role (`tasks/`, `handlers/`, `templates/`, `defaults/`)
* `docs/` — Supporting documentation and command references
  * `AnsibleLabs-commands.txt` — Ansible CLI and troubleshooting commands
* `README.md` — Project overview and documentation
* `releasenotes.md` — Release notes and update history

## Branch Strategy

* `master` — protected production/main branch
* `release` — working branch for changes and Pull Requests
* `gh-pages` — auto-generated release notes site

## Quick Start

    ansible-playbook -i ansible-roles/inventory/hosts.ini ansible-roles/site.yml --syntax-check
    ansible-playbook -i ansible-roles/inventory/hosts.ini ansible-roles/site.yml --check

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
