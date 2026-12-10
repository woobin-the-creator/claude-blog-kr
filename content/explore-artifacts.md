---
slug: "explore-artifacts"
title: "동료가 공유한 아티팩트를 찾아보고 그 위에 만들어 보세요"
nav: "Explore 페이지(베타) · 동료가 공유한 아티팩트를 쓰거나 “Make your own”으로 비공개 사본 만들기, Team·Enterprise 회사 전용 페이지+누구나 보는 공개 페이지(Anthropic·초대 크리에이터 큐레이션, EU·영국 제외), 관리자 추천 고정, Klaviyo 올해 아티팩트 7,000개+, 회사 페이지는 열 수 있는 것만 표시·사본에 원본 파일·저장 데이터 포함 가능, 공개 사본엔 저장 데이터 없음, Ultra는 사용자 이름·공개 프로필(변경 불가), Team 기본 켜짐·Enterprise는 소유자가 켬·HIPAA 미지원"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-09"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 6184
---

<!-- rendered HTML -->
<header>
  <h1>동료가 공유한 아티팩트를 찾아보고 그 위에 만들어 보세요</h1>
  <p>새로운 Explore 페이지에서 동료들이 공유한 것을 찾을 수 있고, 아이디어를 얻을 수 있는 공개 페이지도 생겼습니다</p>
  <div class="meta">
    2026년 12월 9일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude apps
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/explore-artifacts">Find and build on artifacts your coworkers share</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#see-what-your-coworkers-have-shared">동료들이 공유한 것 살펴보기</a></li>
    <li><a href="#get-ideas">Anthropic 사람들과 다른 크리에이터에게서 아이디어 얻기</a></li>
    <li><a href="#share-your-own-work">내 작업 공유하기</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<p>오늘부터 동료가 Claude로 쓸모 있는 무언가를 만들어 <a href="https://claude.ai/explore">Explore 페이지</a>에 공유하면, 처음부터 새로 만들 필요 없이 그것을 그대로 쓰거나 나만의 버전을 만들 수 있습니다. Team·Enterprise 플랜을 쓰는 회사는 자기 회사 전용 Explore 페이지를 갖게 되고, 누구나 둘러볼 수 있는 공개 페이지도 있습니다. Explore는 웹과 데스크톱에서 베타로 제공됩니다. Enterprise에서는 기본적으로 꺼져 있으며, 공개 페이지는 EU와 영국에서는 이용할 수 없습니다.</p>

<div class="video">
  <iframe src="https://www.youtube-nocookie.com/embed/fUFePz0A2bs?rel=0&amp;playsinline=1&amp;modestbranding=1" title="Claude의 Explore 페이지를 소개하는 영상" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>
<p class="video-title">Claude의 Explore 페이지를 소개하는 영상</p>

<p>아티팩트(artifact)란 Claude에게 설명해서 만드는 결과물로, 대시보드나 가격 계산기 같은 것입니다. 아티팩트는 실시간 데이터를 사용할 수 있고, 아티팩트 안에서 Claude에게 질문할 수도 있으며, <a href="https://claude.com/resources/articles/install-as-app">아티팩트를 Mac이나 Windows에 앱으로 설치</a>할 수도 있습니다. 아티팩트를 만드는 Anthropic 팀은 주간 회의를 아티팩트 안에서 진행합니다.</p>

<h2 id="see-what-your-coworkers-have-shared">동료들이 공유한 것 살펴보기</h2>

<p>회사에서 누군가 Claude로 무언가를 만들면, 그것은 대개 만든 사람과 그 사람이 직접 공유한 사람들 사이에만 머뭅니다. 그러다 보면 다른 팀의 누군가가 똑같은 것을 또 만들게 되기도 합니다. 이제는 Explore에서 먼저 찾아보고 원본을 바탕으로 만들어 나갈 수 있습니다.</p>

