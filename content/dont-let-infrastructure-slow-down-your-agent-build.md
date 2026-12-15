---
slug: "dont-let-infrastructure-slow-down-your-agent-build"
title: "인프라 때문에 에이전트 구축이 늦어지지 않게 하세요"
nav: "인프라 때문에 에이전트 구축이 늦어지지 않게 · FDE 15명 중 14명이 시작 시점에 인프라 없었다(데이터 접근 약 5개월·프로덕션 MCP 서버 약 2개월), 도구 호출 약 100만 건 중 절반이 소프트웨어 엔지니어링, 매입채무 송장 예외 에이전트 예시, 프로덕션 준비 스택 7가지(백엔드 접근·용량, 테스트 케이스 스키마·데이터 수집, MCP 게이트웨이, 런타임, 관측성 플랫폼, 평가 하네스, 릴리스 CI/CD), 고정 사본으로 종결 건=정답 데이터, 전문가는 실제 사례로 규칙화, 자기 개선 루프·홀드아웃, 첫 주 요청 표·점검 질문 9개, 다 필요 없는 경우(프로토타입·단일 호출·정적 문서·빠른 성과)"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-14"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .lede { color:#333; font-size: 1.05rem; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  h3 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h4 { font-size: 1.02rem; margin: 24px 0 8px; }"
has_markdown: false
markdown_length: 0
html_length: 18689
---

<!-- rendered HTML -->
<header>
  <h1>인프라 때문에 에이전트 구축이 늦어지지 않게 하세요</h1>
  <p class="lede">엔터프라이즈 에이전트 프로젝트가 늦어지는 이유는 에이전트를 만들기가 너무 어려워서인 경우가 드뭅니다. 그보다는 데이터, 접근 권한, 인프라에 막혀 있는 경우가 더 많습니다.</p>
  <div class="meta">
    2026년 12월 14일
    · 카테고리: Best practices
    · 제품: Claude Platform
    · 글: Alexander Bricken
    · 읽는 시간 20분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build">Don't let infrastructure slow down your agent build</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#sample-project">예시 프로젝트</a></li>
    <li><a href="#the-production-ready-stack">프로덕션 준비가 된 스택</a></li>
    <li><a href="#what-each-component-does-and-what-happens-without-it">각 구성 요소가 하는 일, 그리고 없으면 벌어지는 일</a></li>
    <li><a href="#what-to-request-in-week-one">첫 주에 요청할 것</a></li>
    <li><a href="#when-you-don-t-need-all-of-this">이 모든 것이 필요하지 않은 경우</a></li>
    <li><a href="#acknowledgements">감사의 말</a></li>
  </ol>
</div>

<p><em><a href="https://claude.com/resources/collections/notes-from-the-field">“현장 노트(Notes from the Field)” 시리즈</a>에서는 Anthropic의 포워드 디플로이드 엔지니어(forward deployed engineer)와 기술 배포 리드들이 실제 고객 배포에서 얻은 모범 사례를 공유합니다.</em></p>

<p>에이전트가 프로덕션 준비를 마쳤다고 할 수 있는 때는, 하나의 거버넌스된(governed) 경로로 시스템에 접근하고, 실행할 때마다 트랜스크립트(transcript)를 기록하며, 현실적인 비즈니스 데이터로 품질 eval 결과를 갖고 있을 때입니다.</p>

<p>저희 경험상 프로젝트를 늦추는 것은 에이전트 자체인 경우가 드뭅니다. 지연은 에이전트를 둘러싼 인프라에서 생기고, 그 인프라는 보통 여러 다른 팀의 소관입니다. 저희도 이것을 힘들게 배웠습니다. 에이전트를 처음 만들기 시작했을 때 저희 역시 똑같은 조율 문제에 부딪혔고, 무엇을 요청해야 하는지도 몰랐습니다. 이것은 지금도 저희가 가장 자주 보는 패턴입니다.</p>

<p>저희 포워드 디플로이드 엔지니어 15명에게 최근 배포에 대해 물었을 때, 14명이 작업을 시작할 때 에이전트에 필요한 인프라가 갖춰져 있지 않았다고 답했습니다. 한 프로젝트에서는 데이터 접근에 약 5개월이 걸렸고, 다른 프로젝트에서는 프로덕션 MCP 서버를 갖추는 데 약 2개월이 걸렸습니다.</p>

<p>이 문제는 만들어지는 에이전트의 유형에도 드러납니다. 올해 초 저희는 공개 API에서 에이전트가 실행한 <a href="https://www.anthropic.com/research/measuring-agent-autonomy">도구 호출 약 100만 건을 분석했습니다</a>. 거의 절반이 소프트웨어 엔지니어링을 위한 것이었습니다. 재무, 영업, 고객 서비스는 각각 몇 퍼센트에 불과했습니다.</p>

