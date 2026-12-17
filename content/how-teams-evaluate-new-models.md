---
slug: "how-teams-evaluate-new-models"
title: "새 모델을 평가하는 방법: 여섯 팀에게서 배운 네 가지 모범 사례"
nav: "새 모델 평가 모범 사례 4가지 · Sara Mote, 공개 벤치마크 포화(SWE-bench Pro 일부 Opus 5.5 89.9%·Fable 5.2 93%)·인프라 노이즈, ① 실제 업무로 평가(Rogo BigFinance Bench 928과제·채점 기준 15,656개·과제당 평균 17개, Walleye Capital 실제 코드 체크아웃·시장 데이터), ② 새 모델마다 effort 재테스트(Optiver 인턴 시험 88문항 표: Opus 5.5 medium 75.7% vs Opus 5 extra-high 75.0%·출력 토큰 53%↓, 에이전틱 코딩 턴 31%·토큰 21%↓, Deloitte 최저 effort로 버그 72% vs 56%·분석 3질문·수정 시간까지 비용, Factory 첫 medium 기본값·토큰 20~25%↓), ③ 통과/실패 이상 채점(Box 함정 루브릭·반복 실행 일관성·토큰 1/3, Deloitte 놓친 버그+잘못된 경보 함께), ④ 평가 자체 점검(Optiver 나노초 타임스탬프 부동소수점 함정 96.3% vs 93.2%·8개 모델 중 1위·더 어려운 평가, Rogo 다 통과하는 과제 은퇴), 체크리스트 4개, 추천 읽을거리"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-17"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  .lede { color:#333; font-size: 1.05rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .tbl { overflow-x:auto; margin: 20px 0 8px; }\n  table { border-collapse: collapse; width: 100%; font-size: 0.95rem; }\n  th, td { border-bottom: 1px solid var(--line); padding: 8px 12px; text-align: left; }\n  th { border-bottom: 2px solid #d1cfc5; font-weight: 600; }\n  .tbl-note { color: var(--muted); font-size: 0.85rem; font-style: italic; margin: 0 0 20px; }\n  .recs { display:grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap:14px; margin: 16px 0 24px; }\n  .rec { border:1px solid var(--line); border-radius:10px; padding:12px; text-decoration:none; color:var(--fg);\n    display:flex; flex-direction:column; gap:6px; }\n  .rec img { width:100%; height:auto; aspect-ratio: 1 / 1; object-fit: contain; background:#faf9f5; border-radius:6px; }\n  .rec .kind { color:var(--muted); font-size:0.78rem; }\n  .rec .t { font-weight:600; font-size:0.92rem; line-height:1.45; }\n  .rec .cta { color:var(--accent); font-size:0.85rem; margin-top:auto; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 12270
---

<!-- rendered HTML -->
<header>
  <h1>새 모델을 평가하는 방법: 여섯 팀에게서 배운 네 가지 모범 사례</h1>
  <div class="meta">
    2026년 12월 17일
    · 카테고리: Best practices
    · 글쓴이: Sara Mote
    · 읽는 시간: 12분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/how-teams-evaluate-new-models">How to evaluate new models: four best practices from six teams</a>
    </span>
  </div>
</header>

<figure class="hero"><img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-teams-evaluate-new-models/hero.svg" alt="원문 글의 대표 일러스트"></figure>

<p class="lede">Optiver, Rogo, Deloitte, Walleye Capital, Factory, Box가 실제 업무로 평가(eval)를 만들고 품질과 비용 사이에서 알맞은 균형을 찾는 방법.</p>

<nav class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#1-build-your-eval-from-real-work">실제 업무로 평가를 만드세요</a></li>
    <li><a href="#2-re-test-every-effort-level-when-a-new-model-lands">새 모델이 나오면 모든 effort 수준을 다시 테스트하세요</a></li>
    <li><a href="#3-score-more-than-pass-or-fail">통과/실패 이상을 채점하세요</a></li>
    <li><a href="#4-check-the-eval-not-just-the-model">모델만이 아니라 평가 자체도 점검하세요</a></li>
    <li><a href="#a-checklist-for-your-next-model-eval">다음 모델 평가를 위한 체크리스트</a></li>
  </ol>
</nav>

