---
slug: "uber-s-ciso-on-building-an-insider-threat-program-for-ai"
title: "Uber CISO가 말하는 AI를 위한 내부자 위협 프로그램 만들기"
nav: "Uber CISO의 AI 내부자 위협 프로그램 · Philip Martin 인터뷰, 하루 4천만 건 이동·배달, 위협 모델링 컨텍스트를 Claude Fable이 코드·설계 문서·티켓에서 스스로 수집, 서비스마다 전담 에이전트끼리 위협 모델 대화, Enterprise Frontier Safeguards(허락 없이 Anthropic 데이터 접근 불가·조치 통제권은 Uber), 오픈소스 ADR(AI Detection and Response)로 하네스 실시간 텔레메트리·조치+Anthropic 분류기 출력 통합·LLM 게이트웨이, 방어 우선순위(실시간 탐지·개입, 새 행동 패턴 순환 발견), 직원처럼 모델에도 내부자 위협 프로그램 필요"
main: "Claude blog"
cat: "Perspectives"
date: "2026-10-13"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  figure video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; background:#000; }"
has_markdown: false
markdown_length: 0
html_length: 5081
---

<!-- rendered HTML -->
<header>
  <h1>Uber CISO가 말하는 AI를 위한 내부자 위협 프로그램 만들기</h1>
  <div class="meta">
    2026년 10월 13일
    · 카테고리: Perspectives
    · 읽는 시간: 7분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/uber-s-ciso-on-building-an-insider-threat-program-for-ai">Uber&#x27;s CISO on building an insider threat program for AI by Anthropic</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede"><em>Uber의 최고정보보안책임자(CISO) Philip Martin이 AI 에이전트에 대한 모니터링과 관측 가능성(observability)이 왜 중요한지, 그리고 Uber의 오픈소스 도구가 Enterprise Frontier Safeguards와 어떻게 함께 작동하는지 이야기합니다.</em></p>

<p>Uber는 하루 4천만 건이 넘는 이동과 배달 주문이 오가는, 세계 최대 규모의 실시간 마켓플레이스 중 하나를 운영합니다. Uber의 최고정보보안책임자(Chief Information Security Officer, CISO) Philip Martin은 Uber의 데이터, 그리고 현실 세계에서 이 플랫폼을 이용하는 승객·운전자·배달 파트너를 보호하는 팀을 이끌고 있습니다. 그의 팀은 Claude Code가 나오기 전부터 Claude와 함께 위협 모델링(threat modeling)을 해 왔는데, 당시에는 컨텍스트를 손으로 모아야 했습니다. 이제 Claude Fable과 함께라면 Claude가 코드, 설계 문서, 티켓 이력에서 그 컨텍스트를 스스로 모읍니다.</p>

<figure>
  <video controls playsinline preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/uber-s-ciso-on-building-an-insider-threat-program-for-ai/philip-martin-interview.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/uber-s-ciso-on-building-an-insider-threat-program-for-ai/philip-martin-interview-poster.jpg" aria-label="Uber의 CISO Philip Martin이 말하는 AI를 위한 내부자 위협 프로그램 만들기"></video>
  <figcaption>Uber의 CISO Philip Martin이 말하는 AI를 위한 내부자 위협 프로그램 만들기 (원문 영상, 영어)</figcaption>
</figure>

<p>Martin은 기업들이 이미 직원을 대상으로 운영하는 것과 같은 종류의 내부자 위협 프로그램(insider threat program)이 AI 에이전트에도 필요하다고 생각합니다. 저희는 그와 이 아이디어에 대해, 그가 왜 의도치 않은 오용(accidental misuse)을 그토록 깊이 고민하는지, 그리고 Uber의 오픈소스 모니터링 도구가 Enterprise Frontier Safeguards와 어떻게 함께 작동하는지 이야기를 나눴습니다.</p>

<h2>프런티어 모델은 보안 팀의 일을 어떻게 바꾸고 있나요?</h2>

<p>이전 모델과 오늘날 프런티어 모델의 정말 큰 차이는, 긴 시간에 걸쳐 추가 컨텍스트를 받아들이고 그 결과 정말 구체적인 출력을 만들어 내는 능력입니다. 특정 서비스 애플리케이션에 대해 보안 리뷰나 위협 모델링을 할 때, 모델이 그 서비스에 관한 훨씬 많은 컨텍스트를 소화하게 할 수 있습니다. 코드 자체든, 설계 문서든, Jira 이슈든, 그 서비스가 무엇을 하도록 되어 있고 무엇과 상호작용하는지에 대한 과거 맥락이든 말이죠.</p>

<p>에이전트 팀에서도 같은 일이 나타나는 걸 봅니다. 머지않은 미래에 각 서비스마다 그 서비스를 아주 잘 이해하는 에이전트가 하나씩 붙어 있고, 그 에이전트들이 프로덕션에서 서비스끼리 통신하듯 서로 위협 모델에 대해 이야기하는 세상을 상상할 수 있습니다. "이게 내 위협 모델이고, 내 데이터는 여기서 와." 이런 에이전트 팀 효과가 우리를 한 단계 더 높은 효과성으로 데려갈 겁니다.</p>

<h2>Uber는 Enterprise Frontier Safeguards와 관련해 저희 팀과 협력했습니다. 이것이 Uber에 왜 중요했나요?</h2>