<p>저희는 그 이유 중 하나가, 소프트웨어 팀은 에이전트에 필요한 것을 이미 갖고 있기 때문이라고 생각합니다. 에이전트가 읽을 수 있는 코드, 실행할 장소, 그리고 작업이 맞았는지 보여 주는 테스트입니다. 엔터프라이즈의 대부분의 팀은 이런 것을 갖추고 시작하지 않습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/request-dependencies-early.png" alt="의존성을 일찍 요청하면 개발 수명 주기가 빨라진다.">
  <figcaption>그림 1. 의존성을 일찍 요청하면 개발 수명 주기가 빨라집니다.</figcaption>
</figure>

<p>문제는 각 요구 사항(전문가의 지식, 프로덕션 데이터, 내부 시스템 접근 권한 등)이 대개 다른 팀에 달려 있어서 조직적인 지연이 생긴다는 점입니다. 이 지연은 누적되고, 결국 에이전트를 프로덕션에 올리기까지의 전체 기간에 몇 달을 더하게 됩니다.</p>

<p>이 글에서는 엔터프라이즈에 필요한 주요 인프라 요소와, 팀이 첫 eval 실행에서야 빠진 것을 발견하지 않도록 그것들을 갖추는 방법을 설명합니다.</p>

<h2 id="sample-project">예시 프로젝트</h2>

<p>이 글 전체에서 저희는 <strong>한 제조업체의 매입채무(accounts payable) 팀을 돕는 가상의 에이전트</strong>를 따라갑니다. 이 에이전트는 송장 예외(invoice exception)를 조사합니다. 송장 예외란 공급업체 송장이 그 뒤에 있는 구매 주문서(purchase order)나 입고 기록(goods receipt)과 일치하지 않는 경우를 말합니다.</p>

<p>에이전트는 예외 건마다 세 문서를 모두 읽고, 공급업체의 계약 조건을 조회하고, 원인(입고 기록 누락, 운송비 청구, 중복 송장)을 판단한 뒤, 해결 방안을 제안합니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/call-workflow-agent.png" alt="단일 LLM 호출, 워크플로, 에이전트의 차이.">
  <figcaption>그림 2. 단일 호출은 그 출력을 기대 출력과 비교해 테스트할 수 있습니다. 워크플로는 코드로 정해진 경로를 따르므로 각 단계를 같은 방식으로 테스트할 수 있습니다. 에이전트는 여러 단계에 걸쳐 시스템에 작용하므로, 테스트하려면 호출할 도구, 그 도구 뒤의 데이터, 그리고 무엇이 바뀌었는지 확인할 방법이 필요합니다.</figcaption>
</figure>

<h2 id="the-production-ready-stack">프로덕션 준비가 된 스택</h2>

<p>프로덕션 준비가 된 에이전트(그리고 그 eval)는 다음 인프라 요소에 의존합니다.</p>

<ol>
  <li><strong>백엔드 접근 권한과 용량(capacity)</strong>은 에이전트가 시스템에 과부하를 주지 않으면서 API로 시스템을 호출할 방법을 제공합니다.</li>
  <li><strong>테스트 케이스 스키마와 데이터 수집(data intake)</strong>은 전문가가 첫 테스트 케이스를 바로 기여할 수 있게 해 줍니다. 그다음 실제 데이터의 고정 사본(frozen copy)이 같은 스키마로 현실적인 입력과 기대 출력을 더해 줍니다.</li>
  <li><strong>MCP 게이트웨이</strong>는 에이전트가 시스템에 접근하는 하나의 거버넌스된 방법을 제공하고, 호출이 고정 사본으로 갈지 프로덕션으로 갈지를 결정합니다.</li>
  <li><strong>에이전트 런타임</strong>은 에이전트를 대규모로, eval에서와 프로덕션에서 똑같은 방식으로 실행합니다.</li>
  <li><strong>관측성(observability) 플랫폼</strong>은 모든 트랜스크립트를 그것을 만든 버전 정보와 함께 보관하고, 전문가가 이를 읽고 무엇이 잘못됐는지 말할 수 있게 해 줍니다. eval 중에도, 프로덕션에서도 쓸 수 있습니다.</li>
  <li><strong>평가 하네스(evaluation harness)</strong>는 모든 과제를 에이전트에 돌리고, 결과를 채점하고, 점수를 보고합니다. 또한 각 릴리스의 관문 역할을 하고, 섀도 모드(shadow mode)에서 에이전트를 채점할 수도 있습니다. 섀도 모드에서 에이전트는 실제 결정을 내리지 않고 사람의 프로세스와 나란히 실행됩니다.</li>
  <li><strong>에이전트 릴리스 CI/CD 파이프라인</strong>은 새로 태그된 에이전트 버전을 릴리스 전에 회귀(regression) eval 세트로 돌리고, 여러분이 수용할 수 있는 임계값을 통과한 에이전트만 승격합니다.</li>
