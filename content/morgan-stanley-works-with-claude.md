---
slug: "morgan-stanley-works-with-claude"
title: "모건 스탠리, Claude와 함께 재무 불일치를 조사하고 펀드 관리를 돕다"
nav: "모건 스탠리의 Claude 에이전트 · 월말 장부 마감 때 컨트롤러가 여러 시스템에 걸쳐 불일치(브레이크) 추적, Claude Sonnet 4.6으로 5개월 안에 에이전트 개발·프로덕션 운영(첫 달 브레이크 1만 8,000건 조사·원인 파악, 검토용 조치 제안), Opus 5.5로 이전 계획, CFO Sharon Yeshaya 인용, 모건 스탠리 펀드 서비스(헤지펀드 350곳+·관리 자산 약 1조 달러)는 일일 대사·월간 NAV·투자자 서비스·재무 보고·세무에 Opus 5.5 에이전트, CEO Jessica Zoob “사업 자체를 에이전트화”, 감독·통제·결과 책임은 사람, 공유 기술·테스트·모니터링으로 기존 에이전트 재사용"
main: "Claude blog"
cat: "Enterprise"
date: "2026-12-18"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 2993
---

<!-- rendered HTML -->
<header>
  <h1>모건 스탠리, Claude와 함께 재무 불일치를 조사하고 펀드 관리를 돕다</h1>
  <div class="meta">
    2026년 12월 18일
    · 카테고리: Enterprise
    · 읽는 시간: 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/morgan-stanley-works-with-claude">Morgan Stanley works with Claude to investigate financial differences and help fund administration</a>
    </span>
  </div>
</header>

<p class="lede">모건 스탠리(Morgan Stanley)는 Anthropic과 함께 정보를 추적하고 예외 사항을 조사하는 에이전트를 만들어, 재무·펀드 전문가들이 자신의 판단이 필요한 일에 더 많은 시간을 쓸 수 있게 했습니다.</p>

<p><a href="https://www.morganstanley.com/" target="_blank" rel="noopener noreferrer">모건 스탠리</a>가 매달 장부를 마감할 때면, 컨트롤러(controller)라고 불리는 재무 담당자들은 여러 시스템에 걸쳐 정보를 추적하며 일부 기록이 왜 서로 맞지 않는지 밝혀냅니다. 모건 스탠리는 Anthropic과 함께 이들의 조사를 돕는 AI 에이전트를 만들었습니다. 사용 첫 달에 이 에이전트는 여러 시스템에 걸쳐 1만 8,000건의 불일치, 금융 업계에서 브레이크(break)라고 부르는 항목을 처리하며 이를 조사하고 원인을 찾아냈습니다.</p>

<p>헤지펀드를 위한 핵심 백오피스(back-office) 업무를 제공하는 모건 스탠리 펀드 서비스(Morgan Stanley Fund Services, MSFS)도 Claude와 함께 일하고 있습니다. 고객별 규칙과 예외는 팀이 매일 헤쳐 나가야 하는 워크플로에 단계를 더합니다. <a href="https://claude.com/solutions/agents" target="_blank" rel="noopener noreferrer">Claude 기반 에이전트</a>는 그런 규칙을 처리하고, 예외를 조사하고, 복잡한 프로세스를 해결해 나가는 일을 도울 수 있습니다. 두 사업 모두에서 에이전트는 모건 스탠리 사람들에게 분석과 판단에 쓸 시간을 더 많이 만들어 줍니다.</p>

<h2 id="investigating-breaks-in-finance">재무 부문의 브레이크 조사</h2>

<p>모건 스탠리는 5개월이 채 안 되는 기간에 Anthropic과 함께 Claude Sonnet 4.6을 사용하는 에이전트를 개발했습니다. 현재 프로덕션에서 운영 중인 이 에이전트는 컨트롤러의 전문성을 바탕으로 브레이크 조사를 돕고, 컨트롤러가 검토할 조치를 제안합니다. 덕분에 컨트롤러는 분석과 판단, 전략적 의사결정에 더 많은 시간을 쓸 수 있습니다. 모건 스탠리는 이 에이전트를 더 강력한 모델인 Claude Opus 5.5로 옮길 계획입니다.</p>

<p>모건 스탠리는 이제 엄격한 감독을 유지하면서, 컨트롤러의 전문성을 상품·프로세스·재무 통제(financial control) 전반의 에이전트에 더 많이 담아내고 있습니다.</p>

<blockquote>“우리는 더 이상 AI가 무엇을 할 수도 있을지를 이야기하지 않습니다. AI가 프로덕션에서 실제로 작동하며 재무 부문에서 가장 시간이 많이 드는 일들을 해결하는 모습을 보고 있습니다.” 모건 스탠리 최고재무책임자(CFO) 샤론 예샤야(Sharon Yeshaya)의 말입니다. “Anthropic과 함께 우리는 컨트롤러들의 전문성을 완전히 새로운 방식으로 활용하고 있습니다. 문제를 더 빨리 해결하고, 통제를 강화하며, 우리 사람들이 가장 중요한 판단과 인사이트에 집중할 시간을 더 많이 주고 있습니다. 그리고 이제 막 시작일 뿐입니다.”</blockquote>

<h2 id="applying-agents-across-fund-administration">펀드 관리 전반에 에이전트 적용하기</h2>

<p>모건 스탠리 펀드 서비스는 전 세계 350곳이 넘는 헤지펀드 고객을 위해 장부와 기록 관리부터 펀드 가치 산정, 투자자 서비스에 이르는 핵심 업무를 운영합니다. 관리 자산(assets under administration)은 1조 달러에 가깝습니다. 이 사업부는 일일 대사(reconciliation), 월간 순자산가치(NAV) 산정 프로세스, 투자자 서비스, 재무 보고, 세무 전반에 Opus 5.5 기반 에이전트를 녹여 넣고 있습니다.</p>

<p>헤지펀드가 복잡해질수록 이를 관리하는 데는 대개 더 많은 수작업이 필요합니다. MSFS는 에이전트를 사용해 그 일을 맡기고, 고객이 성장하는 만큼 더 빠르게 서비스하고 있습니다.</p>

<blockquote>“AI 에이전트는 펀드 관리의 경제학을 근본적으로 바꿀 잠재력을 갖고 있습니다.” 모건 스탠리 펀드 서비스 최고경영자(CEO) 제시카 주브(Jessica Zoob)의 말입니다. “지금까지는 새 고객이 늘고 복잡성이 한 겹 더해질 때마다 수작업도 늘어났습니다. Claude와 함께라면 그 연결 고리를 끊기 시작할 수 있습니다. 복잡성을 워크플로 안에서 흡수해 고객과 함께 성장하고, 더 좋고 더 빠르게 서비스할 수 있죠. 우리의 목표는 개별 작업을 자동화하는 데 그치지 않고 사업 자체를 에이전트화(agentify)하는 것입니다.”</blockquote>

<p>두 사업 모두에서 감독, 통제, 결과에 대한 책임은 여전히 모건 스탠리의 전문가들에게 있습니다. 공유 기술, 테스트, 모니터링 덕분에 팀은 매번 처음부터 시작하지 않고 기존 에이전트 위에 쌓아 올릴 수 있습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
