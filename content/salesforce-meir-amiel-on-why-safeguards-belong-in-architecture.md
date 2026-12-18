---
slug: "salesforce-meir-amiel-on-why-safeguards-belong-in-architecture"
title: "Salesforce의 Meir Amiel이 말하는, 안전장치가 아키텍처에 들어가야 하는 이유"
nav: "Salesforce Meir Amiel 인터뷰 · 최고 신뢰·인프라 책임자, 20년 넘은 고객 데이터 신뢰, 모델이 유능해질수록 주변 시스템 기준도 상향·보안·개인정보·통제는 처음부터 아키텍처에, 프런티어 위험 대비와 고객의 프라이버시·규제 의무·통제 감사·증명 능력을 같은 비중으로, Enterprise Frontier Safeguards 비공개 베타 참여·정책이 아닌 아키텍처 수준 협력, 자동화된 검토는 기계 전용·일시적(메모리 분석·미보존·탐지 결과와 운영 신호만 출력), 신뢰할 길을 안 주면 고객이 스스로 찾다 실수, 보안 리더에게 던질 질문(키는 누가·데이터는 어디·운영자 몰래 접근·소프트웨어 침해 시, 무엇을 분석·누가 접근·무엇을 보존·무엇이 나오고 어디 저장), 민감·규제 워크로드로 확대, Salesforce Ventures는 Anthropic 투자자"
main: "Claude blog"
cat: "Perspectives"
date: "2026-12-18"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  figure video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; background:#000; }"
has_markdown: false
markdown_length: 0
html_length: 4845
---

<!-- rendered HTML -->
<header>
  <h1>Salesforce의 Meir Amiel이 말하는, 안전장치가 아키텍처에 들어가야 하는 이유</h1>
  <div class="meta">
    2026년 12월 18일
    · 카테고리: Perspectives
    · 읽는 시간: 3분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture">Salesforce’s Meir Amiel on why safeguards belong in architecture</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede"><em>Salesforce의 최고 신뢰·인프라 책임자(Chief Trust and Infrastructure Officer)가 20년 넘게 쌓아 온 고객 신뢰를 지키는 일, 그리고 보안 리더가 프런티어 AI를 운영하기 전에 던져야 할 질문들에 대해 이야기합니다.</em></p>

<p>Salesforce는 영업, 서비스, 마케팅, 커머스 등 여러 영역에서 기업과 고객을 연결합니다. 이 회사의 사장 겸 최고 신뢰·인프라 책임자인 Meir Amiel은 고객들이 매일 의지하는 신뢰와 인프라의 기반, 즉 가용성, 보안, 거버넌스, 컴플라이언스를 책임지고 있습니다. Salesforce와 Anthropic의 보안 팀은 프런티어 AI를 엔터프라이즈 환경에서 더 실용적으로 쓸 수 있도록 하기 위한 새로운 보안·개인정보 보호 기능을 긴밀하게 협력해 만들어 왔습니다.</p>

<p>우리는 Amiel과 함께 Salesforce가 프런티어 모델의 안전장치(safeguards)에 무엇을 필요로 했는지, Claude의 <a href="https://www.anthropic.com/news/enterprise-frontier-safeguards" target="_blank" rel="noopener noreferrer">Enterprise Frontier Safeguards</a>에서 자동화된 검토(automated review)가 고객 데이터를 어떻게 다루게 될지, 그리고 그가 어떤 AI 제공업체에든 던질 질문은 무엇인지 이야기를 나눴습니다.</p>

<figure>
  <video controls playsinline preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture/meir-amiel-interview.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture/meir-amiel-interview-poster.jpg" aria-label="Salesforce의 Meir Amiel 영상"></video>
  <figcaption>Salesforce의 Meir Amiel 영상 (원문 영상, 영어)</figcaption>
</figure>

<h2 id="how-do-more-capable-models-change-what-you-need-from-the-systems-around-them">모델이 더 유능해지면, 그 주변 시스템에 필요한 것은 어떻게 달라지나요?</h2>

<p>이 모델들은 점점 더 유능해졌습니다. 하지만 능력이 커질수록 주변 시스템에 요구되는 기준도 함께 높아져야 합니다. 보안, 개인정보 보호, 통제는 처음부터 아키텍처 안에 설계되어 있어야 합니다.</p>

<h2 id="why-did-salesforce-work-with-anthropic-on-safeguards-for-frontier-models">Salesforce는 왜 Anthropic과 함께 프런티어 모델의 안전장치를 만들었나요?</h2>

<p>고객들은 20년 넘게 우리에게 자신의 데이터를 맡겨 왔습니다. 바로 그 경험 때문에 우리는 옆에서 지켜보며 기다리기보다 Anthropic과 함께 이 문제를 고민하고 싶었습니다.</p>

<p>우리에게는 프런티어 모델과 함께 오는 가장 심각한 위험에 대비할 안전장치가 필요합니다. 하지만 동시에 고객이 매일 책임지고 있는 것들도 지켜야 합니다. 고객 데이터의 프라이버시, 규제 의무, 그리고 자신의 통제 체계를 직접 운영하고 감사하고 증명(attest)할 수 있는 능력 말입니다. 한 가지 문제를 해결하려고 또 다른 문제를 만들고 싶지는 않았습니다. 아키텍처는 이 두 가지를 똑같은 비중으로 모두 해내야 합니다.</p>