</ol>

<p>보안, 거버넌스, 컴플라이언스 요구 사항도 적용됩니다. 이 글에서 깊이 다루지는 않는데, 대부분의 엔터프라이즈는 특정 에이전트를 만들 때가 아니라 Claude를 처음 도입할 때 이 문제를 정리하기 때문입니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/production-ready-stack.png" alt="프로덕션 준비가 된 스택이 에이전트를 실행하고, 전문가 피드백은 다음 실행으로 들어간다.">
  <figcaption>그림 3. 프로덕션 준비가 된 스택. 고정 사본의 종결된 건(closed case)이 전문가가 작성한 케이스와 함께 테스트 케이스 스키마에 적재됩니다(1). 평가 하네스는 테스트 케이스와 에이전트 설정(config)을 받아(2) 런타임에서 시행(trial)을 시작합니다(3). 에이전트의 도구 호출은 게이트웨이를 거쳐 고정 사본으로 갑니다(4). 트랜스크립트는 관측성 플랫폼에 저장되고(5), 전문가가 그곳에서 검토하며(6), 그들의 새 테스트 케이스와 규칙 수정이 다음 실행에 들어갑니다(7). 백엔드 접근 권한과 용량은 프로덕션 경로의 라이브 시스템에 적용됩니다.</figcaption>
</figure>

<div class="callout">
  <p><strong>참고</strong></p>
  <h4>구축 방법</h4>
  <p>이 가이드는 직접 구축(custom build)을 택한 팀을 위한 것입니다. 보통은 에이전트 루프를 직접 작성하고 실행하고 싶어서 이 방식을 택합니다. <a href="https://claude.com/platform/claude-managed-agents">Claude Managed Agents</a>를 쓰면 루프와 여기 나오는 구성 요소 몇 가지를 대신 실행해 주며, 셀프 호스팅한다면 샌드박스가 여러분의 인프라에서 돌아갑니다. 하지만 백엔드 접근 권한, 테스트 케이스, 전문가 검토는 여전히 여러분이 마련해야 합니다.</p>
</div>

<h2 id="what-each-component-does-and-what-happens-without-it">각 구성 요소가 하는 일, 그리고 없으면 벌어지는 일</h2>

<h3>1. 백엔드 접근 권한과 용량</h3>

<p>어떤 시스템에 대한 API 접근 권한이 없으면, 프로덕션 환경에서 에이전트가 호출할 도구가 없습니다. 그 접근 권한을 열어 주는 것은 시스템 소유자의 일이고, 조직에 따라 몇 달이 걸릴 수 있습니다.</p>

<p>저희 경험상 용량은 자주 간과되는 문제입니다. 대부분의 내부 시스템은 사람을 위해 만들어졌고 API로 노출된 적이 없기 때문입니다. 서버에는 속도 제한(rate limit)이 걸려 있어서, 사람이 클릭하는 정도는 보통 괜찮지만, 그 한도는 여러 에이전트 도구 호출이 동시에 들어오는 상황을 감당하도록 설정되어 있지 않습니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>각 시스템 소유자와 이야기해 연결 방식과 속도 제한을 파악하고, 에이전트의 최대 부하를 추정하고, 첫 프로덕션 실행 전에 부하 테스트를 해 보기를 권합니다.</p>
</div>

<h3>2. 테스트 케이스 스키마와 데이터 수집</h3>

<p>프로덕션에 출시하기 전에 에이전트를 평가해야 합니다. 에이전트에 대한 확신은 현실적인 데이터로, 프로덕션에서 쓸 것과 같은 게이트웨이와 런타임을 거쳐 eval을 돌려 봄으로써 얻습니다. eval은 또한 목표 결과물과, 에이전트의 명세를 반복 개선해 나갈 때 기준이 되는 바(bar)를 제공합니다. 이 과정을 “<a href="https://claude.dev/blog/automating-eval-design-and-hillclimbing/">힐클라이밍(hillclimbing)</a>”이라고 합니다.</p>

<p>에이전트 eval의 모범 사례와 메커니즘은 <a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents"><em>Demystifying evals for AI agents</em></a>에서 많이 다뤘으니, 여기서는 주요 의존성에 집중하겠습니다. 이 경우 그것은 전문가의 판단입니다.</p>