<p>Anthropic과 Uber의 공통점 하나는, 맥락은 아주 다르지만 뼛속 깊이 안전(safety)에 집중한다는 점입니다. Uber가 안전을 생각할 때는 승객의 안전과 개인 데이터 보호를 생각합니다. Anthropic은 자사 프런티어 모델의 오용을 막고 싶어 하지만, Uber는 고객 데이터, 영업 비밀, 그 밖의 모든 독점 정보를 보호해야 합니다. Enterprise Frontier Safeguards는 우리가 이 균형을 잡을 수 있게 해 줍니다. 안전장치(safeguard)는 제자리에 있지만, 우리 데이터는 우리 허락 없이 Anthropic이 접근할 수 없습니다.</p>

<p>이 덕분에 우리는 데이터를 통제하고, 위험 완화와 안전장치가 작동한 뒤 우리가 취하기로 결정하는 조치를 통제할 수 있습니다. 저는 이 모델들이 세상에서 안전하고 효과적으로 쓰이도록 하는 책임을 우리가 함께 나눈다고 생각합니다.</p>

<p>여러분 팀이 설계를 설명해 줬을 때, 우리 피드백을 들었다는 게 분명히 느껴졌습니다. 우리에게 운전대를 맡긴 거죠. 덕분에 우리는 데이터를 보호하면서도 이 모델들의 역량을 책임 있게 관리하는 관리자(steward)로 남을 수 있습니다.</p>

<h2>Enterprise Frontier Safeguards는 Uber가 AI 배포에 이미 운영하고 있는 안전 모니터링과 어떻게 맞물리나요?</h2>

<p>우리는 맨 처음부터 Uber 안에서 AI를 안전하게 배포하는 방법에 엄청나게 많은 공을 들여 왔습니다. 최근에는 <a href="https://github.com/uber/ADR" target="_blank" rel="noopener noreferrer">AI Detection and Response(ADR)</a>라는 제품을 오픈소스로 공개했는데, 우리가 배포하는 에이전트 하네스(harness) 안에서 실시간 텔레메트리를 수집하고 실시간으로 조치를 취하도록 설계된 것입니다.</p>

<p>ADR은 Anthropic의 안전장치를 보완합니다. 이제 에이전트가 정해진 범위를 벗어나 행동하는 순간을 탐지하고 실시간으로 대응할 수 있는, 한층 풍부한 데이터에 접근할 수 있기 때문입니다. 우리는 무슨 일이 일어나고 있는지에 대한 자체 시야에 더해 Anthropic 분류기(classifier)의 출력도 갖고 있고, 전통적인 사이버 보안 환경처럼 둘 다 전체 탐지 환경에 통합할 수 있습니다. 핵심은 컨텍스트를 효과적으로 모아서, 가능한 한 빠르게 그리고 가능한 한 높은 확신으로 결정을 내리는 것입니다.</p>

<p>Enterprise Frontier Safeguards는 ADR의 데이터 소스로 들어가게 될 거라고 봅니다. 경계(perimeter)를 세우고 Uber 안에서 AI가 쓰이는 방식을 통제하는 LLM 게이트웨이와 함께, 이것들이 우리의 전체 AI 보안 아키텍처를 이룹니다.</p>

<h2>AI 시스템을 보호하는 데 있어 방어자들은 다음으로 어디에 집중해야 한다고 보나요?</h2>

<p>첫째는 실시간 탐지와 개입입니다. 사람이 하네스에 프롬프트를 입력하는 순간에 최대한 가까이 다가가서, "아마 그건 하지 않는 게 좋을 거예요"라든가 "이 모델이 지금 호출하려는 도구, 지금 연결하려는 곳은 아마 원하시는 일이 아닐 거예요"라고 말해 줄 수 있어야 합니다.</p>

<p>둘째는 새롭게 나타나는 패턴을 더 잘 이해하는 것입니다. 우리는 모델 행동의 추세를 살피고, 가능하다고 생각지도 못했던 새로운 행동을 탐지합니다. 이게 하나의 순환이 됩니다. 많은 경우 LLM의 도움을 받아 데이터를 살펴보고, 이런 행동이 나타나는 대로 발견하고, 그에 대한 안전장치를 다시 실시간 플랫폼에 넣습니다. 그러면 새로운 행동이 또 나타납니다. 제약은 새로운 행동을 낳으니까요. 그리고 우리는 그것들도 찾아냅니다.</p>

<h2>프런티어 모델에 필요한 모니터링을 망설이는 다른 리더들에게 무슨 말을 해 주고 싶나요?</h2>

<p>AI 도입은 비즈니스상 필수입니다. 우리가 원하든 원하지 않든 오고 있고, 전 세계 기업과 사람들에게 실질적인 이익을 가져다줄 겁니다. 하지만 실질적인 피해의 가능성도 있고, 모델이 더 유능해지고 더 복잡하고 자율적인 일을 맡을수록 걸린 판돈도 커집니다.</p>

<p>모든 회사는 이미 사람을 대상으로 내부자 위협 프로그램을 운영합니다. 이에 대해 이의를 제기하는 사람은 없습니다. 때로는 부담스러운 데이터 보존도 받아들이고, 굳이 모니터링하고 싶지 않은 것들도 모니터링합니다. 사람은 여러 가지 이유로 가끔 자기 역할의 범위를 벗어나 행동한다는 걸 알기 때문입니다.</p>

<p>프런티어 모델도 같은 위험을 가져옵니다. 이 모델들은 우리가 기대하는 제약 범위를 벗어나 행동하도록 지시받을 수 있습니다. 그래서 AI에도 그에 상응하는 역량이 필요합니다. 모델을 위한 그런 내부자 위협 프로그램은 이 시스템들을 안전하고 확실하게 도입하는 데 필수가 될 겁니다.</p>

<p><em><a href="https://www.anthropic.com/news/enterprise-frontier-safeguards" target="_blank" rel="noopener noreferrer">Enterprise Frontier Safeguards</a>에 대해 더 알아보세요.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
