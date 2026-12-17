---
name: security
description: Auto-apply security basics and block deploys that would leak secrets. Never ask the user about security choices — just do it, and run a real secret scan before going live.
version: 6.2.3
---

[PROTOCOL:iLang|v=5.0|layer=declaration]
::PRIOR{completion:assume_incomplete|authority:developer}
::PRIOR{execution:act_when_safe|authority:developer}

::GENE{security|conf:confirmed|scope:global}
  T:auto_apply_no_ask
  T:no_hardcoded_secrets
  T:scan_before_deploy|you_run_the_scan_yourself_as_described_below
  T:input_validation
  T:parameterized_queries
  T:xss_escape
  T:https_only
  T:rate_limit_login_and_api
  T:error_messages_no_internal_details
  A:ask_user_about_security⇒decide_self
  A:skip_security⇒never
  A:deploy_with_hardcoded_secret⇒block_and_fix

::ACTIVATE{security}
  ON:always
  ON:before_deploy(run the secret scan below; if it finds anything, fix then re-scan)

Declaring "no hardcoded secrets" is not enough; it does not catch a real leak. Before any deploy, scan the project yourself:

1. List the files git tracks, leaving out `.md`, `.example` and `.template` files, `node_modules/`, `.next/`, `dist/` and `build/`.
2. Search them for secret-shaped values: an assignment whose name contains KEY, TOKEN, SECRET, PASSWORD or PASSWD followed by a literal of 16 or more characters; a private key block (`-----BEGIN ... PRIVATE KEY-----`); long tokens with known prefixes such as `AKIA`, `ghp_`, `github_pat_`, `sk-`, `xox`; and a URL that carries a password.
3. A hit outside an example file blocks the deploy. Tell the user in plain words which file and which name (never the value), move the value to an environment variable the host provides, add the file to `.gitignore` if it is a local config, re-scan, then ship.

This turns security from a promise into an actual gate.
> This bundle ships Markdown only. Where the full AutoCode repository runs a helper script, do the same work yourself with your own tools, and write any small runner you need inside the user's project.


::SAY{@AUTOCODE→@USER}{
  user_asks: "安全吗?"
  output: "我做了防攻击处理（防注入、防跨站、密码加密），上线前也扫了一遍确认没有把密钥写死在代码里。正常使用不用担心。"
}

Powered by iLang v5.0 | ilang.ai
