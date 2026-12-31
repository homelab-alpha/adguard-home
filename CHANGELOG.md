# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a link to the documentation site to `README.md`
- Add a brand guide and branding files in `.github/branding/` (logo, icons,
  favicon, and social preview), and show the logo at the top of `README.md`
- Add the `badges.yml` workflow and `.github/scripts/generate_badges.py` to render the
  README badges, including Super Linter and CodeQL, as SVG files on the `badges`
  branch
- feat(workflows): add bekende malafide handelspartijen update workflow [5bbb89b](https://github.com/homelab-alpha/adguard-home/commit/5bbb89b2163f51026de11e6170a2c01ae81d8080) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(metadata): synchronize version with AdGuard Home main version [1f36d2a](https://github.com/homelab-alpha/adguard-home/commit/1f36d2ae52f68523ca3d85dc93f136b1df397bce) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(github): add accessibility checks [f5fcf42](https://github.com/homelab-alpha/adguard-home/commit/f5fcf422334cfa65c7287aad99d69243a53ebc52) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(ci): add yearly copyright year update [ba90fc2](https://github.com/homelab-alpha/adguard-home/commit/ba90fc2db50b48c8399714698e05915bb376b3ea) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(release): add hotfix, coldfix and breaking [dece90b](https://github.com/homelab-alpha/adguard-home/commit/dece90b1feb3ebf46da322a657215cd6263e63cf) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(workflows): add filter version update [7d2fe30](https://github.com/homelab-alpha/adguard-home/commit/7d2fe30e9a7459470a68b45e03f8fa9afaf875ce) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(release): post the announcement as a form [2738b89](https://github.com/homelab-alpha/adguard-home/commit/2738b896f524eee86693182159120858abcbcdaf) by [@homelab-alpha](https://github.com/homelab-alpha)

### Changed

- Move the repository tooling (`lint.sh`, `generate_badges.py`, `setup_gpg.sh`,
  and `verify_signatures.sh`) from `scripts/` to `.github/scripts/`, the
  branding from `assets/branding/` to `.github/branding/`, and the code style
  guide from `docs/` to `.github/docs/`
- Add a 20 px protective border to the logo SVGs and show the logo in
  `README.md` at a fixed height of 100 px
- Update the badges only after Lint Repository and CodeQL ran and passed for the
  same commit: remove the `push` trigger from `badges.yml` and add the
  `check-workflows` job
- Replace the `img.shields.io` badges in `README.md` with the self-hosted
  badges
- Enable Bash and Bash Exec validation in `.github/super_linter.env`
- Explain in `codeql.yml` when to add a language
- Ignore `notes.md`, `super_linter.log`, and Python cache files in `.gitignore`
- Run the known malicious trading parties workflow every 8 hours instead of
  every 3 hours
- Replace the deprecated `deny-licenses` option in `dependency_review.yml` with
  an `allow-licenses` list of permissive licenses and CC BY-NC-SA 4.0, so GPL
  and LGPL stay blocked
- Check development dependencies too in `dependency_review.yml`, by setting
  `fail-on-scopes` to `runtime, development`
- chore: adopt the shared template as the repository standard [870e37b](https://github.com/homelab-alpha/adguard-home/commit/870e37ba05de7e617aa529e31122231f3c816431) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(deps): comment on the pull request only when the dependency review fails [03f7bf9](https://github.com/homelab-alpha/adguard-home/commit/03f7bf981dfe66d1191b90b5fa6ca958a34d12de) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: add CLAUDE.md with the project rules for Claude Code [249ac56](https://github.com/homelab-alpha/adguard-home/commit/249ac564bc28361ada693406173628323335dac9) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): run the filter update every 8h [6c084fa](https://github.com/homelab-alpha/adguard-home/commit/6c084fa41b0721a7968682bc566fc939dc67fda7) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(repo): adopt the current repository standard [8732435](https://github.com/homelab-alpha/adguard-home/commit/873243574a74b0137ec2dce61518bc2f0b2640d7) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): add the documentation site link [5d89b9b](https://github.com/homelab-alpha/adguard-home/commit/5d89b9b4be3d161afda294f59ec35913bd05bdc1) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(repo): sync the latest shared updates [3aacac9](https://github.com/homelab-alpha/adguard-home/commit/3aacac95329dc4006c33d2fa6518f4d372897978) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): replace deny-licenses with allow-licenses [fb7ac5e](https://github.com/homelab-alpha/adguard-home/commit/fb7ac5ed36875f940a11d4871e98377839874454) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(cosmetic): update list [41646c4](https://github.com/homelab-alpha/adguard-home/commit/41646c47771be41616308c85f45b211772d259cb) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(cosmetic): update list [ee148bc](https://github.com/homelab-alpha/adguard-home/commit/ee148bcc570dd28a985ce1f5990297b457fc2e49) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(blocklist): update list [82cc552](https://github.com/homelab-alpha/adguard-home/commit/82cc55261ff60e3f1c442227bb85e78ce69a3f3f) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(repo): sync with the shared standard [589797e](https://github.com/homelab-alpha/adguard-home/commit/589797e693ab7564429eac83c3b1041d20500420) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): use pull_request_body.py [ad7f95b](https://github.com/homelab-alpha/adguard-home/commit/ad7f95b9bcd221acab3ff5a4d3871d984e083ea1) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): request a reviewer on bot PRs [8e89bb1](https://github.com/homelab-alpha/adguard-home/commit/8e89bb1ecc7632b15d2912a107e8873b86da8939) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(github): sync Hugo and Dart Sass rules [0f746c8](https://github.com/homelab-alpha/adguard-home/commit/0f746c843f2ae15875d1db22f089a1f21226e20e) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(github): sync runners, Renovate, and linters [d4ba0dc](https://github.com/homelab-alpha/adguard-home/commit/d4ba0dca93e75d7af4f4f2ffd4d804851cea6c78) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): run workflows for bots [e206338](https://github.com/homelab-alpha/adguard-home/commit/e206338d482f2659e184fbaa10dee0d251aeccb0) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): allow BlueOak-1.0.0 license [659326d](https://github.com/homelab-alpha/adguard-home/commit/659326dad9a9a0db491e30ffe47c2b435fe058b8) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(labels): add dependency update labels [e58cc67](https://github.com/homelab-alpha/adguard-home/commit/e58cc67e7069895fa5c457e402c3682d109f13c8) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): remove default assignees [feb5017](https://github.com/homelab-alpha/adguard-home/commit/feb5017ab5b563c35fbb20893dc4f19f0b3afb2a) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): group and automerge updates [387f114](https://github.com/homelab-alpha/adguard-home/commit/387f114d173577bdd4a3f3714755ec8735e0882c) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(sync): sync shared files [65b8425](https://github.com/homelab-alpha/adguard-home/commit/65b84250c7be9af1dd388f0f509378303a39114f) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: move and update AI contribution policy [5ec7198](https://github.com/homelab-alpha/adguard-home/commit/5ec7198886ab59ed41c7e821b6d4cfa9c9c959bf) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore: sync files with the shared standard [bff04c6](https://github.com/homelab-alpha/adguard-home/commit/bff04c62b87c01ae1c34ce4793e6123316079cfd) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): allow the PSF-2.0 license [e009fe7](https://github.com/homelab-alpha/adguard-home/commit/e009fe7fe4ff6fe91db9a567b94bae7b5050d959) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): allow more MIT-like licenses [60f0a27](https://github.com/homelab-alpha/adguard-home/commit/60f0a271b119caf76d2ea76e60ecae48e3926391) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): group npm updates in one pr [1934864](https://github.com/homelab-alpha/adguard-home/commit/19348642269846a980ff9032aff1e26bec384556) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): group docker compose images [e22bc5a](https://github.com/homelab-alpha/adguard-home/commit/e22bc5abad665fa1a6dc8f699a8b6d673f735148) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(labels): add renovate dependency labels [f2ce30e](https://github.com/homelab-alpha/adguard-home/commit/f2ce30e75d0aaeb485cf4dc453d3f887b9161ef6) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: add conventional commits cheatsheet [1dceac8](https://github.com/homelab-alpha/adguard-home/commit/1dceac85432d21589dc80cdcc90ab419595510e2) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): add values to badge alt text [628771f](https://github.com/homelab-alpha/adguard-home/commit/628771f050e4ae8988505061465db9edce0cc3c0) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: add accessibility statement [31cfe96](https://github.com/homelab-alpha/adguard-home/commit/31cfe966cb140a014730957b718cae65ac07c1c8) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: link the accessibility statement [807814c](https://github.com/homelab-alpha/adguard-home/commit/807814c1241ef200f5057dac86286f5e7c38f7b9) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: document NO_COLOR support [a729609](https://github.com/homelab-alpha/adguard-home/commit/a7296091a0f07afc3d73128cf1c0ab280fd6700b) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: update the accessibility statement [98d897a](https://github.com/homelab-alpha/adguard-home/commit/98d897ae35c3589a310c322169c4f5561705d2cc) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): ignore bot and owner commits [f146b32](https://github.com/homelab-alpha/adguard-home/commit/f146b320e2d735e46332e7a1a5ee99486e6d1bf9) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(release): tag version commit, fix mentions [b19ea91](https://github.com/homelab-alpha/adguard-home/commit/b19ea91ca9d7587f3571eabc9413d28689d90de0) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(policy): fix timeout-minutes indentation [512ac6c](https://github.com/homelab-alpha/adguard-home/commit/512ac6cedf62538b9af075aa019ebc5a63d4ce68) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: record the Kairos card checks [5cb016c](https://github.com/homelab-alpha/adguard-home/commit/5cb016c5decce2c6acb346545063ffd56a139608) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore: sync code comments [16cb3cf](https://github.com/homelab-alpha/adguard-home/commit/16cb3cfc8265241be5ce96b90b777c6c6cc8cdf3) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflow): sync release and changelog [1598bec](https://github.com/homelab-alpha/adguard-home/commit/1598becb268e55b8f9801fd979209b1f53d08035) by [@homelab-alpha](https://github.com/homelab-alpha)
- build(node): move dev tooling to Node.js 26 LTS [a093742](https://github.com/homelab-alpha/adguard-home/commit/a093742cf10f58c07bb171f832ce6b214558a4e2) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: sync documentation with the code [d39ac76](https://github.com/homelab-alpha/adguard-home/commit/d39ac760b3733203dde0db9b1a851ff85b39a368) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): pass filter status through env [718c334](https://github.com/homelab-alpha/adguard-home/commit/718c3344c02d7b6ab9f6625bbfefd17a2c347bda) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: correct outdated documentation [8fea925](https://github.com/homelab-alpha/adguard-home/commit/8fea925a9d7f9dfa6dd27b04ae398681605e36bb) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: correct the remaining references [7d5acb1](https://github.com/homelab-alpha/adguard-home/commit/7d5acb1750beef1f9043882d2c7377ac269d3e83) by [@homelab-alpha](https://github.com/homelab-alpha)

### Deprecated

### Removed

### Fixed

- Fix the GitHub link in `NOTICE`, which pointed to `github.com/adguard-home`
  instead of `github.com/homelab-alpha`
- Fix the table of contents link of `CONTRIBUTING.md` to its first heading
- fix(renovate): fix invalid automergeType and vulnerability rule [33f9459](https://github.com/homelab-alpha/adguard-home/commit/33f94596376d367e048768c21e3423e23b37e95a) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(labels): skip unchanged labels and retry failed writes [8f9c742](https://github.com/homelab-alpha/adguard-home/commit/8f9c742ac7d260c7a4b9685ce736f2edc5f60a00) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(docs): fix the TOC link to the first heading [0c88e24](https://github.com/homelab-alpha/adguard-home/commit/0c88e245e976264c632afebae116132548cda412) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(changelog): remove the date from Unreleased [dfea888](https://github.com/homelab-alpha/adguard-home/commit/dfea888125ea7d779ed9c1cd4a726586deeb28f6) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(changelog): remove the Unreleased link [813e7d1](https://github.com/homelab-alpha/adguard-home/commit/813e7d18173f165f790f568cb550fb1bce5597c8) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflow): do not draft Renovate PRs [3b34729](https://github.com/homelab-alpha/adguard-home/commit/3b3472971a0e90f51297e55715273a9715b7b946) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(renovate): remove invalid security rule that disabled grouping [1a700d4](https://github.com/homelab-alpha/adguard-home/commit/1a700d4091723a5b65d74134847664ac299c1fd0) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(renovate): label all updates in a group [3961098](https://github.com/homelab-alpha/adguard-home/commit/3961098d9290bdf5047d039468c7901f2863cb51) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(deps): sync the lockfile with glob 15 [19fe7fc](https://github.com/homelab-alpha/adguard-home/commit/19fe7fcd905551cb619498287a01b6efa5874900) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(renovate): prevent broken npm lockfiles [d4872c3](https://github.com/homelab-alpha/adguard-home/commit/d4872c3e812319d312efe6d030234b5ed91e8e7e) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix: correct filter rules and workflow settings [47706d3](https://github.com/homelab-alpha/adguard-home/commit/47706d3791bb3e4cd9f65f58413f8eb833b0fdee) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflows): keep PRs open, check dev branches [a6147d8](https://github.com/homelab-alpha/adguard-home/commit/a6147d8f081fa6221dc8cf04df8c440ce6197434) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflows): repair workflows and docs [5557e3f](https://github.com/homelab-alpha/adguard-home/commit/5557e3f49b1042e30fa2ef3a4679edfd56e21abb) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflows): support pull requests from forks [0d11dd5](https://github.com/homelab-alpha/adguard-home/commit/0d11dd53f86eff75dc963d37ee13e0ea7167e4f3) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(deps): update js-yaml and Renovate config [fbe8568](https://github.com/homelab-alpha/adguard-home/commit/fbe856855acd049d3e8ed8333ffb358a6897ea07) by [@homelab-alpha](https://github.com/homelab-alpha)

### Security

- Override the transitive dev dependencies `glob` (14.0.3) and `minimatch`
  (11.0.3) to fix Dependabot alerts, which textlint pulls in
