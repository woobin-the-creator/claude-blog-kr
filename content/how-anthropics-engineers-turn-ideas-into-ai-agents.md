---
slug: "how-anthropics-engineers-turn-ideas-into-ai-agents"
title: "Anthropic 엔지니어들은 아이디어를 어떻게 AI 에이전트로 만드는가"
nav: "아이디어를 AI 에이전트로 만드는 FDE 플레이북 · 5단계 13스텝(우선순위→탐색·설계→구축·eval·섀도 모드→운영 개시→유지), 체크포인트 2개(에이전트 형태인가·만들 준비 됐나)·체크리스트 기술 5+사업 5, 결정론적이면 코드로, ARD 첫날부터, 중앙 에이전트 플랫폼(MCP 게이트웨이·런타임), 합격 기준은 구축 전 서면 합의·프로덕션 테스트 전 고정, 프로덕션 스냅샷+목 MCP로 eval, 실패 군집화 후 패치, 일정 병목은 구축이 아니라 접근·환경·승인"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-07"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .lede { color:#333; font-size: 1.05rem; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  h3 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h4 { font-size: 1.02rem; margin: 24px 0 8px; }"
has_markdown: false
markdown_length: 0
html_length: 23876
---

<!-- rendered HTML -->
<header>
  <h1>Anthropic 엔지니어들은 아이디어를 어떻게 AI 에이전트로 만드는가</h1>
  <p class="lede">대기업에서 에이전트를 유스케이스 접수, 설계, 평가(eval), 승인을 거쳐 프로덕션까지 가져가기 위해 저희 포워드 디플로이드 엔지니어(forward deployed engineer)들이 쓰는 프로세스를 소개합니다.</p>
  <div class="meta">
    2026년 12월 7일
    · 카테고리: Best practices
    · 제품: Claude Platform
    · 글: Abby Sticha
    · 읽는 시간 28분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents">How Anthropic's engineers turn ideas into AI agents</a>
      (한글 번역본)</span>
  </div>
</header>

<p><em>“현장 노트(Notes from the Field)” 시리즈에서는 Anthropic의 포워드 디플로이드 엔지니어와 기술 배포 리드들이 실제 고객 배포에서 얻은 모범 사례를 공유합니다. 이번 글에서는 하나의 에이전트를 아이디어에서 프로덕션까지 가져가기 위해 저희가 고객과 함께 실행하는 프로세스를 소개합니다. 목표는 엔터프라이즈가 자체 기술 팀과 비즈니스 팀으로 이 프로세스를 직접 실행할 수 있게 하는 것입니다.</em></p>

<p>오늘날 엔터프라이즈 팀은 동작하는 에이전트 프로토타입을 며칠 만에 만들 수 있습니다. 저희 경험상 그 프로토타입을 프로덕션에 올리는 데는 훨씬 더 오래 걸리고, 규제 산업이라면 더욱 그렇습니다. 그리고 그 시간의 대부분은 에이전트 자체가 아니라 에이전트를 둘러싼 일에 들어갑니다. 예를 들어 작업 팀에는 다음이 필요합니다.</p>
<ul>
  <li>에이전트가 읽고 쓰는 시스템에 대한 접근 권한</li>
  <li>에이전트의 출력이 맞는지 검토해 줄 도메인 전문가(SME)의 시간</li>
  <li>문제가 생겼을 때 결과를 책임지는 리스크·컴플라이언스 이해관계자의 승인</li>
</ul>

<p>명확한 방법론이 없으면 이 길은 막막하게 느껴질 수 있습니다.</p>

<p>조직 곳곳의 이해관계자 그룹은 에이전트가 무엇을 해야 하는지, 그리고 운영에 들어가기(go-live) 전에 어떤 증거가 필요한지에 대해 서로 다른 기대를 갖고 있는 경우가 많습니다. 그 결과 작업 팀은 문제가 뒤늦게 드러나면서 반복적으로 차질을 겪곤 합니다. 데이터 접근의 공백, 계속 움직이는 합격 기준(acceptance bar), 그리고 운영 개시 일주일 전에야 처음 열리는 보안 검토 같은 것들입니다. 반복 가능한 플레이북이 있으면 팀은 이런 단계를 미리 예상하고 프로덕션을 향한 추진력을 유지할 수 있습니다.</p>

<p>에이전트 구축은 새로운 분야이고, 많은 엔터프라이즈가 아직 이 운영 역량을 쌓아 가는 중입니다. 이 글의 목표는 저희 포워드 디플로이드 엔지니어링(FDE) 팀이 만든 플레이북을 공유해, 엔터프라이즈 팀이 아이디어에서 프로덕션까지 가는 명확한 단계를 갖게 하는 것입니다.</p>

<p>이 방법론은 5개 단계(phase)와 13개 스텝으로 이루어져 있습니다. 단계는 다음과 같습니다.</p>
<ul>
  <li><strong>1단계: 유스케이스 우선순위 정하기:</strong> 그 일이 에이전트에 맞는 형태(agent-shaped)인지, 만들 가치가 있는지, 조직이 만들 준비가 되었는지 결정합니다.</li>
  <li><strong>2단계: 탐색과 설계:</strong> 지금 그 일이 어떻게 이루어지는지 탐색(discovery)합니다. 에이전트 아키텍처, 에이전트 플랫폼, 합격 기준(acceptance criteria)을 설계합니다.</li>
  <li><strong>3단계: 구축하고, 평가하고, 프로덕션에서 증명하기:</strong> 에이전트 프로토타입을 만들고, eval을 만들고, 그 eval에 맞춰 에이전트를 힐클라이밍(hillclimb)합니다. 프로덕션을 구성하고, 지금 그 일을 하는 팀과 나란히 에이전트를 프로덕션 섀도 모드(shadow mode)로 실행합니다.</li>
  <li><strong>4단계: 운영 개시(Go live):</strong> 증거를 바탕으로 진행/중단(go/no-go) 결정을 내리고 운영 개시 승인을 마무리합니다.</li>
  <li><strong>5단계: 유지(Sustain):</strong> 에이전트를 배포(rollout)하고, 신뢰를 얻는 만큼 사람의 검토를 줄이고, 계속 측정할 담당자를 지정합니다.</li>
</ul>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-anthropics-engineers-turn-ideas-into-ai-agents/build-loop.gif" alt="아이디어에서 운영 개시와 지속적인 유지보수까지의 구축 루프">
  <figcaption>그림 1: 아이디어에서 운영 개시, 그리고 지속적인 유지보수까지 이어지는 구축 루프.</figcaption>
