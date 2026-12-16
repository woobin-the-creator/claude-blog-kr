---
slug: "claude-science-easier-to-use-and-share"
title: "Claude Science를 더 쉽게 쓰고 공유하기"
nav: "Claude Science, 독립 앱에서 Claude(웹·데스크톱) 안으로 · 과학 DB 검색·내 클러스터에서 장시간 분석·GPU 작업·재현 가능한 그림(코드 동봉), Team·Enterprise 작업 공유, 설치 불필요·다른 컴퓨터·모바일에서 진행 확인, 사례(천체물리 전천 자외선 지도 며칠·화학 QC 시료 25분 내 순도 96.4% vs 96.33%·물리 9루프 산란 진폭), 독립 앱은 Pro·Max·Ultra·Team 2026-12-16·Enterprise 2027-01-08까지, 작업은 로컬 저장이라 claude.ai/move-claude-science로 직접 이전(Team·Enterprise는 관리자 허용 필요), 연결한 클러스터는 재설정, 베타·유료 플랜 포함·가격 변동 없음, 생명과학 플러그인(PubMed·UniProt·GEO)·생명과학 검증 프로그램"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-15"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 4599
---

<!-- rendered HTML -->
<header>
  <h1>Claude Science를 더 쉽게 쓰고 공유하기</h1>
  <p>이제 연구자들은 Claude 안에서 다른 프로젝트·도구와 함께 Claude Science를 사용할 수 있습니다.</p>
  <div class="meta">
    2026년 12월 15일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Science
    · 읽는 시간 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-science-easier-to-use-and-share">Making Claude Science easier to use and share</a>
      (한글 번역본)</span>
  </div>
</header>

<nav class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#how-to-move-existing-work">기존 작업을 옮기는 방법</a></li>
    <li><a href="#availability">제공 범위</a></li>
  </ol>
</nav>

<p>Claude Science가 독립 실행형 앱(standalone app)에서 웹과 데스크톱의 Claude 안으로 옮겨 오며, 핵심 기능도 함께 따라옵니다. 과학 데이터베이스를 검색하고, 내 컴퓨팅 클러스터에서 몇 시간씩 걸리는 분석과 GPU 작업을 돌리고, 원시 데이터(raw data)를 재현 가능한 그림(figure)으로 바꿀 수 있습니다. 모든 그림에는 그것을 만든 코드가 함께 딸려 오므로, 결과에 어떻게 도달했는지 확인할 수 있습니다.</p>

<p>Claude 안으로 옮겨 오면서 <a href="https://claude.com/product/claude-science" target="_blank" rel="noopener noreferrer">Claude Science</a>는 더 쓰기 쉬워지기도 합니다. Team과 Enterprise 플랜에서는 이제 작업을 공유해 동료가 내가 멈춘 지점부터 이어서 할 수 있습니다. 따로 설치할 소프트웨어가 없으며, 한 번 설정해 두면 다른 컴퓨터나 Claude 모바일 앱에서 오래 걸리는 분석의 진행 상황을 확인할 수 있습니다.</p>

<p>Claude Science는 천체물리학, 화학, 물리학 같은 분야에서 쓰여 왔습니다.</p>
<ul>
  <li><a href="https://www.anthropic.com/research/the-missing-map-of-the-sky" target="_blank" rel="noopener noreferrer">천체물리학(Astrophysics)</a>: 각각 하늘의 일부만 다루는 관측 자료(survey)들을 결합하고 보정(calibration)한 다음, 한 번도 관측되지 않았던 약 3분의 1을 예측해 최초의 전천(full-sky) 자외선 지도를 만들었습니다. 사람이 손으로 하면 몇 주가 걸리던 일을 며칠 만에 해냈습니다.</li>
  <li><a href="https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow" target="_blank" rel="noopener noreferrer">화학(Chemistry)</a>: 일상적인 품질 관리(quality-control) 시료의 원시 데이터 파일을 25분도 안 걸려 처리하고 해석했습니다. 결과는 실험실 자체 처리 결과와 일치했으며, 순도는 실험실의 96.33%에 대해 96.4%로 측정되었습니다.</li>
  <li><a href="https://www.anthropic.com/research/yes-claude-can-do-nine-loops" target="_blank" rel="noopener noreferrer">물리학(Physics)</a>: 간단한 프롬프트 하나로 9루프(nine-loop) 산란 진폭(scattering amplitude)을 계산해, 이전 기록보다 한 루프 더 나아갔습니다. 그 기록을 세우는 데 참여했던 물리학자가 결과를 검증했습니다.</li>
