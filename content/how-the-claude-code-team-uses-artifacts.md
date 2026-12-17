---
slug: "how-the-claude-code-team-uses-artifacts"
title: "Claude Code 팀은 아티팩트를 이렇게 씁니다"
nav: "Claude Code 팀의 아티팩트 활용법 · Kevin Martin, “얼마나 오래 쓸모 있을까?”로 일회성(ephemeral) vs 살아 있는(living) 아티팩트 구분·비교 표(역할·누가 여나·데이터·관리·끝나는 시점·예시), 일회성 예시(출시 타임라인 가설 검증·커뮤니티 이벤트 피드백 모음·Claude Meetings 화이트보드·리뷰 브리프·미드풋 프로토타입·설계 결정 아티팩트→스킬 저장), 살아 있는 예시(Claude Tag 루틴으로 갱신하는 Project Tracker·Claude Data 상시 대시보드·예약 작업으로 갱신하는 개인 리뷰 큐), 최신 유지 4가지(같은 URL 새 버전·열람자 커넥터로 라이브 데이터·방문 간 저장 기본 100MB·클라우드 예약 작업), 버리기 전에 프롬프트·레이아웃 남기기, 시작 프롬프트 2개"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-16"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }\n  pre { background: var(--code-bg); padding: 16px 18px; border-radius: 8px; overflow-x: auto; margin: 0 0 16px; }\n  pre code { background: none; padding: 0; font-size: 0.85rem; }\n  pre.prompt { white-space: pre-wrap; border-left: 3px solid var(--accent); }\n  pre.prompt code { white-space: pre-wrap; }\n  details.orig-prompt { margin: -8px 0 18px; font-size: 0.85rem; color: var(--muted); }\n  details.orig-prompt summary { cursor: pointer; }\n  details.orig-prompt pre { margin-top: 8px; }\n  table.cmp td { text-align: left; }\n  table caption { caption-side: top; color: var(--muted); font-size: 0.85rem; margin-bottom: 6px; }\n  .note { color: var(--muted); font-size: 0.88rem; }"
has_markdown: false
markdown_length: 0
html_length: 11169
---

<!-- rendered HTML -->
<header>
  <h1>Claude Code 팀은 아티팩트를 이렇게 씁니다</h1>
  <p><em>어떤 아티팩트는 잠깐 쓰이고 끝나고, 어떤 아티팩트는 팀이 계속 돌아와 쓰는 오래가는 도구가 됩니다. Claude Code 팀이 둘을 어떻게 구분하고, 오래가는 쪽을 어떻게 최신 상태로 유지하는지 소개합니다.</em></p>
  <div class="meta">
    2026년 12월 16일
    · 카테고리: Best practices
    · 글쓴이: Kevin Martin
    · 읽는 시간 9분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts">How the Claude Code team uses Artifacts</a>
      (한글 번역본)</span>
  </div>
</header>

<nav class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#ask-how-long">아티팩트가 얼마나 오래 쓸모 있을지 물어보세요</a></li>
    <li><a href="#ephemeral">일회성 아티팩트는 단기 목적에 쓰입니다</a></li>
    <li><a href="#living">살아 있는 아티팩트는 사람들이 다시 찾아올 이유가 됩니다</a></li>
    <li><a href="#save-before-discard">일회성 아티팩트를 버리기 전에 프롬프트나 레이아웃을 남겨 두세요</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</nav>

<p>10월에 Claude Code 팀은 팀의 큰 목표, 마일스톤, 담당자, 규칙을 담은 “Project Tracker(프로젝트 트래커)” 아티팩트를 만들어 공유했습니다. 같은 날 Claude에게 아티팩트를 하나 더 요청했는데, 프로젝트 첫 단계를 준비하는 데 도움이 될 회의 브리프였습니다. 그 회의가 끝난 뒤로 회의 브리프는 한 번도 열어 보지 않았지만, 트래커는 지금도 계속 업데이트하고 참고하고 있습니다. 트래커는 살아 있는 단일 정보원(source of truth)입니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/project-tracker.png" alt="프로젝트 트래커 아티팩트 스크린샷" loading="lazy">
  <figcaption>팀의 목표, 마일스톤, 담당자, 규칙을 보여 주는 Project Tracker 아티팩트.</figcaption>
</figure>