</figure>

<h2>1단계: 우선순위 정하기</h2>

<p>유스케이스의 우선순위를 정하기 전에, 회사는 자신의 AI 전략과 AI 생태계에서 차지하려는 위치를 정의해야 합니다. 성공적인 에이전트 프로그램은 분명한 야망(ambition), 그리고 회사 경영진과 트랜스포메이션 조직 사이의 정렬에서 시작합니다. 얼마나 멀리, 얼마나 빨리 가고 싶은지, 그리고 그런 유형의 변화를 위해 조직을 어떻게 준비시킬지에 대한 정렬입니다.</p>

<p><strong>야망</strong>은 어떤 유스케이스를 우선할지, 그리고 그 유스케이스가 프런티어에 얼마나 가까운지를 결정합니다. <strong>속도</strong>는 접근 방식을 결정합니다. 조직을 한 조각씩 바꿀 수도 있고, 여러 곳에서 동시에 변화를 추진할 수도 있고, 아예 처음부터 AI 네이티브 방식으로 만든 조직의 거울판(mirror)을 새로 세울 수도 있습니다.</p>

<p>이 글에서는 주로 야망과 전략이 정해진 이후에 일어나는 일에 집중합니다.</p>

<h3><span class="num">01</span> 유스케이스 우선순위 정하기</h3>

<p>저희가 함께 일하는 엔터프라이즈 대부분은 제안된 에이전틱 유스케이스를 수십 개에서 수백 개까지 갖고 있습니다. 저희 FDE 팀의 첫 번째 일은 그 백로그를 가치가 높고 바로 만들 준비가 된 유스케이스로 좁히도록 돕는 것입니다.</p>

<p>저희는 각 유스케이스를 두 개의 체크포인트에 통과시킵니다. 체크포인트 1은 그 유스케이스가 에이전트에 맞는 형태인지를 기술적 관점과 사업적 관점 모두에서 묻습니다. 체크포인트 2는 만들 준비가 되었는지를 묻습니다.</p>

<p>두 답을 바탕으로 유스케이스를 네 개의 바구니 중 하나로 분류하는데, 그중 하나가 유스케이스를 다음 단계인 탐색과 설계로 보냅니다(그림 2).</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-anthropics-engineers-turn-ideas-into-ai-agents/prioritization-checkpoints.png" alt="두 개의 우선순위 체크포인트와 네 가지 경로">
  <figcaption>그림 2: 두 개의 우선순위 체크포인트와 그로부터 나가는 네 가지 경로.</figcaption>
</figure>

<h3>체크포인트: 이 유스케이스는 에이전트에 맞는 형태인가?</h3>

<p>에이전트에 잘 맞는 유스케이스란 모델의 추론 능력을 활용하면서 동시에 비즈니스에 실질적인 효과를 주는 유스케이스입니다.</p>

<h4>다른 해결책부터 먼저 배제하기</h4>

<p>에이전트의 범위를 잡기 전에, 저희는 다른 해결책이 그 일을 더 잘 처리하지 않을지 묻습니다. 예를 들어 기존 Claude 제품이 이미 그 작업을 다루고 있다면, 거기서 시작하기를 권합니다.</p>

<p>또는 AI가 아닌 도구가 그 일에 더 나을 수도 있습니다. 예측에는 ML 모델이, 최적화에는 OR(운영 연구) 솔버가, 완전히 결정론적인(deterministic) 워크플로에는 평범한 코드가, 한 번에 끝나는 분류나 요약 작업에는 API 호출 한 번이 더 나은 경우가 많습니다.</p>

<p>실제 프로세스 대부분은 여러 유형의 해결책이 섞여 있습니다. 예를 들어 보험금 청구 검토에는 보통 결정론적인 스텝 몇 개, 판단이 필요한 지점 몇 개, 그리고 그 사이에 데이터를 가져오고 서식을 맞추는 일이 잔뜩 있습니다.</p>

<p>그래서 저희는 프로세스를 스텝별로 판단합니다. 결정론적 규칙으로 충분한 곳에는 코드를 작성하라고 권합니다(그림 3). 흔한 실패는, 누군가 규칙을 글로 적어 보면 완전히 결정론적인 것으로 드러나는 일에 에이전트를 만드는 것입니다.</p>

<p>더 단순한 선택지를 배제하고 나면 체크리스트로 넘어갑니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-anthropics-engineers-turn-ideas-into-ai-agents/deterministic-vs-agent.png" alt="결정론적 워크플로와 판단이 많이 필요한 에이전트 비교">
  <figcaption>그림 3: 결정론적 워크플로와 판단이 많이 필요한(high-judgment) 에이전트의 비교.</figcaption>
</figure>

<h4>“이게 에이전트여야 할까?” 체크리스트</h4>

<p>이 체크리스트 전반에서 답이 “예” 또는 대체로 “예”라면, 저희는 에이전트를 만들라고 조언합니다.</p>

<p class="phase">기술적 형태: 에이전트가 이 일을 잘 해낼 수 있는가?</p>

<p><strong>오케스트레이션(Orchestration):</strong> 그 일이 여러 스텝과 시스템에 걸쳐 있고, 그 사이사이에 추론이 필요한가?</p>

<p><strong>판단(Judgment):</strong> 각 건마다 맥락, 모호함, 정책을 해석해야 하는가? 아니면 고정된 규칙을 따르는가?</p>

<p><strong>조종 가능성(Steerability):</strong> 에이전트를 이끌어 줄 문서화된 SOP, 정책, 템플릿이 있는가? 없다면 누군가 며칠 안에 작성할 수 있는가?</p>

<p><strong>검증 가능한 출력(Verifiable output):</strong> 출력이 보고서, 신고서, 추출 결과, 의사결정 메모처럼 구조화되어 있고 확인 가능한가?</p>

<p><strong>정의 가능성(Definability):</strong> 트리거, 입력, 그리고 “완료”가 어떤 모습인지를 각각 한 문장으로 말할 수 있는가?</p>

<p class="phase">사업적 형태: 만들어야 하는가?</p>

<p><strong>비즈니스 가치(Business value):</strong> 비용, 처리 시간(cycle time), 처리 역량, 매출 창출, 리스크 감소처럼 비즈니스가 신경 쓰는 측정 가능한 결과가 있는가?</p>

<p><strong>물량과 빈도(Volume and frequency):</strong> 건당 비용을 포함해도 자동화가 ROI 기준을 넘을 만큼 물량과 빈도가 충분한가?</p>

