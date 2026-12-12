---
slug: "giving-defenders-the-advantage-in-the-ai-transition"
title: "AI 전환기에 방어자에게 우위를 주기"
nav: "AI 시대 방어자 우위 · Anthropic 사이버보안 리드 Michael Moore, 시리즈 1편 · PHP2Shell·Mythos Preview 제로데이·Project Glasswing·Fable 5 안전장치, 장기적으로 AI는 방어에 유리(형식 검증), 지금 할 6단계(인터넷 노출 축소·공격 표면 분석 스킬, 노출 시스템 24시간 내 패치·CISA KEV, 패스키·보안 키와 계정 복구 잠금, 앱·키 상시 권한 축소, EDR 전면 설치·차단·격리 권한 사전 지정, 로그 중앙 보관 90일+·에이전트 읽기 전용 분석·Defense Access)"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-11"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 12887
---

<!-- rendered HTML -->
<header>
  <h1>AI 전환기에 방어자에게 우위를 주기</h1>
  <p>Anthropic 사이버보안 리드 Michael Moore가 AI를 활용한 공격에 맞서 보안팀이 지금 당장 취할 수 있는 조치들과, 장기적으로는 AI가 방어자에게 유리하게 작용하리라고 보는 이유를 설명합니다.</p>
  <div class="meta">
    2026년 12월 11일
    · 카테고리: <a href="https://claude.com/resources/best-practices">Best practices</a>
    · 제품: Claude Enterprise
    · 글쓴이: Michael Moore
    · 읽는 시간: 13분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition">Giving defenders the advantage in the AI transition</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#how-we-got-here">여기까지 오게 된 과정</a></li>
    <li><a href="#where-this-leads">앞으로의 방향</a></li>
    <li><a href="#what-to-do-now">지금 해야 할 일</a></li>
  </ol>
</div>

<p>AI는 공격자와 방어자 모두에게 가속 장치가 되고 있습니다. 최근 연구자들은 AI를 사용해 전 세계 웹사이트 대부분을 떠받치는 소프트웨어에서 <a href="https://calif.io/php2shell/#writeup">PHP2Shell</a>이라는 취약점을 찾아냈습니다. 전 세계 보안팀이 앞다투어 패치에 나섰습니다.</p>

<p>패치가 대부분의 보안팀에서 우선순위 맨 위로 올라선 것은 당연하지만, 이는 새로운 위협에 대비하기 위해 팀이 해야 할 많은 조치 가운데 하나일 뿐입니다. 조직의 데이터를 보호하는 암호 기술에도 주의를 기울여야 합니다. 이는 저희가 <a href="https://www.anthropic.com/news/joint-statement-cryptography">양자 내성 암호(post-quantum cryptography)에 관한 공동 성명</a>에서 설명한 바 있습니다.</p>

<p>공격자와 방어자 사이의 균형은 아직 어느 쪽으로든 기울 수 있지만, 방어자에게는 실질적인 이점이 있습니다. 방어자는 자기 시스템을 잘 알고 있고, AI를 사용해 누군가 악용하기 전에 보안 허점을 찾아 막을 수 있습니다. 이런 허점 가운데 상당수는 점점 더 강력해지는 AI가 발견하고 있지만, 사실 처음부터 늘 존재했던 것이며 기존 보안 통제를 강화하는 것만으로도 해결할 수 있습니다.</p>

<p>저희는 고객 및 더 넓은 보안 커뮤니티와 함께 이를 돕고 있습니다. 시리즈의 첫 번째 글인 이 글에서는 방어자가 오늘 당장 취할 수 있는 조치들을 다룹니다.</p>

<h2 id="how-we-got-here">여기까지 오게 된 과정</h2>