<p>여기서 흔한 어려움은, 전문가가 수년간의 경력에서 나온 판단을 요청받는다고 바로 말로 풀어내는 경우가 드물다는 점입니다. 저희 예시에서 매입채무 팀에게 매입채무 지식을 지금 당장 모두 문서로 정리해 달라고 하면 분명 어려워할 것입니다. 하지만 이런 팀이 할 수 있는 일은, 특정 예외 건 하나를 보고, 에이전트가 내린 결론을 읽고, “그건 틀렸어요. 이 공급업체에서 소액 초과가 나오면 항상 운송 할증료예요”라고 말하는 것입니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>저희가 보기에 전문가에게 실제 사례를 보여 주는 것이, 그들이 아는 것을 에이전트가 따르는 규칙으로 바꾸는 가장 믿을 만한 방법입니다. 실제 eval이 돌기 전까지 그 과정은 시작되지 않습니다.</p>
</div>

<p>AI 애플리케이션이 더 단순했을 때는 테스트 케이스를 쓰기가 쉬웠습니다. <a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents">Demystifying evals for AI agents</a>에서는 실제 실패에서 뽑은 단순한 과제 20~50개면 훌륭한 출발점이라고 말합니다. 이는 지금도 유효합니다.</p>

<p>하지만 모델이 나아지면서 프로덕션 에이전트는 더 복잡해졌고, 테스트 케이스도 마찬가지입니다. 전문가는 바탕이 될 현실적인 데이터 없이는 좋은 테스트 케이스를 쓸 수 없는데, 그런 데이터는 구할 수 없는 경우가 많습니다. 프로세스의 대표 표본을 모으기도 어렵고, 운영팀이 케이스에 일일이 수작업으로 레이블을 붙여야 합니다. 그 일은 사업 운영과 경쟁하기 때문에 뒤로 밀리고, 만들어 둔 에이전트는 평가를 기다리게 됩니다.</p>

<p>데이터를 모을 때는 전문가와 스키마에 합의해야 합니다. 처음 다섯 개 테스트 케이스를 위해 즉흥적으로 만든 스키마는 나중에 다시 만들어야 하는 경우가 많습니다. 그런 다음 팀이 그 형식으로 테스트 케이스를 제출할 수 있는 승인된 채널을 마련하세요. 과거 데이터에서 나온 테스트와 전문가가 손으로 쓴 테스트 케이스가 하나의 일관된 테스트 세트를 이루도록 하세요.</p>

<p>이는 많은 경우, 비즈니스가 입력과 출력을 기록하는 데 이미 쓰고 있는 프로세스를 찾아내는 일이 됩니다. 예를 들어 매입채무에서는 예외 건이 들어오고, 담당자가 조사하고, 그가 고른 해결 방안이 같은 시스템에 저장됩니다. 종결된 건 하나하나가 풀이가 달린 예제(worked example)이므로, 테스트 세트는 재설계 없이 손으로 쓴 몇 개의 테스트 케이스에서 대표 표본으로 자라납니다.</p>

<p>이는 실제로는 어려울 수 있는데, 특히 데이터 양이 많고 개인 식별 정보(PII)가 있을 때 그렇습니다. 프로세스가 읽고 쓰는 테이블만으로 시작하고, 얼마나 자주 복사할지와 누가 볼 수 있는지를 데이터 소유자와 합의하기를 권합니다.</p>

<p>eval 생성에 필요한 백엔드 데이터의 타임스탬프가 찍힌 복제본을 자동으로 만들어 주는 스테이징(staging)이나 UAT 환경을 엔지니어링 팀과 함께 구축해야 하는 경우가 많습니다. 한 FDE 프로젝트에서는 eval 데이터에 고객 PII가 들어 있어서, 고객사 네트워크 안에서만 작업하기로 합의했습니다.</p>

<p>그다음 데이터에 레이블을 붙이고 미리 정의한 스키마에 따라 eval 예제로 변환합니다. 이때 도메인 전문가(SME)의 의견과 피드백을 받는 경우가 많습니다. 이 예제들로 에이전트를 돌릴 때는 각 건의 해결 결과와 그 이후에 기록된 모든 것을 숨겨서, 에이전트가 답을 찾아볼 수 없게 하세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/snapshot-ground-truth.png" alt="스냅샷이 과거 결정을 정답 데이터(ground truth)로 바꾼다.">
  <figcaption>그림 4. 종결된 건에는 이미 입력과 사람의 결정이 함께 담겨 있습니다. 고정 사본은 둘 다를 담아 두므로, 정답 데이터(ground truth)가 에이전트보다 먼저 존재하게 됩니다. 고정 사본이 없으면 운영팀이 이를 손으로 다시 만들어야 합니다.</figcaption>
</figure>

<h3>3. MCP 게이트웨이</h3>

<p>에이전트는 MCP 서버를 통해 시스템에 접근합니다. MCP 게이트웨이가 없으면 모든 시스템이 별도의 통합(integration)이 되고 별도의 승인을 거쳐야 합니다. 에이전트가 늘어날수록 이것이 프로세스를 늦출 수 있습니다. 또한 에이전트가 어떤 데이터에 접근할 수 있는지 통제할 단일 지점이 없으므로, eval의 과거 데이터에서 프로덕션의 라이브 데이터로 옮기려면 연결 하나하나를 따로 다시 설정해야 합니다.</p>