<p><strong>오류 허용도(Error tolerance):</strong> 그 워크플로가 에이전트의 오류 양상과 리스크 프로필을 감당할 수 있는가? 아니라면 어떤 사람의 검토와 통제가 필요한가?</p>

<p><strong>보완 통제(Compensating controls):</strong> 통제가 여러 겹으로 되어 있어서(예: 사람의 작성자-검토자(maker-checker) 프로세스, 대사(reconciliation), 확인서(attestation)), 검사 하나를 놓쳤다고 해서 에이전트 오류가 항상 최종 결과물까지 가지는 않는가?</p>

<p><strong>지속성(Durability):</strong> 1년 뒤에도 여전히 가치가 있을까, 아니면 새로운 모델 능력 때문에 머지않아 필요 없어질 가능성이 큰가?</p>

<p>체크리스트의 두 절반을 합치면 유스케이스가 그림 4의 격자 위 어디에 놓이는지 정해집니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-anthropics-engineers-turn-ideas-into-ai-agents/use-case-fit-grid.png" alt="에이전트 개발을 위한 기술적·사업적 기준에 따른 유스케이스 위치 격자">
  <figcaption>그림 4: 유스케이스가 에이전트 개발의 기술적 기준과 사업적 기준에 어떻게 들어맞는지.</figcaption>
</figure>

<h3>체크포인트: 이 유스케이스는 만들 준비가 되었는가?</h3>

<p>유스케이스가 에이전트에 맞는 형태이고 가치도 있지만, 아직 만들 준비는 되지 않았을 수 있습니다. 이 체크포인트는 구축에 무엇이 필요한지 살펴보고, 아래 항목 각각이 갖춰져 있거나 확정된 날짜가 있는지 묻습니다. 그래야만 전담 팀이 배정됩니다.</p>
<ul>
  <li><strong>시스템과 환경:</strong> 원천 시스템과 API가 특정되어 있고, 자격 증명과 네트워크 경로가 확인되어 있으며, 프로덕션을 그대로 반영한 테스트 환경이 있어서 나중에 MCP 서버나 프로덕션 환경이 막히지 않아야 합니다.</li>
  <li><strong>프로세스 지식:</strong> 현행 표준 운영 절차(SOP), 문서화된 의사결정 로직, 그리고 숙련자들이 감으로 처리하는 엣지 케이스.</li>
  <li><strong>데이터 접근:</strong> 실제 프로덕션 데이터에 대한 읽기 권한, 가능하면 스냅샷을 뜰 수 있는 방법까지. 이렇게 하면 팀이 손으로 고른 과거 사례가 아니라 실제 시스템의 스냅샷으로 eval을 만들 수 있고, 프로덕션 섀도 모드에 더 빨리 도달할 수 있습니다.</li>
  <li><strong>사람:</strong> 논쟁이 되는 건을 결론 낼 권한이 있는 비즈니스 DRI(직접 책임자), 매주 검토 시간을 따로 확보한 SME, 커넥터를 만들고 배포할 수 있는 엔지니어, 장애물을 치워 줄 수 있는 경영진 후원자(executive sponsor), 그리고 새로운 일하는 방식을 받아들일 준비가 된 팀. 아무리 강력한 에이전트라도 조직이 일하는 방식을 바꿀 준비가 되어 있지 않으면 효과는 미미합니다.</li>
  <li><strong>보안과 컴플라이언스:</strong> 검토 경로를 파악하고 충분히 일찍 시작해서, 운영 개시 시점이 아니라 구축과 병행해 진행되게 해야 합니다.</li>
</ul>

<p>저희 경험상, 구축 일정 리스크의 대부분은 이 목록에 있습니다. 접근 권한 요청, 환경 프로비저닝, 보안·아키텍처 검토는 첫날부터 시작하기를 권합니다. 이런 일은 다른 팀에 의존하는 경우가 많고, 구축 자체보다 오래 걸릴 수 있기 때문입니다.</p>

<p>에이전트에 맞는 형태이지만 아직 준비되지 않은 유스케이스는 무엇이 바뀌어야 하는지 짧은 목록과 함께 보류(Delay)로 갑니다(그림 2). 두 체크포인트를 모두 통과한 유스케이스는 전담 팀을 배정받고 2단계: 탐색과 설계로 넘어갑니다.</p>

<h2>2단계: 탐색과 설계</h2>

<p>유스케이스가 우선순위 선정을 통과하면, 다음 단계는 탐색과 설계입니다. 탐색과 설계는 서로를 더 날카롭게 만들기 때문에 함께 진행합니다.</p>

<h3><span class="num">02</span> 유스케이스 탐색하기</h3>

<p>현실적으로 대부분의 엔터프라이즈에서는 지금 그 일이 어떻게 이루어지는지에 대한 지식이 글로 남아 있지 않고, 남아 있더라도 오래된 경우가 많습니다. 그 지식은 그 일을 하는, 시간에 쫓기는 사람들에게 있으므로 탐색은 그들의 시간을 잘 써야 합니다.</p>

<p>탐색은 다음이 갖춰져 있을 때 가장 빨리 진행됩니다.</p>
<ul>
  <li>잘 정의된 SOP</li>
  <li>명확하게 정리된 엣지 케이스</li>
  <li>상충하는 정보를 정리해 줄 비즈니스 DRI 한 명</li>
  <li>검토 시간을 따로 확보한 SME</li>
  <li>Claude가 분석할 수 있는 탐색 세션 녹화본</li>
</ul>

<p>저희는 탐색을 비즈니스 도메인 전문가(SME), 엔지니어와 함께하는 일련의 심층 세션(deep-dive session)으로 진행하기를 권합니다. 이 세션에서 저희는 워크플로를 처음부터 끝까지 관찰하면서, 각 스텝과 사용되는 시스템·도구를 기록합니다.</p>

<p>또한 기준 지표(물량, 처리 시간, 오류율, 그리고 팀이 쓰는 품질 지표 무엇이든)를 기록해 두기를 권합니다. 이것이 해당 유스케이스의 가치 기준선(baseline)이 됩니다.</p>

<p>이 세션들의 결과물은 제품 요구사항 문서(PRD)와 비슷한 에이전트 요구사항 문서(Agent Requirement Document, ARD)입니다. ARD는 다음을 다룹니다.</p>
<ul>
  <li>비즈니스 문제와 영향</li>
  <li>현재 상태의 워크플로</li>
  <li>제안하는 에이전트 범위</li>
  <li>가드레일과 사람의 검토</li>
  <li>평가와 성공 기준</li>
  <li>보안과 거버넌스</li>
  <li>역할, 리스크, 일정</li>