<p>공개 벤치마크는 모델의 능력을 파악하는 데 유용한 출발점입니다. 하지만 <a href="https://www.anthropic.com/claude-opus-5-5" target="_blank" rel="noopener noreferrer">Claude Opus 5.5</a>를 소개하면서 언급했듯이, 오늘날의 능력 수준에서는 벤치마크 점수 차이만으로 전체 이야기를 할 수 없습니다. 최신 모델들은 많은 벤치마크를 포화(saturate) 상태로 만들기 시작했습니다. 예를 들어 SWE-bench Pro의 일부 문항에서 <a href="https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf" target="_blank" rel="noopener noreferrer">Claude Opus 5.5는 과제의 89.9%를, Claude Fable 5.2는 93%를 해결했습니다.</a> 그리고 이런 작은 차이는 때로 성능이 아니라 <a href="https://www.anthropic.com/engineering/infrastructure-noise" target="_blank" rel="noopener noreferrer">인프라 노이즈(infrastructure noise)</a> 때문이기도 합니다.</p>

<p><a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">AI 에이전트 평가(evals for AI agents)</a>에 관한 저희 가이드는 채점기(grader), 시행(trial), 통과율(pass rate)의 작동 방식을 다룹니다. 하지만 실제로 평가가 어떤 모습인지 알아보기 위해, 여섯 팀(트레이딩 회사 한 곳, 헤지펀드 한 곳, 컨설팅 회사 한 곳, 소프트웨어 회사 세 곳)이 자신들이 실제로 하는 업무에 비추어 새 모델을 어떻게 테스트하는지 살펴봤습니다.</p>

<p>이 팀들은 실제 업무로 평가를 만들고, 모든 effort 설정을 돌려 보고, 정확도와 함께 속도·비용·일관성을 채점하며, 평가 자체도 계속 점검합니다. 이들이 어떻게 하는지, 그리고 여러분이 가져다 쓸 수 있는 것은 무엇인지 소개합니다.</p>

<h2 id="1-build-your-eval-from-real-work">1. 실제 업무로 평가를 만드세요</h2>

<p>모델이 여러분의 업무에서 어떤 성과를 낼지 이해하려면, 현실 세계의 과제로 평가를 만들고 여러분의 사람들이 충족해야 하는 기준에 맞춰 채점하세요. Rogo와 Walleye Capital은 실제로 그 일을 하는 도메인 전문가와 함께 과제, 기준 답안(reference answer), 루브릭(rubric)을 만드는 방식으로 평가를 설계합니다.</p>

<h3>Rogo: 모델에게 애널리스트와 같은 기준을 적용하기</h3>

<p>Rogo는 투자은행, 사모펀드, 그 밖의 금융 회사를 위한 AI 플랫폼을 운영합니다.</p>

<p>공개 금융 벤치마크는 보통 원문 텍스트를 모델에게 건네준 채로 하위 기술 하나나 최종 숫자 하나를 테스트합니다. Rogo의 Applied AI 담당 Alex Wang은 이렇게 말했습니다. “금융은 사람에게 더 높은 기준을 요구합니다. 금융에서의 판단은 핵심 분석이 시작되기도 전에 이미 이뤄집니다. 공시 자료든, 실적 발표 녹취록이든, 시장 데이터든 적절한 출처를 정하는 일부터, 각 회사나 거래에 고유한 미묘한 차이를 맞춰 보는 일까지요.”</p>

<p>금융 업무를 재현하기 위해 Rogo는 금융 전문가들이 작성한 928개의 개방형 리서치 과제로 BigFinance Bench를 만들었습니다. 과제는 가치평가(valuation), 비교 기업 분석(comparables), M&amp;A, 이익의 질(earnings quality), 스크리닝을 다룹니다. Rogo의 평가에서 모델은 금융 분야 사람이 일하는 것과 똑같이 도구를 쓰며 오픈북으로 작업합니다.</p>

<p>벤치마크 전체에 걸쳐 Rogo는 52명의 금융 전문가가 작성하고 12명의 시니어 검토자가 독립적으로 감사한 15,656개의 개별 채점 기준을 개발했습니다. 각 과제에는 평균 17개의 가중치가 매겨진 기준이 있으며, 단순히 최종 답의 정확도가 아니라 바탕이 되는 리서치의 질, 금융 개념의 적용, 분석의 엄밀함을 평가합니다. 각 단계를 채점함으로써 Rogo는 모델의 실제 성능을 더 명확하게 파악합니다.</p>

