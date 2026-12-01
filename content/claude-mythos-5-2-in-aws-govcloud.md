---
slug: "claude-mythos-5-2-in-aws-govcloud"
title: "검증된 미국 공공 부문 사이버 방어 팀, 이제 AWS GovCloud에서 Claude Mythos로 숨은 취약점을 찾아 고칠 수 있습니다"
nav: "Claude Mythos 5.2 in AWS GovCloud · 검증된 미국 공공 부문 보안 팀에 Mythos 5.2·Opus 5.5·Sonnet 5.5 제공(Amazon Bedrock), Mythos 첫 GovCloud·ITAR 워크로드 첫 리전, Cyber Verification Program으로 신청(자격 제한), 익스플로잇 체인 탐지, 제한 프로그램에서 취약점 12.9만 건+, Booz Allen 분석가 1명이 12일에 저장소 138개 검토, 검증이 새 병목"
main: "Claude blog"
cat: "Product updates"
date: "2026-11-30"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }"
has_markdown: false
markdown_length: 0
html_length: 4905
---

<!-- rendered HTML -->
<header>
  <h1>검증된 미국 공공 부문 사이버 방어 팀, 이제 AWS GovCloud에서 Claude Mythos로 숨은 취약점을 찾아 고칠 수 있습니다</h1>
  <p>검증된 미국 공공 부문 보안 팀은 이제 AWS GovCloud(US)에서 Claude Mythos 5.2, Opus 5.5, Sonnet 5.5를 사이버 방어에 사용할 수 있습니다.</p>
  <div class="meta">
    2026년 11월 30일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Platform
    · 읽는 시간 5분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud">Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud by Anthropic</a>
      (한글 번역본)</span>
  </div>
</header>

<figure class="hero"><img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-mythos-5-2-in-aws-govcloud/hero.svg" alt="Claude Mythos in AWS GovCloud 일러스트레이션"></figure>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#finding-hidden-vulnerabilities-beneath-the-surface">겉으로 드러나지 않는 숨은 취약점 찾기</a></li>
    <li><a href="#what-cyber-defenders-have-found-with-mythos-models">사이버 방어 팀이 Mythos 모델로 찾아낸 것</a></li>
    <li><a href="#increasing-validation-and-remediation-capacity">검증·수정 역량 늘리기</a></li>
    <li><a href="#cyber-verification-program-now-available-in-aws-govcloud-us">이제 AWS GovCloud(US)에서도 Cyber Verification Program 이용 가능</a></li>
  </ol>
</div>

<p>검증된 미국 공공 부문 보안 팀은 이제 AWS GovCloud(US)의 Amazon Bedrock을 통해 Claude Mythos 5.2, Opus 5.5, Sonnet 5.5를 사이버 방어에 사용할 수 있습니다.</p>

<p>Anthropic의 가장 앞선 사이버 보안 모델인 Claude Mythos가 AWS GovCloud(US)에서 제공되는 것은 이번이 처음입니다. 또한 승인된 고객이 ITAR(국제 무기 거래 규정)의 적용을 받는 워크로드에 Mythos를 사용할 수 있는 첫 리전이기도 합니다.</p>

<p>계정 소유자와 관리자는 Anthropic의 <a href="https://www.anthropic.com/news/cyber-verification-program">Cyber Verification Program</a>을 통해 신청하여 보안 팀에 접근 권한을 줄 수 있습니다.</p>

<h2 id="finding-hidden-vulnerabilities-beneath-the-surface">겉으로 드러나지 않는 숨은 취약점 찾기</h2>

<p>정부 기관은 자신이 제공하는 서비스가 사이버 공격으로 중단되지 않도록 지켜야 합니다. 여기에는 급여·수당 지급, 비상 대응, 공중 보건을 뒷받침하는 핵심 서비스가 포함됩니다.</p>

<p>코드를 서비스 하나씩 따로 점검하면 심각한 취약점이 숨은 채로 남을 수 있습니다. 시스템이 서로 연결되고 함께 동작하는 방식에서 비롯되는 취약점도 여기에 포함됩니다. 하나씩 보면 사소해 보이는 여러 약점이 서로 이어져 <a href="https://www.anthropic.com/research/mythos-preview">익스플로잇 체인(exploit chain)</a>을 이루면, 공격자가 민감한 정보에 접근하거나, 시스템을 장악하거나, 핵심 서비스를 마비시킬 수 있습니다.</p>

<p>Claude는 팀이 어디가 취약한지, 무엇부터 고쳐야 하는지 알 수 있도록 돕습니다. Mythos 5.2는 이전 모델보다 더 많은 취약점을 잡아내며, 취약점을 재현하고 수정하는 능력도 더 뛰어납니다.</p>