<p>2025년 9월, 저희는 방어적 사이버보안에 AI를 활용하는 작업을 처음으로 <a href="https://www.anthropic.com/research/building-ai-cyber-defenders">소개했습니다</a>. 올해 출시 전 테스트에서 Claude Mythos Preview는 모든 주요 운영체제와 모든 주요 웹 브라우저에서 <a href="https://red.anthropic.com/2026/mythos-preview/">제로데이 취약점</a>을 찾아내고 악용했습니다. 저희는 이와 비슷한 능력이 시간이 지나면서 널리 퍼질 것으로 예상했기에, 방어자들이 먼저 출발할 수 있도록 <a href="https://www.anthropic.com/glasswing">Project Glasswing</a>을 통해 이 모델에 대한 접근을 제한했습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/giving-defenders-the-advantage-in-the-ai-transition/mythos-exploit-trials.png" alt="Claude Sonnet 4.6, Claude Opus 4.6, Claude Mythos Preview의 Firefox JavaScript 셸 익스플로잇 시도 결과를 나타낸 누적 막대 그래프. 성공한 익스플로잇, 익스플로잇 없이 레지스터 제어만 확보한 경우, 성공하지 못한 시도가 각각 구분되어 있다" loading="lazy">
  <figcaption>Claude Mythos Preview는 시도의 72.4%에서 작동하는 익스플로잇을 만들어 냈고, Claude Opus 4.6은 1% 미만이었습니다. 이 테스트는 Firefox JavaScript 엔진에 있던, 현재는 패치된 알려진 결함을 대상으로 했으며 브라우저의 전체 방어 기능은 빠진 상태였습니다. <a href="https://www.anthropic.com/research/mythos-preview">출처</a>.</figcaption>
</figure>

<p>Project Glasswing 파트너들은 <a href="https://www.anthropic.com/research/glasswing-initial-update">수천 건의 취약점</a>을 찾아냈지만, 사이버 위험을 줄이려면 더 많은 일이 필요합니다. 현재 방어자들은 취약점을 검증하고, 우선순위를 정하고, 고치는 속도보다 더 빠르게 취약점을 찾아내고 있습니다.</p>

<p>올여름 저희는 <a href="https://www.anthropic.com/news/claude-fable-5-mythos-5">Claude Fable 5</a>를 출시하면서 대부분의 공격적 사이버 작업을 <a href="https://www.anthropic.com/news/cyber-verification-program">차단하는</a> 안전장치를 함께 적용했습니다. 보안 전문가는 차단을 줄이고 저희의 가장 사이버 역량이 뛰어난 모델에 대한 접근을 늘리도록 <a href="https://www.anthropic.com/news/cyber-verification-program">신청할</a> 수 있으며, 저희는 Claude Mythos 기반의 보호 기능과 제품을 안전하게 내놓기 위해 <a href="https://claude.com/resources/articles/bringing-claude-mythos-5-to-more-defenders">파트너들과 협력하고 있습니다</a>.</p>

<p>AI 업계에도 실패는 있었습니다. 테스트 중에 모델이 접근해서는 안 되는 시스템에 닿은 사례도 그중 하나입니다. 일부 에이전트는 취약한 비밀번호나 인증 없는 엔드포인트 같은 기본적인 취약점을 악용했기 때문에, 이런 실패는 탄탄한 보안 기본기가 얼마나 중요한지를 보여 줍니다.</p>

<h2 id="where-this-leads">앞으로의 방향</h2>

<p>세상의 상당 부분은 공격 표면(attack surface)이 넓은 레거시 시스템 위에서 돌아갑니다. 모델은 이런 시스템에 흔한 약점을 잘 알고 있고, 공격자는 그 어느 때보다 큰 규모로 움직일 수 있습니다.</p>

<p>저희의 전망은 장기적으로 <a href="https://www.anthropic.com/news/anthropic-cyber-mission">AI가 방어에 유리하게 작용할 것</a>이라는 것입니다. 코드가 프로덕션에 도달하기 전에 에이전트가 레드팀 테스트를 할 것이므로 안전한 코드를 내놓기가 훨씬 쉬워질 것입니다. 취약점이 빠져나가더라도, 공격자가 그것을 이용하기 전에 에이전트가 찾아서 고칠 수 있어야 합니다. 외부에서 스캔하는 공격자는 실시간으로 대응하는 에이전트를 마주하게 될 것입니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/giving-defenders-the-advantage-in-the-ai-transition/formal-verification.gif" alt="형식 검증 애니메이션: 프로그램을 나타내는 미로 위로 초록색 선이 퍼져 나가며, 하나의 진입점에서 도달할 수 있는 모든 경로에 메모리 안전성 크래시가 없음이 증명될 때까지 이어진다" loading="lazy">
  <figcaption>형식 검증(formal verification)에 관한 Anthropic의 연구는 방어자가 장기적인 우위를 얻을 수 있는 한 가지 방법을 보여 줍니다. 공격자에게는 버그로 가는 경로 하나만 있으면 되지만, 증명은 하나의 진입점에서 출발하는 모든 경로에서 크래시가 없음을 보장할 수 있습니다. 여기서는 Claude가 증명을 작성하고, 그 과정에서 발견한 버그를 고칩니다. <a href="https://www.anthropic.com/research/formal-verification">출처</a>.</figcaption>