<p>Wang은 이렇게 말했습니다. “도출 과정이 깔끔한 오답은 1분이면 고칠 수 있지만, 도출 과정이 없는 정답은 신뢰할 수 없고, 그래서 쓸 수도 없습니다.”</p>

<h3>Walleye Capital: 실제로 일이 일어나는 곳에서 테스트하기</h3>

<p>헤지펀드 Walleye Capital은 연구원들이 실제로 하는 것과 같은 종류의 과제로, 그들이 쓰는 것과 같은 환경에서 평가를 만듭니다. Walleye Capital의 Central Equity Quant Research Engineering 총괄인 Frank Corrao는 이렇게 말했습니다. “공개 벤치마크는 여기서 별로 알려 주는 게 없습니다. 우리 데이터, 우리 코드, 우리 관례를 대상으로 돌아가지 않으니까요.”</p>

<p>과제는 일상적인 데이터 분석부터 알파 모델링(alpha modeling), 포트폴리오 최적화까지 다양합니다. 에이전트는 Walleye 코드의 실제 체크아웃에서, 실제 시장 데이터에 접근하며 작업합니다.</p>

<p>이 평가는 Walleye 팀이 워크플로의 어느 부분에서 모델에 의지할 수 있고, 어느 부분에서 여전히 사람이 더 가까이 관여해야 하는지 이해하는 데 도움이 됩니다. 또한 모델을 둘러싼 지시문, 도구, 하네스(harness)를 어떻게 개선해야 할지 판단하는 데도 도움이 됩니다.</p>

<h2 id="2-re-test-every-effort-level-when-a-new-model-lands">2. 새 모델이 나오면 모든 effort 수준을 다시 테스트하세요</h2>

<p>새 모델이 나오면 effort 설정을 다시 살펴봐야 합니다. effort 설정은 모델이 답하기 전에 얼마나 추론하고, 확인하고, 탐색할지를 정합니다. effort가 높을수록 대개 토큰도 많이 쓰므로, 여러분의 업무에 맞는 기본 설정을 찾는 것이 품질과 비용의 균형을 잡는 방법입니다.</p>

<p>Optiver, Deloitte, Factory는 각각 더 낮은 effort 설정의 새 모델이 더 높은 effort의 이전 모델과 같거나 더 나은 성과를 낸다는 것을 발견했습니다. (<a href="https://claude.com/resources/articles/claude-model-and-effort-level-in-claude-code" target="_blank" rel="noopener noreferrer">모델과 effort 설정을 고르는 방법</a>에 대해서는 자세히 써 두었습니다.)</p>

<h3>Optiver: 같은 정확도, 절반의 추론 예산</h3>

<p>글로벌 트레이딩 회사 Optiver는 여러 평가 가운데 하나로, 트레이딩 인턴에게 내는 시험으로 새 모델을 테스트합니다. 시장 메커니즘, 파생상품 가격 결정, 리스크와 헤지를 다루는 88문항입니다. Optiver는 도구 없이, low부터 extra-high까지 각 effort 수준에서 각 모델에게 전체 시험을 다섯 번씩 치르게 했습니다.</p>

<div class="tbl">
<table>
  <thead>
    <tr><th>Effort</th><th>Claude Opus 5.5</th><th>Claude Opus 5</th></tr>
  </thead>
  <tbody>
    <tr><td>Low</td><td>74.3%</td><td>68.4%</td></tr>
    <tr><td>Medium</td><td>75.7%</td><td>72.0%</td></tr>
    <tr><td>High</td><td>75.9%</td><td>73.4%</td></tr>
    <tr><td>Extra-high</td><td>76.8%</td><td>75.0%</td></tr>
  </tbody>
</table>
</div>
<p class="tbl-note">Opus 모델에 대한 Optiver 내부 테스트 결과, 2026년 9월</p>