<blockquote>
  <p>“정부 보안 팀들은 임무 수행에 필요한 통제권을 포기하지 않으면서 사이버 방어에 프런티어 AI를 쓰고 싶다고 말해 왔습니다. AWS GovCloud(US)에서 Claude Mythos 5.2를 쓸 수 있게 되면서, 검증된 방어자들은 ITAR 워크로드를 위해 구축되고 미국 시민이 운영하는 인프라 위에서 취약점을 더 빠르게 찾아 고칠 수 있습니다.” — 알렉스 마르티네스(Alex Martinez), AWS 글로벌 정부 솔루션 아키텍처 디렉터</p>
</blockquote>

<h2 id="what-cyber-defenders-have-found-with-mythos-models">사이버 방어 팀이 Mythos 모델로 찾아낸 것</h2>

<p>앞서 운영한 제한적 접근 프로그램에 참여한 조직 중 일부는 2026년 4월부터 7월 사이에 <a href="https://www.anthropic.com/news/cyber-verification-program">검증된 소프트웨어 취약점을 최소 129,000건</a> 발견했다고 보고했습니다.</p>

<p>Booz Allen도 이 프로그램에 참여했습니다. Claude Mythos Preview를 사용해 분석가 한 명이 <a href="https://claude.com/resources/articles/how-comcast-booz-allen-use-claude-mythos-to-secure-their-codebases">12일 동안 138개 저장소에 걸친 프로덕션 시스템 8개</a>를 검토했습니다. Booz Allen에 따르면, 이 정도 규모의 검토는 원래라면 더 큰 팀이 몇 달은 걸려야 했을 일입니다.</p>

<blockquote>
  <p>“적대 세력에 대한 미국의 우위를 지키려면, 정부가 사이버 모델을 사용해 빠르게 진화하는 위협에 맞서 선제적으로 방어를 강화할 수 있어야 합니다. <a href="https://www.boozallen.com/insights/cyber/cyber-weapon-index.html">우리의 연구</a>에 따르면 취약점 발견 능력은 여전히 다른 국가의 모델에 비해 미국이 확실한 우위를 지닌 분야이며, 이는 반드시 지켜야 할 중요한 차별점입니다.” — 브래드 메데어리(Brad Medairy), Booz Allen 국가 사이버 보안 부문 사장</p>
</blockquote>

<h2 id="increasing-validation-and-remediation-capacity">검증·수정 역량 늘리기</h2>

<p>Mythos는 취약점을 찾고 수정안 초안을 작성할 수 있지만, 그 발견 사항을 검증하고, 무엇이 가장 중요한지 판단하고, 각 수정을 승인하는 일에는 자기 시스템을 잘 아는 사람이 필요합니다.</p>

<p>발견 사항이 늘어날수록 그 일도 늘어납니다. 이제 검증이 <a href="https://claude.com/resources/articles/how-comcast-booz-allen-use-claude-mythos-to-secure-their-codebases">새로운 병목</a>입니다. IT 리더는 취약점 발견 속도를 높이는 만큼 검증과 수정 역량도 함께 늘릴 계획을 세워야 합니다.</p>

<h2 id="cyber-verification-program-now-available-in-aws-govcloud-us">이제 AWS GovCloud(US)에서도 Cyber Verification Program 이용 가능</h2>

<p>고급 역량이 방어자의 손에 머물도록, AWS GovCloud(US)에서 Mythos 5.2에 대한 접근은 <a href="https://www.anthropic.com/news/cyber-verification-program">Cyber Verification Program</a>(“CVP”)과 추가 자격 요건을 통해 검증된 조직으로 제한됩니다. 모든 신청자가 자격을 얻는 것은 아닙니다.</p>

<p>CVP는 Claude Opus 5.5와 Sonnet 5.5에도 적용됩니다. 이 모델들은 이미 AWS GovCloud(US)에서 정식 출시(GA)되어 있으며, CVP 검증을 받으면 사이버 안전장치(safeguard)가 조정되어 방어자가 더 많은 보안 작업을 할 수 있습니다.</p>

<p>Claude Mythos 5.2는 AWS GovCloud(US)의 Amazon Bedrock을 통해 검증된 조직에 제공됩니다.</p>

<p>Anthropic의 <a href="https://claude.com/solutions/government">정부 기관용 솔루션</a>에 대해 더 알아보거나 <a href="https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-claude-mythos-5-2-govcloud/">AWS 발표</a>를 읽어 보세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