</ul>

<p>앞으로도 과학 연구를 위해 특별히 만든 새 기능을 계속 추가할 예정입니다. 이달 초 앱 사용자와 관리자에게 안내했듯이, 독립 실행형 Claude Science 앱은 Pro, Max, Ultra, Team 플랜에서는 2026년 12월 16일까지, Enterprise 플랜에서는 2027년 1월 8일까지 사용할 수 있습니다.</p>

<h2 id="how-to-move-existing-work">기존 작업을 옮기는 방법</h2>
<p>앱 접근이 종료되어도 Claude Science 앱에서 한 작업은 삭제되지 않습니다. 이 작업은 Claude 계정이 아니라 Claude Science 앱이 설치된 컴퓨터나 서버에 저장되어 있기 때문에, Anthropic이 자동으로 옮길 수는 없습니다. 프로젝트, 채팅, 파일, 프로젝트 메모리를 Claude로 옮기려면, 앱을 사용하던 컴퓨터에서 <a href="https://claude.ai/move-claude-science" target="_blank" rel="noopener noreferrer">claude.ai/move-claude-science</a>로 이동하세요.</p>
<ul>
  <li><strong>Pro, Max, Ultra 플랜</strong>: 언제든지 작업을 옮길 수 있습니다.</li>
  <li><strong>Team, Enterprise 플랜</strong>: 먼저 관리자가 작업 이전을 허용해야 할 수도 있습니다.</li>
</ul>
<p>실험실 장비나 클러스터를 연결해 두었다면, <a href="https://claude.com/docs/claude-science-in-claude/your-own-compute" target="_blank" rel="noopener noreferrer">다시 설정</a>해야 합니다.</p>

<h2 id="availability">제공 범위</h2>
<p>Claude Science는 베타 단계이며 유료 플랜에 포함되어 있고, 가격 변동은 없습니다.</p>
<ul>
  <li><strong>Pro, Max, Ultra 플랜:</strong> <a href="https://claude.ai/science" target="_blank" rel="noopener noreferrer">claude.ai/science</a>에서 켜세요.</li>
  <li><strong>Team, Enterprise 플랜:</strong> 소유자(owner)가 <a href="https://claude.ai/admin-settings/claude-science" target="_blank" rel="noopener noreferrer">조직 설정(organization settings)</a>에서 켤 수 있으며, 관리자(admin)가 실험실 컴퓨터로의 연결을 허용해야 할 수도 있습니다. 그다음 구성원은 <a href="http://claude.ai/science" target="_blank" rel="noopener noreferrer">claude.ai/science</a>에서 켤 수 있습니다. 아직 조직에서 사용할 수 없다면 <a href="https://claude.com/docs/claude-science/migration-faq" target="_blank" rel="noopener noreferrer">FAQ</a>를 참고하세요.</li>
</ul>

<p><strong>생명과학 연구를 위해</strong></p>
<p><a href="https://claude.com/docs/claude-science-in-claude/connectors-and-skills" target="_blank" rel="noopener noreferrer">생명과학 플러그인(life sciences plugins)</a>을 추가해 Claude를 PubMed, UniProt, GEO 같은 데이터베이스에 연결하세요. 생물학 연구를 하는 조직은 저희 <a href="https://www.anthropic.com/news/life-sciences-verification-program" target="_blank" rel="noopener noreferrer">생명과학 검증 프로그램(Life Sciences Verification Program)</a>에 <a href="https://claude.com/form/life-sciences-verification-program" target="_blank" rel="noopener noreferrer">신청</a>할 수도 있습니다. 이 프로그램은 Claude가 사용하는 안전장치(safeguards)를 조정해, 해당 팀들이 더 넓은 범위의 작업을 할 수 있게 해 줍니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