</ul>

<p>탐색 단계에서 각 섹션의 리스크와 의존성을 드러내면, 각각에 담당자가 생기고 구축과 병행해 해결할 시간이 생깁니다. 같은 문제를 운영 개시 일주일 전에 발견하면, 그것이 바로 보통 일정을 뒤로 미루는 반갑지 않은 깜짝 사태가 됩니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>대부분의 섹션을 채울 수 없는 상태라도, 탐색 첫날부터 ARD를 쓰기 시작하기를 권합니다. 초안의 빈칸이 각 심층 세션의 안건이 되는데, 이는 열린 인터뷰보다 전문가의 한 시간을 훨씬 잘 쓰는 방법입니다.</p>
</div>

<p>초안은 범위가 너무 좁아 확장하기 어려운지, 혹은 너무 넓어 기술적으로 실현하기 어려운지를 일찍 알려 주는 신호이기도 합니다. 탐색이 끝날 무렵 ARD는 에이전트 설계가 출발하는 작업 문서가 됩니다.</p>

<h3><span class="num">03</span> 에이전트 아키텍처 설계하기</h3>

<p>에이전트 아키텍처 설계는 탐색에서 파악한 현재 상태의 프로세스에서 시작합니다.</p>

<p>에이전트를 설계하기 전에 프로세스를 다시 상상해 보기를 권합니다. 에이전트가 들어간 엔드투엔드 워크플로는 어떤 모습이어야 할까요? 어떤 스텝은 사라지고, 어떤 스텝은 추가되며, 흐름 자체가 바뀔 수도 있습니다.</p>

<p>새 프로세스가 그것에 의존하는 관련 워크플로와 어떻게 맞물릴지 일찍 계획해 두면 도움이 됩니다. 그런 다음 목표 상태(target state)에서 에이전트가 맡는 스텝, 사람에게 남는 스텝, 그 사람들이 달리 하게 될 일, 사람이 에이전트의 작업을 검토하는 지점, 그리고 에이전트가 처리하지 못하는 건이 어떻게 되는지를 정합니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>목표 상태를 현재 상태와 같은 수준의 상세함으로 작성하세요. 그래야 SME가 둘을 나란히 놓고 지금 하는 일 중 빠진 것이 없는지 확인할 수 있습니다.</p>
</div>

<p>그다음 그 워크플로에 맞는 에이전트 아키텍처를 설계합니다. 트리거, 도구, 결정 지점, 에스컬레이션 경로, 그리고 일을 서브에이전트와 도구로 어떻게 나눌지입니다. <a href="https://www.anthropic.com/engineering/building-effective-agents">Building effective agents</a>에 저희가 가장 먼저 꺼내 쓰는 조합 가능한(composable) 패턴들이 정리되어 있습니다.</p>

<h3><span class="num">04</span> 에이전트 플랫폼 설계하기</h3>

<p>다음으로 에이전트 플랫폼을 설계합니다. 여기에는 에이전트를 회사 시스템에 연결하는 MCP 서버, 에이전트가 실행되는 런타임, 그리고 이를 둘러싼 지원 인프라가 포함됩니다.</p>

<p>첫 구축에서는 보통 이런 플랫폼 구성 요소를 유스케이스와 함께 설계합니다. 추상적으로는 제대로 만들기 어렵기 때문입니다. 그 이후에는 플랫폼이 이어져야 합니다. 같은 사업부의 새 에이전트는 플랫폼을 다시 설계하는 대신 그 위에 쌓아 올려야 합니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>공유 에이전트 런타임과 MCP 게이트웨이 같은 중앙화된 에이전트 플랫폼을 설계하면, 에이전트를 만드는 팀들이 이 스텝에 쓰는 시간을 크게 줄일 수 있습니다. 저희 경험상 엔터프라이즈나 사업부마다 플랫폼 하나는 잘 작동하지만, 유스케이스마다 새 플랫폼을 두는 것은 그렇지 않습니다.</p>
</div>

<p><strong>MCP 서버.</strong> 아키텍처의 각 도구가 회사 시스템에 어떻게 연결될지 정합니다. 실제로는 MCP 서버를 설계한다는 뜻입니다. 각 스텝에 필요한 읽기와 쓰기를 나열하고, 이를 서버로 묶고(보통 원천 시스템 하나당 서버 하나), 모든 API 엔드포인트를 그대로 옮기는 대신 에이전트의 작업을 중심으로 도구를 설계합니다. 도구 설계는 <a href="https://www.anthropic.com/engineering/writing-tools-for-agents">Writing effective tools for agents</a>에서 더 깊이 다룹니다.</p>

<p><strong>에이전트 런타임.</strong> 에이전트 런타임은 에이전트가 실행되고 그 도구가 실행되는 샌드박스 환경이며, 그 설계는 격리, 자격 증명 처리, 네트워크 접근을 고려해야 합니다. 샌드박싱 선택지는 <a href="https://code.claude.com/docs/en/agent-sdk/secure-deployment">Securely deploying AI agents</a>에서 더 깊이 다룹니다.</p>

<p><strong>지원 인프라.</strong> 런타임과 함께 플랫폼은 컨테이너 수명 주기 관리, 세션 상태 저장소, 관측 가능성(observability)을 갖춰야 합니다. 이 구성 요소를 일찍 갖추는 데 시간을 들이면, 나중에 프로덕션 구성에 드는 시간이 줄어듭니다.</p>

<p>런타임과 인프라는 Anthropic이 호스팅할 수도 있고(퍼블릭 베타인 <a href="https://www.anthropic.com/engineering/managed-agents">Claude Managed Agents</a> 참고), 서드파티 제공업체가 호스팅할 수도 있고, 자체 인프라 안에 둘 수도 있습니다(관리형 하네스는 그대로 두고 에이전트는 온프레미스에서 실행하는 <a href="https://platform.claude.com/docs/en/managed-agents/self-hosted">Self-hosted Claude Managed Agents</a> 참고).</p>

<p>저희 경험상 팀은 보통 에이전트 자체보다는 기존 제약 조건, 즉 데이터가 어디로 갈 수 있는지, 플랫폼 팀이 이미 무엇을 운영하고 있는지, 인계 후 누가 에이전트를 유지보수할지를 바탕으로 결정합니다. 또한 인프라를 얼마나 직접 관리하고 싶은지, 그리고 직접 관리할 역량이 얼마나 있는지도 따져 봅니다.</p>