<p>예시에서 송장 에이전트는 MCP 서버 세 개를 호출해야 합니다.</p>

<ul>
  <li><strong>구매(Purchasing):</strong> 구매 주문서와 입고 기록</li>
  <li><strong>송장(Invoices):</strong> 송장 항목과 지급 상태</li>
  <li><strong>공급업체 마스터(Supplier master):</strong> 공급업체 정보와 계약 조건</li>
</ul>

<p>직접 연결하면 각각에 자체 자격 증명(credential), 자체 보안 검토, 자체 감사 로그가 필요합니다.</p>

<p>게이트웨이는 이 모두의 앞에 인증된 엔드포인트 하나를 둡니다. 에이전트에게 URL 하나와 환경별로 별도의 자격 증명을 주고, 게이트웨이가 신원을 확인하고, 도구마다 권한을 부여하고, 모든 호출을 로그로 남기고, 그 자격 증명에 따라 경로를 고르게 하세요. 각 자격 증명은 회사의 시크릿 볼트(secrets vault)에 보관해, 런타임이 시작할 때 가져오고 에이전트의 코드나 설정에는 절대 쓰이지 않게 하세요.</p>

<p>같은 게이트웨이가 Claude.ai 같은 회사의 모든 AI 도구에 쓰일 수 있으므로, 이 작업은 이 에이전트 하나보다 훨씬 많은 곳에 도움이 됩니다. 게이트웨이가 있으면 모든 도구 호출이 지나가는 단일 지점도 생기므로, 거기서 각 호출과 응답을 기록해 로그와 트랜스크립트에 더할 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/mcp-gateway.png" alt="MCP 게이트웨이가 스냅샷과 프로덕션 시스템에 대한 접근을 통제한다.">
  <figcaption>그림 5. 에이전트는 두 환경에서 똑같은 도구 호출을 합니다. 게이트웨이는 호출을 라우팅하지만, 에이전트가 얼마나 잘 동작하는지는 그 뒤의 도구가 결정합니다. <a href="https://www.anthropic.com/engineering/writing-tools-for-agents">Writing effective tools for agents</a>에서 이를 자세히 다룹니다.</figcaption>
</figure>

<h3>4. 에이전트 런타임</h3>

<p>에이전트의 첫 버전은 보통 엔지니어의 노트북에서 돌아갑니다. 데모에는 그걸로 충분합니다. 송장 에이전트의 경우, 테스트 케이스 100개에 각각 시행 5번이면 벌써 실행 500번입니다.</p>

<p>공유 런타임이 없으면 몇백 번의 실행을 순서대로 돌리기에는 너무 느리고, 오류 사이에 상태를 유지하기 어렵고, 아무도 그 결과를 재현할 수 없습니다. 점수의 의미도 약해지는데, 테스트한 환경이 배포하는 환경과 다르기 때문입니다.</p>

<p>런타임이 있으면 하네스 버전을 고정(pin)하고, 컨테이너로 패키징하고, 리소스 제한이 있는 네트워크 정책을 설정할 수 있습니다. 대부분의 엔터프라이즈에서 그 정책은 런타임의 아웃바운드 트래픽을 회사의 이그레스 프록시(egress proxy)로 보내며, 이 프록시는 에이전트가 호출하는 각 호스트를 허용해야 합니다. 평가용 에이전트와 프로덕션 에이전트가 실행되어야 할 곳이 바로 여기입니다. 직접 구축하고 싶지 않다면 <a href="https://platform.claude.com/docs/en/managed-agents/overview">Claude Managed Agents</a>가 한 가지 선택지입니다.</p>

<h3>5. 관측성 플랫폼</h3>

<p>관측성 플랫폼이 없으면 eval이나 프로덕션의 실패를 설명할 수 없고, 그러면 고칠 수도 없습니다.</p>

<p>에이전트 실행마다 트랜스크립트가 생깁니다. 에이전트가 한 도구 호출 하나하나, 돌아온 결과, 그리고 다음에 무엇을 하기로 했는지입니다. 관측성 플랫폼은 비즈니스 전반에서 에이전트 트랜스크립트를 처리하기 위한 스키마를 제공합니다. 각 트랜스크립트는 테스트 케이스나 실제 데이터에 연결된 ID, 그리고 그것을 만든 모든 것의 버전과 함께 내구성 있고 검색 가능한 저장소에 기록될 수 있습니다. 결과에서 불일치를 발견하면 트랜스크립트를 열어 그 뒤의 에이전트를 디버깅할 수 있습니다.</p>

