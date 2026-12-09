---
slug: "workload-authorization-grant"
title: "Workload Authorization Grant: 에이전트의 안전한 접근을 위한 오픈 표준"
nav: "Workload Authorization Grant(WAG) · OAuth 기반 오픈 표준, 에이전트마다 추적 가능한 신원·범위 한정 접근, 공유 API 키·서비스 계정 문제(누가 호출했는지 모름·과도한 권한·키 일괄 교체), 플랫폼이 수명 짧은 자격 증명 발급→인가 서버가 액세스 토큰, Claude Managed Agents 자격 증명 보관소·Claude Tag 연합 에이전트 접근(Slack 채널별), Datadog·PostHog MCP 서버 지원, Defakto 지원·Okta 준비 중, CVS Health 참조 아키텍처, IETF 초안(Anthropic·Defakto·Okta·OpenAI·Ping Identity), Claude Tag 퍼블릭 베타·Managed Agents 프라이빗 베타"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-08"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 5509
---

<!-- rendered HTML -->
<header>
  <h1>Workload Authorization Grant: 에이전트의 안전한 접근을 위한 오픈 표준</h1>
  <p>WAG는 OAuth 위에 만든 오픈 표준으로, 각 에이전트에게 추적 가능한 고유 신원과 범위가 정해진 접근 권한을 줘서 도구와 시스템에 접근하게 합니다.</p>
  <div class="meta">
    2026년 12월 8일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Managed Agents, Claude Tag
    · 읽는 시간 5분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/workload-authorization-grant">Workload Authorization Grant: an open standard for secure agent access</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#agents-need-their-own-credentials">에이전트가 시스템에 확장 가능하고 안전하게 접근하려면 자기만의 자격 증명이 필요합니다</a></li>
    <li><a href="#platforms-servers-idps-add-support">에이전트 플랫폼, MCP 서버, ID 제공자가 지원에 나서다</a></li>
    <li><a href="#built-as-an-open-standard">오픈 표준으로 만들다</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<p>오늘 Workload Authorization Grant(WAG) 지원을 발표합니다. WAG는 OAuth 위에 만든 오픈 표준으로, 에이전트가 추적 가능한 신원과 범위가 정해진(scoped) 접근 권한으로 도구와 시스템에 접근할 수 있게 해 줍니다. 이를 통해 기업은 에이전트를 더 잘 통제하고 더 잘 들여다볼 수 있어, 에이전트를 안전하게 확장하기가 쉬워집니다.</p>

<p>WAG는 Anthropic이 공동 저자로 참여한 표준이며, Claude Tag와 Claude Managed Agents에서 베타로 지원됩니다.</p>

<h2 id="agents-need-their-own-credentials">에이전트가 시스템에 확장 가능하고 안전하게 접근하려면 자기만의 자격 증명이 필요합니다</h2>

<p>오늘날의 인가(authorization)는 흔히 모든 요청 뒤에 사람이 있다고 가정합니다. 에이전트가 한 사람을 대신해 일하면서 그 사람의 로그인을 쓸 수 있을 때는 이 방식이 통합니다. 하지만 에이전트가 팀이나 조직을 대신해 일할 때는 무너집니다. 이런 경우 에이전트는 공유 API 키나 서비스 계정에 의존하는 일이 많기 때문입니다. 자격 증명(credential)이 에이전트 하나에 묶여 있지 않으면 다음과 같은 일이 생깁니다.</p>

<ul>
  <li>시스템은 어떤 에이전트가 호출하는지 구분할 수 없습니다</li>
  <li>에이전트가 필요 이상의 접근 권한을 갖게 되는 경우가 많습니다</li>
  <li>에이전트 하나를 차단하려면 모든 에이전트의 키를 교체해야 합니다</li>
</ul>

<p>WAG를 쓰면 각 에이전트는 Claude Tag나 Claude Managed Agents 같은 자기 플랫폼에서 수명이 짧은 고유 자격 증명을 발급받습니다. 에이전트가 이를 시스템의 인가 서버(authorization server)에 제시하면, 인가 서버는 그것이 신뢰할 수 있는 플랫폼에서 왔는지 확인한 뒤 액세스 토큰(access token)을 돌려줍니다. 공유 키가 없고, 접근 범위는 해당 에이전트의 권한으로 한정됩니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/workload-authorization-grant/wag-flow.png" alt="Workload Authorization Grant(WAG) 흐름도. 에이전트 플랫폼이 WAG마다 서명해 에이전트에게 발급하고, 에이전트는 자기 WAG를 인가 서버(자체 서버 또는 IdP)에 제시해 액세스 토큰을 받은 뒤 그 토큰으로 시스템(MCP 서버 또는 API)을 호출한다. 인가 서버는 처음 한 번 플랫폼의 키를 신뢰하도록 설정되고, 시스템은 인가 서버의 토큰을 신뢰한다. 공유 키 없이 각 에이전트가 수명이 짧고 범위가 정해진 접근 권한을 얻는다.">
  <figcaption>WAG 흐름: 에이전트 플랫폼이 WAG를 발급 → 에이전트가 인가 서버(자체 서버 또는 IdP)에 WAG를 제시하고 액세스 토큰을 받음 → 그 토큰으로 시스템(MCP 서버 또는 API)을 호출. 인가 서버는 처음 한 번만 플랫폼의 키를 신뢰하도록 설정하면 됩니다. 공유 키 없이, 에이전트마다 수명이 짧고 범위가 정해진 접근 권한을 얻습니다.</figcaption>
