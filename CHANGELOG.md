# Changelog

All notable changes to this OpenSSH role will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.2.0](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.1.4...v3.2.0) (2026-12-31)


### Features

* **openssh:** enable hybrid post-quantum key exchange by default ([#54](https://github.com/grzegorzfranus/ansible-role-openssh/issues/54)) ([#55](https://github.com/grzegorzfranus/ansible-role-openssh/issues/55)) ([ef4101f](https://github.com/grzegorzfranus/ansible-role-openssh/commit/ef4101fced022f390bd28f6e711c8cc4b86b1085))

## [3.1.4](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.1.3...v3.1.4) (2026-12-21)


### Dependencies

* **deps:** bump raven-actions/actionlint from 2.2.0 to 2.3.0 in the minor-and-patch group ([#51](https://github.com/grzegorzfranus/ansible-role-openssh/issues/51)) ([b975c48](https://github.com/grzegorzfranus/ansible-role-openssh/commit/b975c48bb99daa265e157f9cb7e41cb6476db800))

## [3.1.3](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.1.2...v3.1.3) (2026-10-19)


### CI/CD

* **release:** delete the release PR's CI run before the Merge Check Gate status ([#48](https://github.com/grzegorzfranus/ansible-role-openssh/issues/48)) ([#49](https://github.com/grzegorzfranus/ansible-role-openssh/issues/49)) ([9f508a5](https://github.com/grzegorzfranus/ansible-role-openssh/commit/9f508a5648c24303544e06d60f82c49561cf1122))

## [3.1.2](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.1.1...v3.1.2) (2026-10-18)


### Documentation

* **readme:** describe the current CI and release pipelines ([#45](https://github.com/grzegorzfranus/ansible-role-openssh/issues/45)) ([#46](https://github.com/grzegorzfranus/ansible-role-openssh/issues/46)) ([a474969](https://github.com/grzegorzfranus/ansible-role-openssh/commit/a4749693730228d8cd4d575ecf22d4be16f794eb))

## [3.1.1](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.1.0...v3.1.1) (2026-10-18)


### CI/CD

* **workflows:** align Dependabot, release and CI workflows with github-workflows ([#42](https://github.com/grzegorzfranus/ansible-role-openssh/issues/42)) ([#43](https://github.com/grzegorzfranus/ansible-role-openssh/issues/43)) ([fd3ea50](https://github.com/grzegorzfranus/ansible-role-openssh/commit/fd3ea50c3f00d3b686314c94c784864f000c85f1))

## [3.1.0](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.0.4...v3.1.0) (2026-10-12)


### Features

* **openssh:** remove sshd drop-ins the role does not own ([#37](https://github.com/grzegorzfranus/ansible-role-openssh/issues/37)) ([e5b8fb5](https://github.com/grzegorzfranus/ansible-role-openssh/commit/e5b8fb5eacae2695a83d3c3536f58d60d9c4f48a))

## [3.0.4](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.0.3...v3.0.4) (2026-10-12)


### Miscellaneous

* **openssh:** drop Debian 11 after the end of its LTS ([#39](https://github.com/grzegorzfranus/ansible-role-openssh/issues/39)) ([fa86dbf](https://github.com/grzegorzfranus/ansible-role-openssh/commit/fa86dbfc475cdc4b4272c948f9731628c9a90cf8))

## [3.0.3](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.0.2...v3.0.3) (2026-09-06)


### Bug Fixes

* remove invalid ssh_config_t SELinux file context task ([#31](https://github.com/grzegorzfranus/ansible-role-openssh/issues/31)) ([#32](https://github.com/grzegorzfranus/ansible-role-openssh/issues/32)) ([5f1f71f](https://github.com/grzegorzfranus/ansible-role-openssh/commit/5f1f71f3f86000c6b477ef6b580924e55f49a5a9))

## [3.0.2](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.0.1...v3.0.2) (2026-09-06)


### Bug Fixes

* repair broken checks in molecule verification playbook ([#33](https://github.com/grzegorzfranus/ansible-role-openssh/issues/33)) ([d3c0fef](https://github.com/grzegorzfranus/ansible-role-openssh/commit/d3c0fef591d6a530496349c92ac7fd44e0653dd2))

## [3.0.1](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v3.0.0...v3.0.1) (2026-08-28)


### Documentation

* document every variable in defaults/main.yml individually ([#28](https://github.com/grzegorzfranus/ansible-role-openssh/issues/28)) ([#29](https://github.com/grzegorzfranus/ansible-role-openssh/issues/29)) ([bb31e7a](https://github.com/grzegorzfranus/ansible-role-openssh/commit/bb31e7a66a9e26a83499d953bef792a1ee40c549))

## [3.0.0](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.7...v3.0.0) (2026-08-28)


### ⚠ BREAKING CHANGES

* prefix OS-derived internal variables with double underscore ([#25](https://github.com/grzegorzfranus/ansible-role-openssh/issues/25)) (#26)

### Code Refactoring

* prefix OS-derived internal variables with double underscore ([#25](https://github.com/grzegorzfranus/ansible-role-openssh/issues/25)) ([#26](https://github.com/grzegorzfranus/ansible-role-openssh/issues/26)) ([de7c3e4](https://github.com/grzegorzfranus/ansible-role-openssh/commit/de7c3e4c7b531c776f95df97ce37d7be9fb505b2))

## [2.1.7](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.6...v2.1.7) (2026-08-28)


### CI/CD

* align repository tooling, workflows and documentation structure ([#22](https://github.com/grzegorzfranus/ansible-role-openssh/issues/22)) ([#23](https://github.com/grzegorzfranus/ansible-role-openssh/issues/23)) ([652f6ca](https://github.com/grzegorzfranus/ansible-role-openssh/commit/652f6caed117d9731afca73506bb1b1db6f496b4))

## [2.1.6](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.5...v2.1.6) (2026-07-21)


### CI/CD

* **17:** upgrade github workflows to v3.0.1 and update documentation ([#18](https://github.com/grzegorzfranus/ansible-role-openssh/issues/18)) ([76b3bf9](https://github.com/grzegorzfranus/ansible-role-openssh/commit/76b3bf9416577ecba1291cfd88ac7bb067d0295b))

## [2.1.5](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.4...v2.1.5) (2026-06-29)


### Miscellaneous

* migrate workflows to github-workflows and align configuration ([#14](https://github.com/grzegorzfranus/ansible-role-openssh/issues/14)) ([57f604f](https://github.com/grzegorzfranus/ansible-role-openssh/commit/57f604f93f9574935b8ad599e2c829a5ef03dbaf))

## [2.1.4](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.3...v2.1.4) (2026-06-02)


### Code Refactoring

* standardize comments, headers, and formatting ([#11](https://github.com/grzegorzfranus/ansible-role-openssh/issues/11)) ([a628718](https://github.com/grzegorzfranus/ansible-role-openssh/commit/a6287188809d480e3533df6b4eaaad5db39cdf54))

## [2.1.3](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.2...v2.1.3) (2026-06-01)


### Code Refactoring

* unify role documentation ([#9](https://github.com/grzegorzfranus/ansible-role-openssh/issues/9)) ([19eb19f](https://github.com/grzegorzfranus/ansible-role-openssh/commit/19eb19f46d5f06d9dccfdd9f9d647a9214b0a6da))

## [2.1.2](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.1...v2.1.2) (2026-05-24)


### Documentation

* add Role Output and Troubleshooting sections to README.md ([#7](https://github.com/grzegorzfranus/ansible-role-openssh/issues/7)) ([b22a926](https://github.com/grzegorzfranus/ansible-role-openssh/commit/b22a9269da0548d72fb7598559244c217bbabe28))

## [2.1.1](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.1.0...v2.1.1) (2026-05-22)


### CI/CD

* implement enterprise CI/CD hardening and fix molecule syntax check ([#5](https://github.com/grzegorzfranus/ansible-role-openssh/issues/5)) ([baa1e27](https://github.com/grzegorzfranus/ansible-role-openssh/commit/baa1e2799731a7c941033b040b7318cc746e54bc))

## [2.1.0](https://github.com/grzegorzfranus/ansible-role-openssh/compare/v2.0.1...v2.1.0) (2026-05-21)


### Features

* migrate to centralized CI, Release Please, and Galaxy publish ([#3](https://github.com/grzegorzfranus/ansible-role-openssh/issues/3)) ([c1b66ae](https://github.com/grzegorzfranus/ansible-role-openssh/commit/c1b66aeb7a0ed739b1bf07f01f7b3bbe81c019cd))

## [2.0.1] - 2026-05-18

### Fixed
- Upgraded `actions/checkout` from v4 to v6 (Node.js 24 compatible)
- Upgraded `actions/setup-python` from v5 to v6 (Node.js 24 compatible)

### Changed
- Standardized workflow and job naming to enterprise convention (Numbered Title Case)

## [2.0.0] - 2026-04-24

### ⚠️ Breaking Changes
- Internal variables renamed from `_name_` to `__openssh_*` convention per Red Hat CoP 3.1.4
  - These were never part of the public API but may affect playbooks referencing them directly
- `openssh_sshd_validate_command` removed from `vars/main.yml` — now only in `defaults/main.yml`, allowing user overrides
- `openssh_challenge_response_auth` renamed to `openssh_kbd_interactive_auth`
  - `ChallengeResponseAuthentication` deprecated in OpenSSH 8.7 (bz#3303), replaced by `KbdInteractiveAuthentication`
  - Template now renders version-appropriate directive automatically

### Added ✅
- `meta/argument_specs.yml` for formal argument validation (Ansible 2.11+, CoP 3.1.20)
- `requirements.yml` for collection dependency declaration (`ansible.posix`, `community.general`)
- README: Role Properties section — idempotent, atomic, rollback, check mode designations (CoP 3.1.17)
- README: Managed Configuration Files section with replacement warning (CoP 3.1.14)
- README: Collection Dependencies section with install instructions
- README: Role Outcome section describing post-execution guarantees
- OpenSSH version detection in `tasks/algorithms.yml` for conditional directive rendering
- `ansible-lint` added to CI lint job alongside `yamllint`
- Idempotency test added to Molecule (second converge run)

### Changed 🔄
- SELinux booleans now use `openssh_selinux_chroot_rw_homedirs` and `openssh_selinux_sysadm_login` from defaults instead of hardcoded values
- Handler `restart openssh` now checks `openssh_service_enabled` before restarting
- Handler changed from `ansible.builtin.systemd` to `ansible.builtin.service` for portability
- `.ansible-lint` profile upgraded from `min` to `shared`
- Comment density reduced across all role files — removed boilerplate ASCII-art headers and separators
- `with_items` replaced with `loop` in `tasks/selinux.yml`
- Oracle Linux 9 marked as community-tested (not in CI matrix) in README

### Fixed 🔧
- `tasks/selinux.yml`: `restorecon` task `changed_when: true` replaced with output-based change detection (idempotency fix)
- Template: deprecated `ChallengeResponseAuthentication` → version-conditional `KbdInteractiveAuthentication` rendering

### Quality Improvements 📈
- Full compliance with Red Hat CoP Automation Good Practices v2.0.0
- All internal variables follow `__openssh_*` naming convention
- Formal argument specification enables `ansible-doc` integration and fail-fast validation

## [1.0.6] - 2025-11-23

### Fixed 🔧
- Ansible 2.20 compatibility: replaced deprecated `ansible_os_family` with `ansible_facts['os_family']` syntax
- Resolved deprecation warning: "INJECT_FACTS_AS_VARS default to `True` is deprecated"
- Updated fact references in `tasks/main.yml` and `tasks/selinux.yml` to use modern `ansible_facts` dictionary

### Compatibility 🔄
- Fully compatible with Ansible 2.15 through 2.20 and beyond
- Prepared for Ansible 2.24 where top-level fact injection will be removed

## [1.0.5] - 2025-09-05

### Added ✅
- Variable assertions coverage extended in `tasks/assert.yml`:
  - `openssh_allow_service_stop` (boolean)
  - `openssh_service_name` (non-empty string)
  - `openssh_packages` (non-empty list)
  - `openssh_sshd_validate_command` (string)
- Flow documentation block added to `tasks/algorithms.yml` for clarity.
- README updated to document OS-specific variables and validation command.

### Changed 🔄
- Standardized all task/handler names to "OpenSSH | section | description" and removed emojis from names.
- Aligned tags with the allowed set: replaced `prerequisites` with `requirements`; removed non-standard tags from includes in `tasks/main.yml`.
- Normalized handler name in `handlers/main.yml` (emoji removed).

### Fixed 🔧
- README: removed non-existent variable `openssh_protocol`.
- README: updated Tags section to match allowed tags.

### Quality Improvements 📈
- Lint clean on all edited files.
- Documentation synchronized with defaults and assertions (variables table now consistent).

### Notes 🗒️
- Role naming, tagging, and validation now align with repository Ansible rules.

## [1.0.4] - 2025-08-07

### Added ✅
- Linting configuration: role-local `.yamllint` with 200 column limit and ignores for workflows/Molecule
- Declared required collections in `meta/main.yml`: `ansible.posix`, `community.general`
- Algorithm/version awareness: dynamic probing of supported algorithms (`ssh -Q`) and auto-selection of effective `Ciphers`, `MACs`, `KexAlgorithms`, and `HostKeyAlgorithms` to prevent `sshd -t` failures on older versions

### Changed 🔄
- Service management: when `openssh_service_enabled: false`, the role now stops and disables the service; when true, enables and starts it
- Handler: removed enablement toggle from restart handler to limit handler to restart only
- SELinux configuration reworked to use idempotent modules (`community.general.sefcontext`, `community.general.seport`) and idempotent restorecon execution instead of shell pipes
- Removed obsolete `Protocol` directive from `sshd_config.j2`; protocol 2 is implicit in modern OpenSSH
- Pruned protocol-related defaults and assertions
- Safer service control: added `openssh_allow_service_stop` (default `false`) and protection from stopping SSH when connected over SSH
- Compliance toggle: `openssh_gateway_ports` is tri-state (`yes`/`no`/`clientspecified`) and validated accordingly; template renders the exact value
- Default `MaxStartups` relaxed from `"5:50:10"` to `"10:30:60"`

### Fixed 🔧
- Multiple long-line messages in assertions converted to folded scalars for YAML linting compliance
- FQCN normalization across role tasks where applicable

### Security 🛡️
- Replaced non-idempotent SELinux shell/command operations with proper module usage

### Notes 🗒️
- Molecule scenario files were not modified as per scope; `ansible-lint` syntax-check failures in Molecule are out-of-scope for this change

## [1.0.3] - 2025-06-25

### Changed 🔄
- **Professional Workflow Naming** - Renamed `galaxy.yml` to `publish-to-galaxy.yml` for better clarity
- **CI Pipeline Rebranding** - Renamed `ci.yml` to `test-and-validation.yml` with professional naming
- **Enhanced CI/CD Presentation** - Added emoji indicators throughout all GitHub Actions workflows
- **Improved Job Organization** - Renamed workflow jobs for better semantic meaning and clarity
- **Step Name Clarity** - Enhanced step descriptions with more specific and professional language

### Fixed 🔧
- **CI Badge Reference** - Updated README.md CI status badge to point to renamed `test-and-validation.yml` workflow
- **Documentation Consistency** - Fixed broken badge link that was still referencing old `ci.yml` workflow file
- **Ansible Lint Compliance** - Fixed line length warnings in tasks/assert.yml (5 long lines resolved)
- **YAML Formatting** - Improved multiline success messages for better readability and lint compliance
- **Trailing Spaces Cleanup** - Removed all trailing whitespace in tasks/assert.yml (11 lines cleaned)
- **Code Quality Standards** - Achieved 100% ansible-lint compliance with no warnings or errors

### Workflow Improvements 🚀
- **Galaxy Publishing**: Changed to `📦 Publish to Ansible Galaxy` with descriptive emoji
- **Testing Pipeline**: Updated to `🧪 Test & Validation Pipeline` for professional appearance
- **Job Naming**: Consistent professional naming across all workflows
- **Step Emojis**: Added relevant emoji to all workflow steps:
  - 📥 Check out the codebase
  - 🐍 Set up Python 3
  - 📦 Install dependencies / Install Ansible dependencies
  - 🔍 Lint code
  - 🧪 Molecule test
  - 🚀 Upload role to Ansible Galaxy / Run molecule test

### Task System Enhancements 🎯
- **Main Tasks Organization** - Added emoji to all main task orchestration steps:
  - 📂 OS-specific variables gathering
  - 🧪 Variable validation and requirements checking
  - 🛠️ System prerequisites verification
  - 📦 Package installation
  - 🛡️ SELinux configuration
  - 🌐 Service configuration
- **Validation System Overhaul** - Enhanced all 29 validation tasks with emoji and improved messaging:
  - 🧪 Added emoji to all assertion task names for visual consistency
  - Enhanced error feedback with better context and clarity
- **Task Enhancement Across All Files** - Updated all task files with professional emoji indicators:
  - 🔍 Status checking and verification tasks
  - 🛠️ Setup and configuration tasks
  - 📦 Installation and package management
  - 🌐 Network and service configuration
  - 📝 File and template deployment
  - 🚀 Service management and startup
  - 🛡️ Security and SELinux configuration

### Validation Framework Modernization 🧪
- **Assertion Module Upgrade** - Updated all assertions from `assert:` to `ansible.builtin.assert:` for better compatibility
- **Enhanced Error Messaging** - Improved all 33 assertion error messages with:
  - ❌ Visual error indicators with emoji
  - Variable context showing actual values: `'{{ variable | default('undefined') }}'`
  - Clear, descriptive error descriptions with proper guidance
- **Complete Success Feedback System** - Added comprehensive success messages to all 33 assertions with:
  - ✅ Visual success indicators with emoji
  - Real-time variable value display for verification
  - Detailed status information for complex configurations
  - Dynamic messaging for optional configurations (e.g., custom options)
- **100% Validation Coverage** - Every assertion now provides both error and success feedback
- **Debugging Improvements** - Removed `quiet: true` from all assertions for better execution feedback
- **Professional Error Handling** - Enhanced user experience with meaningful validation messages during role execution

### Code Quality and Standards 📈
- **When Statement Formatting** - Standardized all `when:` statements to use multiline format `when: >` for consistency
- **YAML Structure Compliance** - Improved indentation and formatting across all task files
- **Cross-File Consistency** - Aligned all task files with chrony role patterns and repository standards
- **Enhanced Maintainability** - Improved code readability and debugging capabilities throughout the role

### Documentation Improvements 📚
- **README Table Enhancement** - Updated documentation table header from "CI" to "Tests" for better clarity
- **Professional Naming** - Table now accurately reflects the test-and-validation workflow purpose
- **Badge Alignment** - Column header now matches the actual badge content and workflow name
- **User Experience** - Clearer understanding of what the status badge represents

### Repository Organization 📁
- **Workflow Consolidation**: Two professionally named workflows for complete CI/CD pipeline
- **Consistency**: Aligned all workflow naming and emoji usage for cohesive presentation
- **Enhanced Readability** - Improved visual organization of workflows with meaningful emoji indicators
- **Standards Compliance**: Aligned with repository emoji and English-only policies across all workflow files
- **Professional Presentation**: Consistent emoji usage and professional formatting throughout the CI/CD pipeline
- **Task Organization**: Professional emoji usage across all 6 task files for improved visual organization