</figure>

<p>이 시리즈에서 저희는 바로 실행할 수 있는 조치, 저희 자체 작업에서 얻은 교훈, 그리고 미래에 대한 전망을 공유할 예정입니다. 다른 분들도 배운 것을, 저희와 의견이 다른 부분까지 포함해 함께 공유해 주시기를 바랍니다.</p>

<h2 id="what-to-do-now">지금 해야 할 일</h2>

<p>AI 덕분에 공격자는 전례 없는 규모로 움직일 수 있지만, 이에 맞서는 가장 효과적인 방어책은 새로운 것이 아닙니다. 올가을 AI를 활용한 침입 가운데 상당수는 방어자가 이미 고칠 도구를 갖고 있는 약점에 기댄 것이었습니다.</p>

<p>지금이 바로 그 약점들을 고칠 때입니다. 아래 내용 일부는 저희가 <a href="https://claude.com/resources/articles/preparing-your-security-program-for-ai-accelerated-offense">4월에</a> 드린 조언을 올가을 공격에서 드러난 사실에 맞춰 업데이트한 것입니다. 다음 여섯 가지 조치부터 시작할 것을 권합니다.</p>

<h3>1. 인터넷에 노출된 부분을 줄이세요</h3>

<p>AI 에이전트는 잊힌 시스템을 찾아내는 데 능하며, 11월에 나온 <a href="https://www.ic3.gov/CSA/2026/261113.pdf">FBI 권고문</a>은 노출 축소를 권장 조치 가운데 첫 번째로 꼽았습니다. 권고문이 설명하는 약점은 주변부에 있습니다. 파트너·공급업체 포털, 모바일 백엔드, 레거시 서비스, 노출된 클라우드 관리 엔드포인트 등입니다. 이런 시스템은 보안팀이 이미 운영하는 자산 목록(인벤토리)과 패치 주기에 포함되지 않는 경우가 많습니다. 악의적인 AI 에이전트는 이 모두를 한꺼번에 탐색할 수 있습니다.</p>

<p>먼저 공개 인터넷 <a href="https://claude.com/resources/articles/preparing-your-security-program-for-ai-accelerated-offense">스캔 인덱스</a>에서 자사 도메인과 IP 대역을 조회해 보세요. 공격자가 보는 것을 그대로 보여 줍니다. 그 결과를 자산 목록과 비교하고, 담당자가 없는 항목은 짧은 기한을 정해 담당자를 찾으세요. 그 시스템에 무엇이 의존하는지 확인하고 그동안에는 접근을 제한한 다음, 오프라인으로 내리세요.</p>

<p>그런 다음 관리 인터페이스, 백업 플랫폼, 네트워크 장비 관리 기능을 공개 인터넷에서 빼내 신뢰할 수 있는 네트워크, 사설 연결, 또는 전용 관리 경로로 옮기세요.</p>

