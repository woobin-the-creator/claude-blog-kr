---
slug: "unhobbling-agent-harnesses"
title: "에이전트 하네스의 족쇄 풀기"
nav: "에이전트 하네스의 족쇄 풀기 · 구조 더하기 vs Claude 길 비켜 주기(골디락스 구간은 모델마다 다름), 안티패턴 3갈래: 사라진 빈틈 메우기(검증 의식 +23%·중간 리뷰어 +89%·추론 비계), 푸는 방법 지정(고정 절차·Claude Code 시스템 프롬프트 80%+ 삭제·좁은 도구 대신 SQL·의무 위임 +55%), 자원 신호 숨김(6천 토큰 예산 해결률 41%·경과 시간 표시·부스터 +11%), /doctor prompt-audit·/claude-api prompt-audit·harness-audit로 비용 23%↓"
main: "claude.dev"
cat: "Playbooks"
date: "2026-12-08"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  pre { background: var(--code-bg); padding: 16px 18px; border-radius: 8px;\n    overflow-x: auto; margin: 0 0 16px; line-height: 1.5; }\n  pre code { background: none; padding: 0; font-size: 0.85rem; white-space: pre; }\n  table { border-collapse: collapse; width: 100%; margin: 0 0 20px; font-size: 0.92rem; }\n  th, td { border: 1px solid var(--line); padding: 8px 12px; text-align: left; vertical-align: top; }\n  th { background: var(--code-bg); }\n  .table-wrap { overflow-x: auto; margin: 0 0 20px; }\n  .table-wrap table { margin: 0; min-width: 560px; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure img.phone { max-width: 360px; display:block; margin: 0 auto; }\n  figure video { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#000; display:block; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption b { color: var(--accent); margin-right: 6px; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 17680
---

<!-- rendered HTML -->
<header>
  <h1>에이전트 하네스의 족쇄 풀기</h1>
  <div class="meta">
    2026년 12월 8일
    · 카테고리: Playbooks
    · 글쓴이: Lance Martin (Member of Technical Staff)
    · 출처: <a href="https://claude.dev/blog">claude.dev</a>
    <span class="orig">원문:
      <a href="https://claude.dev/blog/unhobbling-agent-harnesses/">Unhobbling agent harnesses</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede">피해야 할 흔한 안티패턴들.</p>

<p>에이전트 하네스(agent harness)는 <em>구조를 더하는 일</em>과 <em>Claude의 길을 비켜 주는 일</em> 사이에서 균형을 잡아야 한다.</p>

<p>하네스 엔지니어링은 흔히 모델의 한계를 메우거나 관찰된 에이전트 실패를 고치기 위해, 규범적인 지시문 같은 <em>구조를 더하는</em> 일을 포함한다. 하지만 Claude가 더 유능해질수록, 더는 도움이 되지 않는 구조를 걷어 내서 <em>Claude의 길을 비켜 주는</em> 것이 중요해진다(그림 1).</p>

<p>이 글은 프런티어 모델의 발목을 잡는 하네스 안티패턴 몇 가지를 짚는다. 또한 이를 찾아 고치는 데 도움이 되도록 <a href="https://github.com/anthropics/skills/tree/main/skills/claude-api">claude-api 스킬</a>에 들어 있는 명령 두 개, <a href="#applying-this-guidance">harness-audit과 prompt-audit</a>도 소개한다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig1-goldilocks.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig1-goldilocks-poster.png" aria-label="하네스 구조에 따른 성능을 나타낸 개념도. 새 모델의 곡선은 이전 모델보다 더 높은 곳에서, 더 적은 구조에서 정점을 찍는다. 그래서 이전 모델에 딱 맞던 하네스가 이제 새 모델에는 지나친 제약이 된다."></video>
  <figcaption><b>FIG 1</b>하네스 구조의 ‘골디락스’ 구간은 모델마다 달라진다.<br>하네스 구조에 따른 성능을 나타낸 개념도. 새 모델의 곡선은 이전 모델보다 더 높은 곳에서, 더 적은 구조에서 정점을 찍는다. 그래서 이전 모델에 딱 맞던 하네스가 이제 새 모델에는 지나친 제약이 된다.</figcaption>
</figure>

<h2 id="patching-a-gap-that-claude-no-longer-has">Claude에게 더는 없는 빈틈을 메우기</h2>

<p>Claude는 자기 작업을 점검하는 일과 더 긴 호흡의 작업(long-horizon task)을 더 잘하게 되었고, 그 결과 어제의 모범 사례가 오늘의 안티패턴이 되었다. 아래의 땜질들은 이제 성능 향상 없이 비용만 늘리는 경우가 많다.</p>

<h3 id="verification-rituals">검증 의식</h3>

<p>이전 Claude 모델은 <a href="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">작업을 점검하지 않고 완료했다고 선언하곤 했다</a>. 이를 해결하려고 하네스는 “작업을 다시 한번 확인하라” 같은 규범적인 지시문 형태로 구조를 더했다.</p>

<p>Opus 5 출시부터 더 발전한 모델들은 요청하지 않아도 자기 작업을 점검하기 시작했다. 지금 우리 문서는 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#task-scope-and-over-verification">이런 종류의 검증 의식 지시문을 없애라</a>고 권한다.</p>

<p>부정적인 효과를 보여 주기 위해, 장난감 수준의 고객지원 데스크 벤치마크에 검증 의식을 넣어 보았다. 환불이나 에스컬레이션을 한 뒤에는 주문을 다시 조회하라는 의식을 Claude Opus 5.5에 주입하자, 불필요한 조회 때문에 비용이 약 23% 늘었고 성능 향상은 전혀 없었다(그림 2).</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig2-verification-ritual.png" alt="프롬프트의 재확인 문구가 주문 조회를 한 번 더 하게 만드는 에이전트 루프. 막대그래프는 티켓당 비용이 의식 없이 1.59센트에서 의식을 넣으면 1.95센트로 23% 오르는 것을 보여 준다." loading="lazy">
  <figcaption><b>FIG 2</b>고객지원 데스크 벤치마크에서, 환불이나 에스컬레이션 뒤에 주문을 다시 조회하라고 지시하는 검증 의식은 티켓 44개 전체 평균으로 티켓당 비용을 약 23% 높였다.</figcaption>
</figure>

<h3 id="redundant-review-steps">중복된 검토 단계</h3>

<p>이전 Claude 모델은 긴 호흡의 작업에서 신뢰도가 떨어졌다. 이는 Claude가 <em>중간</em> 행동이나 작업 단계를 검토해 다음 결정을 바로잡도록 프롬프트하는 식으로 구조를 더한 하네스로 완화할 수 있었다. 예를 들어 Claude Opus 4.5로 게임 메이커를 만들 때, 우리는 빌드 단계마다 앱을 테스트하도록 <a href="https://www.anthropic.com/engineering/harness-design-long-running-apps">평가자 에이전트(evaluator agent)를 추가했다</a>.</p>

<p>Claude Opus 4.6에서는 이 평가자를 중간 빌드 단계에서 빼고, 최종 애플리케이션에 대한 한 번의 작업 완료 점검으로 옮겼다. 이제는 Claude Code의 <a href="https://code.claude.com/docs/en/goal"><code>/goal</code></a>이나 Claude Managed Agents(베타)의 <a href="https://platform.claude.com/docs/en/managed-agents/workflow-runs">동적 워크플로(dynamic workflows)</a> 같은 하네스 기능으로 그런 최종 완료 점검을 할 수 있다.</p>

<p>우리 고객지원 데스크 벤치마크에서, 모든 도구 호출을 검사하는 리뷰어는 티켓당 비용을 약 89% 높였고 정확도는 개선하지 못했다(그림 3).</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig3-reviewer.png" alt="리뷰어 모델이 모든 도구 호출을 도구에 닿기 전에 검사하는 에이전트 루프. 막대그래프는 티켓당 비용이 리뷰어 없이 1.81센트에서 리뷰어를 두면 3.42센트로 89% 오르는 것을 보여 준다." loading="lazy">
  <figcaption><b>FIG 3</b>우리 고객지원 데스크 벤치마크에서, 모든 도구 호출을 검사하는 리뷰어 모델은 기본 하네스보다 티켓당 평균 비용을 약 89% 높였다.</figcaption>
</figure>

<h3 id="reasoning-scaffolds">추론 비계</h3>

<p>내장 사고(built-in thinking)가 생기기 전에는 Claude가 눈에 보이는 출력 안에서만 추론할 수 있었다. 하네스는 Claude에게 소리 내어 생각하라거나 특정한 <code>&lt;brainstorm&gt;</code> 태그 안에서 브레인스토밍하라고 지시하는 구조를 더했다. 나중에는 도구 호출 사이에 생각할 수 있도록 전용 <a href="https://www.anthropic.com/engineering/claude-think-tool">“think” 도구</a>를 쓰기도 했다.</p>

<p>Claude 4 모델부터는 <a href="https://platform.claude.com/docs/en/build-with-claude/extended-thinking">인터리브드 사고(interleaved thinking)</a> 덕분에 Claude가 도구 호출 사이에 기본적으로 추론할 수 있게 되었고, 전용 think 도구는 대부분의 경우 필요 없어졌다. <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5">Opus 5.5</a>에서는 Claude에게 추론 과정을 써 내라고 요구하는 지시문 때문에 요청이 거절될 수도 있다.</p>

<h2 id="telling-claude-how-to-solve-problems">Claude에게 문제 푸는 방법을 정해 주기</h2>

<p>구조는 Claude가 문제를 푸는 방법을 미리 정해 둘 수 있지만, 이제 Claude는 스스로 더 나은 해법을 찾는 경우가 많다(그림 4).</p>

<figure>
  <video controls muted playsinline loop preload="none" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig4-fixed-steps.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig4-fixed-steps-poster.png" aria-label="도구 호출 위에 ‘고정 단계(Fixed steps)’ 상자가 붙은 에이전트 루프. 그 옆에서 다섯 단계짜리 긴 경로와 Claude가 찾은 두 단계짜리 짧은 경로가 모두 시작(Start)에서 완료(Done)로 이어진다."></video>
  <figcaption><b>FIG 4</b>하네스는 문제를 푸는 특정한 방법을 지정해서 Claude를 제약할 수 있다.<br>도구 호출 위에 ‘고정 단계(Fixed steps)’ 상자가 붙은 에이전트 루프. 그 옆에서 다섯 단계짜리 긴 경로와 Claude가 찾은 두 단계짜리 짧은 경로가 모두 시작(Start)에서 완료(Done)로 이어진다.</figcaption>
</figure>

<h3 id="fixed-process-guidance">고정된 절차 안내</h3>

<p>이전 Claude 모델은 작업을 어떻게 할지에 대한 안내가 필요한 경우가 많았다. 하네스는 이 구조를 코드로, 예컨대 단계 순서가 고정된 <a href="https://www.anthropic.com/research/building-effective-agents">워크플로</a>로 넣거나 규칙으로 넣었다. 우리 게임 메이커에서 Claude Opus 4.5는 일관성을 유지하려면 <a href="https://www.anthropic.com/engineering/harness-design-long-running-apps">긴 빌드를 스프린트로 쪼개야</a> 했고, Claude Code는 파일 삭제 같은 실수를 막으려고 규칙을 썼다.</p>

<p>Claude Opus 5와 Claude Fable 5 같은 모델에 맞춰, Claude Code는 많은 고정 규칙을 포함해 <a href="https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/">시스템 프롬프트의 80% 이상</a>을 걷어 냈는데, 코딩 평가에서 측정 가능한 손실은 없었다. 이 변화로 판단의 주체가 프롬프트에서 Claude로 옮겨 갔다.</p>

<p>예를 들어 예전 Claude Code 시스템 프롬프트는 기본적으로 주석을 피하라고 Claude에게 지시했다. 이 규칙은 미리 정해진 것이라, 상세한 docstring이 있는 코드베이스에는 틀린 규칙일 수 있었다. 이를 대체한 프롬프트는 주변 코드의 “주석 밀도, 이름 짓기, 관용 표현(comment density, naming, and idiom)”에 맞추라고 지시했고, 그래서 Claude는 코드베이스 맥락에 근거해 판단했다.</p>

<p>우리의 <a href="https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/">페르마의 마지막 정리</a>(FLT) 형식화(formalization) 작업에서도 비슷한 변화가 보인다. <a href="https://www.anthropic.com/research/formalizing-fermats-last-theorem">첫 번째 형식화</a>에서는 초기 시도 몇 번 동안 에이전트들이 프로젝트의 흐름을 놓쳤다. 우리는 에이전트들이 작업을 나누고 추적하는 방식을 정리해 주는 플랫폼인 Prove2Me로 바꿔서 구조를 더했다. 그러자 Claude Fable 5.1과 대략 비슷한 수준의 내부 연구 모델이 증명을 완성했다. <a href="https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/">이후 실행</a>에서는 Prove2Me를 git과 SQL 데이터베이스 같은 범용 도구로 대체했다. Fable 5.2의 초기 버전이 팀을 어떻게 조율할지 스스로 정했다(그림 5). 이전 증명의 일부에서 출발한 이 팀은 더 빨리 끝냈고 출력 토큰은 3분의 1만 썼다.</p>

<figure>
  <video controls muted playsinline loop preload="none" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig5-flt-database.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig5-flt-database-poster.png" aria-label="30시간 실행의 애니메이션. 데이터베이스가 빈 상태에서 시작한다. 리드 에이전트가 announce, assign, notes, subtasks, landed라는 테이블을 만들고, 다른 테이블이 뒤따른다. 1,000개 에이전트 팀이 테이블에 쓰고(팀에서 각 테이블로 내려가는 빨간 선) 테이블에서 읽는다(각 테이블에서 같은 팀으로 내려가는 초록 선). 30시간째에는 쓰기 36,612회, 읽기 311,734회에 이른다. 가장 바쁜 테이블은 notes로, 쓰기 20,625회, 읽기 177,177회다."></video>
  <figcaption><b>FIG 5</b>FLT 형식화를 위해 우리는 Claude에게 데이터베이스를 주었지만 어떻게 쓰라고는 알려 주지 않았다. 리드 에이전트가 테이블을 만들었고, 1,000개 에이전트로 이루어진 팀이 거기에 쓰고(빨강) 거기서 읽었다(초록).<br>30시간 실행의 애니메이션. 데이터베이스가 빈 상태에서 시작한다. 리드 에이전트가 announce, assign, notes, subtasks, landed라는 테이블을 만들고, 다른 테이블이 뒤따른다. 1,000개 에이전트 팀이 테이블에 쓰고(팀에서 각 테이블로 내려가는 빨간 선) 테이블에서 읽는다(각 테이블에서 같은 팀으로 내려가는 초록 선). 30시간째에는 쓰기 36,612회, 읽기 311,734회에 이른다. 가장 바쁜 테이블은 notes로, 쓰기 20,625회, 읽기 177,177회다.</figcaption>
</figure>

<h3 id="narrow-tools">좁은 도구</h3>

<p>도구는 Claude가 취할 수 있는 행동을 정함으로써 문제를 푸는 방식을 형성한다. 좁은 도구는 특정 행동을 찾고 쓰기 쉽게 만들어서 덜 유능한 모델을 도울 수 있다. 예를 들어 메시징 도구는 에이전트들에게 소통할 명확한 방법을 준다.</p>

<p>하지만 Claude가 더 유능해질수록, 좁은 도구는 천장이 될 수 있다. 그 도구로 무엇을 할 수 있는지를 도구 작성자가 미리 정해 버리기 때문이다. 더 유능한 모델은 범용 도구를 더 잘 활용할 수 있다. 범용 도구는 대개 Claude가 잘 이해하는 단순한 인터페이스에 폭넓은 쓰임새를 결합한다.</p>

<p>우리의 <a href="https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/">FLT</a> 작업에서는 에이전트들에게 메시징 도구 대신 공유 SQL 데이터베이스를 주었다. Claude는 공지, 할당, 노트, 하위 작업, 완료된 작업을 위한 데이터베이스 테이블을 만들었다(그림 5).</p>

<h3 id="mis-calibrated-sub-agents">잘못 맞춰진 서브에이전트</h3>

<p>하네스는 작업을 나누는 방식으로도 Claude가 문제를 푸는 방법을 형성할 수 있다. 이전 모델에서는 하네스가 미리 정의된 서브에이전트 역할들에 컨텍스트를 나누고 서브에이전트 위임 결정을 강제하는 구조를 더하기도 했다.</p>

<p>Claude는 컨텍스트 관리를 더 잘하게 되었고 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#subagent-orchestration">시키지 않아도 서브에이전트에 위임한다</a>. 여러 엔터프라이즈 배포에서 우리는 스킬로 자기 컨텍스트를 관리하는 단일 에이전트가 미리 정의된 전문 서브에이전트 팀보다 나은 성과를 내는 경우가 많다는 것을 <a href="https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop">발견했다</a>.</p>

<p>우리 고객지원 데스크 벤치마크에서, 사실 확인 작업을 전문가 에이전트를 그냥 쓸 수 있게 두는 대신 반드시 보내도록 요구하자 티켓당 비용이 약 55% 늘었다. 전문가는 자기 나름의 조회를 돌렸고, Claude는 어차피 같은 주문을 또 조회하는 경우가 많았다(그림 6).</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig6-mandatory-delegation.png" alt="프롬프트의 ‘반드시 위임하라’ 문구가 작업을 전문가 에이전트에게 보내고 전문가가 자기 조회를 돌리는 동안 Claude 자신의 조회도 계속되는 에이전트 루프. 막대그래프는 티켓당 비용이 의무 위임 없이 1.63센트에서 의무 위임 시 2.52센트로 55% 오르는 것을 보여 준다." loading="lazy">
  <figcaption><b>FIG 6</b>우리 고객지원 데스크 벤치마크에서, 사실 확인을 전문가에게 위임하라는 의무 규정은 전문가를 제공하되 필수로 하지 않은 같은 하네스보다 티켓당 평균 비용을 약 55% 높였다.</figcaption>
</figure>

<h2 id="hiding-or-distorting-resource-signals">자원 신호를 숨기거나 왜곡하기</h2>

<p>문제를 어떻게 풀지 정하려면, Claude는 시간이 얼마나 남았는지, 얼마나 쓸 수 있는지, 얼마나 열심히 해야 하는지를 아는 편이 도움이 될 때가 많다. 하네스는 이런 신호를 숨기거나 왜곡할 수 있다(그림 7).</p>

<figure>
  <video controls muted playsinline loop preload="none" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig7-resource-signals.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig7-resource-signals-poster.png" aria-label="Claude에서 완료(Done)로 가는 세 경로. 숨겨진 한도는 작업을 중간에 끊고, 보이지만 너무 작은 한도는 Claude가 일찍 마무리하게 만들며, 작업에 맞는 크기로 보이는 한도는 끝까지 마치게 한다."></video>
  <figcaption><b>FIG 7</b>Claude는 볼 수 없는 한도에 맞춰 계획할 수 없고, 너무 작은 한도는 작업을 일찍 멈추게 한다.<br>Claude에서 완료(Done)로 가는 세 경로. 숨겨진 한도는 작업을 중간에 끊고, 보이지만 너무 작은 한도는 Claude가 일찍 마무리하게 만들며, 작업에 맞는 크기로 보이는 한도는 끝까지 마치게 한다.</figcaption>
</figure>

<h3 id="undersized-token-budgets">너무 작은 토큰 예산</h3>

<p>하네스는 고정된 토큰 예산처럼 Claude의 작업 출력을 제한하는 구조를 더할 수 있다. 토큰 사용량은 모델마다 다르기 때문에, 한 모델에 맞춘 예산이 다른 모델에게는 너무 작을 수 있다.</p>

<p>예를 들어 <a href="https://platform.claude.com/docs/en/models/opus-5-5/migration-guide">요청당 토큰</a> 출력을 늘릴 수 있는 사고(thinking)는 Claude Opus 4.8과 그 이전 Opus 모델에서는 기본으로 꺼져 있었다. Opus 5.5에서는 항상 켜져 있다.</p>

<p>작업에 비해 예산이 너무 작으면, Claude는 일을 끝내기 전에 멈출 수 있다. 우리 고객지원 데스크 벤치마크에서, 티켓 12개로 이루어진 한 근무조(shift)에 6,000토큰 예산을 주고 Claude에게 카운트다운을 보여 주었다.</p>

<p>한도를 강제하는 장치는 아무것도 없었지만, 카운트다운이 바닥나 가자 Claude는 멈추고 아무도 이어받지 않는 인수인계 노트를 썼다. 각 근무조의 마지막 티켓 5개 중 41%만 해결했는데, 40,000토큰 예산에서는 100%였다(그림 8).</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig8-token-budget.png" alt="도구 결과와 함께 6,000토큰 카운트다운이 도착하고, Claude가 아무도 이어받지 않는 인수인계 노트를 쓰는 에이전트 루프. 막대그래프는 후반 근무 티켓 해결률이 40,000토큰 예산의 100%에서 6,000토큰 예산의 41%로 59포인트 떨어지는 것을 보여 준다." loading="lazy">
  <figcaption><b>FIG 8</b>장난감 수준의 고객지원 데스크 벤치마크에서, 티켓 12개짜리 근무조에 6,000토큰 예산을 주자 후반 근무 티켓 90개 중 37개(41%)만 해결되었다. 같은 카운트다운을 40,000토큰에서 시작하면 90개 중 90개가 해결되었다. 후반 근무는 마지막 티켓 5개를 뜻하며, 근무조 18개에 걸쳐 측정했다.</figcaption>
</figure>

<h3 id="no-sense-of-time">시간 감각의 부재</h3>

<p>하네스는 타임아웃처럼 Claude가 일할 수 있는 시간을 제한하는 구조를 더할 수 있다. 그 한도 대비 경과 시간을 보여 주는 시계가 없으면, Claude는 자기가 얼마나 오래 일했는지 잘못 판단할 수 있다. 타임아웃 전에 끝낼 수 없는 일을 시작하거나, 작업을 점검할 시간이 아직 남았는데도 멈출 수 있다.</p>

<p>Opus 5.5는 하네스가 경과 시간을 보여 주면 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#time-signals-for-multi-agent-harnesses">그에 매우 민감하게 반응한다</a>. 이는 서브에이전트를 관리할 때 유용하다. 이때 Claude는 할당된 시간을 어떻게 쓸지 결정해야 하기 때문이다. 시간 예산이 있으면 Claude는 작업 속도를 조절하고, 더 많은 서브에이전트를 병렬로 계속 돌려서 더 빨리 끝낼 수 있다.</p>

<h3 id="boosters">부스터</h3>

<p>이전 모델은 지시에 덜 민감했다. 하네스는 IMPORTANT, MUST, CRITICAL 같은 지시 부스터(booster)를 포함해, Claude에게서 노력을 끌어내는 구조를 더했다.</p>

<p>이후 Claude는 시스템 프롬프트에 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#tool-usage">더 민감하게 반응</a>하게 되었고, <a href="https://platform.claude.com/docs/en/build-with-claude/effort">effort 파라미터</a>로 얼마나 많은 일을 할지 조절할 수 있다. 이제 부스터는 부차적이고 보정되지 않은 노력 신호일 뿐이다. 우리 고객지원 데스크 벤치마크에서, “모든 티켓에서 각별히 신중하라”는 문구는 환불 티켓마다 고객의 환불 이력 확인을 추가해 비용을 약 11% 올렸다(그림 9).</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig9-booster.png" alt="프롬프트의 ‘각별히 신중하라’ 문구가 환불 이력 확인을 추가하는 에이전트 루프. 막대그래프는 티켓당 비용이 부스터 없이 1.59센트에서 부스터를 넣으면 1.77센트로 11% 오르는 것을 보여 준다." loading="lazy">
  <figcaption><b>FIG 9</b>우리 고객지원 데스크 벤치마크에서, 모든 티켓에서 각별히 신중하라고 지시하는 부스터는 티켓당 평균 비용을 11% 높였다.</figcaption>
</figure>

<h2 id="adding-and-removing-structure">구조를 더하고 걷어 내기</h2>

<h3 id="overall-guidance">전체 가이드</h3>

<p>이런 안티패턴을 해결하고 피하는 방법에 대한 현재 우리의 가이드는 다음과 같다.</p>

<p><strong>검증(Verification)</strong></p>
<ul>
  <li>끝난 작업에 대해 명확한 완료 기준으로 <a href="https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/">점검을 실행하라</a>.</li>
  <li>구체적인 검증 실패 내용을 Claude에게 돌려보내고, 재시도 횟수는 제한하라.</li>
  <li>중복된 검증 지시문이나 중간 품질 검토 단계는 피하라.</li>
</ul>

<p><strong>노력(Effort)</strong></p>
<ul>
  <li>Claude가 얼마나 열심히 일할지는 <a href="https://platform.claude.com/docs/en/build-with-claude/effort">effort</a>로 조절하라.</li>
  <li>부스터(IMPORTANT, MUST, CRITICAL)와 각본화된 추론은 피하라.</li>
  <li>작업이 얕아 보이면, 지시문을 더하기 전에 effort를 높여 보라.</li>
</ul>

<p><strong>절차 안내(Process guidance)</strong></p>
<ul>
  <li>Claude에게 목표와 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#add-context-to-improve-performance">그 이유</a>, 그리고 완료 기준을 주라.</li>
  <li>순서나 완결성이 중요한 경우가 아니면 단계를 미리 정해 주지 마라.</li>
  <li>낡은 규칙은 없애라.</li>
  <li>남겨 두는 규칙에는 언제 적용되는지와 왜 그런지를 밝혀라.</li>
</ul>

<p><strong>도구 설계(Tool design)</strong></p>
<ul>
  <li>Claude에게 단순한 인터페이스의 범용 도구(예: shell이나 SQL)를 주라.</li>
  <li>서로 겹치는 단일 목적 도구는 피하라.</li>
  <li>경계를 강제하거나 테스트로 유용성이 확인된 좁은 도구는 남겨 두라.</li>
</ul>

<p><strong>멀티 에이전트(Multi-agent)</strong></p>
<ul>
  <li>Claude에게 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#controlling-subagent-spawning">서브에이전트 위임이 언제 가치 있는지</a> 알려 주라.</li>
  <li>의무 위임은 피하라.</li>
  <li>Claude가 <a href="https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop">각 부분에 필요한 컨텍스트에 따라 작업을 나누게</a> 하라.</li>
  <li>고정된 서브에이전트 역할(예: 조직도를 그대로 본뜬 역할)은 피하라.</li>
</ul>

<p><strong>자원 신호와 끈기(Resource signals and persistence)</strong></p>
<ul>
  <li>Claude가 계획의 기준으로 삼아야 할 실제 시간·토큰 한도를 보여 주라.</li>
  <li>빨리 끝내야 하는지, 주어진 자원을 다 써도 되는지 말해 주라.</li>
  <li>Claude가 <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2">일찍 멈춘다면</a>, 피해야 할 멈춤의 종류를 명시하되 필수 승인 절차는 유지하라.</li>
  <li>작업에 비해 너무 작은 자원 한도는 피하되, 최후의 안전장치로서 하드 한도는 유지하라.</li>
</ul>

<h3 id="applying-this-guidance">이 가이드 적용하기</h3>

<p>우리는 이 가이드를 Claude Code에서 실행할 수 있는 <a href="https://github.com/anthropics/skills/tree/main/skills/claude-api">스킬</a>에도 담아 두었다. <code>CLAUDE.md</code>와 스킬 같은 Claude Code 지시문을 감사(audit)하려면, 터미널에서 업데이트한 뒤 세션에서 다음을 실행하라.</p>

<pre><code>$ claude update
$ claude
&gt; /doctor prompt-audit</code></pre>

<p><a href="https://platform.claude.com/">Claude Platform</a> 위에 만든 커스텀 하네스라면, 에이전트의 작업 디렉터리에서 다음 명령을 실행해 프롬프트, 도구 설명, 스킬을 점검하라.</p>

<pre><code>$ claude update
$ claude
&gt; /claude-api prompt-audit</code></pre>

<p>하네스 코드 자체에 안티패턴이 있는지도 점검할 수 있다.</p>

<pre><code>&gt; /claude-api harness-audit</code></pre>

<p>우리는 고객지원 데스크 벤치마크에 안티패턴 8개를 하나씩 심고, 각각에 맞는 감사를 돌렸다. 평균적으로 감사 명령은 티켓당 비용을 약 23% 줄였다(그림 10). 이 패턴들은 우리가 직접 심은 것이므로, 예시로만 받아들이자.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/unhobbling-agent-harnesses/fig10-audits.png" alt="막대그래프 두 개. 티켓당 비용은 안티패턴이 있을 때 2.23센트, 감사 후 1.72센트로 23% 낮아진다. 정확도는 안티패턴이 있을 때 99.1%, 감사 후 99.9%로 0.8포인트 오른다." loading="lazy">
  <figcaption><b>FIG 10</b>우리 고객지원 데스크 벤치마크에서, 감사는 티켓당 비용을 약 23% 줄였고 정확도는 약 0.8포인트 올렸다. 각 막대는 프롬프트 패턴 5개와 하네스 패턴 3개의 평균이며, 각 패턴은 따로 주입하고 따로 측정했다.</figcaption>
</figure>

<p>우리는 이 지침이 대체로 유용하다는 것을 확인했지만, 모든 하네스에 들어맞지는 않을 수 있다. 자기 하네스에 미치는 효과를 측정하려면, 감사가 제안한 변경을 적용하기 전후로 eval을 돌려 점수와 비용을 비교하라. 여기서 다룬 가이드 범위 밖의 하네스 문제를 찾으려면, Claude가 알려 주게 하라.</p>

<p>무인 실행(unattended run)에서는 Claude에게 파일 누락, 작동하지 않는 자격 증명, 오류 없이 실패하는 도구처럼 작업이나 환경의 문제를 보고할 수 있는 도구를 주라. 이런 보고는 그렇지 않으면 놓쳤을 하네스 문제를 드러내 줄 수 있다. <code>/claude-api harness-audit</code>은 이런 도구가 없는 무인 하네스에 이 도구를 추가하라고 제안한다. 프로젝트가 보고를 보관하고 있다면, 감사는 그 보고를 근거로 활용한다.</p>

<p>시간이 지나 Claude가 더 유능해지면, 이 가이드와 하네스 구조의 ‘골디락스’ 구간도 바뀐다. 이 명령들은 우리의 가장 좋은 최신 가이드를 담도록 업데이트되므로, 앞으로도 이 명령으로 프롬프트와 하네스를 Claude의 능력에 맞게 보정해 나갈 수 있다.</p>

<footer>
  이 글은 claude.dev(Anthropic 개발자 블로그) 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