<p>이곳은 전문가가 에이전트의 작업을 검토하는 곳이기도 합니다. 엔지니어는 예외 건이 올바르게 해결됐는지 판단할 수 없고, 전문가는 원본 JSON을 읽으려 하지 않습니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>전문가에게 테스트 케이스 하나, 에이전트의 답, 기대 답, 트랜스크립트를 한 페이지에 보여 주고, 맞는지 틀린지 표시하고 이유를 말할 수 있게 하세요. 에이전트가 얼마나 빨리 나아지는지는, 전문가가 실패한 테스트 케이스를 그 원인이 된 비즈니스 로직까지 얼마나 쉽게 추적할 수 있는지에 달려 있습니다.</p>
</div>

<p>저희의 많은 FDE 프로젝트에서 관측성 플랫폼은 그렇지 않았다면 놓쳤을 문제를 잡는 데 도움이 됐습니다. 에이전트가 겪는 구체적인 문제로 최대한 빨리 파고들 수 있게 해 주기 때문입니다.</p>

<p>한 프로젝트에서는 에이전트가 케이스를 틀리고 있었는데, 요약에는 데이터 일부를 구할 수 없었다는 말만 있었습니다. 트레이스(trace)를 보니, 그 데이터를 가져오는 도구가 입력 키의 공백을 잘라내야(trim) 했던 탓에 매번 호출에 실패하고 있었습니다. 저희는 코드 한 줄로 고쳤습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/observability-mock.png" alt="eval 실행, 테스트 케이스, 트랜스크립트를 보고 레이블을 붙이는 가벼운 프런트엔드의 목업.">
  <figcaption>그림 6. 관측성 플랫폼의 목업. 각 실행에는 점수가 있습니다. 전문가는 실행 하나를 열고, 실패한 테스트 케이스를 골라, 트랜스크립트와 에이전트의 추론을 잘못된 단계까지 읽은 뒤, 판정과 코멘트를 남깁니다.</figcaption>
</figure>

<p>트랜스크립트는 자기 개선 루프(self-improving loop)도 가능하게 하며, 저희가 배포하는 많은 에이전트가 이를 씁니다. 이를 위해 두 번째 에이전트가 많은 트랜스크립트에서 흔한 실패 유형을 찾아, 가장 중요한 것들을 eval로 바꿉니다. 그런 다음 첫 번째 에이전트나 그 아키텍처를 조정하면서 그 eval에 대해 힐클라이밍합니다. 일부 eval은 이 루프 밖에 홀드아웃(holdout) 세트로 남겨 두어, 에이전트가 나아지고 있는지 과적합(overfitting)하고 있는지 구분할 수 있게 하세요. <a href="https://claude.dev/blog/automating-eval-design-and-hillclimbing/">Automating eval design and hillclimbing with Claude</a>에서 Claude Code로 이를 구성하는 방법을 보여 줍니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/dont-let-infrastructure-slow-down-your-agent-build/self-improving-loop.png" alt="저장된 트랜스크립트로 두 번째 에이전트가 첫 번째 에이전트를 개선한다.">
  <figcaption>그림 7. 자기 개선 루프. 두 번째 에이전트가 관측성 플랫폼에서 트랜스크립트를 읽고, 흔한 실패를 eval로 바꾸고, 그 eval로 첫 번째 에이전트를 개선합니다.</figcaption>
</figure>

<p>관측성 플랫폼에도 자체 승인이 필요합니다. 트랜스크립트에는 에이전트가 읽은 모든 것이 들어 있으므로, 컴플라이언스 팀은 그것이 어디에 저장되고, 누가 열람할 수 있고, 얼마나 오래 보관되는지를 정하고 싶어 할 것입니다. 검토 페이지도 같은 기록을 보여 주므로, 싱글 사인온(SSO)과 배포 승인을 갖춰 여러분의 네트워크 안에서 호스팅해야 합니다.</p>

<h3>6. 평가 하네스</h3>

<p>평가 하네스는 테스트 케이스를 에이전트에 대해 실행하고 결과를 확장 가능한 방식으로 채점합니다.</p>

<p>평가 하네스가 없으면 eval이란 엔지니어가 과제를 손으로 돌리고 답을 스프레드시트에 붙여 넣는 일이 됩니다. 이는 규모가 커지면 무너지고, 실행마다 조금씩 다르게 이루어지므로 실행 간 비교도 할 수 없게 됩니다.</p>

<p>평가 하네스는 각 테스트 케이스를 불러와 에이전트 런타임에서 시행을 시작합니다. 에이전트가 끝나면 하네스는 채점기(grader)를 돌리고 결과를 관측성 플랫폼에 기록합니다. eval 중에는 에이전트가 만든 변경이 실제 시스템 대신 로그에 저장되고, 채점기는 그 로그를 확인합니다. 이 모든 것을 명령 하나로 할 수 있어야 합니다.</p>