<p>예를 들어 누군가 작업 추적기(task tracker)를 만들었다면, 그 사람의 팀은 그대로 쓰면 되지만 다른 팀에는 다른 단계나 승인 절차가 필요할 수 있습니다. 그 팀의 누군가가 “Make your own(나만의 버전 만들기)”을 선택하면 비공개 사본을 받을 수 있고, 그다음 Claude에게 무엇이 다른지 말해 주면 됩니다. 누군가 만든 것이 마음에 들면, 그 사람이 공유한 다른 것들도 볼 수 있습니다.</p>

<p>팀이 만드는 아티팩트가 많아질수록 가장 유용한 것을 찾기가 어려워질 수 있습니다. 그럴 때는 관리자에게 그런 아티팩트를 페이지 맨 위에 추천(feature)해 달라고 요청하세요. 신규 입사자가 가장 먼저 봐야 할 것들이 그런 예입니다.</p>

<p>Klaviyo의 팀들은 올해 7,000개가 넘는 아티팩트를 만들었습니다. 블랙 프라이데이와 사이버 먼데이 지표를 추적하는 대시보드, 사내 계산기, 고객 에스컬레이션 대응 플레이북 등이 여기에 포함됩니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/explore-artifacts/explore-klaviyo.png" alt="Claude의 Explore 페이지. ‘Picked for you’ 아래에 Klaviyo의 BFCM 2026 Interface Usage Tracking이 추천되어 있다" loading="lazy">
  <figcaption>Claude의 Explore 페이지. ‘Picked for you(추천 항목)’ 아래에 Klaviyo의 BFCM 2026 Interface Usage Tracking이 추천되어 있습니다.</figcaption>
</figure>

<figure>
  <blockquote>“Explore는 전사적으로 아티팩트를 검색하고 관리하는 데 실질적인 도움이 되었습니다. 이제 Klaviyo 구성원들은 다른 팀이 만든 유용한 대시보드와 맞춤형 도구를 쉽게 찾고, 처음부터 시작하는 대신 자신만의 버전을 만들 수 있습니다.”</blockquote>
  <figcaption>Kyle Jiang, Lead AI Architect, AI Apps &amp; Platform, Klaviyo</figcaption>
</figure>

<p>회사 Explore 페이지에는 내가 이미 열어 볼 수 있는 아티팩트만 표시됩니다. 동료가 내 아티팩트로 자기 버전을 만들면, 그 버전에는 원본의 파일과 그 동료가 볼 수 있는 저장된 데이터가 포함될 수 있습니다. 그러니 공유하기 전에 무엇이 들어 있는지 확인하세요.</p>

<h2 id="get-ideas">Anthropic 사람들과 다른 크리에이터에게서 아이디어 얻기</h2>

<p>Anthropic에서는 아티팩트를 포함해 우리가 작업 중인 것을 늘 공유합니다. 누군가 Slack에 무언가를 올리는데, 완성되기 전인 경우도 많고, 왜 만들었는지도 함께 이야기합니다. 사람들은 그것을 써 보고 어떻게 작동하는지 묻고, 그중 몇몇은 자기만의 것을 만들러 갑니다. 우리 프로젝트의 상당수가 이렇게 시작됩니다. Claude Code도 처음에는 한 엔지니어가 피드백을 받으려고 올린 짧은 데모였습니다. 비슷한 일을 하는 사람이 만든 것을 보면 나만의 아이디어가 떠오를 수 있습니다.</p>

<p>우리는 공개 Explore 페이지가 작은 전시회처럼 느껴지기를 바랐기 때문에, 추천 아티팩트 하나하나를 직접 골랐습니다. Anthropic 사람들의 작업과, 우리가 초대한 몇몇 크리에이터의 작업으로 시작합니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/explore-artifacts/public-explore.png" alt="노트북 화면에 표시된 공개 Explore 페이지. “I'm in the mood for anything”이라는 제목이 보인다" loading="lazy">
  <figcaption>노트북 화면에 표시된 공개 Explore 페이지. “I'm in the mood for anything(무엇이든 좋아요)”이라는 제목이 보입니다.</figcaption>
