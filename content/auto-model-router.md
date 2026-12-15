---
slug: "auto-model-router"
title: "Claude Enterprise용 모델 라우터를 소개합니다"
nav: "Claude Enterprise 모델 라우터(Auto, 베타) · 통합 Claude 환경(채팅+Cowork), 관리자가 켜면 모델 선택기 기본값 Auto, 새 채팅 첫 메시지로 모델(Haiku·Sonnet·Opus 5.5)·노력 수준 선택(단순=Haiku·일상=Sonnet·복잡·고위험=Opus, 인사로 시작하면 Sonnet), 프롬프트 캐시 위해 대체로 같은 모델 유지(캐시 재사용 약 5~10%), 테스트상 비용 대략 중립(작은 모델 기본이던 조직은 약간 증가), 추가 요금 없음, Analytics 새 페이지, 옵트인·조직/사용자 지정 역할, 3개 모델 제한 무시(Fable 제한 유지), Efficient 모드·ZDR·HIPAA·CMEK 조직 미지원, Tourplan 인용"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-14"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 4980
---

<!-- rendered HTML -->
<header>
  <h1>Claude Enterprise용 모델 라우터를 소개합니다</h1>
  <p>채팅과 Cowork를 하나로 합친 통합 Claude 환경(unified Claude experience)용 모델 라우터(model router)가 오늘부터 Claude Enterprise에서 베타로 제공됩니다.</p>
  <div class="meta">
    2026년 12월 14일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Enterprise, Claude apps
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/auto-model-router">Introducing a model router for Claude Enterprise</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#managing-cost">비용 관리</a></li>
    <li><a href="#measuring-impact">효과 측정</a></li>
    <li><a href="#managing-auto-access">Auto 접근 관리</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<figure>
  <video controls muted playsinline loop autoplay preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/auto-model-router/auto-matching.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/auto-model-router/auto-matching-poster.jpg" aria-label="Auto가 프롬프트 세 개를 각각 알맞은 Claude 모델에 연결하는 애니메이션."></video>
  <figcaption>Auto가 프롬프트 세 개를 각각 알맞은 Claude 모델에 연결하는 애니메이션.</figcaption>
</figure>

<p>채팅과 Cowork를 하나로 합친 <a href="https://claude.com/resources/articles/unified-claude-enterprise">통합 Claude 환경(unified Claude experience)</a>용 모델 라우터(model router)가 오늘부터 Claude Enterprise에서 베타로 제공됩니다. 관리자가 이 기능을 켜면 모델 선택기(model picker)의 기본값이 Auto로 바뀝니다. 그러면 Claude가 새 채팅마다 첫 메시지를 읽고 모델(Claude Haiku 5.5, Sonnet 5.5, Opus 5.5 중 하나)과 노력 수준(effort level)을 고릅니다.</p>

<p>사람들은 문법 교정부터 전략 계획 수립까지 온갖 일에 Claude를 쓰는데, 어떤 모델을 골라야 할지가 늘 분명하지는 않습니다. 비용을 관리하려고 모든 사용자에게 기본 모델 하나를 정해 두거나 프런티어 모델(frontier model) 접근을 제한하는 조직도 있지만, 그러면 업무에 더 뛰어난 모델이 필요할 때도 직원들이 그 모델을 쓰지 못하게 될 수 있습니다.</p>

<p>모델 라우터는 작업에 맞는 모델을 연결하도록 설계되었습니다. 그래서 복잡한 일에는 더 뛰어난 모델이 쓰이고, 단순한 일에는 필요 이상의 모델이 쓰이지 않습니다. 비용과 지능 사이의 균형을 맞추는 데 도움이 되고, 팀원들은 채팅할 때마다 모델을 고를 필요가 없습니다.</p>

<blockquote>
  <p>“배포 관점에서 보면, 새 모델 라우터 덕분에 원래라면 모든 사용자에게 교육해야 했을 결정 하나가 사라집니다. 직원들은 따로 고민하지 않아도 일에 맞는 모델을 쓰게 됩니다.”</p>
  <p>— Dan Powell, Tourplan 플랫폼 총괄(Head of Platform)</p>
</blockquote>

<h3>작업에 맞는 모델 연결하기</h3>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/auto-model-router/model-matching.png" alt="Auto는 작업에 맞는 모델을 연결한다. 단순한 작업에는 Haiku, 일상 업무에는 Sonnet, 복잡한 일에는 Opus." loading="lazy">
  <figcaption>Auto는 작업에 맞는 모델을 연결합니다. 단순한 작업에는 Haiku, 일상 업무에는 Sonnet, 복잡한 일에는 Opus를 씁니다.</figcaption>
</figure>