<p>나머지 스택 작업과 병행해 합성 데이터(synthetic data)로 하네스를 만들기를 권합니다. 출시 후에는 모델, 프롬프트, 도구를 바꿀 때마다 회귀 테스트로 재사용할 수 있습니다.</p>

<p>프로덕션 실행을 샘플링해 새로운 실패를 테스트 케이스로 만드는 것도 해 볼 만합니다. 그러면 테스트 세트를 키울 새 표본이 생깁니다. 마찬가지로 eval이 질 높은 신호를 주려면 유지보수가 필요합니다. 비즈니스 프로세스가 바뀌면 고정 사본과 테스트 케이스를 새로 고치기를 권합니다. 전문가도 채점기가 여전히 올바르게 채점하는지 정기적으로 확인해야 합니다.</p>

<h2 id="what-to-request-in-week-one">첫 주에 요청할 것</h2>

<div class="tbl">
<table>
  <thead>
    <tr><th scope="col">요청 항목</th><th scope="col">무엇을 요청할지</th><th scope="col">보통 누가 소유하는지</th><th scope="col">무엇이 지연시킬 수 있는지</th></tr>
  </thead>
  <tbody>
    <tr><td>프로덕션 데이터 접근</td><td>업무 흐름(workstream)의 입력·출력 데이터 소스에 대한 읽기 전용 접근</td><td>사업부 IT 또는 중앙 플랫폼 인프라 팀</td><td>필요한 팀들의 승인과 결재</td></tr>
    <tr><td>백엔드 접근 권한과 용량</td><td>에이전트가 호출할 각 라이브 시스템에 대한 API 접근, 그 시스템의 연결·속도 제한, 그리고 첫 프로덕션 실행 전에 버스트와 재시도로 부하 테스트할 복제본</td><td>시스템 소유자</td><td>API 노출, 복제본 프로비저닝</td></tr>
    <tr><td>테스트 케이스 스키마와 데이터 수집</td><td>테스트 입력과 기대 답에 대해 합의된 스키마, 그리고 전문가가 작성한 테스트 케이스 5개</td><td>사업 스폰서, 전문가, 데이터 거버넌스, 시스템 소유자</td><td>전문가의 가용 시간, 데이터 접근 승인</td></tr>
    <tr><td>MCP 게이트웨이</td><td>모든 시스템을 위한 하나의 엔드포인트, eval과 프로덕션 각각에 별도의 서비스 신원과 경로</td><td>플랫폼, 보안</td><td>인증 설계, 사설 시스템으로의 네트워크 경로 개방</td></tr>
    <tr><td>에이전트 런타임</td><td>에이전트를 실행할 장소(보통 샌드박스 컨테이너), 그리고 에이전트 하네스와 실행을 시작·관리하는 인프라</td><td>플랫폼, 보안</td><td>샌드박스와 그 아웃바운드 네트워크 접근에 대한 보안 검토</td></tr>
    <tr><td>관측성 플랫폼</td><td>트랜스크립트용으로 승인된 저장소, 누가 볼 수 있고 얼마나 오래 보관하는지에 대한 정책, 그리고 플랫폼을 호스팅할 장소</td><td>컴플라이언스, 플랫폼</td><td>트랜스크립트의 민감도 판단, 배포 승인 받기</td></tr>
    <tr><td>평가 하네스</td><td>러너(runner)와 첫 채점기를 만들 시간이 있는 지정된 엔지니어</td><td>에이전트를 만드는 팀</td><td>전담 엔지니어링 인력 부족</td></tr>
    <tr><td>보안·컴플라이언스 요구 사항</td><td>설계 시작 전에, 에이전트와 각 구성 요소에 대한 정보 보안·개인정보·감사 요구 사항을 서면으로 정리한 목록</td><td>보안, 컴플라이언스, 감사</td><td>여러 팀에 흩어져 있는 요구 사항</td></tr>
  </tbody>
</table>
</div>

<p>몇 가지 질문만으로 프로덕션 준비까지 얼마나 남았는지 빠르게 알 수 있습니다.</p>

<ul>
  <li>에이전트가 지금 프로덕션을 건드리지 않고(eval 환경에서) 현실적인 데이터를 읽을 수 있나요? 프로덕션 데이터를 가져올 수 있나요?</li>
  <li>같은 테스트 케이스를 일주일 간격으로 두 번 돌리면 입력이 똑같을까요?</li>
  <li>eval에서 프로덕션으로 바꿀 때 에이전트 자체를 바꿔야 하나요?</li>
  <li>에이전트 작성자가 아닌 다른 사람이 eval 전체 실행을 시작할 수 있나요?</li>
  <li>네트워크 정책 검토를 마친, 에이전트를 배포할 승인된 장소가 있나요?</li>
  <li>지난주에 실패한 테스트 케이스의 트랜스크립트를 열고, 그것을 만든 에이전트 버전을 댈 수 있나요?</li>
  <li>전문가들은 테스트 케이스를 몇 개, 어떤 형식으로, 언제까지 써야 하는지 알고 있나요?</li>
  <li>보안·컴플라이언스 요구 사항을 서면으로 갖고 있나요?</li>
  <li>각 라이브 시스템이 에이전트 트래픽을 얼마나 감당할 수 있는지 알고 있나요?</li>