<h3><span class="num">05</span> 합격 기준 설계하기</h3>

<p>합격 기준은 승인자가 에이전트를 판단할 모든 것입니다. 에이전트의 가치, 리스크, 기능을 정의하는 가장 핵심적인 요소가 포함됩니다. 기준은 다음을 다룹니다.</p>
<ul>
  <li><strong>정확도 목표:</strong> 샘플링 범위와 회귀 테스트 방식을 포함해 어떻게 측정하는지.</li>
  <li><strong>치명적 오류:</strong> 리스크·컴플라이언스 팀과 합의한, 에이전트가 절대 저질러서는 안 되거나 반드시 잡아내야 하는 실수의 짧은 목록. 리스크 유형을 등급으로 나누면 팀이 리스크 등급별로 정확도 목표를 정할 수 있습니다.</li>
  <li><strong>휴먼 인 더 루프(Human-in-the-loop) 체크포인트:</strong> 위험도가 높거나 되돌릴 수 없는 행동에 대한 가드레일.</li>
  <li><strong>권한(Entitlements):</strong> 에이전트가 어떤 시스템과 데이터를 읽을 수 있고, 어디에 쓸 수 있으며, 무엇이 사람 전용으로 남는지.</li>
  <li><strong>상호작용:</strong> 에이전트가 어떻게 트리거되는지, 사용자가 출력을 어디서 보는지, 어떻게 에스컬레이션하거나 무효화(override)하는지.</li>
  <li><strong>비즈니스 지표:</strong> 선행 지표와 후행 지표, 그리고 각각의 기준선을 어떻게 잡을지.</li>
</ul>

<p>이 기준은 구축을 시작하기 전에, 이를 승인할 팀들과 서면으로 합의하기를 권합니다. 구체적인 품질 목표는 출발점으로 삼고, 실제 데이터로 실제 실험을 돌려 본 뒤 조정하세요. 그 전에는 무엇이 달성 가능한지 알기 어려운 경우가 많기 때문입니다. 그런 다음 프로덕션 테스트 전에 목표를 고정하세요. 계속 움직이는 기준은 운영 개시가 늦어지는 흔한 이유이기 때문입니다(그림 5). 합의된 기준은 운영 개시를 위한 관문이지 상한선이 아닙니다. 팀은 운영 개시 후에도 에이전트를 계속 개선할 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-anthropics-engineers-turn-ideas-into-ai-agents/acceptance-bar.gif" alt="결과를 본 뒤 정한 합격 기준과 설계 시점에 합의한 합격 기준 비교">
  <figcaption>그림 5: 결과를 본 뒤에 정한 합격 기준과 설계 시점에 합의한 합격 기준의 비교.</figcaption>
</figure>

<h2>3단계: 구축하고, 평가하고, 프로덕션에서 증명하기</h2>

<p>에이전트를 만드는 팀은 보통 구축을 다섯 스텝으로 진행합니다.</p>
<ul>
  <li>에이전트 프로토타입 만들기</li>
  <li>“좋은 결과”가 무엇인지 정의하는 eval 만들기</li>
  <li>그 eval에 맞춰 에이전트 힐클라이밍하기</li>
  <li>프로덕션 구성하기</li>
  <li>지금 그 일을 하는 팀과 나란히 에이전트를 프로덕션 섀도 모드로 실행하기</li>
</ul>

<p>실제로는 이 스텝들이 겹칩니다. 프로덕션 섀도 모드를 거치는 내내 eval을 계속 추가하고 <a href="https://claude.dev/blog/automating-eval-design-and-hillclimbing/">힐클라이밍</a>하기 때문입니다. 그래도 이 순서로 시작하는 것이 유용하다고 생각합니다.</p>

<h3><span class="num">06</span> 에이전트 프로토타입 만들기</h3>

<p>여기서는 SOP와 ARD를 첫 에이전트 명세의 바탕으로 삼아 0일차(day zero) 프로토타입을 만듭니다. 프로토타입은 에이전트의 핵심 구성 요소를 한데 모읍니다. 시스템 프롬프트, 일이 어떻게 이루어지는지를 담은 스킬, 회사 시스템에 닿기 위해 쓰는 도구, 그리고 참고하는 지식입니다. 이는 팀이 힐클라이밍 동안 다듬게 될 바로 그 조각들입니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>SME는 문서로 된 명세보다 프로토타입에 훨씬 빨리 피드백을 주고, 후원자는 진척을 일찍 볼 수 있습니다.</p>
</div>

<p>SME가 데모에 반응을 주고 나면, 선택한 런타임 위에 에이전트의 첫 동작 버전을 만듭니다.</p>

<h3><span class="num">07</span> eval 만들기</h3>

<p>저희는 에이전트를 골든 데이터셋(golden dataset)에 대고 측정합니다. 골든 데이터셋은 실제 사례의 모음으로, 에이전트가 보는 입력과 그 일이 만들어 내야 하는 출력으로 구성됩니다.</p>

<p>eval 데이터는 프로덕션에 가까울수록 좋습니다. 에이전트는 실제로 하게 될 일에서 배우며 나아지는데, 프로덕션과 다른 데이터로 오래 만들수록 성능이 최적에 못 미치는 기간도 길어집니다. 가장 좋은 출발점은 SME가 손으로 골라 내보낸 과거 사례 묶음이 아니라, 에이전트가 읽는 모든 프로덕션 시스템을 한 기간의 모든 건에 대해 스냅샷으로 뜬 것입니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>에이전트가 사용할 프로덕션 시스템의 스냅샷으로 eval을 만들고, 이를 프로덕션의 실제 서버와 똑같이 생긴 목(mock) MCP 서버로 제공하세요. eval 데이터와 목이 프로덕션의 형태에 충실하면, 에이전트를 프로덕션으로 승격해 운영을 개시할 때 깜짝 놀랄 일이 훨씬 줄어듭니다.</p>
</div>

<p>프로덕션 데이터를 쓰면 이점이 두 가지 있습니다. 첫째, 중간 단계 하나가 사라집니다. 팀이 과거 오프라인 데이터로 먼저 힐클라이밍하고, 에이전트가 실제 데이터를 만난 뒤에 다시 고칠 필요가 없습니다. 둘째, 프로덕션 환경을 구성하는 일을 구축 뒤가 아니라 앞으로 당겨 옵니다.</p>

