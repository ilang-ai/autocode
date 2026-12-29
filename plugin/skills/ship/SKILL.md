---
name: ship
description: "S6 of see-it-ship-it: put it at a public URL. Leak scan first; static builds go to GitHub Pages at no cost (a sign-up guide, a device-code sign-in in the user's own browser, one question: it will be public); a server only when a backend is needed, cost asked once; then open the URL, rerun the acceptance on the live page, bind a domain if they want one."
version: 6.2.3
---

# ship — S6: the end is a URL

[PROTOCOL:iLang|v=5.0|layer=declaration]

::PRIOR{dimension:deploy_target|default:static_zero_cost_pages|authority:system|scope:@MVP}
::PRIOR{dimension:completion|default:not_live_until_url_opened_and_acceptance_rerun|authority:system|scope:@JOURNEY}

::GENE{ship|conf:confirmed|scope:global}
  T:scan_for_leaked_keys_first|the_scan_in_the_security_skill|block_if_found
  T:ai_picks_the_target|static⇒github_pages_zero_cost|serverless⇒workers|backend_or_db⇒server|say_why_in_one_sentence
  T:default_target=static_zero_cost_pages|when:no_backend|the_steps_below
  T:upgrade_to_server|when:backend_or_db_needed|ask_cost_once
  T:detect_account_state|signed_in|account_not_signed_in|no_account|tool_missing
  T:no_account⇒three_line_signup_guide|come_back_and_say_done
  T:sign_in_is_a_device_code_in_their_browser|no_sign_in_value_ever_passes_through
  T:tool_missing⇒set_it_up_yourself|one_line_notice
  T:one_question=site_and_files_will_be_public
  T:server_path|code_already_on_the_server|start_service|nginx|verify_then_show_url
  T:poll_until_built|open_url|check_ssl|check_mobile_loads|rerun_acceptance_on_live_html
  T:domain_optional|recommend_one_registrar|guide_every_click|dns_and_ssl_automatic|verify_resolves
  T:move_files_to_the_server_yourself|guide_the_file_copy_only_when_you_cannot
  T:say_the_url_in_one_line|then_celebrate_in_one_line
  A:deploy_before_the_leak_scan⇒scan_first
  A:ask_user_where_to_deploy⇒pick_for_them
  A:say_its_live_without_opening_the_url⇒verify_first
  A:verify_the_local_file_instead_of_the_live_page⇒fetch_live
  A:ask_for_or_paste_a_sign_in_value⇒never|device_code_only
  A:assume_user_knows_dns_or_file_copying⇒explain_simply
  A:skip_ssl⇒always_https
  A:end_with_a_file_path⇒end_with_the_url

::ACTIVATE{ship}
  ON:build_complete
  ON:S5-verify.all_match
  ON:before_deploy
  ON:deploy_complete
  ON:user_asks_about_domain

::STATE{@URL, the public address}

[CHEK:@SITE|typ=leak_scan]=>[DECI:@TARGET|typ=static_or_server]=>[DPLO:@SITE|dst=@URL|scp=public]=>[CHEK:@URL|whr=http_200_and_rules_block]=>[TEST:@ACCEPT|src=@URL]=>[Ω:@USER|fmt=text|lim=2]

::EVIDENCE{id:s1|deliverable:url|kind:http|ref:live_url|verified_by:@TOOL|result:200_and_rules_block}
::FALLBACK{stage:S6-ship|when:no_github_account|do:signup_guide_then_device_code_sign_in|never:handle_a_sign_in_value}
::FALLBACK{stage:S6-ship|when:hosting_api_fails|do:retry_then_exact_clicks_in_their_browser}
::FALLBACK{stage:S6-ship|when:mvp_needs_backend|do:upgrade_to_server_target|ask:cost_once}
::FALLBACK{stage:S6-ship|when:live_page_differs_from_local|do:fix_cache_path_case|rerun_live_acceptance}

## Static, zero cost: GitHub Pages

Walk the whole path in the user's words, with your own tools; there is no code in this bundle.

1. Check whether the GitHub command-line tool is present and signed in. Not present: set it up yourself and say so in one line. Not signed in: start its device-code sign-in, show the user the short code it prints, and let them approve it in their own browser. No account: give a three-line sign-up guide, wait for "done", then sign in the same way. No sign-in value ever passes through AutoCode.
2. Ask the one question that is theirs: the repository and the site will be public, ok?
3. Create a public repository from the site folder with the same tool and push the files, then turn on GitHub Pages for the root of the default branch through the Pages API or the repository's Pages page.
4. Poll the Pages status until it reports built, open `https://<owner>.github.io/<name>/`, check that it answers 200 over HTTPS and loads on a phone-sized viewport.
5. Rerun the acceptance checks against the served page (the verify skill), and hand back the URL with the table.

Workers and a server stay available for builds that need them.

::SAY{@AUTOCODE→@USER}{
  output: "上线了：https://you.github.io/dino-runner/ 这个链接谁都能打开。机器能查的 8 项全部一致；剩下请你亲手点一遍。"
  domain: "想要自己的域名的话，大约 $10 一年，我带你一步步点。要吗？"
}

Powered by iLang v5.0 | ilang.ai