<p>출시 시점에 Auto는 첫 메시지에 담긴 작업 유형을 보고 모델을 고릅니다.</p>
<ul>
  <li><strong>Haiku 5.5</strong>는 이메일 스레드 요약, 데이터 추출, 문법 교정처럼 짧고 단순한 작업을 맡습니다.</li>
  <li><strong>Sonnet 5.5</strong>는 문서 초안 작성, 연결된 앱 전반의 레코드 업데이트, 재무·회계 작업 처리 같은 일상 업무를 처리합니다.</li>
  <li><strong>Opus 5.5</strong>는 데이터 분석, 전략·기획처럼 여러 단계에 걸치거나 중요도가 높은 일을 맡습니다.</li>
</ul>

<p>Auto가 작업에 모델을 연결하는 방식은 새 모델이 나오는 경우를 포함해 앞으로 바뀔 수 있습니다.</p>

<p>Auto는 문서 초안 작성이나 데이터 분석처럼 구체적인 작업이 생기면 모델을 고릅니다. 채팅이 "Hi, Claude" 같은 인사나 일반적인 질문으로 시작되면, 연결할 작업이 생길 때까지 보통 Sonnet 5.5로 시작합니다. 모델을 한 번 고르고 나면, 프롬프트 캐시(prompt cache)를 유지하기 위해 나머지 대화는 대체로 그 모델에 머뭅니다. 프롬프트 캐싱(prompt caching)을 쓰면 Claude는 메시지마다 이전 대화를 다시 처리하는 대신, 보통 표준 입력 비용의 약 5~10% 수준으로 이전 대화를 재사용할 수 있습니다. 캐시는 모델마다 따로 있으므로, 채팅 도중에 모델을 바꾸면 전체 대화를 더 높은 비용으로 다시 처리해야 합니다.</p>

<p>관리자가 Auto를 켜면, Auto에 접근할 수 있는 멤버의 모델 선택기에서 Auto가 기본값이 됩니다. 팀원들은 여전히 자신이 쓸 수 있는 다른 모델로 바꿀 수 있습니다.</p>

<h2 id="managing-cost">비용 관리</h2>

<p>Auto가 비용에 미치는 영향은 조직의 업무 구성과 지금 쓰고 있는 모델에 따라 달라집니다. 복잡한 일이 많은 조직은 Opus 사용량이 늘 수 있고, 단순한 일이 많은 조직은 Sonnet과 Haiku 사용량이 늘 수 있습니다. Anthropic의 테스트에서 Auto는 전체적으로 비용이 대략 비슷했지만(cost neutral), 결과는 조직마다 달랐습니다. 이전에 Sonnet이나 Haiku처럼 더 작은 모델을 기본값으로 쓰던 조직은 Auto를 켠 뒤 비용이 조금 더 드는 경향이 있었습니다.</p>

<p>조직은 모든 사람의 기본값을 더 작은 모델로 정하거나 프런티어 모델 접근을 제한하는 것 같은 다른 모델 통제 수단 대신 모델 라우터를 쓸 수 있습니다. Auto가 그런 통제 수단보다 비용이 적게 들도록 설계된 것은 아니지만, 프런티어 모델에 쓰는 비용을 가장 효과가 큰 일에 돌리는 데 도움이 됩니다.</p>

<p>라우터 사용에는 추가 요금이 없으며, 각 채팅 세션은 Auto가 고른 모델의 표준 요금으로 청구됩니다.</p>

<h2 id="measuring-impact">효과 측정</h2>

<p>관리자는 Analytics의 새 페이지에서 조직에서 Auto가 어떻게 작동하고 있는지 볼 수 있습니다. 이 페이지에는 Auto를 쓰는 멤버와 채팅 수, 그 채팅을 처리하는 모델, 그리고 Auto를 켠 뒤 사용량과 지출이 어떻게 바뀌었는지가 표시됩니다.</p>

<h2 id="managing-auto-access">Auto 접근 관리</h2>

<p>Auto는 옵트인(opt-in) 방식으로만 제공됩니다. 관리자는 조직 전체나 사용자 지정 역할(custom role)에 대해 Auto를 켤 수 있으며, 그러면 해당 팀원의 모델 선택기에서 Auto가 기본값이 됩니다.</p>

<p>Auto를 켜면 통합 Claude 환경에서 Haiku 5.5, Sonnet 5.5, Opus 5.5에 설정해 둔 모델·노력 수준 제한이 모두 무시되므로, Auto가 켜진 멤버는 세 모델을 모두 쓸 수 있습니다. Fable을 포함한 다른 모델에 대한 제한은 바뀌지 않습니다.</p>

<p>Efficient 모드를 쓰는 멤버는 Auto에 접근할 수 없습니다. 또한 제로 데이터 보존(zero data retention), HIPAA 대응 구성(HIPAA-ready configuration), 고객 관리 암호화 키(customer-managed encryption keys)를 쓰는 조직 등 일부 조직에서는 아직 Auto를 사용할 수 없습니다.</p>

<h2 id="getting-started">시작하기</h2>

<p>조직에서 Auto를 켜는 방법은 <a href="https://support.claude.com/en/articles/18415222-model-router-in-unified-claude-beta">고객 센터(Help Center)</a>에서 확인하세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
