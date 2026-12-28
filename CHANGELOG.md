# Changelog

## 1.12.0

- Move Pi from 1.11.0 to 1.12.0, the current npm release, published
  2026-12-25. 1.12.0 updates `semver` to 7.8.6 to fix a moderate ReDoS in
  version range parsing (GHSA-rfgr-cjwv-66j6), fixes the `bash` tool's timeout
  message for a shell that had already exited counting the shell's run time
  from after the setup that follows `spawn()` instead of from when `spawn()`
  returned, changes the Radius MCP install description, and changes the Google
  AI Ultra plan's expired sign-in and sign-in errors to say "Please sign in
  again" instead of "Run /login to sign in again". The Node engine floor stays
  at `>=22.19.0`, which the base image's Node 22.22.1 satisfies. The settings
  keys the install hook writes (`defaultProvider`, `defaultModel`,
  `defaultThinkingLevel`, `theme`), the `mcp.json` shape it seeds, and the `-p`,
  `--continue`, `--session`, and `--resume` verbs are unchanged. The kit's
  default model `deepseek/deepseek-v4.1-flash-1017` and all seven thinking
  levels remain available.
- The base image pin stays at the 2026-12-16 index digest, and the kit's
  capabilities, network policy, credentials, arguments, and session verbs are
  unchanged.
- The kit version is now 1.12.0: the minor bump covers a Pi release, with no
  capability change.

## 1.11.0

- Move Pi from 1.10.0 to 1.11.0, the current npm release, published
  2026-12-21. 1.11.0 adds decision and image models to `models.json`
  (`classifier` and `image` types, with `classifierModelOverrides` and
  `imageModelOverrides`), Claude Opus 5.6 and Claude Sonnet 5.6 on the
  `anthropic` provider, Gemini Helium as the Google AI Ultra default, Radius
  default-model selection and a billing indicator in the footer, `@` file
  completion that inserts plain paths, clickable Markdown file links with
  `markdown.showLinkUrls`, and faster long transcripts and prompts (a
  1,000-line prompt takes 0.5 ms instead of 365 ms for Up). It fixes file tools
  dropping a leading `@` or converting Unicode spaces in paths, thinking-level
  selectors showing token budgets, OAuth logins lost when Pi exits during a
  token refresh, and catalogue refresh bugs. The Node engine floor stays at
  `>=22.19.0`, which the base image's Node 22.22.1 satisfies. The settings keys
  the install hook writes (`defaultProvider`, `defaultModel`,
  `defaultThinkingLevel`, `theme`), the `mcp.json` shape it seeds, and the `-p`,
  `--continue`, `--session`, and `--resume` verbs are unchanged. The kit's
  default model `deepseek/deepseek-v4.1-flash-1017` and all seven thinking
  levels remain available.
- The base image pin stays at the 2026-12-16 index digest, and the kit's
  capabilities, network policy, credentials, arguments, and session verbs are
  unchanged.
- The kit version is now 1.11.0: the minor bump covers a Pi release, with no
  capability change.

## 1.10.2

- Move the base image pin from the 2026-12-15 index digest to the 2026-12-16
  index digest. This is a nightly rebuild of the same base recipe with security
  updates. Eight of the 618 installed packages change version. The dpkg suite
  moves from 1.23.7ubuntu1 to 1.23.7ubuntu1.1 in three packages: `dpkg`,
  `dpkg-dev`, and `libdpkg-perl`. That update fixes CVE-2026-91094, a directory
  traversal through `.pc` symlinks in a Debian source tarball: the V2 source
  package code now applies the `.pc` exclusion when extracting the Debian
  tarball, and the V3 quilt code erases `.pc` before applying patches on
  unpack. The Perl suite moves from 5.40.1-7ubuntu0.5 to 5.40.1-7ubuntu0.6 in
  four packages: `perl`, `perl-base`, `perl-modules-5.40`, and `libperl5.40`.
  That update fixes CVE-2025-15649 (an out-of-range DOS timestamp in
  `IO::Uncompress::Unzip` makes `Time::Local::timelocal` die instead of
  returning undef), CVE-2026-40558 (input validation that trusted the IP
  address in a 227 reply rather than the control-connection peer address), and
  CVE-2026-148636 (quadratic substitution regex in `CPAN::Meta::YAML`).
  `patch` moves from 2.8-2ubuntu0.26.04.1 to 2.8-2ubuntu0.26.04.2, which fixes
  CVE-2026-115207, creation of files outside the working directory. Node
  22.22.1, npm 9.2.0, `gh` 2.107.0, git 2.53.0, `rg` 15.1.0, `jq --version`
  1.8.1, python3 3.14.4, Ubuntu 26.04.1, the `agent` user with uid 1000, and
  the npm prefix `/usr/local/share/npm-global` report the same as the previous
  pin. No path is added or removed: the sorted file list has the same 66,649
  entries and the same checksum. Inside those paths,
  `/etc/ssl/certs/java/cacerts` is regenerated on 2026-12-16 and holds the same
  112 certificates. The rest is build residue: `/etc/hostname`, `/etc/hosts`,
  the apt lists, and the apt, dpkg, and alternatives logs. The
  `org.opencontainers.image.created` label still carries the 2026-11-23 Ubuntu
  base build.
- Pi stays at 1.10.0, and the kit's capabilities, network policy, credentials,
  arguments, and session verbs are unchanged.

## 1.10.1