</figure>

<p>먼저 살펴볼 만한 아티팩트 두 가지를 소개합니다.</p>

<ul>
  <li><a href="https://claude.ai/artifact/LtfjLCCNdyZCXapJaUf131"><strong>팀 전체가 함께 서명할 수 있는 카드(A card your whole team can sign)</strong></a> — Anthropic의 Felix Rieseberg가 만들었습니다. Felix는 “단순한 아이디어지만, 어느 팀이든 언젠가는 하나쯤 필요하죠”라고 말합니다.</li>
  <li><a href="https://claude.ai/artifact/FcCuRn2WfASyx1AkWKwETr"><strong>Kudos Garden</strong></a> — 크리에이터 Kevin Ngo가 만들었습니다. 팀원이 Slack에서 칭찬(shout-out)을 받으면, Claude가 그 사람의 화단에 꽃을 심어 줍니다. Kevin은 “요즘 많은 팀에 ‘칭찬(kudos)’ 시스템이 있지만, 받아도 별로 보람이 느껴지지 않아요”라고 말합니다.</li>
</ul>

<p>Explore 페이지는 로그인하지 않고도 둘러볼 수 있습니다. 무언가를 보고 아이디어가 떠오르면 “Make your own”을 선택하고 무엇을 바꾸고 싶은지 설명하세요. Claude 계정은 필요하지만, 코딩은 할 줄 몰라도 됩니다.</p>

<p>원본은 여전히 그것을 만든 사람의 것이며, 공개 페이지에서 만든 사본에는 저장된 데이터가 포함되지 않습니다. 이 아티팩트들이 하는 모든 일을 우리가 검증한 것은 아니므로, 계정을 연결하기 전에 아티팩트가 무엇에 접근할 수 있는지 확인하세요.</p>

<h2 id="share-your-own-work">내 작업 공유하기</h2>

<p>아티팩트를 회사에 공유할 준비가 되었다면 “Show on Explore(Explore에 표시)”가 켜져 있는지 확인하세요. Ultra 플랜에서는 사용자 이름(username)을 정하고 프로필을 공개할 수 있습니다. 사용자 이름은 나중에 바꿀 수 없으니 마음에 드는 것으로 고르세요. Team·Enterprise 프로필은 공개할 수 없습니다. EU와 영국에서는 공개 페이지와 공개 프로필을 이용할 수 없지만, Ultra 플랜이 있으면 사용자 이름을 정할 수는 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/explore-artifacts/public-profile.png" alt="June의 공개 프로필 페이지. 가격 계산기, 교대 근무 일정표, 주식 추적기 등 아티팩트 세 개가 있다" loading="lazy">
  <figcaption>June의 공개 프로필 페이지. 가격 계산기, 교대 근무 일정표, 주식 추적기 등 아티팩트 세 개가 있습니다.</figcaption>
</figure>

<h2 id="getting-started">시작하기</h2>

<p>claude.ai/explore로 가서 아티팩트를 하나 써 보세요. Team·Enterprise에서는 사이드바에서 Explore를 선택하면 회사 페이지를 찾을 수 있습니다. 보이지 않는다면 소유자(owner)에게 조직 설정에서 켜 달라고 요청하세요.</p>

<p><strong>관리자를 위한 안내:</strong> Team에서는 Explore가 기본적으로 켜져 있습니다. Enterprise에서는 소유자가 켜기 전까지 꺼져 있습니다. HIPAA 대응(HIPAA-ready) 조직에서는 아직 사용할 수 없습니다. 소유자, 관리자, 그리고 이들이 지정한 사람은 만든 사람이 직접 올리지 않은 작업도 추천할 수 있습니다. 단, 만든 사람이 “Show on Explore”를 꺼 두었다면 추천할 수 없습니다. 누구나 자기 작업을 내릴 수 있고, 소유자는 무엇이든 삭제할 수 있습니다. <a href="https://support.claude.com/en/articles/18944548">자세히 알아보기</a>.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