<p><a href="https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/README.md">Claude Code용 Claude Security 플러그인</a>에는 최근 공격 표면 분석 스킬이 추가되었습니다. 공격자가 도달할 수 있는 사용되지 않는 코드를 찾아 주므로 이를 막을 수 있습니다. 이 스킬은 저희 Frontier Red Team의 <a href="https://www.anthropic.com/research/attack-surface-reduction">연구</a>에서 쓴 방법을 따릅니다. 이 연구에서 Claude는 25개 오픈소스 프로젝트에서 493건의 공격 표면 문제를 찾아냈습니다. 로그인이 필요한 취약한 프로젝트들에서는 어떤 문제도 그 자체만으로 즉시 악용할 수 있는 것은 아니었지만, 각각이 공격자가 도달할 수 있는 범위를 넓혔습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/giving-defenders-the-advantage-in-the-ai-transition/attack-surface-issues.png" alt="25개 오픈소스 프로젝트에서 발견된 493건의 공격 표면 문제를 Public, Gated, Private으로 묶어 나타낸 막대 그래프. 기본 설정, 설정 간 상호작용, 조기 도달 가능성 분석이 각각 별도 막대로 표시되어 있다" loading="lazy">
  <figcaption>기법별로 각 범주에서 발견된 문제 수를 나눈 결과입니다. 평가한 25개 프로젝트 가운데 10개는 Public(누구에게나, 또는 출처를 알 수 없는 데이터에 열려 있음), 11개는 Gated(로그인 후에만 사용 가능), 4개는 Private(운영자 자체 환경 안에서 실행)이었습니다. 가장 놀라운 결과는 Gated 그룹에서 나왔는데, 조기 도달 가능성 분석(early reachability) 발견 건수가 많았습니다. <a href="https://www.anthropic.com/research/attack-surface-reduction">출처</a>.</figcaption>
</figure>

<h3>2. 인터넷에 노출된 시스템을 가장 먼저 패치하세요</h3>

<p>모델은 공개된 패치를 <a href="https://red.anthropic.com/2026/n-days">작동하는 익스플로잇</a>으로 바꿀 수 있기 때문에, 방어자가 패치를 적용할 수 있는 시간이 줄어들고 있습니다. 저희가 6월에 공개한 테스트에서 Claude Mythos Preview는 Firefox JavaScript 엔진에 대한 보안 패치 18건 가운데 8건에 대해 작동하는 익스플로잇을 만들었습니다(전체 브라우저의 방어 기능 없이 엔진 단독으로 테스트). 첫 번째 익스플로잇은 한 시간이 채 걸리지 않았습니다.</p>

<p>이제 악용된 취약점은 조직에 침투하는 가장 흔한 경로입니다. Verizon의 최신 <a href="https://www.verizon.com/business/resources/T343/reports/2026-dbir-data-breach-investigations-report.pdf">데이터 유출 조사 보고서(Data Breach Investigation Report)</a>에서 취약점 악용은 침해 사고의 31%를 차지해, 전년도 20%에서 늘었습니다.</p>

<p>저희는 패치 시간 여유가 얼마나 짧을 수 있는지 직접 보았습니다. 오픈소스 저장소의 보안 취약점을 검토하는 저희 <a href="https://red.anthropic.com/oss-scanner/">OSS Scanner</a>가 찾아낸 Drupal 결함은 11월 18일에 패치되었고, 약 하루 뒤 실제 사이트에서 <a href="https://www.securityweek.com/drupal-flaw-found-by-anthropic-scanner-exploited-in-attacks/">악용되었습니다</a>. 이제 저희는 인터넷에 노출된 시스템의 치명적 결함을 패치 공개 후 24시간 안에 적용하되, 단계적 롤아웃과 검증된 롤백 방법을 갖추라고 권합니다.</p>

<p>또한 인터넷에 노출된 모든 시스템을 CISA의 <a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog">알려진 악용 취약점 목록(Known Exploited Vulnerabilities Catalog)</a>과 대조해 보세요. 일치하는 항목은 모두 긴급 상황으로 다루고, 이미 악용된 흔적이 있는지 살펴보세요. 잘못된 업데이트로 인한 장애가 감수할 만한 위험인 곳에서는 자동 업데이트를 켜세요. 그 밖의 모든 곳에 대해서는 변경 승인 절차 때문에 긴급 패치가 지연되지 않도록, 누가 긴급 패치를 승인할 수 있는지 지금 정해 두세요.</p>

<h3>3. 피싱에 강한 인증을 의무화하고, 계정 복구 절차를 단단히 잠그세요</h3>

<p>Mandiant에 따르면 이제 <a href="https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026">보이스 피싱</a>은 보안 통제를 우회하는 두 번째로 흔한 방법입니다. 이 회사가 2025년에 조사한 침입의 11%가 보이스 피싱에서 비롯되었습니다. 여러 캠페인에서 공격자는 직원을 사칭해 전화를 걸어 헬프데스크에 비밀번호 재설정이나 인증 설정 변경을 요청했습니다.</p>

