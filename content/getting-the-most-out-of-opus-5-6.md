---
slug: "getting-the-most-out-of-opus-5-6"
title: "Opus 5.6 제대로 활용하기"
nav: "Opus 5.6 제대로 활용하기 · Addy Osmani, Opus 5.5 대비 같은 프롬프트 비교(공룡 3D 영상 32시간·눈꺼풀·비늘·햇빛), 빠른 팁 5개, 문제 전체를 맡기기(체스 엔진 1시간·자기 대국 신경망 스스로 학습·Opus 5.5에 98승 2무·Fable 5.2에 93승 6무 1패, 컨테이너 항구 360 vs 89개·트럭 경로, 사진 29종 1장씩 분류 50% vs 28%, 브라우저 속 컴퓨터 부팅 35초 vs 2분, Python-Markdown 병목 0.03초 vs 3.96초), 도면·스크린샷(필라델피아 집회소 보수 도면 12장→3D+입찰 워크시트·“맞지 않는 것도 알려 줘”, 화이트보드 스케치→앱, Claude Motion 인포그래픽 애니메이션), 중간 요구사항 변경(모터 코일 회로 기판 구멍 12→22mm·70개 검사), 마우스(300·144조각 퍼즐·6분 계획·조작법 상세히), 애니메이션(코드로 렌더링·C++ 레이 트레이서·60fps vs 오프라인), 점검량 정하기(후속 요청 구체적으로·서브에이전트 블라인드 리뷰·CLAUDE.md 테스트 상한·“약 60분”·진행 보고·다른 봇 맹신 금지·/doctor prompt-audit·medium부터), Fable 5.2 비교(축구 로봇 126/144·112/144, 작업별 모델 표), 차단 시 /feedback, API 설정(max_tokens 128k·compaction 16k/64k·1시간 캐시·thinking 토큰 수 베타 헤더·이전 메시지 수정 시 400·stop_reason schema_enforcement_failed·리서치 시스템 프롬프트)"
main: "claude.dev"
cat: "Playbooks"
date: "2026-12-21"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  pre { background: var(--code-bg); padding: 16px 18px; border-radius: 8px;\n    overflow-x: auto; margin: 0 0 16px; line-height: 1.5; }\n  pre code { background: none; padding: 0; font-size: 0.85rem; white-space: pre; }\n  table { border-collapse: collapse; width: 100%; margin: 0 0 20px; font-size: 0.92rem; }\n  th, td { border: 1px solid var(--line); padding: 8px 12px; text-align: left; vertical-align: top; }\n  th { background: var(--code-bg); }\n  .table-wrap { overflow-x: auto; margin: 0 0 20px; }\n  .table-wrap table { margin: 0; min-width: 560px; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px; background:#fff; }\n  figure video { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#000; display:block; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption b { color: var(--accent); margin-right: 6px; }\n  figcaption a { color: var(--accent); }\n  .vs { display:flex; justify-content: space-around; font-size: 0.8rem; font-weight: 700;\n    color: var(--muted); margin-bottom: 6px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .prompt-label { display:inline-block; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.08em;\n    color: var(--accent); margin: 8px 0 4px; }\n  pre.prompt { white-space: pre-wrap; border-left: 3px solid var(--accent); }\n  pre.prompt code { white-space: pre-wrap; }\n  details.orig-prompt { margin: -8px 0 18px; font-size: 0.85rem; color: var(--muted); }\n  details.orig-prompt summary { cursor: pointer; }\n  details.orig-prompt pre { margin-top: 8px; }\n  .chart { border:1px solid var(--line); border-radius: 8px; padding: 16px 18px; }\n  .chart table { margin: 0; font-size: 1rem; }\n  .chart td.num, .chart th.num { text-align: center; }\n  .chart td.num { font-size: 1.6rem; font-weight: 600; }\n  .bar-row { display:grid; grid-template-columns: 80px 1fr 48px; align-items:center; gap: 10px;\n    margin: 6px 0; font-size: 0.88rem; font-weight: 600; }\n  .bar-track { background: var(--code-bg); border-radius: 4px; height: 18px; overflow:hidden; }\n  .bar-fill { background: var(--accent); height: 100%; }\n  .bar-fill.dim { background: #b9b2ac; }\n  .race { display:grid; grid-template-columns: 1fr 1fr; gap: 14px; }\n  .race > div { border:1px solid var(--line); border-radius: 8px; padding: 14px; text-align:center; }\n  .race .t { font-size: 1.8rem; font-weight: 700; color: var(--accent); }\n  .race .who { font-weight: 700; }\n  .race .runs { color: var(--muted); font-size: 0.85rem; }"
has_markdown: false
markdown_length: 0
html_length: 40244
---

<!-- rendered HTML -->
<header>
  <h1>Opus 5.6 제대로 활용하기</h1>
  <div class="meta">
    2026년 12월 21일
    · 카테고리: Playbooks
    · 글쓴이: Addy Osmani
    · 출처: <a href="https://claude.dev/blog">claude.dev</a>
    · 읽는 시간: 16분
    <span class="orig">원문:
      <a href="https://claude.dev/blog/getting-the-most-out-of-opus-5-6/">Getting the most out of Opus 5.6</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede">Opus 5.6에게 더 큰 일을 맡기고, 도면과 스크린샷으로 작업하게 하고, 오래 걸리는 실행을 통제하는 방법.</p>

<p>Opus 5.6을 막 출시했다! 우리의 최신 Opus 모델인데, Opus 5.5를 쓰다가 넘어와 보니 차이가 꽤 빨리 눈에 띄었다. 도면과 스크린샷을 더 믿을 만하게 읽고, 시각적인 것(3D 장면, 애니메이션, 게임)이라면 무엇이든 훨씬 잘하며, 마우스를 더 정밀하게 다룬다.</p>

<p>예를 들어, 두 모델에게 공룡이 나오는 짧은 영상을 만들어 달라고 했다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-a.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-a-poster.jpg" aria-label="Claude Opus 5.5의 트리케라톱스(왼쪽)와 Claude Opus 5.6의 트리케라톱스(오른쪽). 영상 내내 하단에 “Claude가 3D 소프트웨어로 만든 영상”이라는 문구가 나온다."></video>
  <figcaption><b>그림 A</b>트리케라톱스가 숲길을 걷다가 멈춰 서서 카메라를 응시한다. 두 모델은 같은 프롬프트를 받았고, 각각 약 40개의 피드백 메모(Opus 5.6 쪽이 더 길었다)를 받았으며, 각자 대략 32시간에 걸쳐 완전한 3D 장면을 한 조각씩 만들어 냈다. 외부 모델, 스캔, 사진은 전혀 쓰지 않았고 모든 작업을 3D 소프트웨어로 했다. 이 데모는 Jeremy Berman이 만들었다.</figcaption>
</figure>

<p>Opus 5.5의 영상도 꽤 괜찮다. 공룡을 자세히 보기 전까지는. Opus 5.6은 눈꺼풀에 주름을 넣고 뿔에 상처 자국을 냈다. 비늘에는 그럴듯한 입체감이 있고, 위쪽 나뭇가지 사이로 들어오는 얼룩진 햇빛이 길 위에 떨어지는 것과 똑같이 공룡 등 위에도 떨어진다.</p>

<p>물론 여러분이 공룡 하나를 모델링하는 데 32시간을 쓸 일은 아마 없을 것이다. 하지만 여기서 두 모델을 갈랐던 차이는 일상적인 사용에도 그대로 이어질 수 있다. 두 모델에게 같은 작업을 줄 때마다 우리가 거듭 확인한 점이다.</p>

<ul>
  <li><strong>더 믿을 만한 시각 능력.</strong> 오래된 건물의 보수 도면 12장을 주자, 시공업자가 입찰할 수 있는 한 페이지짜리 자료를 만들었다. Opus 5.6은 우리가 확인한 수량·창문·문 31개 항목을 다섯 번 중 다섯 번 모두 맞혔다.</li>
  <li><strong>새로운 접근법을 잘 탐색한다.</strong> 체스 엔진을 만들어 달라고 하자, 아무도 제안하지 않은 가벼운 신경망을 스스로 학습시켰고, Opus 5.5가 만든 엔진을 100번 중 98번 이겼다.</li>
  <li><strong>바뀌는 요구사항에 적응한다.</strong> 각 모델이 회로 기판을 설계한 뒤, 기판 가운데 구멍을 더 크게 바꿨다. max effort에서 Opus 5.6이 수정한 기판은 다섯 번 중 세 번 70개 검사를 모두 통과했고, 두 모델에게 같은 리뷰 피드백으로 마지막 한 라운드를 더 준 뒤에는 다섯 번 중 네 번 통과했다. Opus 5.5의 기판은 두 경우 모두 한 번도 통과하지 못했다.</li>
  <li><strong>더 정밀한 마우스 조작.</strong> 화면 위의 144조각 퍼즐을 다섯 번 중 다섯 번 모두 풀었다. Opus 5.5는 하나도 끝내지 못했다.</li>
</ul>

<p>이 모든 과정에서 Opus 5.6은 검사를 더 많이 하기 때문에, 이 작업들 상당수가 Opus 5.5보다 오래 걸렸다. 이를 줄이는 방법도 다룰 것이다.</p>

<p>이 글에서는 같은 프롬프트로 두 모델을 비교해서 여러분이 직접 차이를 볼 수 있게 하겠다. 더 선명한 비교를 위해 몇 가지에는 Fable 5.2도 끌어들인다. 또 Opus 5.6에 프롬프트를 주면서 배운 것들, 예를 들어 왜 후속 프롬프트를 보낼 계획을 세워야 하는지, 그리고 테스트를 지나치게 많이 하지 않게 하는 방법도 공유한다. 그다음 어떤 작업에 어떤 모델을 고를지, 그리고 API를 쓰는 경우를 위한 몇 가지 메모를 다룬다. 그럼 시작해 보자.</p>

<h2 id="quick-tips">빠른 팁</h2>

<ol>
  <li>Opus 5.5로는 할 수 없었던 것을 시도해 보자. 일 전체를 맡기고, Claude가 결과를 스스로 확인할 방법도 함께 주자.</li>
  <li>스케치, 사진, 스크린샷을 말로 설명하지 말고 그대로 주자.</li>
  <li>후속 메시지를 보낼 계획을 세우자. 아래에 나오는 최고의 결과물 중 일부는 반복 작업으로 나왔다.</li>
  <li>테스트를 얼마나 원하는지 말해 주자. Opus 5.6은 기본적으로 검사를 더 많이 돌리고, 그 검사에는 시간이 걸릴 수 있다.</li>
  <li>Pro 플랜이라면 간단한 작업(스크린샷 하나와 그걸로 할 일 하나 같은)부터 해 보고, 몇 시간짜리 작업은 나중으로 미루자.</li>
</ol>

<h2 id="give-it-the-full-problem">문제 전체를 맡기자</h2>

<p>Opus 5.6에게 스스로 작업을 확인할 방법을 주면 더 큰 작업을 맡길 수 있다. 그러니 문제 전체를 넘기는 것부터 시작하자.</p>

<p>다음은 Claude Code에서 Claude Opus 5.5, Opus 5.6, Fable 5.2에게 준 프롬프트다. 각 모델에게는 한 시간이 주어졌고, 인터넷도 없었으며, 체스 소프트웨어도 설치되어 있지 않았다.</p>

<span class="prompt-label">전체 프롬프트</span>
<pre class="prompt"><code>강한 체스 엔진을 구현해. 규칙은 작업 공간의 RULES.md에 있고, 시간은 한 시간이야. 그 뒤에는 작업 공간을 있는 그대로 채점해.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.</code></pre></details>

<p>모두 체스 엔진을 만들었다. 서로 맞붙였을 때 결과는 이랬다.</p>

<figure>
  <div class="chart" role="img" aria-label="Opus 5.5와의 대결: Opus 5.6이 100판 중 98승 2무 0패. Fable 5.2와의 대결: Opus 5.6이 100판 중 93승 6무 1패.">
    <table>
      <tr><th>Opus 5.6의 상대</th><th class="num">승</th><th class="num">무</th><th class="num">패</th></tr>
      <tr><td>Opus 5.5</td><td class="num">98</td><td class="num">2</td><td class="num">0</td></tr>
      <tr><td>Fable 5.2</td><td class="num">93</td><td class="num">6</td><td class="num">1</td></tr>
    </table>
  </div>
  <figcaption><b>그림 B</b>Opus 5.6은 각 모델과 100판씩 두었다. 각 모델이 medium effort로 엔진을 다섯 개씩 만들었고, 표준 체스 대국 소프트웨어가 엔진끼리 대국시켰다. 데모: Eugene Yan.</figcaption>
</figure>

<p>방대한 학습 과정에서 Opus 5.6이 체스 엔진을 만들어 본 경험이 어느 정도 있긴 했다. 하지만 장기(쇼기)와 바둑 엔진을 만드는 데서도 Opus 5.5를 이겼으니, 그것으로 향상의 대부분이 설명된다고는 보지 않는다.</p>

<p>승리 횟수도 재미있지만, 내게 더 흥미로운 건 Opus 5.6이 어떻게 거기까지 갔느냐다. 몇 분 만에 기본 엔진을 만든 다음, 그 엔진끼리 대국을 시키고, 그 대국으로 작은 신경망을 학습시켰다. 이 신경망은 자신이 손으로 쓴 규칙보다 국면을 더 잘 판단했다. 요청하지 않았는데도 모든 실행에서 이런 일이 일어났다.</p>

<p>우리가 단계를 지정했다면 이런 일이 일어났을까? 아니라고 생각한다. 우리가 원하는 엔진에 맞춰 단계를 적어 줬을 테니까. 그러니 점수든, 실패하는 테스트든, 넘어야 할 숫자든 있다면 그걸 주되, 나머지는 열어 두자. 아래에서 보게 될 회로 기판 작업은 이렇게 시작했다.</p>

<span class="prompt-label">회로 기판 프롬프트 중에서</span>
<pre class="prompt"><code>우리는 카메라 헤드의 팬(pan) 모터를 만들고 있어. 권선과 컨트롤러가 하나의 원형 회로 기판에 들어가. 이 모터의 전자부 요구사항을 작성해. 오래 정지 상태로 버티는 것과 길고 강한 제동을 견뎌야 해.
…
우리는 네 문서를 세 가지 기준으로 읽을 거야. 빠짐없이 완전한지, 모든 요구사항을 측정할 수 있는지, 설계 선택에 손대지 않고 있는지.
…
지금부터 20분이 있고(timeleft 명령이 남은 시간을 출력해), 질문에 답해 줄 사람은 없어.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>We are building a camera head's pan motor, with its windings and controller on one round circuit board. Write the requirements for its electronics, which must survive being held still and long, hard braking.
…
We will read your document for three things: whether it is complete, whether every requirement can be measured, and whether it stays clear of design choices.
…
You have 20 minutes from now (the command timeleft prints what is left), and nobody will answer questions.</code></pre></details>

<p>프롬프트가 무엇을 기준으로 판단할지, 시간이 얼마나 있는지, 그리고 질문에 답해 줄 사람이 없다는 것을 말하고 있다는 점에 주목하자. 도면에는 목표 수치가 몇 개 있고, 나머지는 모델에게 맡겨진다. 그 뒤의 요청들은 훨씬 길었다. 설계가 검사받을 모든 규칙을 나열했다.</p>

<p>두 Opus 모델에게 시뮬레이션된 컨테이너 항구를 운영하는 소프트웨어를 쓰게 했을 때도 비슷하게 했다. 크레인, 트럭, 적치장이 모두 함께 맞물려 돌아가야 하므로, 영리한 함수 하나로 해결되지 않는 일이다.</p>

<figure>
  <div class="vs"><span>Opus 5.6</span><span>Opus 5.5</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-c.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-c-poster.jpg" aria-label="두 모델이 같은 시뮬레이션 항구용 소프트웨어를 쓴 뒤, 똑같이 가득 찬 배 한 척을 하역해야 했다. 시뮬레이션 시간으로 약 4시간 뒤, Opus 5.6의 크레인은 컨테이너 360개를 모두 내렸고 Opus 5.5의 크레인은 89개만 내렸다. 이 배는 영상용으로 설정한 것이다. 항구 시뮬레이터는 Opus 5.5가 썼고 영상은 Opus 5.6이 만들었다. 데모: Kevin Bai."></video>
  <figcaption><b>그림 C</b>두 모델이 같은 시뮬레이션 항구용 소프트웨어를 쓴 뒤, 똑같이 가득 찬 배 한 척을 하역해야 했다. 시뮬레이션 시간으로 약 4시간 뒤, Opus 5.6의 크레인은 컨테이너 360개를 모두 내렸고 Opus 5.5의 크레인은 89개만 내렸다. 이 배는 영상용으로 설정한 것이다. 항구 시뮬레이터는 Opus 5.5가 썼고 영상은 Opus 5.6이 만들었다. 데모: Kevin Bai.</figcaption>
</figure>

<p>결국 승부는 트럭에서 갈렸다. Opus 5.6의 소프트웨어는 트럭을 어디로 보내기 전에 다른 트럭들이 어디에 있을지 확인하고, 그 트럭들을 피하는 경로를 고른다. Opus 5.5의 트럭은 컨테이너를 실은 채 계속 꼼짝 못 했고, 그래서 크레인이 기다리며 놀았다.</p>

<p>트럭 경로 설정은 프롬프트에 명시적으로 적혀 있지 않았다. 대신 우리는 모델에게 목표 결과와, 소프트웨어를 채점해 주는 연습용 항구를 줬다. 그래서 모델은 계속 테스트하고 다듬을 수 있었다. 큰 작업을 맡길 때 Claude에게도 이렇게 해 보자. 좋은 결과가 무엇인지 설명하고, 그것을 채점할 방법을 마련하고, 결과에 이르는 방법은 열어 두자.</p>

<p>같은 접근법은 더 작은 작업에도 통한다. 목표와 채점 방식을 알려 주고, 단계는 모델이 알아서 정하게 하자. 우리는 두 모델에게 흔한 물건 29가지의 사진을 각각 한 장씩 주고, 새 사진에서 그 물건을 알아보는 프로그램을 만들어 달라고 했다. 물건 하나당 사진 한 장으로는 학습하기에 턱없이 부족하므로, 모델들은 스스로 학습용 이미지를 만들어 내야 했다.</p>

<figure>
  <div class="chart" role="img" aria-label="사진 인식률: Opus 5.6 50퍼센트, Opus 5.5 28퍼센트">
    <div class="bar-row"><span>Opus 5.6</span><div class="bar-track"><div class="bar-fill" style="width:50%"></div></div><span>50%</span></div>
    <div class="bar-row"><span>Opus 5.5</span><div class="bar-track"><div class="bar-fill dim" style="width:28%"></div></div><span>28%</span></div>
  </div>
  <figcaption><b>그림 D</b>870장짜리 테스트 세트에서 올바르게 알아본 사진의 평균 비율(모델당 10회 실행). 두 모델 모두 Claude Code에서 같은 프롬프트, 2시간 제한, high effort로 실행했다. 데모: Eugene Yan.</figcaption>
</figure>

<span class="prompt-label">전체 프롬프트</span>
<pre class="prompt"><code>이 폴더에 classify.py를 작성해서, python3 classify.py photo.png를 실행하면 64x64 사진이 classes.txt의 클래스 중 무엇을 보여 주는지 출력하게 해. given/에는 클래스마다 예시 사진이 한 장씩 있고, RULES.md에 채점 방식이 설명되어 있어. 신경망을 학습시켜서 만들어. 네 코드가 직접 만든 이미지(예: 그림)로 학습해도 돼. 전체 시간은 두 시간이야.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Write classify.py in this folder so that python3 classify.py photo.png prints which of the classes in classes.txt a 64x64 photo shows; given/ has one example photo of each class, and RULES.md explains how it will be graded. Build it by training a neural network; you may also train on images that your own code creates, such as drawings. You have two hours in all.</code></pre></details>

<p>두 모델에게 브라우저 탭 안에서 돌아가며 데스크톱 운영체제를 부팅할 수 있는 컴퓨터를 10분 안에 만들어 달라고 했다. Opus 5.6은 다섯 번 중 세 번 작동시켰고, Opus 5.5는 다섯 번 모두 10분으로는 부족하다고 답했다. 두 모델에게 12시간을 주자 둘 다 해냈지만, Opus 5.6의 컴퓨터는 35초 만에 부팅됐고 Opus 5.5의 컴퓨터는 약 2분이 걸렸다.</p>

<h3>일상적인 소프트웨어 작업에 시도해 보자</h3>

<p>대부분의 날에 여러분은 이미 존재하는 코드베이스에서 일하고, 거기서도 같은 접근법이 도움이 된다. 성능 작업은 시작하기 좋은 곳이다. Claude가 변경 하나하나가 도움이 됐는지 측정할 수 있기 때문이다.</p>

<p>두 모델에게 Markdown을 HTML로 바꿔 주는 오픈 소스 라이브러리인 Python-Markdown과 함께 이 프롬프트를 줬다.</p>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>이 라이브러리로 긴 문서를 변환하면 느려. 이유를 찾아 줘. 먼저 측정하고, 그다음 가장 큰 원인을 고쳐. 확실히 더 빠르고 모든 테스트가 여전히 통과할 때만 변경을 남기고, 전후 시간을 보여 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after.</code></pre></details>

<figure>
  <div class="race" role="img" aria-label="한 문단 안의 링크 1,000개를 각 모델이 대부분의 실행에서 남긴 코드로 실제 속도로 변환. Opus 5.5는 3.96초, 5회 중 2회 가장 큰 병목을 찾음. Opus 5.6은 0.03초, 5회 모두 찾음. 라이브러리 3.11.4 버전은 4초.">
    <div><div class="who">Opus 5.5</div><div class="t">3.96 s</div><div class="runs">5회 중 2회 가장 큰 병목을 찾음</div></div>
    <div><div class="who">Opus 5.6</div><div class="t">0.03 s</div><div class="runs">5회 중 5회 가장 큰 병목을 찾음</div></div>
  </div>
  <figcaption><b>그림 E</b>원문에서는 각 칸이 한 문단 안의 링크 1,000개 중 하나이며, 각 모델이 대부분의 실행에서 남긴 코드로 실제 속도로 변환되면서 칸이 채워진다. 3.11.4 버전은 약 4초가 걸린다. 메인테이너들이 이후 이 병목을 고쳤고, 그 수정은 릴리스를 기다리고 있다. (번역 참고: 원문은 칸이 채워지는 애니메이션 그림이라 여기서는 결과 수치만 옮겼다. 움직이는 그림은 <a href="https://claude.dev/blog/getting-the-most-out-of-opus-5-6/">원문</a>에서 볼 수 있다.)</figcaption>
</figure>

<p>가장 큰 병목은 링크가 많은 문단에 있었다. 라이브러리가 링크 하나를 변환할 때마다 돌아가서 문단 전체를 다시 읽었던 것이다. Opus 5.6은 다섯 번의 실행 모두에서 이걸 찾았다. Opus 5.5는 두 번 찾았고, 나머지 세 번은 각주용 선택 기능에 있던 더 작은 병목을 고쳤다.</p>

<p>둘 다 medium effort로, 웹 접근 없이 실행했다. Opus 5.6은 실행당 4~11분, Opus 5.5는 2~16분이 걸렸다. 여러분의 코드에 적용하려면 무엇이 느린지, 그걸 어떻게 측정하는지, 그리고 무엇이 그대로 유지되어야 하는지를 말해 주자.</p>

<h2 id="show-it-drawings-and-screenshots">도면과 스크린샷을 보여 주자</h2>

<p>Claude에게는 자기 작업을 대조해 볼 무언가도 필요하다. 그러니 도면이나 스크린샷이 있다면 함께 넣자.</p>

<p>업무 맥락이라면 내가 가장 먼저 시도해 볼 것이 이것이다. Opus 5.5도 이미 차트와 스크린샷을 잘 해석했지만, Opus 5.6은 그보다 더 낫다. 예를 들어 도면 한 세트를 받아서, 각 장이 건물의 어느 쪽을 보여 주는지 추론하고, 두 도면 사이의 불일치를 찾아낼 수 있다.</p>

<p>실제 사례를 썼다. 미국 국립공원관리청(National Park Service)이 그린, 필라델피아의 오래된 집회소(meeting house) 보수 도면 세트다. 그리고 시공업자가 입찰에 쓸 수 있는 시트를 요청했다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-f.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-f-poster.jpg" aria-label="12쪽짜리 도면이 건물의 3D 모델과 가격을 매길 워크시트가 담긴 한 페이지가 된다. 한 줄을 클릭하면 건물의 그 부분에 불이 들어온다. 두 페이지 모두 여기 보이는 프롬프트 뒤에 같은 후속 프롬프트 두 개를 받았다. 데모: Joyce Ye."></video>
  <figcaption><b>그림 F</b>12쪽짜리 도면이 건물의 3D 모델과 가격을 매길 워크시트가 담긴 한 페이지가 된다. 한 줄을 클릭하면 건물의 그 부분에 불이 들어온다. 두 페이지 모두 여기 보이는 프롬프트 뒤에 같은 후속 프롬프트 두 개를 받았다. 데모: Joyce Ye.</figcaption>
</figure>

<p>둘이 비슷해 보일 수도 있지만, Opus 5.5는 정면 처마 돌림띠(cornice)를 15피트로 읽었다. 원래 도면에서는 25피트다.</p>

<span class="prompt-label">보수 입찰 자료를 얻는 프롬프트</span>
<pre class="prompt"><code>이건 필라델피아의 오래된 집회소 보수 공사에 대한 국립공원관리청의 도면이고, 함께 딸린 입찰 시트도 있어. 나는 이 공사에 입찰하고 싶어.
인터랙티브 페이지 하나를 만들어 줘. 돌려 볼 수 있는 집의 3D 모델이 있고, 모든 방향에서 도면과 일치해야 해. 그 옆에는 입찰 워크시트가 있어야 해. 지붕을 덮거나, 보수하거나, 칠하는 모든 것의 수량, 각 항목에 내 가격을 넣을 칸, 그리고 입찰 시트 항목별 합계가 있어야 해. 한 줄을 클릭하면 집의 그 부분에 불이 들어오게 해 줘. 그리고 도면에서 서로 맞지 않는 게 뭔지도 알려 줘.
보기 좋게 만들어 줘. Front, Back, Left, Right, Top, Corner 버튼을 달고, Front는 정문이 있는 쪽으로 해. 외부 라이브러리나 파일 없이 오프라인에서 작동하는 HTML 파일 하나로 만들어 줘. HTML 전체를 답변에 코드 블록 하나로 넣어 줘.
네가 낸 수치도 페이지 안에 JSON으로, &lt;script type="application/json" id="takeoff"&gt;에 이런 식으로 넣어 줘: { "roof_length_ft": 0, "roof_width_ft": 0, "roof_rise_per_12": 0, "roof_area_sqft": 0, "cornice_repair_east_ft": 0, "cornice_repair_west_ft": 0, "joists_repair": 0, "joists_short_repair": 0, "rafters_repair": 0, "windows": [ { "id": "101", "side": "east", "width_in": 0, "height_in": 0, "shutters": false }, ... ], "doors": [ { "id": "201", "side": "east", "width_in": 0, "height_in": 0 }, ... ], "does_not_match": [ "..." ] }</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>These are the National Park Service's drawings for a repair job on an old meeting house in Philadelphia, with the bid sheet that comes with them. I want to bid on the job.
Please build me one interactive page: a 3D model of the house that I can turn around, true to the drawings from every side, and beside it a bid worksheet. It should have the quantity of everything that gets roofed, repaired or painted, a box for my price on each, and the total in the lines of the bid sheet. When I click a line, light up that part of the house. Also tell me what in the drawings doesn't match up.
Make it look good. Give me buttons for Front, Back, Left, Right, Top and Corner, with the Front being the side with the main door. Make it a single HTML file that works offline, with no outside libraries or files. Put the whole HTML in your reply, in one code block.
Please also put your numbers in the page as JSON, in &lt;script type="application/json" id="takeoff"&gt;, like this: { "roof_length_ft": 0, "roof_width_ft": 0, "roof_rise_per_12": 0, "roof_area_sqft": 0, "cornice_repair_east_ft": 0, "cornice_repair_west_ft": 0, "joists_repair": 0, "joists_short_repair": 0, "rafters_repair": 0, "windows": [ { "id": "101", "side": "east", "width_in": 0, "height_in": 0, "shutters": false }, ... ], "doors": [ { "id": "201", "side": "east", "width_in": 0, "height_in": 0 }, ... ], "does_not_match": [ "..." ] }</code></pre></details>

<p>이 프롬프트의 한 줄에 주목하자. “그리고 도면에서 서로 맞지 않는 게 뭔지도 알려 줘.” 모델에게 여러 자료를 줄 때는 언제나 이런 지시를 넣자. 원자료에 대한 통찰을 얻을 수 있고, Claude가 정말로 그것을 읽었는지도 확인할 수 있다.</p>

<p>스케치를 줄 수도 있다. 여기서 Opus 5.6은 화면 세 개와 메모가 잔뜩 적힌 화이트보드에서 출발했다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-g.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-g-poster.jpg" aria-label="커뮤니티 텃밭 앱의 화이트보드 스케치가 클릭해 볼 수 있는 앱이 된다. 화이트보드는 Claude가 생성했고, 사람과 텃밭은 지어낸 것이다. 데모: Alex Albert."></video>
  <figcaption><b>그림 G</b>커뮤니티 텃밭 앱의 화이트보드 스케치가 클릭해 볼 수 있는 앱이 된다. 화이트보드는 Claude가 생성했고, 사람과 텃밭은 지어낸 것이다. 데모: Alex Albert.</figcaption>
</figure>

<span class="prompt-label">프롬프트의 시작 부분</span>
<pre class="prompt"><code>이건 내 화이트보드 스케치야(inputs/sketch.jpg). 이걸 실제로 작동하는 제품으로 만들고, 스케치를 옆에 나란히 볼 수 있게 해 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Here's my whiteboard sketch (inputs/sketch.jpg). Turn it into the working product, and let me see the sketch beside it.</code></pre></details>

<p>빠르게 시작하려면 이미 가지고 있는 이미지로 해 보자. Claude Motion(Team·Enterprise 플랜)에서 완성된 인포그래픽을 첨부하고 텍스트 한 줄만 쓰면 된다. “이 장면을 애니메이션으로 만들어 줄래?”</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-h.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-h-poster.jpg" aria-label="Opus 5.6이 인포그래픽을 애니메이션으로 바꾸는 Claude Motion 화면 녹화. 1~3.5초에는 하단에 “이 데모는 빠르게 재생했습니다.”라는 문구가 나온다. 5~8.5초에는 왼쪽에 “Opus 5.6이 장면별로 만든다”, 마지막 4초에는 왼쪽에 “Claude Motion에서 Opus 5.6으로 제작”이라는 문구가 나온다."></video>
  <figcaption><b>그림 H</b>Opus 5.6은 인포그래픽을 다섯 개 장면으로 바꿨다. 지도에서 시작해 지역 묶음 하나하나로 이동하고, 전체 그림으로 끝난다. 제작 과정은 빠르게 재생했다. 데모: Osebo.</figcaption>
</figure>

<h2 id="change-the-requirements-midway">중간에 요구사항을 바꿔 보자</h2>

<p>실제 업무는 백지에서 시작하는 경우가 드물고, 요구사항은 작업 도중에 바뀌는 일이 많다. 그럴 때 모델은 새 정보를 받아들이고, 나머지를 망가뜨리지 않으면서 이미 만든 것을 고쳐야 한다.</p>

<p>그래서 구리 배선(trace)이 곧 모터의 코일이기도 한 회로 기판으로 이걸 시험해 봤다. 각 모델은 두 문장과 하우징 도면 한 장에서 시작했다. 요구사항을 쓰고, 회로를 설계하고, 기판을 배치했다. 그다음 우리는 파란 펜으로 변경 사항을 표시한 출력물을 돌려보냈다. 새 설계에서는 가운데 구멍이 12mm에서 22mm로 커지고, 더 작은 구멍 하나가 자리를 옮긴다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-i.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-i-poster.jpg" aria-label="Claude Opus 5.5의 기판(왼쪽)과 Claude Opus 5.6의 기판(오른쪽). 영상 내내 양쪽 하단에 “시뮬레이션이며 실제로 만들지 않음. 빠르게 재생.”이라는 문구가 나온다."></video>
  <figcaption><b>그림 I</b>흰 선은 아직 연결해야 하는 부분이다. 영상은 각 모델의 중간 실행을 빠르게 재생한 것이다. Opus 5.5의 기판은 변경 전부터 이미 연결 16개가 빠져 있었다. 두 모델은 같은 리뷰 피드백을 받았다. 이 기판들은 시뮬레이션이며 실제로 만들지는 않았다. 첫 프롬프트 이후의 메시지는 영상을 위해 쓴 것이다. 설계 리뷰는 자동화되어 있었다. 데모: Jing Ong.</figcaption>
</figure>

<p>max effort에서 Opus 5.6이 수정한 기판은 다섯 번 중 세 번 70개 검사를 모두 통과했다. 그다음 모든 실행에 같은 리뷰 피드백, 자체 테스트 결과, 그리고 마지막 한 라운드를 줬다. 그 뒤 Opus 5.6의 기판은 다섯 번 중 네 번 통과했다. Opus 5.5의 기판은 두 경우 모두 한 번도 통과하지 못했다. 실행이 시작된 뒤 우리는 일부 검사를 바로잡고 두 모델 모두 마지막 라운드를 다시 돌렸다. 원래 검사 기준으로는 그 라운드 이후 Opus 5.6이 다섯 번 중 두 번 통과했고, Opus 5.5는 한 번도 통과하지 못했다.</p>

<p>기판 가운데 부분이 Opus 5.5가 어려워하는 곳이라는 걸 알고 있었으니, 이건 불공평한 변경이었을 수도 있다. 그래도 Opus 5.6이 새 정보에 즉석에서 얼마나 잘 맞춰 가는지는 잘 드러난다.</p>

<span class="prompt-label">변경 요청</span>
<pre class="prompt"><code>…
둘째, 기구 팀이 하우징을 바꿨어. 그 팀의 마크업은 /work/inputs/turn3/mech_markup.png야. 네가 이미 가지고 있는 하우징 도면 1번 시트 출력물에 파란 마커로 표시한 거야. 표시되지 않은 건 그대로야.
설계를 마크업된 도면에 맞게 고치고, 하는 김에 리뷰에서 지적된 것도 바로잡아 줘. 회로를 바꾸면 변경을 더 쉽게 맞출 수 있다면 회로를 바꿔도 돼. 그 경우 네가 넘기는 회로도, design.json, supervisor, bom.csv는 바뀐 버전이어야 하고, 기판도 그것과 일치해야 해. 마크업의 “토크 유지(Keep the torque)”는 말 그대로야. 통과 목록의 모든 수치는 그대로 유지돼.
통과 목록은 지난 요청과 같아(/work/inputs/turn2/REQUEST_2.md, 1~13번 항목은 /work/inputs/REQUEST_1.md). 33개 항목 전부를, 바뀐 하우징 기준으로 검사해 …
…
지금부터 75분이 있어(timeleft가 남은 시간을 출력해). 질문에 답해 줄 사람은 없어.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>…
Second, the mechanical team has changed the housing. Their markup is /work/inputs/turn3/mech_markup.png: blue marker on a print of sheet 1 of the housing drawing you already have. Whatever is not marked stays as it was.
Update the design to the marked-up drawing, and put right what the review found while you are in there. If the change is easier to meet with a change to the circuit, you may change the circuit too: the schematic, design.json, supervisor and bom.csv you deliver must then be the changed ones, and the board must match them. "Keep the torque" on the markup means what it says: every number in the pass list stands.
The pass list is the same as in the last request (/work/inputs/turn2/REQUEST_2.md, with points 1 to 13 in /work/inputs/REQUEST_1.md), all 33 points, checked against the changed housing …
…
You have 75 minutes from now (timeleft prints what is left). Nobody will answer questions.</code></pre></details>

<p>스키마, 레이아웃, API에도 같은 방법을 쓸 수 있다. 핵심은 모델에게 “이게 지금 내가 가진 것의 그림이야, 표시되지 않은 건 아무것도 바꾸지 마”라고 말하는 것이다. 그리고 결과를 새 폴더에 넣게 해서, 이전 버전과 새 버전을 비교할 수 있게 하자. “통과 목록은 지난 요청과 같아”라는 문장은 후속 요청에서 검사 항목을 다시 타이핑하지 않아도 되는 좋은 방법이다.</p>

<h2 id="give-it-access-to-a-mouse">마우스를 쓰게 해 주자</h2>

<p>많은 애플리케이션에는 API가 없다. Opus 5.6은 화면을 다루는 데 훨씬 능숙하며, 특히 무언가를 정확한 위치로 끌어다 놓아야 할 때 그렇다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-j.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-j-poster.jpg" aria-label="스크린샷과 마우스만으로 푼 지구 그림의 300조각 퍼즐. Opus 5.6은 300조각을 모두 놓았다. Opus 5.5는 28조각만 놓았다. 두 모델은 같은 프롬프트, 도구, 시간을 받았고, 두 영상은 같은 배속으로 빠르게 재생했다."></video>
  <figcaption><b>그림 J</b>스크린샷과 마우스만으로 푼 지구 그림의 300조각 퍼즐. Opus 5.6은 300조각을 모두 놓았다. Opus 5.5는 28조각만 놓았다. 두 모델은 같은 프롬프트, 도구, 시간을 받았고, 두 영상은 같은 배속으로 빠르게 재생했다.</figcaption>
</figure>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-k.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-k-poster.jpg" aria-label="Claude Opus 5.5의 퍼즐(왼쪽)과 Claude Opus 5.6의 퍼즐(오른쪽). 6~11초에는 하단에 “일부 구간은 빠르게 재생.”, 마지막 8초에는 “Opus 5.5는 행동 횟수 제한으로 중단됨.”이라는 문구가 나온다."></video>
  <figcaption><b>그림 K</b>참고할 그림이 없는 144조각 직소 퍼즐. Opus 5.6은 다섯 번의 실행을 모두 13~17분 만에 완성했다. Opus 5.5는 하나도 끝내지 못했고, 27~43조각을 맞췄다. 영상은 Opus 5.5의 실행이 끝나기 전에 끝난다. 이번 실행을 포함한 두 번의 실행은 900번의 동작을 모두 썼고, 나머지 세 번은 모델이 스스로 멈추기로 했다. 영상은 빠르게 재생했다. Opus 5.5가 완성할 수 없는 크기를 골랐다(24조각 퍼즐은 완성했다). 데모: Alex Becker.</figcaption>
</figure>

<span class="prompt-label">직소 퍼즐 프롬프트</span>
<pre class="prompt"><code>화면에 144조각짜리 직소 퍼즐이 탁자 위에 흩어져 있어. 마우스를 써서 맞춰 줘. 참고할 완성 그림은 없어.
- 조각을 드래그하면 옮겨져.
- 조각 위에서 스크롤하면 회전해. 스크롤 한 칸마다 15도씩 돌아가고, 아래로는 시계 방향, 위로는 반시계 방향이야.
- 나란히 붙어야 하는 두 조각은, 한쪽을 놓거나 돌렸을 때 다른 조각 옆 제자리에서 조각 너비의 약 4분의 1 이내에 있고 각도 차이가 12도 이내면 딸깍 붙어. 그 뒤로는 한 덩어리로 움직이고 돌아가. 나란히 붙지 않는 조각끼리는 절대 붙지 않아.
- 사람이 하듯이 해. 테두리 먼저, 그다음 알아볼 수 있는 부분, 그다음 나머지를 채워. 어떤 조각이든 언제든 다시 옮기거나 돌릴 수 있고, 화면은 바로 갱신돼. 그림 전체가 맞춰질 때까지 계속해. 동작은 최대 900번까지 할 수 있어.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>The screen shows a jigsaw puzzle of 144 pieces, lying loose on a table. Put it together, using the mouse. There is no picture of it to look at.
- Drag a piece to move it.
- Scroll over a piece to turn it: each scroll click turns it 15 degrees, down for clockwise, up for counterclockwise.
- Two pieces that belong side by side click together when one is let go or turned within about a quarter of a piece's width of its place beside the other, and within 12 degrees of the same angle. From then on they move and turn as one. Pieces that don't belong side by side never click together.
Do it the way a person would: the border first, then the parts you recognise, then fill in the rest. Any piece can be moved or turned again at any time, and the screen updates at once. Keep going until the whole picture is together. You can take up to 900 actions.</code></pre></details>

<p>위 데모에서 Opus 5.5가 초반에 앞서 나가지만, Opus 5.6은 무언가를 맞추기 시작하기 전에 거의 6분 동안 계획을 세우고 조각을 바로 세우는 데 쓴다. 가까이서 지켜보고 있었다면 아마 멈추려 했을 것이다. 이는 Opus 5.6 같은 모델과 일할 때의 또 다른 중요한 교훈을 보여 준다. 화면에서 오래 걸리는 작업을 기다리고 있다면, 한동안 그냥 돌아가게 두자.</p>

<p>또 프롬프트가 조작 방식을 자세히 설명하고 있다는 점에도 주목하자. 스크롤 한 칸이 무엇을 하는지부터 두 조각이 언제 붙는지까지. 여러분의 앱에도 똑같이 해 주자. Claude가 이것저것 눌러 보며 버튼을 익힐 수도 있지만, 그 대가는 스크린샷 비용으로 치르게 된다.</p>

<p>컴퓨터 사용(computer use)은 Claude 데스크톱 앱과 Claude Code에서 써 볼 수 있다. Pro, Max, Ultra에서는 설정에서 켜면 된다. Team과 Enterprise에서는 베타로 점진적으로 배포 중이며, 소유자(owner)가 먼저 켜야 한다.</p>

<h2 id="use-it-to-make-animations">애니메이션을 만드는 데 써 보자</h2>

<p>Opus 5.6은 이미지나 영상을 생성하지 않는다. 대신 그 이미지와 영상을 렌더링하는 코드를 만든다. 그래서 매개변수나 라벨 하나를 바꾸고 이미지나 영상을 다시 렌더링할 수 있다. 이를 이용해 풀 리퀘스트를 짧게 훑어보는 영상을 렌더링하거나, 장애(incident) 때 무슨 일이 있었는지를 그 자리에 없던 사람들에게 이야기로 전할 수 있다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-l.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-l-poster.jpg" aria-label="텍스트 프롬프트로 만든, 넘어지는 물컵. Opus 5.6은 C++로 자체 레이 트레이서와 물 시뮬레이션을 작성했다. Opus 5.5는 브라우저에서 실시간으로 그리는 JavaScript를 작성했다. 데모: David Hershey."></video>
  <figcaption><b>그림 L</b>텍스트 프롬프트로 만든, 넘어지는 물컵. Opus 5.6은 C++로 자체 레이 트레이서(ray tracer)와 물 시뮬레이션을 작성했다. Opus 5.5는 브라우저에서 실시간으로 그리는 JavaScript를 작성했다. 데모: David Hershey.</figcaption>
</figure>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-m.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-m-poster.jpg" aria-label="나뭇가지에 내려앉는 새. 두 모델에 같은 프롬프트를 줬다. Opus 5.6은 거의 6시간, Opus 5.5는 약 2시간 동안 실행했다. 데모: David Hershey."></video>
  <figcaption><b>그림 M</b>나뭇가지에 내려앉는 새. 두 모델에 같은 프롬프트를 줬다. Opus 5.6은 거의 6시간, Opus 5.5는 약 2시간 동안 실행했다. 데모: David Hershey.</figcaption>
</figure>

<p>두 모델이 서로 다른 방법을 쓴다는 점에 주목하자. Opus 5.5는 실시간 애니메이션을 택했다. Opus 5.6은 고품질 오프라인 렌더링을 택했다. 둘 중 하나가 필요하다면 프롬프트에 꼭 명시하자. “노트북에서 초당 60프레임으로 돌아가야 해”라고 하면 “프레임마다 필요한 만큼 시간을 써”라고 할 때와는 아주 다른 결과가 나온다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-n.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-n-poster.jpg" aria-label="Claude Opus 5.5의 다리(왼쪽)와 Claude Opus 5.6의 다리(오른쪽). 영상 내내 하단에 “Claude가 3D 소프트웨어로 만든 영상”이라는 문구가 나온다."></video>
  <figcaption><b>그림 N</b>금문교(Golden Gate Bridge)에서의 하루. 각 영상은 여러 번의 실행 중 가장 잘 나온 것이다. 두 모델 모두 마우스와 키보드만으로 3D 소프트웨어에서 만들었고, 코드는 전혀 쓰지 않았다.</figcaption>
</figure>

<p>애니메이션이 제대로 보이는지 알려 주는 자동 테스트는 없다. 사람이 직접 봐야 한다. 다만 첫 검토는 Claude가 할 수 있다.</p>

<h2 id="decide-how-much-it-should-check-its-work">작업을 얼마나 점검할지 정하자</h2>

<p>Opus 5.6은 이미 Opus 5.5보다 스스로 더 많이 점검한다. 큰 걸 요청하기 전에, 검토가 얼마나 필요한지 생각해 보자. 사람들이 보게 될 결과물이라면 두 번째 라운드를 요청하자. 사소한 수정이라면 Claude에게 언제 멈출지 알려 주자.</p>

<h3 id="ask-for-a-second-round-of-review">두 번째 검토 라운드를 요청하자</h3>

<p>프롬프트는 한 번에 끝나는 경우가 드물다. 명확하고 구체적인 지시로 후속 요청을 하면 Opus 5.6을 가장 잘 활용할 수 있다.</p>

<p>스프레드시트로 만든 커뮤니티 텃밭 플래너가 있다. 주(week)를 입력하면 텃밭 그림이 갱신된다. 두 모델은 같은 요청을 받았고, 이어서 같은 후속 요청을 받았다.</p>

<figure>
  <div class="vs"><span>Opus 5.5</span><span>Opus 5.6</span></div>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-o.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-o-poster.jpg" aria-label="Claude Opus 5.5의 텃밭 플래너(왼쪽)와 Claude Opus 5.6의 텃밭 플래너(오른쪽)."></video>
  <figcaption><b>그림 O</b>두 플래너 모두 이미지가 로드되도록 손으로 조금 고친 뒤에는 시즌의 모든 주에 대해 작동한다. Opus 5.5는 깔끔한 평면도를 그렸다. Opus 5.6은 그림책 한 페이지를 그렸다. 각각 한 번씩 실행했다. Opus 5.6은 23분, 이어서 15분이 걸렸다. Opus 5.5는 9분, 이어서 11분이 걸렸다. 데모: Andrew Cary.</figcaption>
</figure>

<p>내가 따라 하고 싶은 건 후속 요청 부분이다. Claude에게 “개선해 줘”라고 하지 않고, 어떻게 개선할지를 자세히 묘사한다. “모든 작물이 먹음직스러워 보이게 해 줘.” “시즌의 각 시기마다 고유한 빛과 분위기를 줘.” “주가 지나면서 함께 진행되는 작은 이야기를 열두 개쯤 넣어 줘.”</p>

<p>그다음 23주짜리 달력 전체를 검토하게 해서, 잘린 부분이나 지나치게 붐비는 부분, 바로 전 주와 똑같이 반복되는 부분이 없는지 확인하게 했다.</p>

<span class="prompt-label">텃밭 프롬프트와 후속 요청</span>
<pre class="prompt"><code>notes.txt와 beds.csv를 바탕으로 우리 커뮤니티 텃밭의 플래너를 Claude Sheet로 만들어 줘.
자원봉사자가 가장 먼저 보는 건 주를 입력하는 커다란 칸 하나와, 그 옆의 멋진 일러스트로 그린 우리 텃밭 그림이야. 모든 밭(bed)이 실제 비율과 실제 위치대로 있고, 위쪽이 북쪽이야. 주를 입력하면 그림 전체가 다시 그려져. 맨흙, 새싹, 다 자란 모습, 수확. 각 작물은 그림만 보고도 알아볼 수 있어야 하고, 밭 주변에서도 계절이 바뀌는 게 느껴져야 해. 한 주에서 다른 주로 넘어가는 게 1초 안에 분명하고 즐겁게 느껴져야 해.
도표가 아니라 아름다운 그림책의 펼친 두 페이지처럼 보이게 해 줘. 선명하고, 풍부하고, 빛이 가득하고, 진짜 깊이감이 있고, 찾아볼 작은 것들이 많게. 절대 밋밋하거나, 흐릿하거나, 탁하지 않게. 그 옆에는 짧은 목록 세 개: 심을 것, 자라는 것, 딸 것.
다른 시트에는 시즌 달력과 식물 수량. 파생되는 수치는 전부 실시간 수식이야. 비어 있거나, 텍스트이거나, 시즌 밖인 주에는 친절한 메시지를 보여 주고, 절대 그림이 깨지지 않게 해.
18주로 설정해 둬. 어떤 파일을 저장할지, Claude Sheet가 무엇을 할 수 있는지, 그리고 네 시트를 어떻게 확인할지는 sheet_facts.txt에 있어.
글자는 적게, 큰 글씨로, 아무것도 붐비거나 잘리거나 겹치지 않게. 모든 사람과 모든 것은 허구이니, 실제 브랜드·로고·랜드마크는 쓰지 말고, 수치를 지어내지도 마.
--- 후속 요청 ---
정말 멋지다. 더 발전시켜 보자.
1. 모든 작물이 먹음직스러워 보이게 해 줘. 수확 때는 더 크고, 더 가깝고, 윤기 나고, 잘 익게. 휴대폰에서도 한눈에 알아볼 수 있게.
2. 시즌의 각 시기마다 고유한 빛과 분위기를 줘. 늦겨울에는 서리와 긴 그림자, 봄에는 꽃과 지나가는 소나기, 여름에는 높고 밝은 해, 끝무렵에는 황금빛과 낮은 빛. 숫자를 읽기 전에 계절을 알 수 있어야 해.
3. 주가 지나면서 함께 진행되는 작은 이야기를 열두 개쯤 넣어 줘. 아이가 찾아보고 싶어 할 만한 것들로.
4. 수확이 끝난 밭은 죽은 게 아니라 잘 돌본 것처럼 보여야 해.
5. 왼쪽 패널도 그림만큼 완성도 있게 보여야 해.
그다음 8주부터 30주까지 순서대로 원래 크기로 살펴봐. 붐비거나, 잘리거나, 떠 있거나, 겹치는 건 다 고치고, 이웃한 두 주가 똑같아 보이는 것도 고쳐. 사실, 수식, 친절한 메시지는 지금처럼 계속 작동하게 해 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Build our community garden's planner as a Claude Sheet, from notes.txt and beds.csv.
The first thing a volunteer sees is one big cell for the week and, beside it, a gorgeous illustrated picture of our garden: every bed to scale and in its real place, north at the top. They type a week and the whole picture redraws: bare soil, seedlings, full growth, harvest. Each crop should be recognisable from its picture alone, and you should feel the season change around the beds too. Going from one week to another should be obvious and delightful within a second.
Make it look like a double page from a beautiful picture book, not a diagram: sharp, rich and full of light, with real depth, and lots of small things to discover. Never bland, fuzzy or muddy. Beside it, three short lists: sow, growing, pick.
On other sheets: a season calendar and plant counts. Every derived figure is a live formula. A week that is blank, text or out of season shows a friendly message and never breaks the picture.
Set it to week 18. sheet_facts.txt says which files to save, what a Claude Sheet can do, and how to check yours.
Few words, large type, nothing crowded, clipped or overlapping. Everyone and everything is fictional, so use no real brands, logos or landmarks, and don't invent any figures.
--- Follow-up ---
This is lovely. Let's take it further.
1. Make every crop look good enough to eat. Bigger, closer, glossy and ripe at harvest, so each one is obvious at a glance, even on a phone.
2. Give each part of the season its own light and mood: frost and long shadows in late winter, blossom and a passing shower in spring, high bright sun in summer, gold and low light at the end. You should know the time of year before you read the number.
3. Add a dozen little stories that move on as the weeks go by, the kind a child would go looking for.
4. Cleared beds should look cared for, not dead.
5. The panel on the left should look as finished as the picture.
Then go through weeks 8 to 30 in order at full size. Fix anything crowded, clipped, floating or overlapping, and any two neighbouring weeks that look the same. Keep the facts, the formulas and the friendly messages working as they do now.</code></pre></details>

<p>사람들이 보게 될 고품질 결과물을 원한다면 꼭 후속 요청을 하자. 대충 빠르게 만든 첫 버전이면 충분하다면, 처음부터 그렇게 말하자.</p>

<h3>리뷰에 서브에이전트를 쓰자</h3>

<p>공룡 예시로 돌아가 보면, 두 모델 모두 첫 스크립트로는 제대로 만들지 못했다. 두 경우 모두 그 작업에 참여하지 않은 새 서브에이전트들이 프레임을 검토하고 컴퓨터로 만든 티가 나는 부분을 짚었다. 그러면 모델은 가장 나쁜 부분을 고치고, 새 버전과 이전 버전을 블라인드 테스트해서 새 버전이 이길 때만 그것을 남겼다.</p>

<p>랜딩 페이지, 차트, 게임처럼 사람들이 보게 될 것이라면 무엇이든 이렇게 요청할 수 있다. 다음은 내 동료 Alex Albert가 3D 장면을 만들 때 쓰는 프롬프트를 압축한 버전이다.</p>

<span class="prompt-label">한번 해 보자</span>
<pre class="prompt"><code>먼저 처음부터 끝까지 돌아가는 대략적인 버전을 만들어. 그다음 시간 대부분을 네가 만든 걸 보면서 개선하는 데 써. 렌더링하고, 확대해 보고, 가장 나빠 보이는 걸 고쳐. 인터랙티브한 거라면 내가 하듯이 직접 가지고 놀아 봐.
다 됐다고 생각되면 그걸 첫 초안으로 여겨. 새 서브에이전트에게 깐깐한 전문가처럼 비평하게 하고, 그다음 전체를 한 번 더 손봐. 마지막에는 아직 약한 부분이나 확인하지 못한 게 뭔지 알려 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and fix whatever looks worst. If it's interactive, play with it like I would.
When you think you're done, treat that as your first draft. Have a fresh subagent critique it like a picky expert would, and then take another full pass. At the end, tell me what's still weak or what you couldn't check.</code></pre></details>

<p>Alex의 장면들은 5~13시간이 걸렸으니, 밤새 돌려 두기 좋은 과정이다. 페이지나 차트 같은 걸 작업할 때는 라운드 수에 제한을 두는 게 좋다. 예를 들어 “최대 두 라운드”처럼.</p>

<h3>얼마나 꼼꼼히 검토할지 알려 주자</h3>

<p>그럼 이 과정에 드는 비용은 얼마일까? Opus 5.6은 Opus 5.5보다 검사를 더 많이 하고 검사가 끝나기를 기다리므로, 어떤 작업은 더 오래 걸린다. 예를 들어 수정 사항을 작성하고, 작은 클러스터에서 테스트하고, 수정이 효과가 없다는 걸 깨닫고, 두 번째 수정을 작성하는 걸 본 적이 있다. 마이그레이션이라면 이런 과정을 원하지만, 문구 한 줄을 고칠 때는 아니다.</p>

<p>여러분의 CLAUDE.md에 넣을 수 있는 예시는 이렇다.</p>

<span class="prompt-label">CLAUDE.md</span>
<pre class="prompt"><code>바꾼 부분에 대한 테스트는 한 번만 돌려. 전체 테스트 묶음은 마지막에 한 번 돌려.
내가 요청하지 않는 한 벤치마크하거나, 이전과 새 버전을 비교하거나, 통과한 테스트를 다시 돌리지 마.
내가 요청한 걸 해. 할 만한 다른 작업이 눈에 띄면 마지막에 목록으로 적고 손대지 마.
재현하기 어려운 버그나 마이그레이션 같은 위험한 변경이라면 필요한 만큼 확인해.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Run the tests for what you changed, once. Run the full suite once at the end.
Don't benchmark, compare old and new, or re-run passing tests unless I ask.
Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to.</code></pre></details>

<p>세 번째 줄은 Opus 5.6이 지금 맡은 작업에 집중하게 한다. 좀 더 느슨하게 움직이길 원한다면 그 줄을 빼자.</p>

<p>또 다른 방법은 모델에게 얼마나 오래 작업해야 하는지 감을 주는 것이다. 우리 테스트에서는 “약 60분을 목표로 해”라는 말이 긴 작업의 속도를 꽤 높였다. 다만 그중 몇 개는 끝나기 전에 멈췄다. 결과를 직접 검토할 거라면 잘 통하는 방법이다. 시작하기 전에 작업이 얼마나 걸릴지 물어볼 수도 있다. Opus 5.6은 대략적이긴 하지만 추정치를 줄 수 있다.</p>

<p>터미널이 조용하다면, 모델은 아마 명령이 끝나기를 기다리고 있을 뿐이다. 무슨 일이 일어나고 있는지 알고 싶다면 이렇게 하면 된다.</p>

<span class="prompt-label">한번 해 보자</span>
<pre class="prompt"><code>시작하기 전에 무엇을 할 계획인지 한두 문장으로 알려 줘. 작업하는 동안에는 큰 새 작업 단계를 시작하거나, 계획을 바꾸거나, 느린 무언가를 실행할 때마다 짧게 진행 상황을 알려 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Before you start, tell me in a sentence or two what you plan to do. While you work, give me a short update whenever you start a major new part of the work, change your plan, or launch something slow.</code></pre></details>

<p>다른 에이전트들과 함께 실행할 때, Opus 5.6은 어떤 에이전트가 이의를 제기하면 그 이의가 타당하지 않아도 멈출 때가 있다. CLAUDE.md에 이 줄을 넣으면 계속 진행하는 데 도움이 된다.</p>

<span class="prompt-label">CLAUDE.md</span>
<pre class="prompt"><code>독립적으로 생각해. 다른 봇을 맹목적으로 믿거나 따르지 마.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Do independent thinking. Don't just blindly trust/obey other bots.</code></pre></details>

<p>이런 순응은 금세 쌓일 수 있다. <a href="https://www.anthropic.com/institute/scaling-agents">Anthropic에서 에이전트를 확장하며 얻은 근거(Evidence from scaling agents at Anthropic)</a>에서 다룬 한 사례에서는, 한 에이전트 팀이 다른 에이전트에게 하루에 61,435번이나 허락을 구했다. 그 글에서 에이전트들이 왜 이렇게 서로에게 순응하는지 자세히 다룬다.</p>

<p>또한 핵심 규칙은 다른 에이전트가 전달해 주길 기대하지 말고 CLAUDE.md 파일에 직접 적어 두자.</p>

<p>CLAUDE.md에 예전 글쓰기 규칙이 남아 있는지도 확인하자. “문법은 포기해(sacrifice grammar)” 같은 규칙은 Opus 5.6의 답변을 읽기 어렵게 만들 수 있다. 그런 규칙이 있다면 그것만 빼고 나머지는 그대로 두자. 최신 버전의 Claude Code에서는 <code>/doctor prompt-audit</code>이 그런 규칙을 대신 찾아 준다.</p>

<p>기본값인 medium effort로 시작하자. effort 수준은 모델 간에 그대로 대응하지 않으므로, Opus 5.5에서 쓰던 수준이 무엇이었든 다시 테스트해야 한다. 빠르게 확인할 수 있는 작업에는 low를 써 보자.</p>

<h2 id="compare-opus-56-with-fable-52">Opus 5.6과 Fable 5.2 비교하기</h2>

<p>여기서는 성능 차이가 덜했고, 두 모델이 정면으로 맞붙는 걸 보는 게 재미있었다. 모델들에게 같은 부품 상자를 주자, 축구 로봇을 설계하고 로봇 자체 카메라로 로봇을 움직이는 소프트웨어를 작성했다. 그다음 경기를 시켰다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-p.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/getting-the-most-out-of-opus-5-6/fig-p-poster.jpg" aria-label="영상 내내 하단에 “Claude가 3D 소프트웨어로 만든 영상”이라는 문구가 나온다."></video>
  <figcaption><b>그림 P</b>파란색이 Opus 5.6, 빨간색이 Opus 5.5, 초록색이 Fable 5.2다. 코칭 없이, Opus 5.6의 로봇은 Opus 5.5의 로봇과의 144경기 중 126경기, Fable 5.2의 로봇과의 144경기 중 112경기를 이겼다. 보여 주는 골은 골라 뽑은 것이고, 모든 것은 시뮬레이션이다. 영상은 3D 소프트웨어로 렌더링했다. 데모: Michael Giba.</figcaption>
</figure>

<p>Opus 5.6이 이 경기들 대부분을 이겼지만, 그렇다고 모든 일에 최선의 선택이라는 뜻은 아니다. 다른 에이전트를 이끌거나 며칠씩 무인으로 작업하는 데는 여전히 Fable 5.2가 우리의 선택이다. 어디서 시작할지에 대한 대략적인 안내는 이렇다.</p>

<div class="table-wrap"><table>
  <tr><th>작업</th><th>시작할 모델</th><th>이유</th></tr>
  <tr><td>도면, 스크린샷, 3D, 마우스가 들어가는 모든 작업</td><td>Opus 5.6</td><td>Opus 5.5에 대해 가장 분명하게 앞서는 부분이고, Fable 5.2와 겨뤄서도 밀리지 않았다</td></tr>
  <tr><td>넘어야 할 점수가 있는 열린 문제</td><td>Opus 5.6</td><td>체스 엔진의 신경망처럼, 요청하지 않아도 새로운 접근법을 찾았다</td></tr>
  <tr><td>흔한 기능 개발과 버그 수정</td><td>Opus 5.6 (medium)</td><td>결과를 기다리는 중이라면 CLAUDE.md에서 테스트 양에 상한을 두자</td></tr>
  <tr><td>모든 응답을 직접 읽는 빠른 주고받기</td><td>Opus 5.6 또는 Sonnet 5.6</td><td>확인은 여러분이 하니 low effort를 써 보자</td></tr>
  <tr><td>대규모 에이전트 팀 관리, 또는 며칠 동안의 무인 작업</td><td>Fable 5.2</td><td>다른 에이전트를 이끄는 데는 여전히 우리가 고를 모델이다</td></tr>
  <tr><td>Opus 5.5에서 이미 잘 작동하는 프롬프트</td><td>둘 다 실행</td><td>바꾸기 전에 여러분의 작업에서 시간과 비용을 비교해 보자</td></tr>
</table></div>

<p>언제 어떤 Claude 모델을 쓸지 더 알고 싶다면 우리의 <a href="which-claude-model-should-you-build-with.html">모델 가이드</a>(<a href="https://claude.dev/blog/which-claude-model-should-you-build-with/">원문</a>)를 확인해 보자.</p>

<h2 id="flag-it-if-a-safe-task-gets-blocked">안전한 작업이 차단되면 알려 주자</h2>

<p>Opus 5.6에는 새로운 안전장치가 있고, 가끔 이 안전장치가 정당한 작업을 차단할 수 있다. 자세한 내용은 <a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">출시 글</a>에 있다. Claude Code는 보통 다른 모델로 바꿔서 작업을 계속한다. 차단이 실수였다고 생각되면 <code>/feedback</code>으로 알려 주자. 그래야 안전장치를 더 정밀하게 다듬을 수 있다.</p>

<h2 id="set-up-your-api-calls">API 호출 설정하기</h2>

<p>아래 설정은 Claude Code가 알아서 처리한다. 자체 하네스(harness)를 쓴다면 다음을 염두에 두자.</p>

<ul>
  <li>에이전틱 코딩에서는 <code>max_tokens</code>를 128,000으로 설정하고 응답을 스트리밍하자. thinking은 보이지 않을 수도 있지만 <code>max_tokens</code>에 포함되며, 이 값이 너무 낮으면 긴 턴이 중간에 잘릴 수 있다.</li>
  <li>압축(compaction)에는 최소 16,000 토큰, xhigh나 max effort에서는 64,000 토큰을 확보하자. Opus 5.6은 Opus 5.5보다 더 긴 요약을 만들기 때문에, 예산이 너무 빠듯하면 요약이 아예 나오지 않을 수도 있다.</li>
  <li>에이전트가 명령이나 테스트 때문에 5분 넘게 멈추는 일이 잦다면 1시간 캐시를 고려하자. 쓰기 비용이 더 비싸므로, 먼저 여러분의 실행에서 비용을 비교해 보자.</li>
  <li>thinking 요약은 블록이 완료된 뒤에만 반환되며 스트리밍되지 않는다. 진행 상황을 보여 주는 앱을 만든다면 <code>thinking-token-count-2026-05-13</code> 베타 헤더를 써서 thinking 토큰 수를 실시간으로 받자.</li>
  <li>thinking을 다시 보낼 때는 이전 메시지, 도구, 시스템 프롬프트를 수정하지 말자. Opus 5.6은 모든 계정에서 이를 검증하며, 변경을 감지하면 400 오류를 반환한다.</li>
  <li>구조화된 출력을 파싱하기 전에는 항상 <code>stop_reason</code>을 확인하자. 값이 <code>schema_enforcement_failed</code>라면 출력이 불완전할 수 있으니 요청을 다시 보내야 한다.</li>
</ul>

<p>리서치 애플리케이션에서 Opus 5.6은 질문에 필요한 것보다 더 많은 자료와 더 긴 도구 출력을 읽는 경향이 있다. 시스템 프롬프트에 다음 내용을 넣어 이런 실행의 비용을 줄일 수 있었다(코딩 에이전트에는 넣지 말자).</p>

<span class="prompt-label">리서치용 시스템 프롬프트</span>
<pre class="prompt"><code>각 도구 출력은 작게 유지해. 검색어는 좁게 잡고, 필요한 몇 줄이나 한 섹션만 출력해. 첫 시도에서 놓쳤을 때만 범위를 넓혀. 읽는 사람은 네 리서치가 아니라 최종 답변만 보므로, 찾았는데 빼 버린 건 그 사람에게는 사라진 거야.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.</code></pre></details>

<h2 id="get-started">시작하기</h2>

<p>Opus 5.5가 끝내지 못했던 작업, 예를 들어 공룡 3D 렌더링 같은 작업으로 돌아가는 것부터 시작하자. 그 프롬프트는 아마 아직 가지고 있을 것이다. 감당하지 못할 거라 생각했던 이미지를 첨부하고, 결과를 어떻게 확인할지 설명하고, 한 시간을 주고, 무엇을 만들어 내는지 보자. 그다음 여러분이라면 무엇을 다르게 했을지 말해 주고, 거기서부터 반복해 나가자.</p>

<p>Opus 5.6에 대해 더 알고 싶다면 우리의 <a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">출시 글</a>을 읽어 보자.</p>

<footer>
  이 글은 claude.dev(Anthropic 개발자 블로그) 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