<p>이 방식은 SME에게 테스트 케이스를 만들어 달라고 요청하지 않고, 대신 그들의 여력을 에이전트 출력을 검토하고, 어디서 틀렸는지 표시하고, 무엇을 했어야 하는지 평문 피드백을 주는 데 쓰게 합니다.</p>

<p>저희는 보통 SME가 코드를 건드리지 않고 이 일을 할 수 있도록 간단한 검토 UI를 만들기를 권합니다. 그 뒤에는 평가 하네스(evaluation harness)가 있습니다. 명령 하나로 모든 테스트 케이스를 에이전트에 돌리고, 결과를 채점하고, 점수를 보고해서 피드백 라운드마다 이전 라운드와 비교할 수 있게 합니다.</p>

<p>에이전트가 그 피드백을 엔지니어가 검토할 프롬프트나 스킬 변경안으로 바꾸고, 각 수정 사항은 새 eval 케이스가 됩니다.</p>

<p>실제 데이터에 대한 읽기 권한을 일찍 확보할 수 없다면, 팀은 과거 사례에서 시작하고 SME가 각 결과 뒤의 추론을 주석으로 달 수 있습니다. 이렇게 하면 구축은 굴러가지만, 보통 프로덕션 섀도 모드에서 일이 더 많아집니다. 과거 기록은 흔한 경로에 치우쳐 있고 추론이 담긴 경우는 드물기 때문입니다.</p>

<p>합성 데이터(synthetic data)도 좋은 우회책처럼 들릴 수 있지만, 첫 프로토타입 이후로는 의존하지 말라고 조언합니다. 합성 데이터로는 좋은 eval 품질에 도달하기 어렵기 때문입니다. 더 나은 선택은 에이전트가 실제로 마주할 구조와 지저분함을 그대로 간직한, 정제·마스킹된 과거 데이터입니다.</p>

<p>팀이 어떤 출처로 eval을 만들든, 몇 가지 규칙은 변하지 않습니다.</p>
<ul>
  <li><strong>입력은 에이전트가 보는 그대로 고정하세요.</strong> 미리 정리하거나 골라내지 마세요. 프로덕션 데이터가 지저분하면 eval 데이터도 지저분해야 합니다.</li>
  <li><strong>프로덕션 비율에 맞추세요.</strong> 흔한 경로, 엣지 케이스, 알려진 어려운 변형을 팀이 지금 보는 것과 대략 같은 비율로 포함하세요.</li>
  <li><strong>라벨만이 아니라 근거도 남기세요.</strong> 추론 없는 통과/실패는 에이전트가 틀렸다는 사실만 알려 줄 뿐, 문제를 고치는 데 도움이 되는 맥락은 주지 않습니다.</li>
  <li><strong>세트에 버전을 매기고 고정하세요.</strong> 고정된 버전에 대고 힐클라이밍하고, 새 케이스는 다음 버전에 추가하세요. 특히 세트가 작을 때는 어떤 케이스가 틀린 것으로 드러나 제거하거나 수정해야 할 때가 있습니다. 그럴 때는 두 에이전트 실행을 비교하기 전에 그 변화를 반영해서, 점수 변화가 eval 세트가 아니라 에이전트 성능의 변화를 나타내도록 하세요.</li>
  <li><strong>홀드아웃(held-out) 세트를 두세요.</strong> 프롬프트와 스킬을 반복해서 바꾸다 보면 에이전트가 작업이 아니라 eval 세트에 맞춰질 수 있습니다. 힐클라이밍에 쓰지 않는 케이스 묶음을 따로 두고, 릴리스마다 그것으로 확인하세요.</li>
  <li><strong>민감 데이터 처리 방식에 합의하세요.</strong> 민감 데이터가 조금이라도 옮겨지기 전에 처리 방식을 정하세요.</li>
</ul>

<p>다음으로 2단계의 합격 기준을 채점기(grader)로 바꾸기를 권합니다. 채점기는 답을 맞춰 볼 수 있는 경우의 코드 기반 검사이거나, 판단이 필요한 경우 SME가 초안을 쓴 루브릭에 대한 모델 점수(SME가 샘플을 검토)입니다.</p>

<p>저희는 보통 오류의 비용에 따라 채점기에 가중치를 둡니다. 규제가 있는 워크플로 대부분에서는 놓친 오류가 잘못된 경보보다 훨씬 중요합니다. 저희가 기준으로 삼는 자료는 <a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents">Demystifying evals for AI agents</a>입니다.</p>

<h3><span class="num">08</span> eval에 맞춰 힐클라이밍하기</h3>

<p>저희가 말하는 힐클라이밍은, 합격 기준을 충족할 때까지 벤치마크에서의 작업 성능을 높이도록 에이전트 지침을 반복해서 다듬는 과정입니다. 팀은 보통 Claude Code 기반 워크플로를 활용해 에이전트 실행을 검토하고, 실패 양상을 찾고, 개선안을 제안합니다. 일반적인 힐클라이밍 한 바퀴는 다음과 같습니다.</p>
<ul>
  <li><strong>전체 세트를 돌립니다.</strong> 모든 케이스를, 가능하면 케이스마다 여러 번 시도해 실행합니다.</li>
  <li><strong>트레이스를 읽습니다.</strong> SME가 출력과 전체 트랜스크립트(도구 호출, 추론, 중간 결과)를 살펴보고 에이전트가 밟은 좋은 스텝과 나쁜 스텝을 찾습니다.</li>
  <li><strong>실패를 군집화합니다.</strong> 팀은 Claude Code로 대량의 에이전트 실행 궤적(trajectory)과 SME 피드백을 분석합니다. 이렇게 하면 근본 원인을 찾고, 출력을 검증하기 전에 멈추거나 잘못된 도구를 고르는 것 같은 실패 양상의 군집을 보고할 수 있습니다. 저희는 보통 가장 최근 케이스가 아니라 가장 흔한 양상부터 고칩니다. 패치하기 전에 군집화하는 것이 에이전트를 개별 케이스가 아니라 엔드투엔드 워크플로에 맞춰 조정된 상태로 유지해 줍니다.</li>
  <li><strong>기본 구성 요소(primitive)를 패치합니다.</strong> 시스템 프롬프트, 도구, 스킬을 바꿔 그 실패 양상을 막은 뒤, 전체 세트를 다시 돌려 개선되었는지, 그리고 다른 곳이 퇴행하지 않았는지 확인합니다.</li>