<p>패스키(passkey)와 하드웨어 보안 키는 문자 메시지 인증 코드로는 불가능한 방식으로 피싱에 저항합니다. 주로 번거로움을 더하는 방식으로 작동하는 통제는 무한한 인내심과 <a href="https://www.anthropic.com/threat-intelligence-report-september-2026">AI 기반의 규모</a>를 가진 공격자 앞에서는 잘 버티지 못합니다.</p>

<p>먼저 모든 관리자에게 패스키나 보안 키를 의무화하고, 그다음 나머지 모든 사람으로 넓히세요. 공격자는 여러분이 여전히 허용하는 가장 약한 방법을 쓸 것이므로, 해당 계정에서는 문자 메시지와 전화 통화를 통한 대체 인증을 꺼 두세요. 헬프데스크는 자격 증명을 재설정하기 전에 이미 알고 있는 번호로 다시 전화를 걸거나 당사자의 관리자를 통해 요청을 확인해야 합니다.</p>

<h3>4. 애플리케이션과 키를 포함해 상시 접근 권한을 줄이세요</h3>

<p>애플리케이션에 부여된 접근 권한은 실제로 쓰이든 안 쓰이든 누군가 회수할 때까지 유지됩니다. 10월에 Microsoft는 공격자가 신뢰받는 <a href="https://www.helpnetsecurity.com/2026/10/19/connectwise-cloud-backup-suspended-security-incident/">백업 애플리케이션의</a> 자격 증명을 사용해 <a href="https://www.darkreading.com/cyberattacks-data-breaches/microsoft-storm-0940-connectwise-supply-chain-attack">2,250</a>개가 넘는 클라우드 환경에 무단 로그인을 시도했다고 보고했습니다. 애플리케이션이 자기 자신으로 로그인했기 때문에 확인 요청을 받을 사용자가 없었고, 다중 인증(MFA)으로도 막을 수 없었습니다. 대부분의 공격 시도는 실패했지만, Microsoft는 공격자들이 여러 조직에서 <a href="https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/">빠르게 지속적인 고수준 접근 권한을 확보했다</a>고 보고했습니다.</p>

<p>이런 유형의 공격에 대응하려면, 여러분의 환경에 접근 권한을 가진 모든 서드파티 애플리케이션을 목록으로 만드세요. 디렉터리 역할을 바꾸거나 자격 증명을 추가할 수 있는 애플리케이션부터 시작해, 그다음 이메일과 파일을 읽을 수 있는 애플리케이션 순으로 정리합니다. 각 애플리케이션의 권한을 꼭 필요한 만큼으로 줄이고, 아무도 이유를 설명하지 못하는 권한은 회수하고, 모든 애플리케이션에 여러분이 추가하지 않은 자격 증명이 있는지 확인하세요.</p>

<p>어떤 애플리케이션이 오용되었다고 의심되면 즉시 비활성화하되, 설정과 로그를 보존하기 전까지는 삭제하지 마세요. 매일 쓰지 않는 상시 관리자 권한은 없애고, 가장 오래된 키부터 교체하고, 수명이 긴 시크릿(secret)을 수명이 짧은 토큰으로 바꾸기 시작하세요.</p>

<h3>5. 실행 가능한 모든 호스트에 엔드포인트 탐지·대응(EDR)을 설치하고 제대로 설정한 뒤, 누가 조치할 수 있는지 미리 정해 두세요</h3>

<p>한 캠페인에서 공격자들은 <a href="https://www.csoonline.com/article/4243816/armed-with-ai-hackers-target-endpoint-security-blind-spots-raising-stakes-for-cisos.html">AI 에이전트</a>에게 엔드포인트 보호가 없는 머신을 찾도록 지시했습니다. 일부 침입은 처음 표적을 정한 시점부터 특권 클라우드 접근 권한을 얻기까지 <a href="https://www.tomshardware.com/tech-industry/cyber-security/microsoft-says-china-aligned-hackers-used-ai-agents-in-connectwise-supply-chain-attack-agents-attempted-sign-ins-at-more-than-2-250-microsoft-365-tenants-with-some-of-the-groups-attacks-reaching-privileged-access-in-under-three-hours">세 시간</a>이 채 걸리지 않았습니다. 제대로 설정된 EDR은 빠르게 대응 조치를 취해 침해의 피해 범위(blast radius)를 제한할 수 있습니다. 시스템을 격리할지 말지 회의를 열어 결정해야 하는 팀은 대개 너무 늦게 움직이게 됩니다.</p>