</figure>

<p>이 방식은 기업에 더 높은 가시성과 통제력을 줍니다. 각 에이전트를 여러 시스템에 걸쳐 추적할 수 있고, 꼭 필요한 접근 권한만 줄 수 있습니다. 공유 키가 없으니 다른 배포에 영향을 주지 않고도 손쉽게 접근 권한을 회수할 수 있습니다.</p>

<h2 id="platforms-servers-idps-add-support">에이전트 플랫폼, MCP 서버, ID 제공자가 지원에 나서다</h2>

<p>WAG는 오픈 표준이므로 어떤 에이전트 플랫폼, MCP 서버, ID 제공자(identity provider)든 채택할 수 있습니다.</p>

<ul>
  <li><strong>에이전트 플랫폼</strong>은 WAG를 발급해, 에이전트가 보안 팀이 보고 통제할 수 있는 접근 권한으로 조직 전반에서 일할 수 있게 합니다. Claude Managed Agents는 자격 증명 보관소(credential vault)에서 WAG를 발급하므로, 오래 실행되는 에이전트가 저장된 API 키 없이 MCP 서버에 접근할 수 있습니다. Claude Tag에서는 관리자가 <a href="https://claude.com/docs/claude-tag/admins/federated-access/overview">연합 에이전트 접근(federated agent access)</a>을 사용해 어떤 Slack 채널이 특정 시스템에 접근할 수 있는지 정합니다.</li>
  <li><strong>MCP 서버</strong>는 WAG를 받아들여 에이전트가 그 안에서 작업을 수행할 수 있게 하며, 모든 요청은 특정 에이전트와 연결됩니다. Datadog과 PostHog는 자사 MCP 서버에서 WAG를 지원합니다. Claude Managed Agents로 만든 Datadog의 에이전트는 WAG를 사용해 Datadog MCP 서버에 로그인하고 사용자를 위해 작업을 완료합니다.</li>
  <li><strong>ID 제공자</strong>는 에이전트와 MCP 서버 사이에 위치합니다. 그래서 서버는 모든 에이전트 플랫폼을 일일이 신뢰할 필요 없이 회사의 ID 제공자 하나만 신뢰하면 됩니다. 에이전트형 IdP인 Defakto가 현재 WAG를 지원하고, Okta도 지원을 준비하고 있습니다.</li>
</ul>

<p>CVS Health는 WAG를 사용해 Claude Managed Agents로 만든 에이전트를 사내 MCP 서버에 연결합니다. 이 구성을 공식 지원하는 참조 아키텍처(reference architecture)에 추가한 덕분에, 조직 전체의 팀이 관리자가 에이전트를 하나하나 수작업으로 설정하지 않아도 에이전트를 만들 수 있습니다.</p>

<h2 id="built-as-an-open-standard">오픈 표준으로 만들다</h2>

<p>WAG는 Anthropic, Defakto, Okta, OpenAI, Ping Identity의 엔지니어들이 공동 저자로 참여한 <a href="https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant">IETF 초안(IETF draft)</a>으로 제안되었습니다. WAG는 대부분의 앱이 이미 접근 권한 부여에 쓰고 있는 표준인 OAuth를 기반으로 합니다. 에이전트 플랫폼과 MCP 서버 개발자들이 WAG 지원에 대해 더 알아보시길 권합니다.</p>

<h2 id="getting-started">시작하기</h2>

<p>WAG는 오늘부터 Claude Tag에서 퍼블릭 베타로, Claude Managed Agents에서는 <a href="https://platform.claude.com/docs/en/managed-agents/overview">호스팅</a> 배포와 <a href="https://platform.claude.com/docs/en/managed-agents/self-hosted">셀프 호스팅</a> 배포 모두 프라이빗 베타로 제공됩니다. 시작하려면 Claude Tag의 경우 <a href="https://claude.com/docs/claude-tag/admins/federated-access/authorization-server">문서를 살펴보고</a>, Claude Managed Agents의 경우 <a href="https://claude.com/form/workload-authorization-grants">접근을 신청하세요</a>.</p>

<p>MCP 서버를 만들고 있다면 Claude Managed Agents가 보내는 <a href="https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants">WAG를 받아들이는 방법</a>을 배우거나, <a href="https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/experimental/workload-identity-federation.mdx">프로토콜 확장(protocol extension)</a>을 사용해 어떤 에이전트 플랫폼이든 지원하도록 할 수 있습니다.</p>

<p>에이전트 플랫폼이나 다른 도구에 WAG를 도입하려면 <a href="https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/">명세(specification)</a>를 읽고 <a href="https://github.com/pcarleton/draft-carleton-workload-authz-grant">GitHub</a>에서 개발 과정을 지켜보세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