<p>Claude에게 아티팩트를 만들어 달라고 하기 전에, 우리는 그것이 얼마나 오래 쓸모 있을지를 묻습니다. 팀이 의존하는 살아 있는 아티팩트(living artifact)에는 담당자와 관리가 필요하고, 우리는 이 관리를 루틴(routine, Claude가 일정에 따라 실행하는 작업)을 통해 Claude에게 맡기는 경우가 많습니다. 다음 주에 아무도 열어 보지 않을 일회성 아티팩트(ephemeral artifact)에는 그 정도의 관심이 필요하지 않습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/meeting-brief.png" alt="회의 브리프 아티팩트 스크린샷" loading="lazy">
  <figcaption>프로젝트 첫 단계를 준비하기 위한 회의 브리프 아티팩트.</figcaption>
</figure>

<p>이 글에서는 우리 팀들이 만드는 두 종류의 아티팩트와 각각의 예시, 루틴과 라이브 데이터로 살아 있는 아티팩트를 최신 상태로 유지하는 방법, 그리고 일회성 아티팩트를 버리기 전에 무엇을 남겨 둘지를 다룹니다.</p>

<h2 id="ask-how-long">아티팩트가 얼마나 오래 쓸모 있을지 물어보세요</h2>

<p><a href="https://claude.com/features/artifacts">아티팩트(artifact)</a>는 Claude가 여러분을 위해 만드는 모든 것입니다. 문서일 수도, 대시보드일 수도, 프로토타입이나 작은 인터랙티브 도구일 수도 있습니다. 만들 수 있는 아티팩트의 종류는 매우 다양하지만, 우리가 보기에 대개는 두 갈래로 나뉩니다.</p>

<ol>
  <li><strong>일회성 아티팩트</strong>는 짧은 기간 동안 유용하고, 관리되지 않으며, 시간이 흐르면 잊힙니다.</li>
  <li><strong>살아 있는 아티팩트</strong>는 오랜 기간 지속적인 가치를 주고, 자주 관리되거나 라이브 데이터에 연결되어 있으며, 자주 참고되거나 열람됩니다.</li>
</ol>

<p>어떤 아티팩트가 어느 쪽에 속하는지 빠르게 판단하려면 “이 아티팩트는 얼마나 오래 쓸모 있을까?”라고 물어보기만 하면 됩니다.</p>

<p>우리는 두 종류 모두 많이 만들고, 때로는 한 종류로 시작했다가 다른 종류로 옮겨 가기도 합니다. 아래 표는 둘이 어디서 다른지 보여 줍니다.</p>

<table class="cmp">
  <caption>일회성 아티팩트와 살아 있는 아티팩트 비교</caption>
  <thead><tr><th scope="col"></th><th scope="col">일회성(Ephemeral)</th><th scope="col">살아 있는(Living)</th></tr></thead>
  <tbody>
    <tr><td>역할</td><td>회의나 리뷰 같은 한 순간을 지원</td><td>프로젝트나 제품 출시 같은 지속적인 작업을 지원</td></tr>
    <tr><td>누가 여나</td><td>그 시점에 나와 몇몇 사람</td><td>나 혼자뿐이더라도 누군가 계속해서 다시 찾음</td></tr>
    <tr><td>데이터</td><td>스냅샷</td><td>Claude Data로 실시간 연결되거나 루틴으로 갱신되며, 마지막 갱신 시각이 표시됨</td></tr>
    <tr><td>관리</td><td>없음</td><td>지정된 담당자, 또는 루틴</td></tr>
    <tr><td>끝나는 시점</td><td>누군가 그 내용을 바탕으로 행동했을 때</td><td>아티팩트가 지원하던 이니셔티브가 끝났을 때</td></tr>
    <tr><td>예시</td><td>회의 브리프나 페이지, 출시 타임라인, 리뷰 브리프, 목업</td><td>프로그램·프로젝트 트래커, 상시 대시보드, 참고 페이지</td></tr>
  </tbody>
</table>

<h2 id="ephemeral">일회성 아티팩트는 단기 목적에 쓰입니다</h2>

<p>우리는 가설을 검증하거나 리뷰어에게 상황을 브리핑하는 것처럼, 대개 짧게 끝나는 하나의 목적을 위해 일회성 아티팩트를 만듭니다. 몇 가지 예를 들어 보겠습니다.</p>

