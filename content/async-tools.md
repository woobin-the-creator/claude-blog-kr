---
slug: "async-tools"
title: "도구를 기다리는 동안에도 에이전트가 계속 일하게 하기"
nav: "비동기 도구(async tools) 정식 출시 · Messages API GA·Claude Managed Agents(퍼블릭 베타)에서도 사용, 결과가 나중에 온다고 알리면 Claude가 다른 작업 진행(20분 테스트 스위트 도는 동안 릴리스 노트 작성), 테스트·대규모 데이터 분석·다문서 검색에 적합, 기존 도구 정의 유지·호출마다 선택, Managed Agents는 세션 생성 시 켜면 서브에이전트도 계속 작업·메시지 응답, Opus 4.8 이상, Google 관리형·Microsoft Foundry는 Messages API만"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-09"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 2898
---

<!-- rendered HTML -->
<header>
  <h1>도구를 기다리는 동안에도 에이전트가 계속 일하게 하기</h1>
  <p>비동기 도구(async tools)를 쓰면 도구가 실행되는 동안에도 Claude가 계속 일할 수 있습니다. Messages API에서 정식 출시되었고, Claude Managed Agents에서도 사용할 수 있습니다.</p>
  <div class="meta">
    2026년 12월 9일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Platform, Claude Managed Agents
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/async-tools">Keep agents working while they wait for tools</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#how-async-tools-work">비동기 도구의 작동 방식</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<p>오늘 비동기 도구(async tools)를 Messages API에서 정식 출시(GA)합니다. 비동기 도구는 퍼블릭 베타로 제공 중인 Claude Managed Agents에서도 사용할 수 있습니다. 비동기 도구를 쓰면 도구 하나를 기다리느라 나머지 작업이 멈추지 않으므로, 빌드나 테스트 실행이 끝나는 동안에도 Claude가 계속 일할 수 있습니다.</p>

<h2 id="how-async-tools-work">비동기 도구의 작동 방식</h2>

<p>비동기 도구가 없으면 Claude는 모든 도구 호출(tool call)의 결과를 기다린 뒤에야 다음으로 넘어갑니다. 비동기 도구를 쓰면 애플리케이션이 Claude에게 결과가 나중에 온다고 알려 줄 수 있어서, Claude가 다른 작업으로 넘어갈 수 있습니다. 예를 들어 Claude에게 20분 걸리는 테스트 스위트(test suite)를 실행하고, 그와 무관한 릴리스 노트를 작성하라고 요청했다고 해 봅시다. Claude는 테스트가 끝나기를 기다리는 대신, 테스트가 실행되는 동안 노트를 작성할 수 있습니다.</p>

<figure>
  <video controls muted playsinline loop autoplay preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/async-tools/async-timeline.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/async-tools/async-timeline-poster.png" aria-label="비동기 도구가 없을 때와 있을 때의 Claude를 비교하는 애니메이션 타임라인. 비동기 도구가 없으면 Claude는 프런트엔드·백엔드 테스트가 끝나기를 기다리고, 비동기 도구가 있으면 테스트가 실행되는 동안 변경 로그(changelog)와 릴리스 노트를 작성하고 실패한 테스트를 고친다."></video>
  <figcaption>비동기 도구가 없을 때(프런트엔드·백엔드 테스트가 끝나기를 기다림)와 있을 때(테스트가 실행되는 동안 변경 로그와 릴리스 노트를 작성하고 실패한 테스트를 고침)의 Claude를 비교한 애니메이션 타임라인.</figcaption>
</figure>

<p>애플리케이션은 Claude에게 테스트가 아직 실행 중이라고 알리고, Claude는 릴리스 노트 작업으로 넘어갑니다. 테스트가 끝나면 애플리케이션이 결과를 보내고, Claude는 실패한 테스트가 있으면 원인을 살펴볼 수 있습니다.</p>

<p>테스트 실행, 대규모 데이터셋 분석, 많은 문서에 걸친 검색은 비동기 도구를 쓰기 좋은 경우입니다. 단, 도구 호출이 실행되는 동안 Claude가 할 다른 일이 있어야 합니다. 기존 도구 정의(tool definition)는 그대로 둔 채, 어떤 결과를 나중에 보낼지 호출마다 정할 수 있습니다.</p>

<p>Claude Managed Agents에서는 세션을 만들 때 비동기 도구를 켜면, Claude와 그 서브에이전트(subagent)가 도구가 실행되는 동안에도 계속 일할 수 있습니다. 그 사이에 Claude가 여러분의 메시지에 응답할 수도 있습니다.</p>

<h2 id="getting-started">시작하기</h2>

<p>비동기 도구는 Claude Opus 4.8 이상 모델에서 사용할 수 있습니다. Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud(Anthropic 관리형)에서는 Messages API와 Claude Managed Agents 모두에서 비동기 도구를 쓸 수 있습니다. Claude Models on Google Cloud(Google 관리형)와 Microsoft Foundry에서는 Messages API에서만 비동기 도구를 사용할 수 있습니다.</p>

<p>에이전트에 비동기 도구를 추가하려면 <a href="https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools">문서를 읽어 보세요</a>.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