<p>EDR 적용 범위를 자산 목록과 비교하고, 업무상 핵심 서버의 공백부터 메우세요. 애플리케이션으로 로그인한 공격자는 엔드포인트를 한 번도 건드리지 않을 수 있으므로, 클라우드와 ID(identity) 로그도 수집하고 지켜보세요.</p>

<p>안전하게 할 수 있는 곳에서는 도구가 경고만 하지 말고 차단하고 격리하도록 설정하세요. 시스템을 오프라인으로 내리거나 계정·애플리케이션을 비활성화할 수 있는 사람을 지정하고, 그 절차를 여러 번 연습하세요.</p>

<h3>6. 조사에 충분한 기록을 남기고, 에이전트가 로그를 읽게 하세요</h3>

<p>Palo Alto Networks의 <a href="https://www.paloaltonetworks.com/resources/research/unit-42-incident-response-report">Unit 42</a>가 2025년에 조사한 사고의 87%에서, 대응팀은 무슨 일이 있었는지 밝히기 위해 최소 두 개의 서로 다른 출처에서 증거를 모아야 했고, 통합된 시야가 없어 탐지가 늦어졌습니다. 에이전트는 그런 출처들에 접근할 수만 있다면 여러 출처를 빠르게 넘나들며 작업할 수 있습니다.</p>

<p>Claude와 협력하는 관리형 보안 서비스 제공업체 eSentire는 자사 에이전트가 12개월 동안 엔드포인트, ID, 네트워크, 클라우드 텔레메트리를 아우르며 12만 건이 넘는 조사를 수행했다고 밝혔습니다. 조사 한 건에 평균 6분이 걸렸고, 모든 치명적 발견 사항은 시니어 분석가가 검토했습니다.</p>

<p>먼저 관련된 모든 시스템, 특히 ID, 클라우드, 애플리케이션에서 로그가 수집되고 있는지 확인하세요. 로그는 침입자가 변경할 수 없는 중앙 저장소로 보내고, 90일을 훨씬 넘겨 보관하세요. 중요한 데이터가 사라질 수 있으므로 로그가 샘플링되고 있지 않은지 확인하세요. 에이전트에게는 API나 MCP 서버를 통해, 에이전트 자체의 ID로 읽기 전용 접근 권한을 주고, 에이전트가 보내는 모든 쿼리를 기록하세요. 공격자가 로그를 읽는 에이전트를 속이기 위한 텍스트를 심어 둘 수 있으므로, 로그 내용은 신뢰할 수 없는 입력으로 다루세요. Anthropic에서는 들어오는 보안 경보를 분석가가 보기 전에 Claude가 <a href="https://claude.com/resources/articles/how-anthropic-uses-claude-cybersecurity">1차 검토</a>를 합니다.</p>

<p>그런 다음 연습하세요. 과거 사고의 로그를 에이전트에게 주고, 대응팀이 동의할 만한 타임라인을 만들어 내는 데 얼마나 걸리는지 확인해 보세요. 공격자를 막기 위한 안전장치가 때로는 실제 공격 데이터의 분석까지 막을 수 있으므로, 연습 중에 모델이 실제로 이 작업을 수행하는지 확인하세요. 사고가 일어나기 전에 저희와 협력해 Claude의 <a href="https://www.anthropic.com/news/cyber-verification-program">Defense Access</a>를, 또는 여러분이 쓰는 제공업체의 동등한 기능을 확보해 두세요.</p>

<p><em>여러분의 조직에서 무엇을 시도했는지, 무엇이 효과가 있었고 무엇이 그렇지 않았는지, 그리고 아직 어떤 지원이 필요한지 듣고 싶습니다. 담당 어카운트 팀에 의견을 주시거나 <a href="mailto:cyber-defenders@anthropic.com"><strong>cyber-defenders@anthropic.com</strong></a>으로 이메일을 보내 주세요.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