<h3>가설 검증하기</h3>

<p>우리 팀의 한 엔지니어는 제품을 출시(rollout)할 때 시간이 어디에 쓰이는지 보고 싶었습니다. Claude는 이를 시각화할 수 있도록 타임라인 아티팩트를 만들었습니다. 몇몇 막대가 다른 것보다 훨씬 길게 나타나자 엔지니어는 가설을 하나 세웠지만, Claude에게 그 가설을 확인해 달라고 하자 가설은 틀린 것으로 드러났습니다.</p>

<p>이 아티팩트는 Claude가 가설을 확인할 때 한 번 갱신되었고, 그걸로 끝이었습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/rollout-timeline.png" alt="타임라인 아티팩트 스크린샷" loading="lazy">
  <figcaption>제품 출시 과정에서 시간이 어떻게 배분되는지 보여 주는 타임라인 아티팩트.</figcaption>
</figure>

<h3>임시로 모든 것을 모아 두는 곳</h3>

<p>10월에 우리는 Claude Code 커뮤니티 멤버 몇 분을 사무실에 초대했습니다. 사용자들이 Claude Code를 어떻게 활용하고 있는지, 그리고 제품이 어떤 면에서 나아질 수 있는지 직접 듣고 싶었습니다. 게스트들이 피드백을 줄 때마다 Claude에게 그것을 하나의 아티팩트에 추가하게 했습니다. 그날 밤이 끝날 무렵에는 모든 피드백이 카테고리별로 정리되어 한곳에 모여 있었고, 덕분에 공통된 주제를 찾아내고 대응을 시작할 수 있었습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/event-feedback.png" alt="이벤트 피드백 아티팩트 스크린샷" loading="lazy">
  <figcaption>커뮤니티 이벤트 피드백을 모은 아티팩트.</figcaption>
</figure>

<p>Claude Meetings(베타)의 화이트보드도 같은 방식으로 씁니다. Claude와 함께 통화에 들어가면, 우리가 나누는 논의를 시각화하고 모두의 생각을 정리해 두기 위해 화이트보드를 시작해 달라고 요청합니다. 이 화이트보드는 다른 작업 세션의 원자료가 되는 경우가 많고, 그렇게 처리되고 나면 버립니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/meetings-whiteboard.png" alt="회의 논의를 시각화한 아티팩트 스크린샷" loading="lazy">
  <figcaption>통화 중 논의를 시각화하는 Claude Meetings(베타) 화이트보드.</figcaption>
</figure>

<h3>리뷰 브리프</h3>

<p>리뷰를 위해 올라온 변경 묶음을 설명하는 아티팩트를 Claude에게 만들게 할 때가 있습니다. 이 아티팩트는 맥락을 거의 또는 전혀 모르는 경우가 많은 리뷰어를 위해, 그 변경들을 기본 원리부터 소개합니다. 그 변경 묶음이 머지되면 아티팩트는 버립니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/review-brief.png" alt="리뷰 브리프 아티팩트 스크린샷" loading="lazy">
  <figcaption>변경 묶음을 시각화한 리뷰 브리프.</figcaption>
</figure>

<h3>미드풋(midput): 입력과 출력 사이</h3>

<p>우리 사용자 리서치(UXR) 팀은 Claude가 입력과 출력 사이에서 만드는 반쯤 완성된 결과물을 “미드풋(midput)”이라고 부릅니다.</p>

<p>소프트웨어 개발에서 입력은 보통 아이디어나 가설이고, 미드풋은 프로토타입 아티팩트이며, 출력은 프로토타입이 검증을 통과했다는 전제에서 정식 CR(change request, 변경 요청)입니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/prototype-midput.png" alt="프로토타입 아티팩트 스크린샷" loading="lazy">
  <figcaption>팀이 아이디어를 시험해 보도록 돕는 프로토타입 미드풋.</figcaption>
</figure>

<p>열려 있는 설계 선택지가 많은 무언가를 만들기 전에, 우리 팀의 한 엔지니어는 Claude에게 모든 설계 결정을 하나의 아티팩트에 담아 달라고 요청했습니다. 각 결정에는 설명, 다이어그램, 예시, 그리고 근거를 곁들인 Claude의 추천안이 들어 있었습니다.</p>