- Move the base image pin from the 2026-12-14 index digest to the 2026-12-15
  index digest. This is a nightly rebuild of the same base recipe with security
  updates. Nine of the 618 installed packages change version. The GNU binutils
  suite moves from 2.46-3ubuntu2.1 to 2.46-3ubuntu2.2 in eight packages:
  `binutils`, `binutils-common`, `binutils-x86-64-linux-gnu`, `libbinutils`,
  `libctf0`, `libctf-nobfd0`, `libgprofng0`, and `libsframe3`. That update
  fixes CVE-2026-140038, a local file overwrite in `gprofng`, which now creates
  its temporary directory with `mkdtemp` and fails if creation fails. `sudo`
  moves from 1.9.17p2-1ubuntu3.2 to 1.9.17p2-1ubuntu3.3, which fixes
  CVE-2026-150135 (NULL pointer dereference in `sudo_logsrvd` after
  `AlertMessage`, from `closure->evlog` in `store_alert_local()`) and
  CVE-2026-149763 (NULL pointer dereference in `sudo_logsrvd` on log restart
  with `log_exit` enabled). Node 22.22.1, npm 9.2.0, `gh` 2.107.0, git 2.53.0,
  `rg` 15.1.0, `jq --version` 1.8.1, python3 3.14.4, Ubuntu 26.04.1, the
  `agent` user with uid 1000, and the npm prefix `/usr/local/share/npm-global`
  report the same as the previous pin. No path is added or removed: the sorted
  file list has the same 66,650 entries and the same checksum. Inside those
  paths, `/etc/ssl/certs/java/cacerts` is regenerated on 2026-12-15 and holds
  the same 112 certificates. The rest is build residue: `/etc/hostname`,
  `/etc/hosts`, the apt lists, and the apt, dpkg, and alternatives logs. The
  `org.opencontainers.image.created` label still carries the 2026-11-23 Ubuntu
  base build.
- Pi stays at 1.10.0, and the kit's capabilities, network policy, credentials,
  arguments, and session verbs are unchanged.

## 1.10.0

- Move the base image pin from the 2026-12-11 index digest to the 2026-12-14
  index digest. This is a nightly rebuild of the same base recipe with security
  updates. Fourteen of the 618 installed packages change version. The GNU C
  Compiler 16 runtime moves from 16-20260322-1ubuntu1 to 16-20260322-1ubuntu1.1
  in thirteen packages: `gcc-16-base`, `libasan8`, `libatomic1`, `libcc1-0`,
  `libgcc-s1`, `libgomp1`, `libhwasan0`, `libitm1`, `liblsan0`,
  `libquadmath0`, `libstdc++6`, `libtsan2`, and `libubsan1`. That update fixes
  CVE-2026-102010, a use-after-free in the pbds binary heap (upstream PR127656).
  `gh` moves from 2.106.1 to 2.107.0: `gh repo create`,
  `gh extension create`, and `gh pr create` accept `--hash-algorithm`
  for SHA-256 repositories, `gh pr review` accepts `--attach` for images and
  videos, and `gh auth` checks credential storage before refreshing a token.
  Node 22.22.1, npm 9.2.0, git 2.53.0, `rg` 15.1.0, `jq --version` 1.8.1,
  python3 3.14.4, Ubuntu 26.04.1, the `agent` user with uid 1000, and the npm
  prefix `/usr/local/share/npm-global` report the same as the previous pin. No
  path is added or removed: the sorted file list has the same 66,649 entries and
  the same checksum. `/etc/ssl/certs/java/cacerts` holds the same 112
  certificates, regenerated on 2026-12-14. The rest is build residue:
  `/etc/hostname`, `/etc/hosts`, the apt lists, and the apt, dpkg, and
  alternatives logs. The `org.opencontainers.image.created` label still carries
  the 2026-11-23 Ubuntu base build.
- Move Pi from 1.9.1 to 1.10.0. Pi gains GPT-6.3 Astra on the `openai` and
  `openai-codex` providers, thinking levels read from a llama.cpp chat template,
  and faster regular-mode rendering of long transcripts: a frame of 50,000
  lines takes about 8 ms instead of 57 ms and holds about 40 MB less. Codemode
  scripts no longer wait for MCP servers they might reach, and a namespace whose
  tools are still coming is declared with `pi.registerPendingNamespace()`. That
  is a breaking change to the `codemode` tool's `reachesTools`, which now
  returns no tools for a pending namespace; the kit declares no codemode tools
  or extensions, so nothing in the kit is affected. The Pi to Radius intro no
  longer plays on startup. The kit's own configuration is unchanged: the
  `deepseek/deepseek-v4.1-flash-1017` default model and all seven thinking
  levels are still present, and Pi's `node >=22.19.0` engine requirement is met
  by the base image's Node 22.22.1.

## 1.9.0