<h2 id="what-s-different-about-enterprise-frontier-safeguards">Enterprise Frontier Safeguards는 무엇이 다른가요?</h2>

<p>우리는 Enterprise Frontier Safeguards 비공개 베타(private beta)에 참여하고 있는데, 제가 고무적이라고 느끼는 점은 정책 수준에 그치지 않고 아키텍처 수준에서 보안·개인정보 보호 기능을 함께 만들어 올 수 있었다는 것입니다.</p>

<p>좋은 예가 자동화된 검토입니다. 이 검토는 기계만 수행하고(machine-only) 일시적으로만(ephemeral) 이루어지도록 설계되었습니다. 고객 콘텐츠는 해당 작업을 위해 메모리 안에서 분석되며, 검토 시스템에 보존되지 않습니다. 결과로 나오는 것은 의도적으로 정해진 탐지 결과(findings)와 운영 신호(operational signals)로 제한되며, 고객 콘텐츠는 포함되지 않습니다.</p>

<p>이는 기업에 필요한 종류의 아키텍처, 즉 고객의 프라이버시와 통제권을 지키면서 안전성을 높이는 아키텍처를 향한 의미 있는 진전입니다. 일부 조직이 기대하는 신뢰 수준을 온전히 충족하려면 아직 할 일이 더 있지만, 이것은 중요한 한 걸음입니다.</p>

<h2 id="why-prioritize-safeguards-right-now">왜 지금 안전장치를 우선해야 하나요?</h2>

<p>모두가 AI의 세대적인(generational) 잠재력과 그것이 자기 조직에 만들어 낼 수 있는 가치를 알고 있습니다. 그러니 어떻게든 AI를 쓸 방법을 찾을 것입니다. 우리가 고객에게 신뢰할 수 있는 길을 제시하지 않으면, 고객은 스스로 길을 찾을 것입니다. 그리고 바로 그 지점에서 실수가 실제 보안, 개인정보 보호, 컴플라이언스 위험을 불러올 수 있습니다.</p>

<p>그래서 신뢰는 나중에 덧붙이는 것이 아니라 기반 계층(foundational layer)에서부터 설계되어야 합니다. 조직이 처음부터 안전하고 거버넌스가 갖춰진 방식으로 AI를 쓸 수 있게 해야, 불필요한 위험을 들이지 않고 그 이점을 누릴 수 있습니다.</p>

<h2 id="what-would-you-tell-other-security-leaders-weighing-frontier-ai-right-now">지금 프런티어 AI 도입을 저울질하는 다른 보안 리더들에게 무슨 말을 하고 싶나요?</h2>

<p>정책 수준에서 멈추지 마세요. 아키텍처를 파고들어 어려운 질문을 던지세요. 키를 누가 쥐고 있는지, 데이터가 실제로 어디에 있는지, 운영자가 여러분 모르게 실행 중인 시스템에 접근할 수 있는지, 그리고 소프트웨어 자체가 실패하거나 침해당하면 어떻게 되는지 물어보세요.</p>

<p>안전 모니터링은 중요하지만, 그것을 어떻게 만드느냐도 그만큼 중요합니다. 어떤 데이터가 분석되는지, 누가 접근할 수 있는지, 무엇이 보존되는지, 그 검토에서 무엇이 나오는지, 그리고 그 신호들이 최종적으로 어디에 저장되는지 물어야 합니다. 목표는 기업이 기대하는 프라이버시와 통제권을 포기하지 않으면서 안전장치를 강화하는 것이어야 합니다.</p>

<h2 id="what-do-you-want-to-make-possible-next">다음으로 무엇을 가능하게 하고 싶나요?</h2>

<p>제가 기대하는 것은 이것이 고객에게 가능하게 해 줄 일들입니다. 데이터가 매우 민감하거나, 규제받는 환경이거나, 신뢰 요건이 특히 높아서 조직들이 프런티어 AI로 옮기기를 주저하는 워크로드가 여전히 있습니다. 그럴 만도 합니다. 지금의 기회는 보안, 개인정보 보호, 거버넌스, 고객 통제 전반에서 신뢰의 기준을 계속 높여, 더 많은 조직이 이런 기능을 안전하고 자신 있게 쓸 수 있게 하는 것입니다.</p>

<p>아직 할 일이 더 남아 있지만, 이것이 우리가 계속 밀고 나가야 할 방향입니다. 보안, 개인정보 보호, 거버넌스, 고객 통제 전반에서 기준을 높여 조직들이 이런 기능을 자신 있게 쓸 수 있도록 하는 것이죠. 고객들은 20년 넘게 우리에게 자신의 데이터를 맡겨 왔습니다. 걸린 것이 커질수록, 그 신뢰를 계속 얻어 내는 것이 우리의 책임입니다.</p>

<p><em>현재 퍼블릭 베타로 제공 중인 <a href="https://www.anthropic.com/news/enterprise-frontier-safeguards" target="_blank" rel="noopener noreferrer">Enterprise Frontier Safeguards</a>에 대해 더 알아보세요.</em></p>

<p><em>Salesforce Ventures는 Anthropic의 투자자입니다.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