<p>다음 날 아침 그 엔지니어는 자신의 선택을 제출했는데, 몇 가지는 Claude의 추천을 뒤집었습니다. 그러자 Claude가 저장소(repo)에서 구현을 시작했습니다. 미드풋은 제 역할을 다했고, 엔지니어는 이 형식이 꽤 마음에 들어서 나중에 다시 실행할 수 있도록 Claude에게 스킬로 저장하게 했습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/design-decisions.png" alt="설계 결정 아티팩트 스크린샷" loading="lazy">
  <figcaption>선택지마다 Claude의 추천이 달린 설계 결정 아티팩트. 나중에 스킬로 저장되었습니다.</figcaption>
</figure>

<h2 id="living">살아 있는 아티팩트는 사람들이 다시 찾아올 이유가 됩니다</h2>

<p>어떤 아티팩트는 그것이 지원하는 작업이 계속되는 동안 내내 쓸모가 있습니다. 아래의 각 예시는 루틴이나 커넥터의 라이브 데이터를 통해 최신 상태를 유지합니다.</p>

<h3>늘 최신인 문서</h3>

<p>팀이 어떤 프로젝트나 프로그램의 현황을 논의할 때는 그 트래커를 가리킵니다. 액션 아이템을 번호로 부르고, 매주 정리(weekly recap)할 때마다 트래커 링크를 겁니다. Claude Tag의 루틴이 트래커를 최신 상태로 유지하고, 우리는 모든 변경을 기록해 두기 때문에 시간이 지나며 상황이 어떻게 바뀌었는지 이력을 볼 수 있습니다.</p>

<h3>상시 대시보드</h3>

<p>제품을 출시하면 우리 데이터 사이언스 팀은 Claude Data로 대시보드 아티팩트를 만듭니다. 이 대시보드는 커넥터를 통해 라이브 데이터를 가져오므로 KPI와 추세선을 추적할 수 있습니다. 이 대시보드 아티팩트는 팀이 제품에 대해 아는 것의 기준점이 되고, 팀은 계속 이곳으로 돌아옵니다. 다른 지표를 추적하고 싶으면 Claude에게 추가해 달라고 요청합니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/standing-dashboard.png" alt="상시 대시보드 아티팩트 스크린샷" loading="lazy">
  <figcaption>커넥터를 통해 라이브 데이터를 가져오는 상시 대시보드 아티팩트.</figcaption>
</figure>

<h3>개인 리뷰 큐</h3>

<p>중요한 변경을 많이 리뷰하는 우리 엔지니어 한 명은 자신의 리뷰를 기다리는 모든 변경을 나열한 아티팩트를 갖고 있습니다. 이 아티팩트는 UX 흐름을 담은 짧은 동영상을 포함해 각 변경의 이전·이후 상태를 보여 줍니다. Claude는 예약 작업(scheduled tasks, 이전 이름은 루틴, 리서치 프리뷰)으로 이 아티팩트를 최신 상태로 유지합니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/review-queue.png" alt="개인 리뷰 아티팩트 스크린샷" loading="lazy">
  <figcaption>각 변경의 이전·이후 상태가 담긴 개인 리뷰 큐.</figcaption>
</figure>

<h3>살아 있는 아티팩트를 최신으로 유지하기</h3>

<ul>
  <li><strong>링크는 하나.</strong> <a href="https://code.claude.com/docs/en/artifacts">게시한 업데이트는 매번</a> 같은 URL에서 새 버전이 되며, 새로 시작한 세션에서도 기존 아티팩트를 업데이트할 수 있습니다.</li>
  <li><strong>라이브 데이터.</strong> 아티팩트는 누군가 방문할 때마다 <a href="https://code.claude.com/docs/en/artifacts#pull-live-data-with-mcp-connectors">커넥터를 호출</a>할 수 있습니다. 기본적으로 이 호출은 게시자의 커넥터가 아니라 각 열람자 본인의 커넥터를 사용합니다.</li>
  <li><strong>저장된 데이터.</strong> 아티팩트는 <a href="https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them">방문 사이에 정보를 저장</a>할 수 있으며, 열람자마다 개인적으로 저장하거나 팀원들과 공유할 수 있습니다. 저장 용량은 기본적으로 100MB로 제한됩니다. 더 많은 공간이 필요하다면 별도의 백엔드를 두고 커넥터를 통해 노출하기를 권장합니다.</li>
  <li><strong>예약 작업(이전 이름은 루틴).</strong> 이미 게시한 아티팩트에 <a href="https://code.claude.com/docs/en/routines">예약 작업</a>을 연결해 최신 상태로 유지할 수 있습니다. 담당자의 노트북이 닫혀 있어도 계속 실행되도록 루틴은 <a href="https://code.claude.com/docs/en/claude-code-on-the-web">클라우드</a>에서 실행하세요.</li>
