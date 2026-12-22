---
slug: "claude-3d-builds"
title: "Claude 3D Builds로 아이디어를 실제 물건으로 만드세요"
nav: "Claude 3D Builds(베타) · 3D 물체를 디자인하는 새 아티팩트, CAD 경험 불필요, Opus 5.6·Sonnet 5.6의 시각적 추론·공간 인식 향상, Pro·Max·Ultra 베타, 디자인하기(설명·사진·스케치·CAD 파일, 채팅·디자인에 직접 코멘트·크기·사양 조정, 이전 버전 복원)·시험하기(물리 시뮬레이션·응력 테스트, 하중·안전 부품은 실제로도 시험)·만들기(부품·제작법·조립, 3D 프린팅 소프트웨어·다른 CAD·인쇄용 템플릿), LED 디스플레이 벽걸이 케이스·날개 달린 유니콘(Fable 5.2) 예시, 프롬프트 2개(창문 아래 책장·기어 유니콘), 사용량 한도에 포함·무기·저작권 캐릭터 거절"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-21"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .quote-card { border:1px solid var(--line); border-radius: 8px; padding: 18px 20px; margin: 16px 0; }\n  .quote-card img.logo { height: 28px; width: auto; display:block; margin-bottom: 10px; }\n  .quote-card blockquote { border-left: none; padding: 0; margin: 0 0 8px; }\n  .quote-card .who { color: var(--muted); font-size: 0.88rem; }\n  pre { background: var(--code-bg); padding: 16px 18px; border-radius: 8px;\n    overflow-x: auto; white-space: pre-wrap; word-break: break-word; }\n  pre code { background: none; padding: 0; font-size: 0.85rem; line-height:1.5; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }"
has_markdown: false
markdown_length: 0
html_length: 4069
---

<!-- rendered HTML -->
<header>
  <h1>Claude 3D Builds로 아이디어를 실제 물건으로 만드세요</h1>
  <div class="meta">
    2026년 12월 21일
    · 카테고리: Product updates
    · 제품: Claude apps
    · 읽는 시간: 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-3d-builds">Turn ideas into physical objects with Claude 3D Builds by Anthropic</a>
    </span>
  </div>
</header>

<p class="lede">이제 베타로 출시된 Claude 3D Builds로 아이디어에서 3D 모델까지 단숨에 가 보세요.</p>

<p>오늘 Claude와 함께 3D 물체를 디자인하는 새로운 유형의 아티팩트(artifact), <a href="https://claude.ai/new/3d-builds">Claude 3D Builds</a>를 출시합니다. 맞춤형 수납함이나 스스로 움직이는 장난감처럼 만들고 싶은 것을 설명하면, Claude가 3D 모델을 만들어 줍니다. Claude와 함께 모델을 다듬은 다음, 내보내서 3D 프린트하거나 직접 만들 수 있습니다. 시작하는 데 컴퓨터 지원 설계(CAD, computer-aided design) 경험은 전혀 필요하지 않습니다.</p>

<p>이것은 Claude가 실제 물리적인 물건을 설계(engineer)하는 일을 어떻게 도울 수 있는지 보여 주는 초기 모습이며, Claude Opus 5.6과 Sonnet 5.6의 시각적 추론(visual reasoning)과 공간 인식(spatial awareness) 능력 향상을 반영합니다.</p>

<p>Claude 3D Builds는 오늘부터 Claude Pro, Max, Ultra 플랜에서 베타로 이용할 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-3d-builds/led-display-case.png" alt="Claude 3D Builds에서 본 벽걸이형 LED 디스플레이 케이스의 세 가지 모습: 시간·날씨·다음 열차를 보여 주는 완성된 표지판, 부품별로 분해한 디자인, 가운데 부분의 응력 테스트">
  <figcaption>Claude 3D Builds와 Opus 5.6으로 디자인한 LED 디스플레이용 벽걸이 케이스. 디자인을 분해해 부품들이 어떻게 맞물리는지 보고, 응력 테스트(stress test)를 실행해 어디가 휠 수 있는지 추정해 보세요.</figcaption>
</figure>

<h2>디자인하고, 시험하고, 만들기</h2>

<p>모든 빌드는 대화로 시작해서, 3D 프린터로 혹은 가위와 골판지만으로 실제 물리적인 물건을 만드는 데 쓸 수 있는 파일로 끝납니다. 작동 방식은 다음과 같습니다.</p>