- Move the base image pin from the 2026-12-10 index digest to the 2026-12-11
  index digest. This is a nightly rebuild of the same base recipe with security
  updates. Twelve packages change version in the 618 installed packages. The
  GNU Privacy Guard suite (`dirmngr`, `gnupg`, `gpg`, `gpg-agent`, `gpgconf`,
  `gpgsm`) moves from 2.4.8-4ubuntu3.1 to 2.4.8-4ubuntu3.2, which fixes
  `gpg --verify` exiting non-zero with "no valid OpenPGP data found" on armored
  signatures that have neither a CRC24 checksum nor base64 padding, although the
  signature verifies (LP: #2173093). `jq` and `libjq1` move from
  1.8.1-4ubuntu2.1 to 1.8.1-4ubuntu2.2, which fixes CVE-2025-9403 (reachable
  assertion on NaN in the expected value assertion), CVE-2026-40612
  (uncontrolled recursion in the containment check), CVE-2026-43894 (integer
  overflow on overlong numeric literals), CVE-2026-47770 (uncontrolled recursion
  in `jv_equal` and `jv_cmp`), and CVE-2026-54679 (integer overflow in the
  string append length bound). `patch` moves from 2.8-2build1 to
  2.8-2ubuntu0.26.04.1, which fixes CVE-2026-56288 (null pointer dereference on
  bad hunks in `src/pch.c`) and CVE-2026-56289 (infinite loop on null ranges in
  `src/patch.c`). `libldap-common` and `libldap2` move from
  2.6.10+dfsg-1ubuntu5 to 2.6.13+dfsg-0ubuntu0.26.04.1, an upstream jump that
  fixes a heap buffer overflow in `parse_whsp` (ITS#10430) and a possible null
  dereference in `ber_bvreplace_x` (ITS#10438), among other LDIF and slapd
  fixes. `docker-ce-cli` moves from 5:29.10.1-1 to 5:29.10.2-1: 29.10.2 enables
  hybrid post-quantum TLS key exchange by default in CLI connections, updates
  Go to 1.27.5, `golang.org/x/crypto` to 0.59.0 (CVE-2024-7594),
  `golang.org/x/net` to 0.64.0 (CVE-2026-97044, CVE-2026-97047), and gRPC to
  1.85.1, and fixes Windows junction handling (CVE-2026-115540). Node 22.22.1,
  npm 9.2.0, `gh` 2.106.1, git 2.53.0, `rg` 15.1.0, `jq --version` 1.8.1,
  python3 3.14.4, Ubuntu 26.04.1, the `agent` user with uid 1000, and the npm
  prefix `/usr/local/share/npm-global` report the same as the previous pin. No
  path is added or removed: the sorted file list has the same 66,649 entries and
  the same checksum. `ca-certificates.crt` and `/etc/ssl/openssl.cnf` are
  byte-identical, and the Java keystore in `/etc/ssl/certs/java/cacerts` holds
  the same 112 certificates. The rest is build residue: the apt lists, the apt,
  dpkg, and alternatives logs, `ldconfig`'s `aux-cache`, `/etc/hostname`,
  `/etc/hosts`, and the last-change day on the `agent` line in `/etc/shadow`
  (20797 to 20798). The `org.opencontainers.image.created` label still carries
  the 2026-11-23 Ubuntu base build.
- Move Pi from 1.9.0 to 1.9.1, the current npm release, published 2026-12-10.
  1.9.1 ships Radius memberships, which extend Pi with an inference gateway. It
  changes the system prompt to name the model in a `model` section that follows
  model switches, because Qwen4 35B A3B skipped reasoning on about half its
  agent turns without it, and it makes Radius default to
  `deepseek-v4.1-flash`, retiring the `balanced` virtual model. It fixes the
  exported session header (`/export`, `/share`, `--export`) counting only
  assistant replies rather than the same token and cost usage as `/session`,
  slow resizes and redraws of long transcripts, `pi update` reverting a Bun
  launcher to Node, pi hanging on exit, `/reload`, or MCP server disable when a
  stdio launcher left a process holding its output open, and MCP servers and
  their children outliving pi on Windows. The release has no breaking changes.
  Its Node engine floor is 22.19.0, which the base image's 22.22.1 satisfies.
  The settings keys the install hook writes (`defaultProvider`, `defaultModel`,
  `defaultThinkingLevel`, `theme`), the `mcp.json` shape it seeds, and the `-p`,
  `--continue`, `--session`, and `--resume` verbs are unchanged, so the kit's
  capabilities, network policy, secrets, arguments, and session verbs stay as
  they are. Radius is not part of the kit's OpenRouter path and the kit's
  network policy gains no Radius hosts for it: a sandbox that uses it must allow
  those hosts in the host policy.
- The kit version is now 1.9.0: the minor bump covers a Pi release and a base
  digest move, with no capability change.
- Publish 1.9.0 to Docker Hub from the tag workflow, so the published image, its
  keyless signature, and the recorded digest match this source.

## 1.8.0

- Move the base image pin from the 2026-12-08 index digest to the 2026-12-10
  index digest. This is a nightly rebuild of the same base recipe. Six packages
  change version. `libc-bin`, `libc-dev-bin`, `libc-gconv-modules-extra`,
  `libc6`, and `libc6-dev` move from glibc 2.43-2ubuntu2.7 to 2.43-2ubuntu2.8,
  which fixes CVE-2026-100290 (double free in `regcomp` and `regexec` after an
  allocation failure), CVE-2026-115819 (a one-byte overflow from the double null
  terminator in wide `scanf` `%s` and `%[` conversion), CVE-2026-121758
  (ISO-2022-CN-EXT decoder reading past its input), CVE-2026-124024 (IBM1390
  and IBM1399 encoders reading past their input bounds), CVE-2026-126765
  (double free in `glob` after an allocation failure), and CVE-2026-136270
  (privilege escalation in AT_SECURE programs that set `OUTPUT_CHARSET`). The
  same build fixes a segfault in the 8-bit generic iconv modules such as
  IBM1047 on s390x (LP: #2176181). `libpopt0` moves from 1.19+dfsg-2build1 to
  1.19+dfsg-2ubuntu0.26.04.1, which fixes CVE-2026-18739 (off-by-one in
  `poptStuffArgs` that overflows the option stack when args are stuffed
  repeatedly), CVE-2026-18743 (bad `realloc` logic in
  `poptConfigFileToString` that overflows the heap buffer), and CVE-2026-18839
  (integer underflow in help default values and indent length). These six
  packages are the only version changes in the 618 installed packages. Node
  22.22.1, npm 9.2.0, `gh` 2.106.1, git 2.53.0, `rg` 15.1.0, jq 1.8.1,
  python3 3.14.4, Ubuntu 26.04.1, the `agent` user with uid 1000, and the npm
  prefix `/usr/local/share/npm-global` report the same as the previous pin. No
  path is added or removed: the sorted file list has the same 66,652 entries and
  the same checksum. `ca-certificates.crt` and `/etc/ssl/openssl.cnf` are
  byte-identical, and the Java keystore in `/etc/ssl/certs/java/cacerts` holds
  the same 112 certificates. The rest is build residue: the apt lists, the apt,
  dpkg, and alternatives logs, `ldconfig`'s `aux-cache`, `/etc/hostname`,
  `/etc/hosts`, and the last-change day on the `agent` line in `/etc/shadow`
  (20795 to 20797). The `org.opencontainers.image.created` label still carries
  the 2026-11-23 Ubuntu base build.
- Move Pi from 1.8.0 to 1.9.0, the current npm release, published 2026-12-09.
  1.9.0 adds Google AI Ultra plan sign-in (`/login google-ai-ultra`), a codemode
  `api()` lookup with a shorter `codemode` description, and ranked and labelled
  models in `/model` and `--list-models`. It fixes codemode
  `searchTools(query, { namespace })` ranking, requests failing on an MCP tool
  parameter name that providers reject, the MCP OAuth callback server throwing
  on a target that is not a URL, stdio MCP wrapper processes outliving their
  server, llama.cpp models missing when the server is set only through
  `LLAMA_BASE_URL`, and an invalid `keybindings.json` being ignored without a
  message. `codemode.inlineBudget` now defaults to 0 (was 3000), so with the
  codemode tool active a script's tool declarations are no longer inlined in
  the prompt. The release has no breaking changes. Its Node engine floor is
  22.19.0, which the base image's 22.22.1 satisfies. The settings keys the
  install hook writes (`defaultProvider`, `defaultModel`,
  `defaultThinkingLevel`, `theme`), the `mcp.json` shape it seeds, and the
  `-p`, `--continue`, `--session`, and `--resume` verbs are unchanged, so the
  kit's capabilities, network policy, secrets, arguments, and session verbs stay
  as they are. Google AI Ultra sign-in is not part of the kit's OpenRouter path
  and the kit's network policy gains no Google hosts for it: a sandbox that uses
  it must allow those hosts in the host policy.
- The kit version is now 1.8.0: the minor bump covers a Pi release and a base
  digest move, with no capability change.
- Publish 1.8.0 to Docker Hub from the tag workflow, so the published image, its
  keyless signature, and the recorded digest match this source.

## 1.7.2

- Move the base image pin from the 2026-12-07 index digest to the 2026-12-08
  index digest. This is a nightly rebuild of the same base recipe with security
  updates. `libexpat1` 2.7.4-1ubuntu0.4 to 2.7.4-1ubuntu0.5 fixes CVE-2026-141595
  (denial of service from valueless default attribute declarations, where every
  tag scanned the declaration list) and CVE-2026-141596 (parser state confusion
  when a document suspends inside an entity-based CDATA section), both in
  `expat/lib/xmlparse.c`. `libicu78` 78.2-2ubuntu1 to 78.2-2ubuntu1.1 fixes a
  heap buffer overflow in `genrb`, where `bundle_addKeyBytes()` did not grow the
  key buffer for a long key; that is a build-time tool, and no CVE number is
  assigned. These two packages are the only version changes in the 618
  installed packages. `git --version` still reports 2.53.0, `jq --version` still
  reports 1.8.1, and Node 22.22.1, npm 9.2.0, `gh` 2.106.1, `rg` 15.1.0,
  python3 3.14.4, Ubuntu 26.04.1, and the `agent` user with uid 1000 report the
  same versions as the previous pin, because both moves are package revisions.
  No path is added or removed: the sorted file list has the same 57,067 entries
  and the same checksum. `ca-certificates.crt` and `/etc/ssl/openssl.cnf` are
  byte-identical, and the 112 certificates in `/etc/ssl/certs/java/cacerts` are
  identical by count, so the keystore differs only in entry timestamps. The rest
  is build residue: the apt lists, the apt, dpkg, and alternatives logs,
  `ldconfig`'s `aux-cache`, `/etc/hostname`, `/etc/hosts`, and the last-change
  day on the `agent` line in `/etc/shadow` (20794 to 20795). The
  `org.opencontainers.image.created` label still carries the 2026-11-23 Ubuntu
  base build.
- Pi stays at 1.8.0, which is the current npm release. The capabilities,
  network policy, secrets, arguments, and session verbs are unchanged.
- The kit version is now 1.7.2: the patch bump covers a digest-only move, with
  no Pi release and no capability change.
- Publish 1.7.2 to Docker Hub from the tag workflow, so the published image, its
  keyless signature, and the recorded digest match this source.

## 1.7.1

- Move the base image pin from the 2026-12-04 index digest to the 2026-12-07
  index digest. This is a nightly rebuild of the same base recipe. One package
  moves: `linux-libc-dev` 7.0.0-44.44 to 7.0.0-48.48, which carries kernel UAPI
  headers and no runtime code. Its changelog adds 7.0.0-46.46, with
  CVE-2026-99312 (a KVM guest can reset the MMU context when emulating INIT,
  and a triple fault when L1 clears `EFER.SVME`), and 7.0.0-48.48, with the
  SAUCE fixes for x86 FPU state restore and XFD MSR updates at the KVM
  boundary, arm64 `vgic-its` preemption and PINTID bounds, an x86 MMU TLB flush
  when a huge SPTE splits, and `mm/filemap` stopping fault-around when the walk
  steps back. `usr/include/linux/iommufd.h` changes one comment block and no
  declaration, and no path is added or removed across the 66,649 entries in
  the image. Headers are not loaded at runtime, so the sandbox is unaffected:
  the other 617 packages report the same version as the previous pin, as do
  Node 22.22.1, npm 9.2.0, `gh` 2.106.1, git 2.53.0, `rg` 15.1.0, jq 1.8.1,
  python3 3.14.4, Ubuntu 26.04.1, and the `agent` user with uid 1000.
  `ca-certificates.crt` and `/etc/ssl/openssl.cnf` are byte-identical, and the
  112 certificates in `/etc/ssl/certs/java/cacerts` are identical by
  fingerprint, so the keystore differs only in entry timestamps. The rest is
  build residue: the apt lists, the apt, dpkg, and alternatives logs,
  `ldconfig`'s `aux-cache`, `/etc/hostname`, `/etc/hosts`, and the last-change
  day on the `agent` line in `/etc/shadow`. The
  `org.opencontainers.image.created` label still carries the 2026-11-23 Ubuntu
  base build.
- Pi stays at 1.8.0, which is the current npm release. The capabilities,
  network policy, secrets, arguments, and session verbs are unchanged.
- The kit version is now 1.7.1: the patch bump covers a digest-only move, with
  no Pi release and no capability change.
- Publish 1.7.1 to Docker Hub from the tag workflow, so the published image, its
  keyless signature, and the recorded digest match this source.

## 1.7.0

- Move the base image pin from the 2026-12-03 index digest to the 2026-12-04
  index digest. This is a nightly rebuild of the same base recipe. `perl`,
  `perl-base`, `perl-modules-5.40`, and `libperl5.40` 5.40.1-7ubuntu0.4 to
  5.40.1-7ubuntu0.5 fix CVE-2026-48959 (CPU exhaustion in `IO::Uncompress::Unzip`
  `fastForward`), CVE-2026-48961 (a crash in the `zipdetails` command),
  CVE-2026-48962 (arbitrary code execution in `File::GlobMapper`), CVE-2026-7017
  (`HTTP::Tiny` leaking `Authorization`, `Cookie`, and `Proxy-Authorization` on
  cross-origin redirects), and CVE-2026-9538 (memory exhaustion in
  `Archive::Tar` entry size handling). `gh` 2.106.0 to 2.106.1 reports
  credential storage failures during token refresh instead of losing them,
  warns when an expiring token cannot be refreshed, and adds WordPress Studio
  support to `gh skill`. These five packages are the only version changes in the
  618 installed packages. `git --version` still reports 2.53.0, `jq --version`
  still reports 1.8.1, and `rg` 15.1.0, python3 3.14.4, `tzdata` 2026f, Node
  22.22.1, npm 9.2.0, and the agent user with uid 1000 report the same versions
  as the previous pin, as does Ubuntu 26.04.1. No path is added or removed across
  the 66,646 files in the image. `ca-certificates.crt` and
  `/etc/ssl/openssl.cnf` are byte-identical, `ca-certificates` is unchanged, and
  the 112 certificates in `/etc/ssl/certs/java/cacerts` are identical by
  fingerprint, so the keystore differs only in entry timestamps. The
  `org.opencontainers.image.created` label still carries the 2026-11-23 base
  build, and the rebuild adds its own apt log entry dated 2026-12-04 on top of
  the unchanged 2026-11-23 entries.
- Move Pi from 1.7.0 to 1.8.0. Pi speaks MCP `2026-07-28`, the stateless
  revision, so a sandbox can reach MCP servers that reject `initialize`, and
  `mcp.json` accepts a `$schema` key for editor completion. `/model` lists
  unloaded llama.cpp models from the Hugging Face cache, codemode image
  generation accepts OpenRouter image models served only on `POST /images`, and
  extensions can record usage with `pi.appendUsage()`. Two dependency moves in
  Pi carry security fixes: `cross-spawn` 7.1.2 for GHSA-ghv9-86vm-4v8m (command
  injection when spawning batch files through `cmd.exe` on Windows) and
  `minimatch` 11.0.9 for GHSA-cf2h-pxjq-68xw, GHSA-hqmv-qgp3-jx75, and
  GHSA-c859-jr93-m5j4 (slow compiling of long wildcard patterns, and memory
  growth from the pattern cache). The breaking changes are in the extension API
  and in the OpenRouter image API name, where `openrouter-images` for
  chat-completions models is now `openrouter-chat-images` and models saved by
  1.7.0 are migrated on load, so a session that uses the kit as documented is
  unaffected. Pi still needs Node 22.19.0 or later, and the base image provides
  22.22.1.
- The kit version is now 1.7.0: the minor bump covers a Pi release on top of the
  digest move. The capabilities, network policy, secrets, arguments, and session
  verbs are unchanged, and the MCP hook still writes the same `mcp.json` shape,
  which 1.8.0 reads: the smoke test reports the gateway connected with 5 tools.
- Publish 1.7.0 to Docker Hub from the tag workflow, so the published image, its
  keyless signature, and the recorded digest match this source.

## 1.6.3

- Move the base image pin from the 2026-12-02 index digest to the 2026-12-03
  index digest. This is a nightly rebuild of the same base recipe with security
  updates. `util-linux` 2.41.3-3ubuntu2.2 to 2.41.3-3ubuntu2.4, which carries
  `bsdextrautils`, `bsdutils`, `libblkid1`, `libmount1`, `libsmartcols1`,
  `libuuid1`, `login`, `mount`, and `util-linux`, fixes CVE-2026-76642 (mount
  skips post-mount hooks after a failed helper) and CVE-2026-78408 (privilege
  escalation through a leaked `cgroup.procs` descriptor in `nsenter`).
  `openssl` 3.5.5-1ubuntu3.7 to 3.5.5-1ubuntu3.8, which carries `libssl3t64`,
  `libssl-dev`, `openssl`, and `openssl-provider-legacy`, fixes CVE-2026-88823
  (authentication bypass on zero-length updates) and eight denial-of-service
  issues: CVE-2026-107493, CVE-2026-107494, CVE-2026-107496, CVE-2026-121482,
  CVE-2026-84786, CVE-2026-95691, CVE-2026-124709, and CVE-2026-95692.
  `libnghttp2-14` 1.68.0-2ubuntu0.2 to 1.68.0-2ubuntu0.3 corrects the
  CVE-2026-58055 patch, which stalled `nghttpx` CONNECT tunnels (LP: #2175561).
  These three source packages are the only version changes in the 618 installed
  packages. `git --version` still reports 2.53.0, `jq --version` still reports
  1.8.1, and `openssl version` still reports 3.5.5, because each move is a
  package revision. Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, `gh` 2.106.0, `rg`
  15.1.0, python3 3.14.4, `tzdata` 2026f, `docker-ce-cli` 29.10.1, and the agent
  user with uid 1000 report the same versions as the previous pin. The Ubuntu
  cloud build serial is unchanged at 20261123, so the base layers are the same
  and the package moves arrive through the build's own apt layer. The only
  other files that differ are the apt lists, the `dpkg` status, the apt, dpkg
  and alternatives logs, the file modification times the rebuild touches, and
  the java keystore entry timestamps; the 112 certificates in
  `/etc/ssl/certs/java/cacerts` are identical by fingerprint,
  `ca-certificates.crt` and `/etc/ssl/openssl.cnf` are byte-identical, and
  `ca-certificates` is unchanged at 20261130ubuntu0.26.04.1. No path is added
  or removed. Pi stays at 1.7.0, which is the current npm release.
- The kit version is now 1.6.3: the patch bump covers a digest-only move, and
  the arguments, capabilities, network policy, secrets, and session verbs are
  unchanged.
- Publish 1.6.3 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.6.2

- Move the base image pin to the 2026-11-23 index digest. This is a nightly
  rebuild of the same base recipe with security updates. `git` and `git-man`
  1:2.53.0-1ubuntu1.1 to 1:2.53.0-1ubuntu1.2 fix CVE-2024-52005 (ANSI escape
  sequence injection in sideband messages), CVE-2026-105437 (heap buffer
  overflow during large merges), and CVE-2026-111760 (code execution when
  cloning malicious repositories). `jq` and `libjq1` 1.8.1-4ubuntu2 to
  1.8.1-4ubuntu2.1 fix CVE-2026-41256, CVE-2026-41257, CVE-2026-43895,
  CVE-2026-43896, CVE-2026-44777, and CVE-2026-49839. These four packages are
  the only version changes in the 618 installed packages. `git --version` still
  reports 2.53.0 and `jq --version` still reports 1.8.1, because both moves are
  package revisions. Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, `gh` 2.106.0,
  `rg` 15.1.0, python3 3.14.4, `tzdata` 2026f, and the agent user with uid 1000
  report the same versions as the previous pin. The only other files that
  differ are the apt lists and logs, `dpkg` status, the image build serial
  (20261105.1 to 20261123), and the java keystore entry timestamps;
  `ca-certificates` is unchanged and `ca-certificates.crt` is byte-identical.
  Pi stays at 1.7.0, which is the current npm release.
- The kit version is now 1.6.2: the patch bump covers a digest-only move, and
  the arguments, capabilities, network policy, secrets, and session verbs are
  unchanged.
- Publish 1.6.2 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.6.1

- Move the base image pin to the 2026-12-01 index digest. This is a nightly
  rebuild of the same base recipe. `rsync` 3.4.1+ds1-7ubuntu0.3 to
  3.5.2+ds1-2ubuntu0.26.04.1, `ca-certificates` 20260816ubuntu0.26.04.2 to
  20261130ubuntu0.26.04.1, `libexpat1` 2.7.4-1ubuntu0.3 to 2.7.4-1ubuntu0.4,
  `libsqlite3-0` 3.46.1-9ubuntu0.4 to 3.46.1-9ubuntu0.5, and the `libsasl2` pair
  (`libsasl2-2`, `libsasl2-modules-db`) 2.1.28+dfsg1-9ubuntu3 to
  2.1.28+dfsg1-9ubuntu3.1 are the only changes in the 618 installed packages.
  Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, `gh` 2.106.0, git 2.53.0, `rg`
  15.1.0, `jq` 1.8.1, python3 3.14.4, `tzdata` 2026f, `docker-ce-cli` 29.10.1,
  and the agent user with uid 1000 report the same versions as the previous pin.
  Pi stays at 1.7.0, which is the current npm release.
- The kit version is now 1.6.1: the patch bump covers a digest-only move, and
  the arguments, capabilities, network policy, secrets, and session verbs are
  unchanged.
- Publish 1.6.1 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.6.0

- Move Pi from 1.6.1 to 1.7.0. The release removes install telemetry: the
  `/api/report-install` call, the `enableInstallTelemetry` setting, and
  `PI_TELEMETRY` are gone, so the image no longer sets that variable. The kit
  sets only `defaultProvider`, `defaultModel`, `defaultThinkingLevel`, and
  `theme`, none of which changed, and its default model
  `deepseek/deepseek-v4.1-flash-1017` is still in the catalog. The release also
  adds terminal session resume over OSC 7577, image generation in codemode,
  `--agent-dir` as the command-line form of `PI_CODING_AGENT_DIR`, and GitHub
  Copilot prompt-cache retention across thinking-level and tool changes. The
  session verbs the descriptor declares (`-p`, `--continue`, `--session`,
  `--resume`) are unchanged.
- Move the base image pin to the 2026-11-30 index digest. `docker-compose-plugin`
  5.8.0-1ubuntu.26.04 to 5.8.1-1ubuntu.26.04 is the only change in the 618
  installed packages. Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, `gh` 2.106.0, git
  2.53.0, `rg` 15.1.0, `jq` 1.8.1, python3 3.14.4, `tzdata` 2026f, and the
  agent user with uid 1000 report the same versions as the previous pin. Pi
  1.7.0 needs Node 22.19.0 or later, which this image meets.
- The kit version is now 1.6.0: the minor bump covers the Pi release. The
  arguments, capabilities, network policy, secrets, and session verbs are
  unchanged.
- Publish 1.6.0 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.5.1

- Move the base image pin to the 2026-11-27 index digest. This is a nightly
  rebuild of the same base recipe. `binutils` 2.46-3ubuntu2 to 2.46-3ubuntu2.1
  across the eight packages that carry it (`binutils`, `binutils-common`,
  `binutils-x86-64-linux-gnu`, `libbinutils`, `libctf-nobfd0`, `libctf0`,
  `libgprofng0`, `libsframe3`) are the only changes in the 618 installed
  packages. Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, `gh` 2.106.0, git 2.53.0,
  `rg` 15.1.0, `jq` 1.8.1, python3 3.14.4, `tzdata` 2026f, `docker-ce-cli`
  29.10.1, `libsqlite3-0` 3.46.1-9ubuntu0.4, and the agent user with uid 1000
  report the same versions as the previous pin. Pi stays at 1.6.1, which is the
  current npm release.
- The kit version is now 1.5.1: the patch bump covers a digest-only move, and
  the arguments, capabilities, network policy, and session verbs are unchanged.
- Publish 1.5.1 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.5.0

- Move Pi from 1.6.0 to 1.6.1. The release replaces the `showCacheMissNotices`
  setting with `notices.cacheMisses`, `notices.cacheWarming`,
  `notices.compactionCosts`, and `notices.reasoningDrops`; an existing
  `showCacheMissNotices` value migrates to all four on read, and the
  `SettingsManager.getShowCacheMissNotices()` and `setShowCacheMissNotices()`
  API is removed. This kit sets only `defaultProvider`, `defaultModel`,
  `defaultThinkingLevel`, and `theme`, so no descriptor change is needed. The
  release also adds decision models to codemode, `blockedKind` on extension
  dialogs, `full_output_error` on the bash tool, and retries or fixes for
  Cloudflare 525, Anthropic `api_error`, OpenRouter empty responses, and Gemini
  3+ providers, and it changes the default Mistral model to
  `mistral-medium-latest` because Mistral retired Devstral.
- Move the base image pin to the 2026-11-25 index digest. `gh` 2.105.0 to
  2.106.0, the krb5 libraries 1.22.1-2ubuntu4.1 to 4.3, and `libexpat1`
  2.7.4-1ubuntu0.2 to 0.3 are the only changes in the 618 installed packages.
  Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, git 2.53.0, `rg` 15.1.0, `jq` 1.8.1,
  python3 3.14.4, `tzdata` 2026f, `docker-ce-cli` 29.10.1, `libsqlite3-0`
  3.46.1-9ubuntu0.4, and the agent user with uid 1000 report the same versions
  as the previous pin.
- The kit version is now 1.5.0: the minor bump covers the Pi release, and the
  arguments, capabilities, network policy, and session verbs are unchanged.
- Publish 1.5.0 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.4.6

- Move the base image pin to the 2026-11-25 index digest. This is a nightly
  rebuild of the same base recipe. `docker-ce-cli` 29.10.0 to 29.10.1 and
  `libsqlite3-0` 3.46.1-9ubuntu0.3 to 3.46.1-9ubuntu0.4 are the only package
  changes. Ubuntu 26.04.1, Node 22.22.1, npm 9.2.0, `gh` 2.105.0, git 2.53.0,
  `rg` 15.1.0, `jq` 1.8.1, python3 3.14.4, `tzdata` 2026f, and the agent user
  with uid 1000 report the same versions as the previous pin. Pi stays at
  1.6.0, which is the current npm release.
- Publish 1.4.6 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.4.5

- Move the base image pin to the 2026-11-24 index digest. This is a nightly
  rebuild of the same base recipe, and `tzdata` 2026e to 2026f is the only
  package that changed. `gh` 2.105.0, Ubuntu 26.04, Node 22.22.1, npm 9.2.0,
  git 2.53.0, `rg` 15.1.0, `jq` 1.8.1, python3 3.14.4, and the agent user with
  uid 1000 report the same versions as the previous pin. Pi stays at 1.6.0,
  which is the current npm release.
- Publish 1.4.5 to Docker Hub from the tag workflow, so the published image,
  its keyless signature, and the recorded digest match this source.

## 1.4.4

- Retry the signature check for up to five minutes. Docker Hub's referrers
  index lags the signature push, so an immediate read reports an unsigned
  image for a signature that is already stored. The CI failure on the 1.4.2 and
  1.4.3 tags was that lag, not a missing signature; both verify from outside CI
  against the workflow identity for their tag.
- Docs: record the published tag and digest for each version on Docker Hub, use
  the current digest in the verify and run examples, and state the referrers lag
  that the workflow retries through.

## 1.4.3

- Sign after an `sbx login` session, the credential source `sbx kit sign`
  prefers, and keep the published-digest check as a job gate. The gate failed on
  the 1.4.2 and 1.4.3 tags although both signatures were attached, because
  Docker Hub's referrers index lags the push. Both images verify from outside
  CI; 1.4.4 makes the gate wait for the index.

## 1.4.2

- Publish the image to Docker Hub from CI. `.github/workflows/publish.yml` runs
  on a `v<version>` tag, builds both architectures, pushes `<version>`, signs
  it keyless with the workflow's own OIDC identity, and verifies the signature
  before the job succeeds. The registry needs `DOCKERHUB_USERNAME` and
  `DOCKERHUB_TOKEN` secrets; signing needs none, so no long-lived key is stored.
- Docs: replace the manual publish procedure with the workflow and its dispatch
  form for a republish, and document the signer identity, which is the workflow
  file at the tag ref. 1.4.0 predates the workflow and is signed by the
  maintainer's GitHub login, which the README now records.

## 1.4.1

- Move the base image pin to the 2026-11-21 index digest. This is a nightly
  rebuild of the same base recipe: `gh` 2.105.0, Ubuntu 26.04, Node 22.22.1,
  git, `rg`, `jq`, python3, and the agent user report the same versions as the
  previous pin. Pi stays at 1.6.0, which is the current npm release.
- Docs: make the published image optional. Document the three kit sources with
  their requirements: local directory, Git tag, and published image. A Git
  source needs its publisher in `kit.allowedSources`, which defaults to
  `docker.io/` and `dhi.io/`.
- Docs: name the Docker Hub namespace in the publish section and replace the
  placeholder verify identity with the GitHub signer identity and issuer the
  image is signed with. The previous example used a Google issuer, which fails
  verification.
- Record the 1.4.0 Docker Hub publication: a signed multi-arch image, keyless
  signature attached as an OCI referrer. 1.4.1 ships from GitHub only, so the
  published image stays at 1.4.0.

## 1.4.0

- Move Pi to 1.6.0. The base image digest is unchanged. Upstream adds the
  GPT-6.2 Astra and GPT-6.2 Sol models and makes Sol the default on the
  `openai`, `azure`, and `openai-codex` providers, adds `deepseek-v4.1-flash`
  and `deepseek-v4.1-flash-1017` to the Qwen Token Plan providers, updates
  `undici` to 8.12.4 for six security advisories, and makes extension
  `render()` return `readonly string[]`. The kit's OpenRouter default model is
  unchanged, and the kit uses no extensions, so no configuration changes are
  needed.

## 1.3.4

- Move the base image pin to the 2026-11-20 index digest. This is a nightly
  rebuild of the same base recipe: `gh` 2.105.0, Ubuntu 26.04, Node 22.22.1,
  git, `rg`, `jq`, python3, and the agent user report the same versions as the
  previous pin. Pi stays at 1.5.2, which is the current npm release.

## 1.3.3

- Move the base image pin to the 2026-11-19 index digest. This is a nightly
  rebuild of the same base recipe: `gh` 2.105.0, Ubuntu 26.04, Node 22.22.1,
  git, `rg`, `jq`, python3, and the agent user report the same versions as the
  previous pin. Pi stays at 1.5.2, which is the current npm release.

## 1.3.2

- Move the base image pin to the 2026-11-18 index digest. The base now carries
  `gh` 2.105.0. Ubuntu 26.04, Node 22.22.1, the other base tools, and the agent
  user are unchanged.

## 1.3.1

- Move the base image pin to the 2026-11-17 index digest. The base now carries
  `gh` 2.104.0. Ubuntu 26.04, Node 22.22.1, the other base tools, and the agent
  user are unchanged.

## 1.3.0

- Install `fd` in the image, so Pi's find tool does not download a release
  binary that the egress policy blocks.
- Allow `registry.npmjs.org`, so `pi install`, `pi update`, and startup package
  fetches work, and allow `release-assets.githubusercontent.com`, where GitHub
  release downloads redirect.
- Merge the `model` and `thinking` arguments into `settings.json` at create
  instead of rewriting the file, so packages and other settings survive a
  re-create with a retained volume.
- Install Pi as `agent`, so `pi update --self` can replace the package tree.
- Bind prompts after `--` in the declared session verbs, so a prompt that starts
  with a dash is not read as an option.
- Fail the build when the installed Pi does not report the pinned version.
- CI: pin the kit schema to a release commit, check that the descriptor and the
  Dockerfile agree on the Pi version, build both architectures, and take
  Dependabot updates.
- Docs: correct the egress model, the model override examples, and the smoke
  test paths.

## 1.2.0

- Expose the host's shared skills store to Pi at `/home/agent/.agents/skills`
  via `agent-skills@1`, read-only and optional.

## 1.1.0

- Seed Pi's MCP config with the sandbox MCP gateway via a lifecycle install
  hook, so registered servers are available without manual configuration. The
  hook creates the agent directory when absent, so first-run on a fresh volume
  works.

## 1.0.0

First public release.

- Pi 1.5.2 in a Docker Sandboxes v3 workload kit.
- Proxy-managed OpenRouter and GitHub credentials.
- GitHub over HTTPS and SSH (forwarded host agent).
- Persistent `/home/agent/.pi` volume.
- Inline global instructions via `agent-context@2`.
- Headless `pi-headless` wrapper.
- CI: schema validation, linting, OCI build. Manual smoke workflow.