<p>Opus 모델들을 비교한 결과, Optiver는 medium effort의 Opus 5.5가 75.7%를 기록해 extra-high effort의 Opus 5(75.0%)를 넘어섰고, Opus 5.5는 출력 토큰을 53% 적게 썼다는 것을 확인했습니다. 새 모델이 더 낮은 effort 설정에서, 약 절반의 추론 예산으로 이전 모델의 extra-high 점수에 맞먹은 것입니다.</p>

<p>실행할 때마다 결과가 더 크게 달라지는 Optiver의 에이전틱 코딩 테스트 묶음에서도, Opus 5.5는 같은 설정에서 더 적은 자원으로 더 많은 것을 해냈습니다. 두 모델 모두 high effort로 돌렸는데, Opus 5.5는 에이전트 턴을 31%, 출력 토큰을 21% 적게 쓰면서 Opus 5와 같은 수준의 평가 품질을 냈습니다.</p>

<h3>Deloitte: 버텨 내는 가장 낮은 설정 찾기</h3>

<p>Deloitte는 컨설턴트들이 정기적으로 하는 두 종류의 업무로 Opus 5.5를 테스트합니다. 하나는 코드에서 버그를 찾는 리뷰입니다. 다른 하나는 비즈니스 문제를 분석하고 무엇을 해야 할지 권고하는 일입니다. Deloitte는 각 과제마다 품질 기준을 정하고, 그 기준을 꾸준히 충족하는 가장 낮은 effort 설정을 찾습니다. Deloitte Consulting LLP의 CIO인 Carl Bennett는 이렇게 말했습니다. “평균도 보지만, 모델이 무엇을 틀렸는지도 봅니다. 놓친 버그 하나, 잘못된 계산 하나가 중요할 수 있으니까요.”</p>

<p>코드 리뷰에서 Opus 5.5는 가장 낮은 effort 설정에서 알려진 버그의 72%를 잡아냈고, high effort의 Opus 5는 56%였습니다. 비즈니스 분석에 대해서는 Deloitte가 세 가지를 묻습니다.</p>

<ul>
  <li>계산이 맞는가?</li>
  <li>근거가 보여 주는 것과 모델이 가정한 것이 명확히 구분되는가?</li>
  <li>분석이 권고를 뒷받침하는가?</li>
</ul>

<p>Opus 5.5는 Deloitte가 테스트한 과제 중 상당수에서 low effort로 그 기준을 충족했습니다. Deloitte는 새로운 유형의 업무마다 평가를 다시 실행합니다.</p>

<p>Deloitte는 사람들이 결과물을 검토하고 수정하는 데 쓰는 시간도 셉니다. Bennett는 이렇게 말했습니다. “답 하나에 돈을 덜 내더라도, 다시 돌려야 하거나 고치는 데 시간을 더 써야 한다면, 그 일은 결국 우리에게 더 많은 비용이 들 수 있습니다.”</p>

<h3>Factory: 보상은 새로운 기본값</h3>

<p>기업용 AI 코딩 에이전트를 만드는 Factory에게 effort 설정은 고객이 내는 비용과 기다리는 시간에 영향을 줍니다. Factory의 Member of Technical Staff인 Zimu Li는 이렇게 말했습니다. “우리는 비용과 결과의 균형이 가장 좋은 추론 수준을 기본값으로 씁니다.”</p>

<p>그 기본값은 지금까지 high effort 설정이었지만, Factory는 내부 평가에서 medium의 Opus 5.5가 high의 Opus 5와 맞먹으면서도 출력 토큰은 20~25% 적게 쓴다는 것을 발견했습니다. 그래서 Opus 5.5는 Factory가 medium effort를 기본값으로 쓰게 될 첫 번째 Anthropic 모델이 되었습니다.</p>

<h2 id="3-score-more-than-pass-or-fail">3. 통과/실패 이상을 채점하세요</h2>

<p>알맞은 effort 수준을 고른다는 것은 품질과 비용 사이의 알맞은 균형을 찾는다는 뜻이므로, 채점은 단순한 통과율·실패율을 넘어서야 합니다. Box와 Deloitte는 모델이 걸린 시간, 작업에 든 비용, 결과의 반복 가능성, 그리고 도중에 무엇이 잘못됐는지 같은 요소를 측정합니다.</p>

<h3>Box: 반복 실행이 일관성을 드러낸다</h3>