<p><strong>디자인하기:</strong> 여러분의 집을 닮은 새집처럼 만들고 싶은 것을 설명하거나, 사진·스케치·CAD 파일을 공유하세요. 핵심 치수와 어떻게 만들 계획인지도 함께 알려 주세요. Claude가 첫 번째 버전을 만들고, 거기서부터 채팅으로 변경을 요청하거나, 디자인에 직접 코멘트를 달아 수정할 곳을 표시하거나, 크기와 사양을 조정할 수 있습니다. 디자인은 손보기 쉽고, 언제든 이전 버전으로 되돌릴 수 있습니다.</p>

<p><strong>시험하기:</strong> 만들기 전에 디자인이 어떻게 작동하는지 확인하세요. 토끼 모양 옷걸이를 시험하려고 코트를 잡아당겨 보거나, 바퀴 달린 장난감을 밀어서 어떻게 움직이는지 볼 수 있습니다. 이 모든 것이 현실적인 물리 법칙을 적용한 시뮬레이션 안에서 이뤄집니다. 응력 테스트를 실행해 부품이 어디서 휘거나 부러질 수 있는지 초기 추정치를 얻을 수도 있습니다. 무게를 지탱하거나 안전에 영향을 주는 것이라면 실제로도 부품을 시험해 보세요.</p>

<p><strong>만들기:</strong> Claude가 필요한 부품, 각 부품을 만드는 방법, 그리고 부품들이 어떻게 맞물리는지를 정리해 줍니다. 파일을 다운로드해 3D 프린팅 소프트웨어에서 열거나, 다른 CAD 프로그램에서 계속 작업하세요. 3D 프린팅을 하지 않나요? 인쇄해서 쓸 수 있는 템플릿(printable template)을 비롯해 다른 방식으로 만드는 것도 Claude가 도울 수 있습니다.</p>

<figure>
  <video controls playsinline preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-3d-builds/winged-unicorn.mp4" aria-label="Claude 3D Builds와 Fable 5.2로 디자인한 날개 달린 유니콘 장난감. 밀면 기어가 다리를 걷게 하고 날개를 퍼덕이게 한다."></video>
  <figcaption>Claude 3D Builds와 Fable 5.2로 디자인한 날개 달린 유니콘 장난감. 밀고 가면 기어가 맞물려 다리가 종종걸음을 치고 날개가 퍼덕입니다.</figcaption>
</figure>

<h2>시작하기</h2>

<p>시작하려면 채팅을 열고 Claude에게 3D Builds를 사용해 달라고 요청한 뒤, 만들고 싶은 것을 설명하세요. Claude가 대화 안에서 바로 새 아티팩트를 열고 디자인을 시작합니다. 아티팩트 메뉴에서 <a href="https://claude.ai/new/3d-builds">새 3D Build</a>를 시작할 수도 있습니다.</p>

<p>시도해 볼 만한 프롬프트 두 가지를 소개합니다.</p>

<pre><code>3D Builds를 사용해서 내 창문 아래에 들어가는, 폭 48인치(약 122cm)·높이 28인치(약 71cm)에 선반이 두 개 있는 낮은 책장을 디자인해 줘. 나는 톱과 드릴이 있고, 철물점에서 파는 목재를 쓰고 싶어. 구매 목록과 조립 단계도 포함해 줘.</code></pre>

<pre><code>3D Builds를 사용해서 내가 밀면 걸으면서 날개를 퍼덕이는 날개 달린 유니콘을 만들어 줘. 기어가 잘 보이게 하고, 모터는 빼고, 가정용 3D 프린터로 출력할 수 있게 해 줘.</code></pre>

<p>원문 프롬프트:</p>

<pre><code>Use 3D Builds to design a low bookshelf with two shelves that fits under my window, 48 inches wide and 28 inches tall. I have a saw and a drill, and I want to use wood from the hardware store. Include a shopping list and assembly steps.</code></pre>

<pre><code>Use 3D Builds to make a winged unicorn that walks and flaps its wings when I push it. Show off the gears, skip the motors, and make sure I can print it on a home 3D printer.</code></pre>

<p>3D Builds 디자인은 플랜의 사용량 한도에 포함되며, 디자인 하나는 일반적인 채팅보다 더 많은 사용량을 씁니다. 저희 사용 정책(usage policy)은 무기나 저작권이 있는 캐릭터를 허용하지 않으며, Claude는 그런 요청을 거절하도록 설계되어 있습니다. 플랜 사용량, 파일 형식, 현재 지원되는 항목에 대해 더 알아보려면 <a href="https://support.claude.com/en/articles/19151300">고객센터(Help Center) 글</a>을 읽어 보세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