</ul>

<p>에이전트뿐 아니라 정답(ground truth)을 고치는 경우도 많습니다. 예를 들어 보험금 청구 검토자는 어떤 건에 “승인” 라벨을 붙였는데, 지난 분기에 정책이 바뀌었기 때문에 에이전트가 거절한 것이 맞았을 수 있습니다.</p>

<p>또한 어떤 버전이 어떤 결과를 냈는지 명확한 기록이 남도록 버전이 매겨진 릴리스를 내고, 에이전트가 골든 데이터셋에서 합격 기준을 충족할 때까지 계속하기를 권합니다.</p>

<p>시작하기 전에 힐클라이밍의 예산과 중단 규칙을 정해 둘 수도 있습니다. 라운드마다 모든 케이스와 채점기를 돌리므로, 긴 에이전트 실행의 비용은 빠르게 불어날 수 있기 때문입니다. 팀은 힐클라이밍 루프 밖의 빠른 확인에는 케이스의 작은 부분집합을 쓰고, 확인할 가치가 있는 변경에만 전체 실행을 아껴 쓸 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-anthropics-engineers-turn-ideas-into-ai-agents/hillclimb-loop.gif" alt="힐클라이밍 루프와 합격 기준을 향한 버전별 릴리스">
  <figcaption>그림 6: 힐클라이밍 루프와 합격 기준을 향해 나아가는 버전별 릴리스. 수치는 예시입니다.</figcaption>
</figure>

<h3><span class="num">09</span> 프로덕션 환경 구성하기</h3>

<p>에이전트가 골든 데이터셋에서 기준을 통과하면, 스택을 프로덕션 환경으로 승격합니다. 내부 구축 팀은 다음을 수행합니다.</p>
<ul>
  <li>MCP 서버, 컨테이너, 에이전트 런타임을 테스트 환경에서 프로덕션으로 배포합니다.</li>
  <li>각 도구가 프로덕션 자격 증명으로 프로덕션 기록 시스템(system of record)을 가리키도록 바꿉니다.</li>
  <li>케이스 관리, 티켓 시스템, 문서 저장소처럼 에이전트가 읽고 다시 써 넣는 주변 시스템과 에이전트를 통합합니다.</li>
  <li>일정, 상위 시스템의 이벤트, 사용자 요청처럼 에이전트를 시작시키는 트리거 워크플로를 구현합니다.</li>
  <li>사용자와 검토자가 에이전트의 출력을 보고 조치하는 에이전트 UI를 배포합니다.</li>
  <li>합격 기준에서 합의한 에이전트 아이덴티티, 접근 통제, 권한을 구현합니다.</li>
</ul>

<p>환경이 구성되면, 에이전트가 모든 도구에 닿고 한 건을 끝까지 처리할 수 있는지 확인하는 프로덕션 스모크 테스트를 돌리기를 권합니다.</p>

<h3><span class="num">10</span> 프로덕션 섀도 모드로 실행하기</h3>

<p>프로덕션 스택이 갖춰지면, 에이전트를 현재 프로세스와 나란히 실제 건에 실행하되 그 출력에 따라 조치하지는 않습니다. SME는 에이전트와 현재 프로세스를 같은 루브릭으로 채점합니다.</p>

<p>이 과정에서 발견된 에이전트 오류는 골든 데이터셋에 추가되고, 팀은 힐클라이밍을 계속합니다. 섀도 모드는 또한 운영 개시 전에 에이전트에 대한 신뢰를 쌓고, 비용과 지연 시간을 측정하고, 테스트 환경에서는 결코 나타나지 않는 통합 문제를 드러냅니다.</p>

<div class="callout">
  <p><strong>Pro tip</strong></p>
  <p>에이전트를 가능한 한 일찍 프로덕션 섀도 모드에 올리세요. 힐클라이밍은 여기서도 계속할 수 있으므로, 스냅샷으로 힐클라이밍할 필요가 줄거나 없어집니다. 에이전트가 실제 일을 처리하는 동안에도 팀은 실제 건을 정적 eval 세트로 계속 스냅샷할 수 있습니다.</p>
</div>

<h2>4단계: 운영 개시</h2>

<h3><span class="num">11</span> 운영 개시 승인 마무리하기</h3>

<p>이 시점이 되면 운영 개시 결정은 거의 기계적이어야 합니다. 이해관계자 팀들은 2단계에서 정한 기준에 이미 동의했고, 그 기준에 대한 증거는 3단계에서 이미 모였습니다.</p>

<p>팀은 진행/중단 결정을 증거와 함께 기록하고, 비즈니스 후원자와 필요한 거버넌스 이해관계자의 승인을 마무리합니다.</p>

<p>이 단계에서도 여전히 흔한 실패 양상이 두 가지 있습니다.</p>
<ul>
  <li><strong>단일 결정 책임자가 없음.</strong> 여러 이해관계자가 결정의 일부씩을 쥐고 있어서, 아무도 최종 결정을 내리지 못한 채 진행/중단이 멈춥니다.</li>
  <li><strong>운영 준비가 안 됨.</strong> 지정된 담당자, 롤백 트리거, 교육받은 팀이 아직 없습니다. 규제 환경에서는 거버넌스 문서가 새 프로세스를 반영하지 못하고 있을 수도 있습니다.</li>
</ul>

<p>바로 여기서 합격 기준을 일찍, 올바른 이해관계자와 합의해 둔 것이 효과를 발휘합니다. 승인자는 자신들이 요청한 증거로 자신들이 정한 기준을 확인하는 것입니다.</p>

<h2>5단계: 유지</h2>

<p>에이전트가 승인을 받으면, 마지막 단계는 그것을 배포하고 계속 잘 작동하게 하는 것입니다. 1~4단계와 달리, 이 단계는 에이전트가 퇴역할 때까지 끝나지 않습니다.</p>

<h3><span class="num">12</span> 배포 계획 세우기</h3>

<p>팀은 에이전트를 한 번에 모두 배포할지, 특정 건 유형부터 배포할지, 기간을 정한 파일럿으로 배포할지 결정해야 합니다. 단계적 배포에서는 프로덕션 섀도 모드에서 에이전트가 가장 잘했던 건 유형부터 시작해 범위를 넓혀 갑니다.</p>

<p>사람의 검토도 같은 방식으로 줄여 갑니다. 규제 업무의 에이전트 대부분은 사람이 출력의 일부 또는 전부를 확인하는 상태로 출발하며, 더 작은 샘플만 검토하는 단계로 넘어가려면 어떤 증거가 필요한지 비즈니스·리스크 팀과 합의해 둡니다.</p>

