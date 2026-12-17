---
slug: "claude-for-microsoft-365-enterprise"
title: "Claude for Microsoft 365를 한 단계 더 발전시키다"
nav: "Claude for Microsoft 365 업데이트 · Claude for Outlook 모든 유료 플랜 정식 출시(Excel·PowerPoint·Word에 합류), Outlook 읽지 않은 메일 정리·답장 초안·글쓰기 스타일 피드백 저장·반복 회의 지원, Word 수정 표시 재설계(변경 내용 추적 한곳에서 수락/거부·확장 사이드바, 법무팀 계약서), PowerPoint 회사 템플릿 준수·데이터에 맞는 차트·여러 슬라이드 동시 작업(첫 슬라이드=스타일 가이드), Bain·PwC 인용, Enterprise 보안 통제(Compliance API 세션 검토·OpenTelemetry 수집기·고객 관리형 키·Purview 민감도 레이블 차단), M365 관리 센터 설치(목록 2개), Bedrock·Vertex AI·Foundry·자체 게이트웨이 고객은 Enterprise Admin Console(베타)"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-16"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 4140
---

<!-- rendered HTML -->
<header>
  <h1>Claude for Microsoft 365를 한 단계 더 발전시키다</h1>
  <div class="meta">
    2026년 12월 16일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Enterprise
    · 읽는 시간 3분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-for-microsoft-365-enterprise">Advancing Claude for Microsoft 365</a>
      (한글 번역본)</span>
  </div>
</header>

<p><a href="https://marketplace.microsoft.com/en-us/product/WA200010724?tab=Overview">Claude for Outlook</a>이 이제 모든 유료 플랜에서 정식 출시(GA)되어, <a href="https://marketplace.microsoft.com/en-us/product/WA200010725">Claude for Excel, PowerPoint, Word</a>와 나란히 제공됩니다.</p>

<p>또한 Word의 수정 표시(redlining)를 새로 설계했고, PowerPoint에서 Claude가 덱을 만드는 방식도 개선했습니다.</p>

<h3 id="new-in-outlook-word-powerpoint">Outlook, Word, PowerPoint의 새로운 기능</h3>

<p><strong>Outlook의 이메일과 회의.</strong> Claude는 읽지 않은 이메일을 따라잡고 답장 초안을 작성하는 일을 돕습니다. 이번 업데이트로, 초안이 내 글쓰기 스타일과 맞지 않을 때(예를 들어 너무 격식을 차렸거나 너무 길 때) Claude에게 그렇다고 말하고, 그 피드백을 저장해 앞으로의 이메일 초안에 반영하게 할 수 있습니다. 반복 회의(recurring meetings) 지원도 추가했습니다.</p>

<p><strong>Word의 수정 표시(redlining).</strong> 특히 계약서를 다루는 법무팀을 위해, Claude의 수정 내용을 더 쉽게 따라갈 수 있게 만들고 싶었습니다. 이제 Claude의 변경 내용 추적(tracked changes)이 한곳에 모여 표시되어, 하나씩 수락하거나 거부할 수 있습니다. 또한 확장된 사이드바가 채팅 옆에 수정 내용을 보여 주므로, 어떤 수정에 대해 궁금한 점이 있으면 바로 물어볼 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-for-microsoft-365-enterprise/word-redlining.png" alt="Word에서 Claude의 변경 내용 추적 목록과 확장된 사이드바" loading="lazy">
  <figcaption>이제 Claude는 모든 변경 내용 추적을 한곳에 나열하고, 채팅 옆의 확장된 사이드바에 수정 내용을 보여 줍니다. 이 스크린샷은 설명을 위해 데모 정보로 생성한 것입니다.</figcaption>
</figure>

<p><strong>PowerPoint의 덱 작성.</strong> 이제 Claude는 회사 템플릿을 더 잘 따르고, 데이터에 맞는 차트를 더 잘 고릅니다. 또한 여러 슬라이드를 동시에 작업할 수 있으며, 처음 만든 슬라이드를 나머지 덱의 스타일 가이드로 삼습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-for-microsoft-365-enterprise/powerpoint-deck.png" alt="PowerPoint 덱을 작업 중인 Claude" loading="lazy">
  <figcaption>Claude가 PowerPoint 덱을 작업하는 모습을 보여 주는 예시 스크린샷입니다.</figcaption>
</figure>

<div class="cust">
  <blockquote>“내부 평가(eval)에서 Claude for PowerPoint의 개선은 분명했습니다. 기본적인 서식뿐 아니라 시각적 완성도에서도 향상이 있었습니다. 저희 컨설턴트들도 이를 체감하고 있으며, 레이아웃 이해가 눈에 띄게 좋아졌고 슬라이드가 실제 사용 가능한 수준에 더 가까워졌다고 말합니다.”</blockquote>
  <p class="who">Abhirath Sharma, Manager, TSG Product Management, Bain &amp; Company</p>
</div>

<div class="cust">
  <blockquote>“PwC에서는 팀들이 매일 이미 사용하는 Microsoft 365 도구 안에서 Claude for PowerPoint를 쓰면서, 복잡한 분석을 고객을 위한 명확하고 설득력 있는 이야기로 바꾸는 기준을 높이고 있습니다. 구성원들은 고객이 큰 가치를 느끼는 곳, 즉 사고를 검증하고, 인사이트를 날카롭게 다듬고, 권고안을 구체화하는 데 힘을 쏟습니다. 모든 결과물은 고객에게 전달되기 전에 여전히 사람의 검토를 거칩니다. 이것이 저희가 신뢰를 바탕으로 AI를 확장하는 방식입니다.”</blockquote>
  <p class="who">Sanjay Subramanian, Anthropic Alliance Leader 겸 Principal, PwC US</p>
</div>

<h3 id="security-controls">보안팀을 위한 통제 기능</h3>

<p>Enterprise 플랜에서는 보안팀이 <a href="https://support.claude.com/en/articles/13015708-access-the-compliance-api">Compliance API</a>로 추가 기능(add-in) 세션을 검토하거나, 활동 내역을 자체 <a href="https://support.claude.com/en/articles/14447276-configure-a-custom-opentelemetry-collector-for-office-agents">OpenTelemetry 수집기(collector)</a>로 스트리밍할 수 있습니다. 또한 고객 관리형 키(customer-managed keys)로 추가 기능 데이터를 암호화할 수 있습니다. <a href="https://claude.com/resources/articles/microsoft-purview-sensitivity-labels">Microsoft Purview</a>를 사용한다면, 어떤 민감도 레이블을 접근 금지로 할지 선택할 수 있습니다.</p>

<h3 id="getting-started">시작하기</h3>

<p>관리자는 Microsoft 365 관리 센터(admin center)에서 추가 기능을 설치할 수 있습니다. <a href="https://marketplace.microsoft.com/en-us/product/WA200010725">Excel, PowerPoint, Word</a>용 목록이 하나 있고, <a href="https://marketplace.microsoft.com/en-us/product/WA200010724?tab=Overview">Outlook</a>용 목록이 따로 있습니다. 배포 계획에 도움이 필요하면 <a href="https://claude.com/contact-sales">영업팀에 문의하세요</a>.</p>

<p>Amazon Bedrock, Google Cloud Vertex AI, Microsoft Foundry, 또는 자체 게이트웨이를 통해 Claude를 사용하는 고객은 이제 <a href="https://claude.com/docs/office-agents/admin-console">Enterprise Admin Console</a>(베타)에서 추가 기능을 관리할 수 있습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