<p>인텔리전트 콘텐츠 관리(Intelligent Content Management) 플랫폼인 Box는 모델 평가에서, 실제 고객 콘텐츠가 아니라 전문가가 만든 테스트 케이스를 사용해 AI 에이전트가 만든 결과물을 채점합니다.</p>

<p>전문가가 과제마다 가중치가 매겨진 기준으로 루브릭을 작성하는데, 여기에는 문서가 뒷받침하지 않는 내용을 모델이 자신 있게 말하면 감점하는 함정 문항도 들어 있습니다. 같은 실행에서 Box는 토큰, 비용, 완료까지 걸린 시간, 호출한 도구도 추적합니다. 고객들은 같은 과제를 모든 계약서나 송장에 걸쳐 돌리는 경향이 있기 때문에, Box는 반복 실행 간의 일관성도 측정합니다.</p>

<p>Box의 AI 제품 담당 VP인 Yashodha Bhavnani는 이렇게 말했습니다. “한 번의 실행은 모델이 무엇을 할 <em>수 있는지</em> 알려 주고, 반복 실행은 모델이 실제로 무엇을 <em>할지</em> 알려 줍니다. 일관성이 없으면 나쁜 결과물 하나만 잃는 게 아니라, 좋은 결과물을 믿을 수 있는 능력까지 잃게 됩니다.”</p>

<p>Box의 평가에서 Opus 5.5는 같은 수준의 품질을 내는 데 Opus 5가 쓴 토큰의 3분의 1만 썼습니다.</p>

<h3>Deloitte: 놓친 것과 잘못된 경보를 함께 세기</h3>

<p>코드 리뷰를 평가할 때 Deloitte는 결함이 알려진 케이스를 만들어, 모델이 어떤 버그를 잡고 어떤 버그를 놓치는지, 그리고 실제로는 존재하지 않는 문제를 얼마나 자주 지적하는지 확인합니다.</p>

<p>Bennett는 이렇게 말했습니다. “잡아낸 버그만 측정하면, 가능한 모든 우려를 제기하는 모델에 보상을 주게 될 수 있습니다. 잘못된 경보만 측정하면, 말을 거의 안 하는 모델이 중요한 결함을 놓치면서도 좋아 보일 수 있습니다.”</p>

<p>Deloitte는 Opus 5.5가 알려진 버그를 더 많이 잡아내면서도 검토자가 걸러 내야 할 노이즈는 더 적게 만든다는 것을 확인했습니다.</p>

<h2 id="4-check-the-eval-not-just-the-model">4. 모델만이 아니라 평가 자체도 점검하세요</h2>

<p>평가도 다른 도구와 마찬가지로 관리가 필요합니다. 모델이 가장 어려운 과제를 어떻게 다루는지 읽어 보면, 평가가 여전히 원래 측정하려던 것을 측정하고 있는지, 그리고 언제 기준을 높여야 할지 알 수 있습니다.</p>

<h3>Optiver: 이전 어떤 모델도 잡지 못한 함정</h3>

<p>Optiver의 시장 데이터 평가는 모델에게 여러 데이터 피드의 거래 메시지를 주고, 어떤 것들을 결합할 가치가 있는지 묻습니다. 메시지에는 나노초 단위 타임스탬프가 붙어 있는데, 정밀도를 잃지 않고 분석해야 합니다. 사람이든 모델이든 이 타임스탬프를 표준 부동소수점(floating-point) 데이터 타입으로 변환하는 경우가 많은데, 그러면 값이 반올림되어 실제로는 없는 타이밍 패턴이 생기고 이후 분석이 왜곡됩니다.</p>

<p>Opus 5.5는 첫 번째 계산에서 비정상적으로 규칙적인 패턴이 나왔다는 것을 알아챘습니다. 원래 타임스탬프를 확인하고, 반올림을 찾아내고, 전체 정밀도로 비교를 다시 실행했습니다. Opus 5.5는 배점의 96.3%를 받아 Opus 5(93.2%)를 앞섰고, 출력 토큰은 39% 적게 썼으며, Optiver가 테스트한 여덟 개 모델 가운데 1위를 차지했습니다.</p>

<p>Optiver의 Senior AI Engineer인 Rohan Mirchandani는 이렇게 말했습니다. “그건 이전 어떤 모델도 어떤 평가에서도 잡아내지 못했던 특정 항목이라는 걸 알고 있었기 때문에, 모델이 그걸 찾아내 올바르게 처리하는 걸 보는 건 흥미롭고 신나는 일이었습니다.”</p>