<p>또한 이미 진행 중인 건을 포함해 전환(cutover)을 운영 개시 전에 계획하고, 당직자가 회의 없이도 바로 조치할 수 있을 만큼 구체적인 롤백 트리거를 정의하기를 권합니다.</p>

<p>팀은 에이전트와 함께 일할 사람들도 교육합니다. 그들은 에이전트가 무엇을 하고 무엇을 하지 않는지, 어떻게 에스컬레이션하는지, 어떻게 무효화하는지 알아야 합니다. 그리고 에이전트를 무효화하는 것이 무언가 잘못되었다는 신호가 아니라 당연히 예상되는 일이라는 것도 알아야 합니다.</p>

<p>교육만으로는 충분하지 않으니 변화 관리(change management)도 계획하세요. 에이전트가 어떻게 작동하는지 설명해도 사람들이 일하는 방식은 바뀌지 않는 경우가 많습니다. 사용자 그룹마다 왜 그것을 써야 하는지 설명하세요. 그들에게 무엇이 쉬워지는지, 하루가 어떻게 달라지는지, 무엇이 여전히 그들의 몫으로 남는지를요.</p>

<h3><span class="num">13</span> 에이전트 유지보수하기</h3>

<p>운영 개시 전에 에이전트 담당자를 지정하기를 권합니다. 보통 해당 유스케이스의 테크 리드와 SME 리드입니다. 담당자는 런북, eval 스위트, 프롬프트, 롤백 절차를 최신으로 유지합니다. 이렇게 하면 처음 구축한 팀이 아닌 사람들도 에이전트를 운영하고 변경할 수 있습니다.</p>

<p>저희는 또한 담당자가 에이전트를 회사의 기존 릴리스 프로세스에 편입하도록 돕습니다. 그래서 프롬프트, 도구, 모델에 대한 변경이 다른 프로덕션 시스템과 마찬가지로 검토되고, eval 스위트로 테스트되고, 단계적으로 배포되게 합니다. 경우에 따라서는 구축에 앞서 이런 릴리스 프로세스와 거버넌스 프레임워크를 검토하고, 에이전트 구축에 맞게 고치도록 변경을 권하기도 합니다.</p>

<p>에이전트가 운영에 들어가면, 담당자는 두 가지 핵심을 책임집니다.</p>
<ul>
  <li><strong>에이전트 측정하기.</strong> 실제 출력에 대한 샘플링 QA와, 모델 업그레이드를 포함한 모든 변경에 대한 회귀 eval을 실행하고, 드리프트와 건당 비용에 알림을 걸어야 합니다. 검토자가 에이전트가 틀린 건을 발견하면 골든 데이터셋에 추가해 다음 변경이 그 건으로 테스트되게 하세요. eval 스위트가 갖춰져 있으면, 팀은 모델 업그레이드를 하나의 프로젝트가 아니라 일상적인 변경으로 다룰 수 있습니다.</li>
  <li><strong>에이전트와 SOP를 발맞춰 유지하기.</strong> 절차가 바뀌면 에이전트의 지침도 동시에 업데이트해서, 에이전트가 옛 지침과 새 지침을 나란히 놓고 일하는 일이 없게 하세요. 반대 방향도 마찬가지입니다. 구축 중에 SME가 내린 각 결정은 SOP로 되돌아가므로, 엔터프라이즈는 에이전트뿐 아니라 사람을 위해서도 더 날카로운 절차를 갖게 됩니다.</li>
</ul>

<h2>반복 가능한 프로세스는 에이전트만큼 가치 있는 결과물입니다</h2>

<p>프로덕션 에이전트는 결과물 중 하나일 뿐입니다. 다른 결과물은 다음과 같습니다.</p>
<ul>
  <li>유스케이스 우선순위 체크포인트</li>
  <li>MCP 서버</li>
  <li>에이전트 런타임</li>
  <li>eval 스위트</li>
  <li>합격 기준 프레임워크</li>
  <li>런북</li>
  <li>루프를 한 번 거치며 에이전트 구축 방법론을 더 깊이 이해하게 된 팀</li>
</ul>

<p>이 과정이 얼마나 걸리는지 자주 질문을 받습니다. 저희 경험상 구축 자체가 가장 오래 걸리는 부분(long pole)인 경우는 드뭅니다. 환경 구성, 시스템 접근, 전문가 가용성, 범위 정의, 승인이 그렇습니다.</p>

<p>팀은 킥오프 전에 기술적 준비 상태를 점검하고, 실제로 시간이 배정된 SME를 지정하고, 승인자와 합격 기준을 미리 합의함으로써 이 가장 긴 부분을 줄입니다.</p>

<h2>추가 자료</h2>
<ul>
  <li><a href="https://www.anthropic.com/research/building-effective-agents">Building effective agents</a>: 워크플로와 에이전트의 차이, 그리고 그 사이의 패턴들.</li>
  <li><a href="https://www.anthropic.com/engineering/managed-agents">Scaling Managed Agents: Decoupling the brain from the hands</a></li>
  <li><a href="https://platform.claude.com/docs/en/managed-agents/self-hosted">Self-hosted Claude Managed Agents</a>: 자체 인프라에서 Claude Managed Agents를 실행하는 방법.</li>
  <li><a href="https://docs.claude.com/en/docs/agent-sdk/overview">Claude Agent SDK overview</a></li>
  <li><a href="https://code.claude.com/docs/en/agent-sdk/secure-deployment">Securely deploying AI agents</a>: 에이전트를 샌드박싱하고, 자격 증명을 관리하고, 네트워크 접근을 통제하는 방법.</li>
  <li><a href="https://www.anthropic.com/engineering/writing-tools-for-agents">Writing effective tools for agents</a>: 에이전트가 잘 쓸 수 있는 도구를 설계하는 방법.</li>
  <li><a href="https://docs.anthropic.com/en/docs/test-and-evaluate/define-success">Define success criteria and build evaluations</a>: 합격 기준을 측정 가능한 eval로 바꾸는 방법.</li>
  <li><a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents">Demystifying evals for AI agents</a></li>
</ul>

<h2>감사의 말</h2>

<p>Abby Sticha가 썼고, Giorgio Demarchi, Alex Paris, Garvan Doyle, Joe Sweeny, Alena Fedorenko, 그리고 Anthropic FDE 팀의 다른 구성원들이 기여했습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
