---
slug: "connect-plugins-with-claude-account"
title: "Claude 계정으로 사용자가 플러그인에 가입하고 연결하게 하세요"
nav: "Claude로 로그인(Sign in with Claude) 플러그인 지원(베타) · 지원 플러그인에 Claude 계정으로 가입·로그인, 개발자는 플러그인 MCP 서버에서 Claude를 로그인 옵션으로 추가(신규 사용자 확보·가입 이탈 감소, 기존 계정 연결), 자체 앱·웹사이트 로그인 페이지에도 추가 가능·Claude Platform 결제 연결, Team·Enterprise 자동 연결(auto-connect)과 함께 동작, 지원 플러그인 22곳(Airtable·Apollo·Clerk·Consensus·Descript·Evernote·Harvest·HyperFrames·Lucid·monday.com·Netlify·Runway·Sentry·Supabase·Supermetrics·Vercel·vidIQ·Webflow·Wix·WordPress.com·Zapier·Zoho, HubSpot·Plaud 곧), Free·Pro·Max·Ultra·Team 베타, 계정 생성·로그인 전용(크레딧·플랜 사용량 미포함), Claude Console에서 OAuth 앱 생성"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-16"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 3417
---

<!-- rendered HTML -->
<header>
  <h1>Claude 계정으로 사용자가 플러그인에 가입하고 연결하게 하세요</h1>
  <p><em>이제 개발자는 자신의 플러그인에 Claude를 로그인 옵션으로 추가할 수 있습니다. 오늘부터 베타로 제공됩니다.</em></p>
  <div class="meta">
    2026년 12월 16일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude apps
    · 읽는 시간 3분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/connect-plugins-with-claude-account">Let users sign up and connect to your plugin with their Claude account</a>
      (한글 번역본)</span>
  </div>
</header>

<nav class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#for-plugin-developers-reach-more-claude-users">플러그인 개발자를 위해: 더 많은 Claude 사용자에게 닿기</a></li>
    <li><a href="#for-claude-users-manage-fewer-logins">Claude 사용자를 위해: 관리할 로그인 줄이기</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</nav>

<p>오늘부터 사용자는 지원되는 플러그인에 자신의 Claude 계정으로 가입하거나 로그인할 수 있습니다. 플러그인(plugin)은 Claude를 앱과 도구에 연결합니다. Claude가 채팅 중에 출처 인용을 위한 연구 데이터베이스처럼 관련 있는 플러그인을 추천할 때, 새 사용자는 먼저 계정을 만들어야 하는 경우가 많습니다. 이제는 Claude 계정으로 그 계정을 만들 수 있어, 관리할 로그인은 줄이면서 플러그인을 더 쉽게 추가할 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/connect-plugins-with-claude-account/sign-in-with-claude.gif" alt="플러그인용 Claude로 로그인(Sign in with Claude)">
</figure>

<h2 id="for-plugin-developers-reach-more-claude-users">플러그인 개발자를 위해: 더 많은 Claude 사용자에게 닿기</h2>

<p>Claude는 사용자가 필요로 하는 바로 그 순간에 플러그인을 추천할 수 있습니다. 사용자가 그 제품을 처음 접한다면, 가입 단계는 잠재적인 신규 사용자가 이탈하는 지점이 되기 쉽습니다. 이 단계를 더 간단하게 만들기 위해, 이제 개발자는 플러그인의 MCP 서버에서 Claude를 로그인 옵션으로 추가할 수 있습니다.</p>

<p>이를 통해 개발자는 다음과 같은 도움을 받습니다.</p>

<ul>
  <li><strong>신규 사용자 확보.</strong> Claude 사용자가 제품을 처음 써 보기 쉽게 만들어 가입 단계에서의 이탈을 줄입니다.</li>
  <li><strong>더 많은 기존 사용자 연결.</strong> 이미 플러그인 계정이 있는 사용자는 자신의 Claude 계정으로 그 계정을 연결할 수 있습니다.</li>
</ul>

<p>플러그인 외에도, 개발자는 자체 앱이나 웹사이트의 로그인 페이지에 Claude를 로그인 옵션으로 추가할 수 있습니다. 고객이 Claude Platform을 사용한다면, 개발자는 자격을 갖춘 조직이 <a href="https://claude.com/resources/articles/linked-billing-on-claude-platform">결제를 연결</a>하도록 할 수도 있습니다.</p>

<p>Claude로 로그인하기는 <a href="https://claude.com/docs/connectors/building/enterprise-managed-auth">자동 연결(auto-connect)</a>과 함께 동작합니다. 자동 연결은 Team 및 Enterprise 관리자가 조직 내 모든 사람을 위해 플러그인을 연결할 수 있게 해 줍니다. 두 가지를 모두 지원하면 개인과 조직 모두 더 쉽게 연결할 수 있으므로, 플러그인의 도달 범위가 넓어집니다.</p>

<h2 id="for-claude-users-manage-fewer-logins">Claude 사용자를 위해: 관리할 로그인 줄이기</h2>

<p>새 앱에 가입하든 플러그인을 연결하든, Claude로 로그인하면 사용자가 관리할 로그인이 하나 줄어듭니다. 이제 사용자는 Airtable, Apollo, Clerk, Consensus, Descript, Evernote, Harvest, HyperFrames, Lucid, monday.com, Netlify, Runway, Sentry, Supabase, Supermetrics, Vercel, vidIQ, Webflow, Wix, WordPress.com, Zapier, Zoho의 플러그인에 Claude로 로그인할 수 있으며, HubSpot과 Plaud도 곧 지원될 예정입니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/connect-plugins-with-claude-account/supported-plugins.png" alt="지원되는 플러그인에서 Claude로 로그인을 사용할 수 있습니다">
</figure>

<h2 id="getting-started">시작하기</h2>

<p>이 베타는 Free, Pro, Max, Ultra, Team 플랜에서 사용할 수 있습니다. Claude로 로그인하기는 계정 생성과 로그인 전용이며, Claude 크레딧이나 Claude 플랜의 사용량은 포함되지 않습니다.</p>

<p>개발자는 <a href="https://platform.claude.com/customers/oauth-apps">Claude Console</a>에서 앱을 만들고 <a href="https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude">문서</a>의 단계를 따라 Claude로 로그인하기 지원을 추가할 수 있습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