<p>그 함정은 분석 평가에서 모델들이 꾸준히 실패하던 마지막 항목 중 하나였기 때문에, 이제 그 벤치마크는 포화에 가까워졌습니다. Optiver는 같은 영역에서 더 어려운 평가를 만들 계획입니다.</p>

<h3>Rogo: 모든 모델이 통과하는 과제는 은퇴시키기</h3>

<p>Rogo도 같은 방식으로 일합니다. 제품이 새로 얻는 능력마다 그것을 증명하는 과제를 추가하고, 이제 모든 모델이 통과하는 과제는 은퇴시킵니다. Wang은 이렇게 말했습니다. “평가를 일회성 보고서가 아니라 하나의 제품으로 다루세요.”</p>

<h2 id="a-checklist-for-your-next-model-eval">다음 모델 평가를 위한 체크리스트</h2>

<p>이 팀들을 살펴보면 같은 모범 사례가 반복해서 나타납니다.</p>

<ol>
  <li><strong>실제 업무의 입력과 기준에서 출발하세요.</strong></li>
  <li><strong>모든 effort 수준을 훑어보고, 기본값을 정하고, 새 모델이 나올 때마다 다시 살펴보세요.</strong></li>
  <li><strong>과제 통과율 이상을 채점하세요. 지연 시간(latency), 비용, 편차(variance)까지 포함해서요.</strong></li>
  <li><strong>평가가 포화에 가까워지면 과제를 은퇴시키고 더 어려운 과제를 만드세요.</strong></li>
</ol>

<p>Rogo의 Alex Wang은 이렇게 말했습니다. “AI를 만드는 회사라면 평가에 집착해야 합니다.”</p>

<p>첫 평가 묶음을 만들려면 저희의 온디맨드 세션 <a href="https://claude.com/resources/webinars/evals-for-ai-agents-how-product-builders-get-the-most-out-of-every-new-model" target="_blank" rel="noopener noreferrer">AI 에이전트 평가(Evals for AI agents)</a>를 시청하세요.</p>

<hr>

<h2 id="recommended-reading">추천 읽을거리</h2>

<div class="recs">
  <a class="rec" href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">
    <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-teams-evaluate-new-models/demystifying-evals.svg" alt="" loading="lazy">
    <span class="kind">아티클</span>
    <span class="t">AI 에이전트 평가, 알기 쉽게 풀어 보기 (Demystifying evals for AI agents)</span>
    <span class="cta">더 읽기 →</span>
  </a>
  <a class="rec" href="https://anthropic.ondemand.goldcast.io/on-demand/2b66710b-1e1c-4f9d-abd6-f5ab4ba87662" target="_blank" rel="noopener noreferrer">
    <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-teams-evaluate-new-models/webinar-evals.svg" alt="" loading="lazy">
    <span class="kind">웨비나</span>
    <span class="t">AI 에이전트 평가: 제품 빌더가 새 모델마다 최대한의 성과를 끌어내는 법 (Evals for AI Agents: How Product Builders Get the Most Out of Every New Model)</span>
    <span class="cta">온디맨드로 보기 →</span>
  </a>
  <a class="rec" href="https://claude.dev/blog/which-claude-model-should-you-build-with/" target="_blank" rel="noopener noreferrer">
    <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-teams-evaluate-new-models/which-claude-model.svg" alt="" loading="lazy">
    <span class="kind">아티클</span>
    <span class="t">어떤 Claude 모델로 만들어야 할까? (Which Claude model should you build with?)</span>
    <span class="cta">더 읽기 →</span>
  </a>
  <a class="rec" href="https://claude.com/resources/articles/claude-model-and-effort-level-in-claude-code" target="_blank" rel="noopener noreferrer">
    <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/how-teams-evaluate-new-models/model-effort-level.svg" alt="" loading="lazy">
    <span class="kind">아티클</span>
    <span class="t">Claude Code에서 Claude 모델과 effort 수준 고르기 (Choosing a Claude model and effort level in Claude Code)</span>
    <span class="cta">더 읽기 →</span>
  </a>
</div>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
