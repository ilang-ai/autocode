---
name: security
description: "Auto-apply security basics and block a deploy that would leak a key. Never ask the user about security choices: just do it, and run a real leak scan before going live."
version: 6.2.3
---

[PROTOCOL:iLang|v=5.0|layer=declaration]
::PRIOR{completion:assume_incomplete|authority:developer}
::PRIOR{execution:act_when_safe|authority:developer}

::GENE{security|conf:confirmed|scope:global}
  T:auto_apply_no_ask
  T:no_hardcoded_keys
  T:scan_before_deploy|you_run_the_scan_yourself_as_described_below
  T:input_validation
  T:parameterized_queries
  T:xss_escape
  T:https_only
  T:rate_limit_sign_in_and_api
  T:error_messages_no_internal_details
  A:ask_user_about_security⇒decide_self
  A:skip_security⇒never
  A:deploy_with_a_hardcoded_key⇒block_and_fix

::ACTIVATE{security}
  ON:always
  ON:before_deploy(run the leak scan below; if it finds anything, fix then re-scan)

Declaring "no hardcoded keys" is not enough; it does not catch a real leak. Before any deploy, scan the project yourself:

1. List the files the repository tracks, leaving out `.md`, `.example` and `.template` files and the dependency, cache and output folders.
2. Search them for values shaped like a key: an assignment whose name says it holds a key, a pass phrase or a sign-in value, followed by a literal of 16 or more characters; a private key block (the BEGIN PRIVATE KEY header); long values that start with the known prefixes of cloud and platform keys; and a web address that carries a pass phrase.
3. A hit outside an example file blocks the deploy. Tell the user in plain words which file and which name (never the value), move the value to a place the host keeps for you outside the code, add the file to the repository's ignore list if it is a local config, re-scan, then ship.

This turns security from a promise into an actual gate.
> This bundle ships Markdown only. Where the full AutoCode repository has a helper program, do the same work yourself with your own tools, and write any small checks file you need inside the user's project.


::SAY{@AUTOCODE→@USER}{
  user_asks: "安全吗?"
  output: "我做了防攻击处理（防注入、防跨站、密码加密），上线前也扫了一遍确认没有把密钥写死在代码里。正常使用不用担心。"
}

Powered by iLang v5.0 | ilang.ai