</ul>

<p>이 결과물들의 소유권을 합의해 두면 도움이 됩니다. 저희는 간단한 분담을 제안합니다. 에이전트를 만드는 팀은 평가 하네스와 관측성 플랫폼을 소유합니다. 시스템 소유자는 자기 시스템 앞의 MCP 서버와 그 뒤의 용량을 소유합니다. 보안과 데이터 거버넌스는 접근과 보관을 소유합니다. 사업 쪽은 테스트 세트와 결과를 검토할 전문가 시간을 소유합니다.</p>

<p>또한 프로덕션 수준의 구축을 시작하기 전에 정보 보안, 개인정보, 감사 팀에 요구 사항을 물어보기를 권합니다.</p>

<h2 id="when-you-don-t-need-all-of-this">이 모든 것이 필요하지 않은 경우</h2>

<p>위에서 설명한 인프라를 갖추는 것이 항상 결정적으로 중요하지는 않습니다. 모든 것을 처음부터 요청하지 않아도 되는 예를 몇 가지 들어 보겠습니다.</p>

<ul>
  <li><strong>그 유스케이스가 할 만한 가치가 있는지 아직 판단 중이다.</strong> 목(mock) 데이터로 프로토타입을 만들어 최대한 빨리 보여 주세요. Claude는 프로토타입에서 거꾸로 작업해 나가는 데 매우 능하므로, 저희는 대체로 모든 경우에 이렇게 하기를 권합니다. 게다가 진짜처럼 보이는 라이브 데모는 어떤 아키텍처 다이어그램보다 팀을 더 잘 설득합니다.</li>
  <li><strong>과제가 도구 없는 단일 모델 호출이다.</strong> 입력과 기대 출력을 담은 스프레드시트와 짧은 스크립트면 충분합니다. 격리할 환경이 없습니다.</li>
  <li><strong>에이전트가 정적인 문서만 읽는다.</strong> 에이전트가 정적 데이터를 대상으로 무언가를 한다면, Claude Code 같은 저희 에이전트형 제품 중 하나를 쓰기를 권합니다.</li>
  <li><strong>빠른 성과를 찾고 있다.</strong> <a href="https://code.claude.com/docs/en/routines">Claude.ai의 예약 작업(scheduled tasks)</a>이나 다른 단순한 워크플로·에이전트로 많은 것을 이룰 수 있습니다. 빠른 결과를 원하고 보안·컴플라이언스 리스크가 낮다면 이 모든 인프라가 필요하지 않습니다.</li>
</ul>

<p>모든 유스케이스를 아우르는 총체적인 시스템을 만드는 것보다 가치를 우선하기를 권합니다. 최근 한 프로젝트에서 고객이 에이전트 플랫폼 인프라에 대해 도움을 요청했습니다. 저희는 먼저 실제 에이전트 유스케이스 몇 개를 고르고, 그것으로 플랫폼 작업을 결정하고 검증하기로 고객과 합의했습니다.</p>

<p>더 알아보려면 다음을 권합니다.</p>

<ul>
  <li>과제와 채점기를 설계하는 방법은 <a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents">Demystifying evals for AI agents</a>를 읽어 보세요.</li>
  <li>eval을 만들고 그에 맞춰 에이전트를 개선하는 방법은 <a href="https://claude.dev/blog/automating-eval-design-and-hillclimbing/">Automating eval design and hillclimbing with Claude</a>를 읽어 보세요.</li>
  <li>에이전트를 내부 시스템에 연결하는 방법은 <a href="https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp">Building agents that reach production systems with MCP</a>를 읽어 보세요.</li>
  <li>런타임을 직접 운영하고 싶지 않다면 <a href="https://www.anthropic.com/engineering/managed-agents">Scaling Managed Agents</a>를 읽어 보세요.</li>
  <li>저희 포워드 디플로이드 엔지니어들이 에이전트를 아이디어에서 프로덕션까지 가져가는 방법은 <a href="https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents">How Anthropic's engineers turn ideas into AI agents</a>를 읽어 보세요.</li>
</ul>

<h2 id="acknowledgements">감사의 말</h2>

<p><em>Alexander Bricken이 썼습니다. Alex Paris, Mikaela Grace, Tobias Harrison-Noonan, Michael Segner, Willem Pienaar의 기여에 감사드립니다. 이 글은 Anthropic의 Applied AI 팀과 Forward Deployed Engineering 팀의 공동 노력을 반영합니다.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