</ul>

<p>이 기능들 대부분은 유료 플랜에서 Claude Code와 웹·데스크톱용 Claude 앱 모두에서 동작합니다.</p>

<h2 id="save-before-discard">일회성 아티팩트를 버리기 전에 프롬프트나 레이아웃을 남겨 두세요</h2>

<p>위에서 든 예시 중 몇몇 아티팩트는 수명이 짧았지만, 우리는 그 일부를 나중에 다시 쓰려고 남겨 두었습니다.</p>

<p>Claude에게 모든 설계 결정을 하나의 아티팩트에 담게 했던 엔지니어(“미드풋” 참고)는 그 형식을 다시 실행할 수 있는 스킬로 남겼습니다. 한 사용자 리서처는 자유 서술형 설문 응답을 탐색하는 아티팩트를 만들었습니다. 처음에는 스냅샷으로 시작했지만 주제 목록과 필터는 남겨 둘 가치가 있었기 때문에, 다음 날 팀의 상설 리서치 도구로 옮겨졌습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-the-claude-code-team-uses-artifacts/survey-explorer.png" alt="설문 탐색 아티팩트 스크린샷" loading="lazy">
  <figcaption>자유 서술형 설문 응답을 주제별로 탐색하는 아티팩트.</figcaption>
</figure>

<p>일회성 아티팩트를 떠나보내기 전에, 프롬프트나 레이아웃이 남겨 둘 만한지 확인하세요.</p>

<h2 id="getting-started">시작하기</h2>

<p>아티팩트를 만들려면 Claude에게 요청하면서 무엇을 보고 싶은지 설명하세요. 첫 버전을 받고 나면 평범한 말로 수정을 요청할 수 있습니다.</p>

<p>아직 한 번도 만들어 본 적이 없다면 여기서 시작하세요.</p>

<pre class="prompt"><code>[보고 싶은 것]을 보여 주는 아티팩트를 만들어 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트</summary>
<pre class="prompt"><code>Make an artifact that shows [what you want to see].</code></pre></details>

<p>살아 있는 아티팩트에는 관리도 필요합니다. 두 가지 방법으로 설정할 수 있습니다.</p>

<ul>
  <li><strong>커넥터</strong>는 누군가 아티팩트를 열 때마다 <a href="https://code.claude.com/docs/en/artifacts#pull-live-data-with-mcp-connectors">라이브 데이터</a>를 가져옵니다.</li>
  <li><strong>예약 작업</strong>은 Claude가 정해진 주기로 <a href="https://code.claude.com/docs/en/routines">아티팩트를 업데이트</a>하게 합니다.</li>
</ul>

<p>살아 있는 아티팩트를 요청하면 이런 모습입니다.</p>

<pre class="prompt"><code>우리 팀이 매일 쓸 수 있는 아티팩트를 만들어 줘. [커넥터]에서 라이브 데이터를 가져오고, 데이터가 마지막으로 갱신된 시각을 보여 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트</summary>
<pre class="prompt"><code>Make an artifact my team can use daily. Pull live data from [connector], and show when the data was last refreshed.</code></pre></details>

<p>여러분의 팀이 아티팩트를 만든다면, 어떤 것을 남겼고 어떤 것을 버렸는지, 그리고 여러분과 팀에게 아티팩트가 더 좋아지려면 우리가 무엇을 하면 좋을지 알려 주세요.</p>

<p><em>자신들의 작업을 소개하도록 허락해 준 Erik Olesund, Jane Leibrock, Celeste Ridlen, JB Lau, Euan Lau, Lily Zhao, 그리고 글을 검토해 준 Aleksandra Todorova, Addy Osmani, Lydia Hallie에게 감사드립니다.</em></p>

<p class="note"><em>이 글의 모든 이미지는 설명을 위한 예시일 뿐이며, 실제 데이터나 정보를 담고 있지 않습니다.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
