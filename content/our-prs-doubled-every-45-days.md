---
slug: "our-prs-doubled-every-45-days"
title: "우리 PR은 45일마다 두 배로 늘었다. 코드 리뷰는 이렇게 따라잡았다"
nav: "PR 45일마다 2배, 코드 리뷰 따라잡기 · 6~10월 리버트 비율 약 2/3↓(1,000건당 4.9→1.6)·반영 변경 7배+, Claude Approvals(결정론적 정책·세분화 분류기·의도 바뀔 때만 재승인), 인시던트·리버트·카나리 실패로 eval 구축, Code Review가 실제 인시던트 80% 가까이 탐지·리뷰 라운드 감소, 단순한 모델 분류기로 고위험/저위험 분리, 11월 초 96%가 사람 1명 이하·약 1/3은 0명, 매일 도는 바깥 루프, 팀별 중첩 정책(위험·아키텍처·결정·비상 해제), PR Steward, claude.ai 첫 푸시→프로덕션 21→8시간"
main: "claude.dev"
cat: "Engineering"
date: "2026-12-08"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  pre { background: var(--code-bg); padding: 16px 18px; border-radius: 8px;\n    overflow-x: auto; margin: 0 0 16px; line-height: 1.5; }\n  pre code { background: none; padding: 0; font-size: 0.85rem; white-space: pre; }\n  table { border-collapse: collapse; width: 100%; margin: 0 0 20px; font-size: 0.92rem; }\n  th, td { border: 1px solid var(--line); padding: 8px 12px; text-align: left; vertical-align: top; }\n  th { background: var(--code-bg); }\n  .table-wrap { overflow-x: auto; margin: 0 0 20px; }\n  .table-wrap table { margin: 0; min-width: 560px; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure img.phone { max-width: 360px; display:block; margin: 0 auto; }\n  figure video { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#000; display:block; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption b { color: var(--accent); margin-right: 6px; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 14618
---

<!-- rendered HTML -->
<header>
  <h1>우리 PR은 45일마다 두 배로 늘었다. 코드 리뷰는 이렇게 따라잡았다</h1>
  <div class="meta">
    2026년 12월 8일
    · 카테고리: Engineering
    · 글쓴이: Mohamed Hegazy (Member of Technical Staff)
    · 출처: <a href="https://claude.dev/blog">claude.dev</a>
    <span class="orig">원문:
      <a href="https://claude.dev/blog/our-prs-doubled-every-45-days/">Our PRs doubled every 45 days. Here's how code review kept up.</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede">6월부터 10월까지 Claude Code CLI와 Claude 웹·데스크톱·모바일 앱 전반에서, 변경을 되돌리는(revert) 비율은 약 3분의 2 줄었고, 그동안 반영(land)한 변경은 일곱 배 넘게 늘었다.</p>

<h2 id="earlier-this-year-we-had-a-problem">올해 초, 우리에게는 문제가 있었다</h2>

<p>우리는 PR을 처리하는 속도보다 더 빠르게 PR을 열고 있었다. 변경이 쌓여 가고 있었다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/our-prs-doubled-every-45-days/figA-merged-changes.png" alt="2026년 6월 1일 주부터 11월 9일 주까지 웹·데스크톱, 모바일, CLI 저장소의 주간 머지된 변경 수를 나타낸 막대그래프. 6월과 7월의 주들은 약 2,600~4,100 사이에 머문다. 8월부터 막대가 거의 매주 올라가 4,558에서 11월 2일 주의 30,323까지 늘고, 마지막 막대인 11월 9일 주는 38,876으로, 첫 주의 3,099에서 크게 늘었다. 7월 27일 주에는 막대가 없다." loading="lazy">
  <figcaption><b>FIG A</b>주간 머지된 변경 수는 23주 만에 12배 넘게 늘었다 — 웹·데스크톱, 모바일, CLI 저장소 합계, 주별, 2026년.<br>2026년 6월 1일~11월 15일의 주간 머지된 변경 수. 7월 27일 주는 데이터가 불완전해서 뺐다.</figcaption>
</figure>

<p>사람들이 이 문제에 대응하는 방식은 두 가지 중 하나로 갈렸다.</p>

<ul>
  <li><strong>어떤 팀은 서로의 변경에 도장을 찍어 주기(stamping) 시작했다.</strong> Slack에 ‘도장 채널’이 생겨서, 사람들이 자기 PR을 올리면 서로 막힌 것을 풀어 주었다.</li>
  <li><strong>다른 팀은 리뷰 원칙을 고수했다.</strong> 그 결과 몇 주 치 백로그가 쌓였고, 이는 지속 가능하지 않았다.</li>
</ul>

<p>이것은 Anthropic만의 문제가 아니다. 우리 고객들도 AI 코드 리뷰를 도입했는데도 같은 문제를 겪고 있다.</p>

<p><a href="https://fion.ac/jellyfish.pdf">655개 기업을 대상으로 한 하버드 연구</a>에 따르면, 코딩 에이전트는 풀 리퀘스트 수를 늘렸지만 제출부터 승인까지 걸리는 시간도 함께 늘었다. 그리고 그 기업의 79%는 이미 AI 코드 리뷰 도구를 도입한 상태였다.</p>

<p>내 경험상 AI 리뷰어를 추가하는 것만으로는 충분하지 않다. 사람이 여전히 모든 변경을 승인해야 한다면, 여전히 사람이 병목이다.</p>

<p>Claude Code와 Claude 앱의 PR은 대략 45일마다 두 배로 늘고 있었다. 이 속도라면, 사람이 모든 것을 들여다보는 데 기대는 방식은 어떤 것이든 따라갈 수 없다.</p>

<p>10월에 우리는 <a href="https://claude.dev/blog/solving-code-review-at-anthropic/">Claude Code 팀이 코드 리뷰를 하는 방식</a>을 공유했다. 이 글은 그다음 이야기다. 어떤 변경에 사람이 필요한지 우리가 어떻게 결정하는지, 무엇이 통했고 무엇이 통하지 않았는지를 다룬다.</p>

<h2 id="making-pr-approval-tunable">PR 승인을 조정 가능하게 만들기</h2>

<p>우리가 처음 원한 것은 PR 승인 정책을 자동으로 제어할 방법이었다.</p>

<p>사람이 모든 변경을 들여다보는 것은 지속 가능하지 않았다. 그렇다고 사람이 코드를 아예 보지 않아도 될 만큼 준비되었다고 느끼지도 않았다. 우리는 결과가 걱정됐다. 이 변화가 안정성에는 어떤 의미일까? 제품 품질에는? 사용자 만족도에는? 성능에는?</p>

<p>우리는 이전에 GitHub 워크플로와 봇을 여러 개 만들어 두었고, 각각이 PR의 서로 다른 측면을 살폈다. 하지만 이들 사이의 상호작용 때문에 엔지니어는 무슨 일이 일어나고 있는지 알기 어려워졌고, 중앙 DevEx 팀은 어느 영역에 주의가 필요한지 알기 어려워졌다는 것을 깨달았다.</p>

<p>그래서 우리에게는 적응할 수 있고, 잡음 속에서 신호를 골라낼 수 있게 해 주는 정책이 필요했다.</p>

<p>그렇게 만든 것이 지금 베타로 제공되는 <a href="https://claude.com/product/claude-ship">Claude Approvals</a>다. 이것은 모든 변경에 정해진 검사들을 실행하고, 누가 그 변경을 승인해야 하는지를 정하는 결정론적(deterministic) 시스템이다. 그 승인은 사람의 승인일 수도, 코드 리뷰일 수도, 우리가 중요하게 여기는 다른 어떤 신호일 수도 있다.</p>

<p>중요한 부분은 이것이 세분화되어 있다는 점이다. 그저 “이 파일은 민감하다”라고 말하는 대신, 이 파일에 어떤 종류의 변경을 허용할지까지 이야기할 수 있다. 우리는 특정 변경을 감지하는 분류기(classifier)를 만들고, 그 위에 승인 정책을 적용했다.</p>

<p>초기에 흔히 겪은 문제 하나는 같은 PR이 여러 차례 리뷰를 거치는 것이었고, 그러면 사람이 같은 PR을 여러 번 승인해야 했다.</p>

<p>그래서 우리는 이를 단순하게 만들었다. Claude Approvals는 푸시할 때마다 무작정 재승인을 요구하는 대신, PR의 의도나 형태가 재승인이 필요할 만큼 바뀌었는지를 감지할 수 있다.</p>

<p>이 덕분에 엔지니어들의 삶의 질이 크게 나아졌다. PR을 승인하고 원하는 변경을 코멘트로 남겨 두면, 이후 변경이 코멘트의 범위 안에 머물고 위험이나 범위를 더하지 않는 한, 다시 들여다보지 않아도 PR이 반영될 거라고 믿을 수 있다.</p>

<h2 id="identifying-safe-changes-by-looking-at-outcomes">결과를 보고 안전한 변경 가려내기</h2>

<p>이것을 갖춘 다음, 우리는 무엇이 안전한 변경이고 무엇이 아닌지 가려내기 시작했다.</p>

<p>처음에는 코드 리뷰 코멘트를 살펴봤다. 그런데 코드 리뷰 코멘트는 주관적일 수 있어서 쓸모가 없었다. 일관되지도 않고 빠짐없지도 않은 경향이 있어서, 그 위에 eval을 세우기가 어렵다.</p>

<p>대신 우리는 결과를 봤다. 사용자에게 영향을 준 문제들이다. 이것들의 좋은 점은 보통 단일한 진실 공급원(single source of truth)이 있다는 것이다. 변경이 안전했는지 아닌지를 판단할 수 있다.</p>

<p>그래서 지난 12개월 동안의 모든 활동을 훑어 다음을 모았다.</p>

<ul>
  <li><strong>인시던트.</strong> 사용자에게 영향을 준 모든 인시던트를, 원인이 된 변경까지 추적했다.</li>
  <li><strong>공개 이슈.</strong> 사용자들이 GitHub에 보고한 것 중 화제가 되었거나 여러 사용자의 반응을 얻은 것.</li>
  <li><strong>리버트.</strong> 전부.</li>
  <li><strong>포워드 수정(fix-forward).</strong> 우리가 만든 회귀(regression)를 고친 변경.</li>
  <li><strong>앱별 신호.</strong> Claude Code CLI에는 카나리 릴리스가 있다. 카나리를 stable로 승격하지 못할 때마다 이를 데이터 포인트로 삼고, 승격을 막은 변경을 살펴봤다.</li>
</ul>

<p>이 데이터 세트를 확보한 뒤, 우리 파이프라인이 제대로 된 것을 잡아내는지 테스트하는 eval을 만들기 시작했다.</p>

<h2 id="getting-code-review-to-where-green-means-something">Code Review의 초록불이 의미를 갖게 만들기</h2>

<p>eval 세트를 손에 넣은 뒤, 우리는 코드 리뷰가 이 문제들의 대다수를 잡아내기를 원했다. PR에서 초록불이 켜지면, 그 PR에 버그가 없을 확률이 높다고 자신할 수 있기를 바랐다.</p>

<p>그래서 우리는 <a href="https://claude.com/product/code-review">Code Review</a>를 만들고 그 데이터 세트에 맞춰 최적화했다. 다른 공개 데이터 세트도 만들고, 업계에 나와 있는 벤치마크로도 테스트했다. 9월 말에는 Code Review가 우리 eval에 있는 실제 인시던트의 80% 가까이를 잡아내고 있었다.</p>

<p>또 하나 우리가 공들인 것은 PR이 반영되기까지 거치는 리뷰·수정 라운드 수다. 여기에 많은 시간을 들였고, 그 상당 부분은 <a href="https://claude.dev/blog/solving-code-review-at-anthropic/">10월 글</a>에서 다뤘다.</p>

<p>이것은 양방향 작업이었다. Claude가 처음부터 제대로 하도록, 우리가 기대하는 바를 더 명확히 하는 쪽으로 코딩 표준을 바꿨고, 리뷰어는 더 적지만 더 유용한 코멘트를 하도록 최적화했다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/our-prs-doubled-every-45-days/figB-review-rounds.png" alt="2026년 7월 6일부터 11월 2일까지 주별 선 그래프로, 축이 두 개다. 실선은 왼쪽 축의 머지된 PR당 리뷰 라운드 95번째 백분위수로, 11에서 시작해 8월 24일 주에 최고 16까지 올랐다가 9월 말부터 6~8 사이로 떨어지고 7로 끝난다. 점선은 오른쪽 축의 반영까지 걸린 시간 중앙값(시간)으로, 8월까지 약 9~14시간 사이였다가 9월 말부터 약 5~7시간 사이로 떨어지고 5.7시간으로 끝난다." loading="lazy">
  <figcaption><b>FIG B</b>PR당 리뷰 라운드와 반영까지 걸린 시간 — 라운드는 리뷰 피드백 뒤에 이어진 푸시를 뜻한다. 반영까지 걸린 시간은 PR을 연 시점부터 머지까지다. 주별, 2026년.<br>머지된 PR당 리뷰 라운드의 95번째 백분위수, 그리고 PR을 열고 머지하기까지 걸린 시간의 중앙값, 주별. 웹·데스크톱, 모바일, CLI 저장소, 2026년 7월 6일~11월 8일. 7월 27일 주는 보간했다.</figcaption>
</figure>

<p>리뷰어에 가한 변경은 제품의 일부다. 예를 들어 Code Review는 기본적으로 초안(draft)을 건너뛴다. 또 같은 패턴이 나올 때마다 하나하나 지적하는 대신 패턴 자체에 피드백을 준다. 그리고 사소한 지적(nit)이나 기존부터 있던 문제보다 중요한 문제에 집중하게 했다. 이후 라운드는 새 변경에 집중하고, 이미 닫힌 지적을 다시 열지 않는다.</p>

<p>라운드가 줄어드니 엔지니어들은 PR을 붙잡고 지켜보거나, 무엇이 PR을 막고 있는지 계속 확인할 필요가 없다. 결국 PR이 반영되기까지 기다리는 시간이 줄어든다.</p>

<h2 id="deciding-what-needs-human-review">무엇에 사람의 리뷰가 필요한지 결정하기</h2>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/our-prs-doubled-every-45-days/figC-one-human-or-fewer.png" alt="2026년 6월 29일부터 11월 8일까지의 선 그래프로, 축이 두 개다. 왼쪽 축의 점이 찍힌 선은 사람 한 명 이하로 들어간 머지된 PR의 주간 비율이다. 6월 29일 주 61.9%, 8월까지 약 60~72%를 오가다가 9월 21일 주 87.1%, 11월 2일 주 95.9%로 오른다. 오른쪽 축의 점 없는 선은 하루에 머지된 PR 수로, 평일과 주말에 따라 톱니 모양을 그린다. 7월 초 평일 약 600개에서 11월 평일 약 3,800~5,100개로 늘어난다." loading="lazy">
  <figcaption><b>FIG C</b>머지된 PR 수, 그리고 사람 한 명 이하로 들어간 비율 — 웹·데스크톱, 모바일, CLI 저장소 합계, 2026년. PR 수는 일별, 비율은 주별.<br>웹·데스크톱, 모바일, CLI 저장소, 2026년 6월 29일~11월 8일. 일별 PR 수는 근사치다. ‘사람 한 명 이하’는 사람인 작성자와 최종 커밋을 승인한 사람을 센다. 7월 27일 주는 보간했다. CLI는 11월 4일에 웹·데스크톱 저장소로 옮겨졌다. Approvals가 돌지 않는 다른 코드 호스트로 변경이 옮겨 가기 시작하기 전에서 끝난다.</figcaption>
</figure>

<p>Code Review가 좋은 구성 요소라고 확신하게 해 준 지표를 얻고 나니, 다음 질문은 이것이었다. 어떤 변경은 추가로 사람이 보지 않아도 반영해도 안전하고, 어떤 변경은 그렇지 않은가?</p>

<p>염두에 둘 배경이 있다. 우리는 변경에 <a href="https://code.claude.com/docs/en/claude-security">추가 보안 스캔</a>을 돌리는데, 이 스캔은 버그 탐지기가 보통 잡지 못하는 더 깊은 문제 일부를 잡아낸다. 또 어떤 변경이든 위험도와 영향 범위를 식별하는 분류기 세트도 만들었다.</p>

<p>첫 시도는 너무 복잡했다. 다중 벡터 결정 트리(decision tree)를 썼다. 어떤 파일이 위험한지, 전반적인 위험 분석, 변경 자체, 변경 크기를 살피고, 이 모두를 이용해 결정에 이르려 했다. 재현율(recall)은 괜찮았다. 문제는 정밀도(precision)였다. 안전한 변경을 문제로 너무 많이 표시했다. 너무 엄격했다.</p>

<p>흥미롭게도 가장 잘 통한 것은 훨씬 단순한 해법이었다. 우리 시스템을 설명한다. 어떤 종류의 제품인지, 위험이 어디에 있는지, 고치는 비용이 크다고 느끼는 곳이 어디인지. 그런 다음 분류기가 모델에게 이 변경에 추가로 사람의 입력이 필요한지 판단해 달라고 묻게 했다.</p>

<p>우리는 분류기를 과거 데이터로, 일부를 따로 떼어 둔(held out) 채 조정하고 테스트했기 때문에, 이것을 프로덕션에서 켜기 전에 이미 상당한 확신이 있었다. 같은 분류기를 지난 1년간의 PR에 돌려 볼 수 있었고, 그 결과는 분류기가 실제로 어떻게 동작할지 잘 보여 주는 지표였다.</p>

<p>이를 통해 변경을 고위험과 저위험, 두 집합으로 나눌 수 있었다.</p>

<p>저위험 변경에서는 신호에 기댔다. 신호가 초록이면 그 변경은 사람 한 명이 관여한(one human in the loop) 상태로, 즉 단 한 사람만 본 상태로 들어간다. 보통 그 사람은 처음에 Claude에게 그 변경을 만들라고 지시한 사람이다. 모든 신호가 초록이 되면, 그 사람이 코드를 보고 반영해도 안전하다고 판단해 머지를 누른다.</p>

<p>코드의 나머지 부분은 그대로 두어, 변경에 사람 두 명의 관여가 필요하게 했다.</p>

<h3 id="from-one-to-zero">한 명에서 0명으로</h3>

<p>다음 단계는 이것이었다. 코드 대부분에서 사람의 승인을 0으로 줄이려면 어떻게 해야 할까? 우리는 어디에서 사람의 승인을 요구하고 있는지, 그리고 왜 그런지를 살펴보기 시작했다. 왜 이런 위험 등급이 있었을까?</p>

<p>일부는 타당했다. 어떤 위험은 영향 범위 때문에 본질적으로 따라온다. 결제, 사용자 데이터 처리, 보안, 로그인, 자격 증명 관리와 관련된 모든 것이 그렇다.</p>

<p>일부는 컴플라이언스 때문이기도 하다. 많은 고객과 마찬가지로 우리에게도 따라야 하는 업계 규제가 있고, 어떤 경로는 항상 사람이 필요하다.</p>

<p>우리가 관찰한 바로는, 변경의 압도적 다수는 이런 부분을 건드리지 않는다. 그래서 그 밖의 모든 것에 집중했고, 인시던트 비율을 높이지 않으면서 사람의 리뷰 시간을 최소화하는 길에 나섰다.</p>

<p>위험이 낮은 곳에서는 이를 허용했다. <strong>목표 지표가 궤도를 벗어날 때마다 울리는 모니터는 여전히 둔 채로.</strong> 그런 결정을 내릴 수 없는 곳이라면, 그 사실이 우리로 하여금 시스템 설계를 들여다보게 했다. 왜 이 변경이 생각보다 더 위험할까? 대개는 설계를 다시 검토해야 한다는 뜻이었다.</p>

<p>한 예가 Claude Code CLI의 시작(startup) 시퀀스다. 자동 업데이트가 작동하기 전, 시작 시점에 발생한 크래시에서 복구하는 비용은 나중에 생긴 버그에서 복구하는 비용보다 훨씬 크다.</p>

<p>그런데 우리는 대부분의 구성 요소를 시작 경로에서 로드하고 있었고, 그 때문에 다른 코드까지 위험해졌다. 코드 대부분에서 발생하는 예외 하나하나가 시작 시 크래시로 이어질 수 있었다.</p>

<p>그래서 해법은 시작 경로를 다시 검토해 애플리케이션을 시작하는 데 꼭 필요한 최소한의 조각으로 묶어 두고, 그 이후에는 예외를 평소대로 처리하는 것이다. 우리는 이런 설계 변경 일부에 착수했고, 그 덕분에 위험을 훨씬 작은 구성 요소들로 격리할 수 있었다.</p>

<p>더 많은 자동 승인으로 가는 데 도움이 된 또 하나는 사용자의 신뢰를 얻는 것이었다. Claude Approvals가 사람의 승인 없이도 PR을 허용하게 켠 뒤에도, 사람들이 여전히 코드 리뷰를 요청하고 누군가 리뷰할 때까지 자기 변경을 스스로 막아 두는 모습이 보였다. 우리가 배운 것은, 정책을 가능하게 하는 도구는 퍼즐의 한 조각일 뿐이라는 점이다.</p>

<p>나머지는 팀이 시스템에 대한 신뢰를 쌓는 일이었고, 여기에는 시간이 걸렸다. 그 신뢰를 어떻게 쌓았는지는 다음 절, 바깥 루프에서 설명한다.</p>

<p>11월 초에는 웹·데스크톱, 모바일, CLI 저장소 전반에서 변경의 96%가 사람 한 명 이하로 들어갔고, 약 3분의 1은 정책이 허용하는 곳에서 사람의 리뷰 없이 들어갔다.</p>

<h2 id="the-outer-loop-checking-that-quality-holds">바깥 루프: 품질이 유지되는지 확인하기</h2>

<p>이 모든 것에서 가장 중요한 질문은 이것이다. 품질, 안정성, 사용자 만족도를 떨어뜨리지 않고 있다는 것을 어떻게 확인할까? 그리고 시간이 지나도 그것이 어떻게 유지될까?</p>

<p>그래서 우리는 아래에서 보듯 루프 위에 루프를 하나 더 만들었다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/our-prs-doubled-every-45-days/figD-outer-loop.png" alt="두 루프의 다이어그램. 모든 변경마다 도는 안쪽 루프: 변경(Claude가 작성하고 사람이 요청한 것)은 신호와 정책(코드 리뷰, 보안 스캔, 위험 분류기)으로 가고, 사람 두 명·한 명·0명과 함께 반영된다. 거기서 화살표가 아래의 바깥 루프로 이어지며, 바깥 루프는 매일 돈다: 결과 살펴보기(인시던트, 버그, 리버트, 안정성, 막힌 카나리), 베이스라인 확인(eval 실행, 베이스라인을 놓치면 들여다볼 문제가 있다는 뜻), 분류기 업데이트(다음에 비슷한 변경이 오면 알맞은 리뷰를 받도록). 분류기 업데이트에서 신호와 정책으로 다시 올라가는 화살표가 있다." loading="lazy">
  <figcaption><b>FIG D</b>머지 이후에 일어나는 일이 다음 변경에 무엇이 필요한지를 정한다.<br>바깥 루프. 안쪽 루프(INNER LOOP, 모든 변경마다): 변경(A change — Claude가 작성하고 사람이 요청) → 신호와 정책(Signals and policy — 코드 리뷰, 보안 스캔, 위험 분류기) → 반영(It lands — 사람 두 명, 한 명, 또는 0명과 함께). 바깥 루프(OUTER LOOP, 매일): 결과 살펴보기(Look at outcomes — 인시던트, 버그, 리버트, 안정성, 막힌 카나리) → 베이스라인 확인(Check the baselines — eval 실행, 베이스라인을 놓치면 들여다볼 문제가 있다는 뜻) → 분류기 업데이트(Update the classifiers — 다음에 비슷한 변경이 알맞은 리뷰를 받도록).</figcaption>
</figure>

<p>우리는 매일 우리가 중요하게 여기는 데이터를 본다. 안정성, 인시던트, 버그, 리버트, 앞서 말한 모든 결과다. 이 데이터를 이용해, 어떤 변경은 추가적인 사람의 감독 없이 반영해도 안전하고 어떤 변경은 아닌지 결정하는 분류기를 이끌고, 계속 반복해서 개선한다.</p>

<p>우리는 문제가 생기면 알려 주는 eval 베이스라인을 세워 두었다. 문제가 생기면 그 문제를 들여다보고 분류기를 업데이트한다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/our-prs-doubled-every-45-days/figE-reverts.png" alt="2026년 월별 머지된 변경 1,000개당 머지된 리버트 수 막대그래프: 6월 4.9(변경 13,362개 머지), 7월 3.6(13,098개), 8월 2.5(30,527개), 9월 1.6(58,235개), 10월 1.6(100,788개)." loading="lazy">
  <figcaption><b>FIG E</b>변경 1,000개당 리버트는 6월 4.9에서 10월 1.6으로 떨어졌다 — 2026년 6월~10월, 머지된 변경 1,000개당 머지된 리버트 수와 머지된 변경 수.<br>웹·데스크톱, 모바일, CLI 저장소 합계. 포워드 수정은 리버트로 세지 않았다.</figcaption>
</figure>

<p><strong>6월부터 10월까지, 변경을 되돌리는 비율은 약 3분의 2 줄었고, 그동안 반영한 변경은 일곱 배 넘게 늘었다.</strong></p>

<p>지난 3개월 동안 Claude 채팅 API의 가용성은 99.76%에서 99.988%로, Claude Code API는 99.82%에서 99.985%로 올랐다. 여기에는 많은 팀의 많은 노력이 들어갔지만, 핵심은 더 많은 변경을 반영한 것이 그 노력에 방해가 되지 않았다는 점이다.</p>

<p>바깥 루프 덕분에 우리는 내부 파이프라인을 최적화하는 동안에도 품질과 사용자 경험에 관한 불변 조건(invariant)을 지킬 수 있었다. 내부 사용자들과 신뢰를 쌓은 것도 바깥 루프 덕분이다.</p>

<h2 id="letting-teams-write-their-own-policies">팀이 직접 정책을 쓰게 하기</h2>

<p>우리는 웹·데스크톱, 모바일, CLI 저장소를 모두 아우르는 단일 정책과 단일 분류기 세트로 시작했다. 그러다 여러 영역을 가로지르는 위험 분류는 통하지 않는다는 것을 발견했다. 특히 제품이 서로 다를 때, 예를 들어 CLI냐 데스크톱 앱이냐, API냐 백엔드 서비스냐에 따라 그렇다. 너무 엄격하거나 너무 느슨해진다.</p>

<p>그래서 방식을 바꿨다. 이제는 코드 대부분을 아우르는 기본 정책이 있다. 그리고 프로젝트와 팀이 무엇을 어떻게 출시하는지에 따라 이 위험 분류 일부를 재정의(override)한다. 중앙 정책은 여전히 유지되므로, 정책이나 분류기에 대한 변경이 모든 프로젝트에서 같은 절차를 따르도록 보장할 수 있다.</p>

<p>폴더별, 제품별, 또는 조직 전체에 대해 정책을 빠르게 정의할 수 있는 시스템을 갖춘 것은 큰 도움이 되었다. 덕분에 팀들은 자기 시스템에 대한 통찰을 스스로 쌓고 자기 정책을 직접 정할 수 있었다.</p>

<p>사람들이 만든 커스텀 분류기의 예는 다음과 같다.</p>

<ul>
  <li><strong>위험(Risk).</strong> 이 변경이 잘못됐다면 얼마나 나빠질 수 있는가?</li>
  <li><strong>아키텍처(Architecture).</strong> 이 시스템, 또는 시스템의 이 부분이 지켜야 하는 불변 조건은 무엇인가?</li>
  <li><strong>결정(Decisions).</strong> 이 PR에서 사람이 필요한 결정이 내려지고 있는가?</li>
  <li><strong>비상 해제(Break glass).</strong> 이 PR이 진행 중인 인시던트 대응의 일부인가? 그렇다면 반영 전에 적용되는 규칙 일부를 완화할 수 있다.</li>
</ul>

<p>이것은 또한 권한을 분산(federate)할 수 있게 해 준다. Claude Approvals는 중첩된 정책 파일을 지원하므로, 모두가 따라야 하는 단일 정책은 없지만 기본 최상위 정책은 존재한다.</p>

<p>우리 보안 팀은 이것의 변형을 쓴다. 대량의 취약점 수정을 빠르게 들여보낼 수 있도록 Approval 정책을 설정하는 것이다.</p>

<p>이것이 유용한 이유는, 수정을 빠르게 리뷰하고 머지할 방법이 없으면 그 수정들이 쌓이고, 엔지니어링 팀이 그것들을 처리하느라 발이 묶일 수 있기 때문이다.</p>

<h2 id="from-approval-to-merge">승인에서 머지까지</h2>

<p>물론 PR이 승인됐다고 과정이 끝나는 것은 아니다. 다음 단계는 승인에서 머지까지 가는 것이다.</p>

<p>이를 위해 우리는 <a href="https://code.claude.com/docs/en/pr-steward">PR Steward</a>라는 도구를 만들었고, 지금 베타로 제공한다. 이 도구가 하는 일은 사람이 붙잡고 지켜보지 않아도 PR을 반영할 준비가 되게 만드는 것이다.</p>

<p>머지 충돌이 있으면 대신 해결한다. 테스트가 실패하면 대신 해결한다. 스스로 무언가를 승인하거나 머지하지는 않도록 설계되었다.</p>

<p>main 브랜치를 중심으로 조율도 한다. 어떤 변경 때문에 main이 깨지면, 모든 브랜치가 각자 고칠 방법을 찾으려 하는 대신 main이 고쳐질 때까지 기다렸다가 나머지 브랜치들을 업데이트한다.</p>

<p>그리고 반영은 이야기의 절반일 뿐이다. main을 건강하게 유지하고 일주일에 수만 건의 변경을 프로덕션으로 내보내야 하다 보니, 반영과 릴리스 흐름도 최적화하게 되었다. 그것만으로도 큰 이야기이므로, 어떻게 했는지는 후속 글에서 공유하겠다.</p>

<h2 id="focusing-on-developer-experience-as-an-empirical-problem">개발자 경험을 경험적 문제로 다루기</h2>

<p>사람들은 변경을 반영하는 일을 시스템에 믿고 맡기고, 실제 코드 리뷰를 해야 할 때만 관여한다. 이를테면 이런 질문들이다. 이것이 풀어야 할 올바른 문제인가? 올바른 접근인가? 제약과 트레이드오프는 무엇인가?</p>

<p>이제 사람들은 코드 리뷰를 요청하러 다니고, 그중 일부 리뷰를 두고 논쟁하고, 수정이 끝날 때까지 붙잡고 지켜보고, 테스트가 초록이 될 때까지 계속 기다렸다가 반영할 필요가 없다. 안전하고 타당한 경우에는 이 과정의 상당 부분이 알아서 관리된다.</p>

<p>웹의 claude.ai에서는 이렇게 나타난다.</p>

<div class="table-wrap">
<table>
  <thead>
    <tr><th>중앙값</th><th>약 3개월 전</th><th>11월 초</th></tr>
  </thead>
  <tbody>
    <tr><td>승인 대기</td><td>5시간</td><td>2시간</td></tr>
    <tr><td>반영에서 프로덕션까지</td><td>11시간</td><td>4시간</td></tr>
    <tr><td>첫 푸시에서 프로덕션까지</td><td>21시간</td><td>8시간</td></tr>
  </tbody>
</table>
</div>

<p>Approvals는 그 일부다. 지속적 배포(continuous deployment)와 더 빠르고 더 신뢰할 수 있는 리뷰도 여기에 들어 있다.</p>

<p>우리가 이런 결과를 얻은 데에는 개발자 경험에 경험적(empirical) 접근을 취한 것도 한몫했다. 우리는 문제를 결과의 관점에서, 그리고 숫자의 관점에서 봤다.</p>

<p>우리는 시스템의 어느 한 조각이 모든 것을 해내거나 그냥 잘 돌아가리라고 믿지 않는다. 우리는 eval로 테스트하고 과거 데이터에 맞춰 조정하면서 이 조각들에 대한 확신을 쌓았다. 그리고 모든 부분에 어떤 형태로든 안전장치를 둬서, 시스템 전체가 올바른 방향으로 움직이고 있다는 것을 알 수 있게 한다.</p>

<footer>
  이 글은 claude.dev(Anthropic 개발자 블로그) 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
