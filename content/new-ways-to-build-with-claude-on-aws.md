---
slug: "new-ways-to-build-with-claude-on-aws"
title: "AWS에서 Claude로 만드는 새로운 방법"
nav: "AWS에서 Claude로 만드는 새로운 방법 · re:Invent 발표 2가지, Claude Managed Agents for Amazon Bedrock(퍼블릭 프리뷰, AWS가 운영·IAM·CloudTrail, 레거시 이전·감사 전 통제 테스트·제품 내장 에이전트), Claude via AWS AI Factories(첫 온프레미스, 고객 데이터 센터에서 추론·Opus·Sonnet·Haiku, Fable은 지역별), AWS용 EFS(자체 S3 버킷·ZDR 호환, Managed Agents 세션 미적용), Bedrock·Platform on AWS·Marketplace Enterprise·Desktop on Bedrock 비교"
main: "Claude blog"
cat: "Enterprise"
date: "2026-12-02"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .lede { color:#333; font-size: 1.05rem; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }"
has_markdown: false
markdown_length: 0
html_length: 4972
---

<!-- rendered HTML -->
<header>
  <h1>AWS에서 Claude로 만드는 새로운 방법</h1>
  <p class="lede">Claude Managed Agents for Amazon Bedrock과 Claude via AWS AI Factories로, 고객은 에이전트를 만드는 방식과 Claude를 배포할 위치를 더 폭넓게 고를 수 있습니다.</p>
  <div class="meta">
    2026년 12월 2일
    · 카테고리: <a href="https://claude.com/resources/enterprise-announcements">Enterprise</a>
    · 제품: Claude Managed Agents
    · 읽는 시간 6분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws">New ways to build with Claude on AWS</a>
      (한글 번역본)</span>
  </div>
</header>

<figure class="hero"><img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/new-ways-to-build-with-claude-on-aws/hero.svg" alt="AWS에서 Claude로 만들기 일러스트레이션"></figure>

<div class="toc">
  <ol>
    <li><a href="#new-claude-managed-agents-for-amazon-bedrock">신규: Claude Managed Agents for Amazon Bedrock</a></li>
    <li><a href="#new-claude-via-aws-ai-factories">신규: Claude via AWS AI Factories</a></li>
    <li><a href="#enterprise-frontier-safeguards-for-aws-customers">AWS 고객을 위한 Enterprise Frontier Safeguards</a></li>
    <li><a href="#other-ways-to-build-with-claude-and-aws">Claude와 AWS로 만드는 그 밖의 방법</a></li>
  </ol>
</div>

<p>이번 주 re:Invent에서 AWS에서 Claude로 만드는 새로운 방법 두 가지를 발표합니다. 바로 Claude Managed Agents for Amazon Bedrock과 Claude via AWS AI Factories입니다.</p>

<p><a href="https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock">Claude Managed Agents for Amazon Bedrock</a>을 사용하면 팀이 한 번에 몇 시간씩 일할 수 있는 에이전트를 만들고 실행할 수 있으며, 서비스 운영과 데이터 처리는 AWS가 맡습니다.</p>

<p><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Claude via AWS AI Factories</a>는 AWS가 배포하고 운영하는 인프라 위에서, Claude 모델을 고객 자신의 데이터 센터로 가져옵니다.</p>

<h2 id="new-claude-managed-agents-for-amazon-bedrock">신규: Claude Managed Agents for Amazon Bedrock</h2>

<p>에이전트를 몇 시간씩 실행하려면 보통 에이전트를 돌릴 환경과 진행 상황을 저장할 방법을 직접 만들어야 합니다. 이제 퍼블릭 프리뷰로 제공되는 Claude Managed Agents for Amazon Bedrock에서는 이 두 가지를 모두 처리하는 서비스를 AWS가 운영합니다. 팀은 에이전트 접근을 관리하는 IAM, 활동을 기록하는 CloudTrail 등 이미 쓰고 있는 AWS 거버넌스 통제 아래에서 Claude Managed Agents로 에이전트를 만들 수 있습니다.</p>

<p>Claude Managed Agents는 여러 시스템에 걸친, 오래 걸리는 복잡한 작업에 잘 맞습니다. 예를 들어 제조업체는 수십 년 된 시스템을 현대적인 언어로 옮기는 에이전트를 만들고, 엔지니어는 그 변경 사항을 검토할 수 있습니다. 금융 서비스 기업은 감사에 앞서 통제(control)를 테스트하고 고쳐야 할 점을 보고하는 데 에이전트를 쓸 수 있습니다. 소프트웨어 기업은 자사 제품에 에이전트를 넣어 고객에게 제공할 수 있습니다. 예컨대 프로젝트 관리 도구 안의 에이전트가 프로젝트의 작업과 파일을 바탕으로 캠페인 브리프 초안을 쓴 뒤 검토용으로 돌려주는 식입니다.</p>

<h2 id="new-claude-via-aws-ai-factories">신규: Claude via AWS AI Factories</h2>

<p>규제와 데이터 주권(sovereignty) 규칙 때문에 일부 조직은 가장 민감한 데이터를 자체 데이터 센터에 두어야 하는데, 지금까지 그곳에서는 Claude를 쓸 수 없었습니다. Claude via AWS AI Factories로 AWS와 Anthropic은 처음으로 Claude 모델을 온프레미스(on premises)로 제공합니다.</p>

<p>고객은 Claude Opus, Claude Sonnet, Claude Haiku 모델을 사용할 수 있습니다. Claude Fable 이용 가능 여부는 지역에 따라 다릅니다. AWS AI Factories에서는 추론이 전적으로 고객 자신의 데이터 센터에서 실행되므로, 프롬프트와 출력은 기본적으로 온프레미스에 머뭅니다.</p>

<p>예를 들어 계좌 기록을 자체 데이터 센터에 보관하도록 규제하는 나라에서 영업하는 은행이라면, 수백만 건의 거래에 걸친 민감한 금융 활동을 서로 연관 지어 살펴야 하는 사기 방지나 자금 세탁 방지 조사 같은 핵심 업무에 Claude를 활용할 수 있습니다.</p>

<h2 id="enterprise-frontier-safeguards-for-aws-customers">AWS 고객을 위한 Enterprise Frontier Safeguards</h2>

<p>고객이 AWS에서 Claude로 무엇을 어떻게 만들지 정할 때, 금융 서비스나 헬스케어처럼 규제가 많은 산업의 상당수는 데이터를 어디에 저장하고 누가 접근하는지에 대한 통제권을 내려놓지 않으면서도 AI 오용을 막아야 합니다. 100곳이 넘는 고객, 그리고 AWS를 비롯한 클라우드 파트너와 함께 개발한 <a href="https://www.anthropic.com/news/enterprise-frontier-safeguards">Enterprise Frontier Safeguards</a>(EFS)는 제로 데이터 보존(zero data retention, ZDR)과 호환되면서도 정교한 오용을 최첨단 수준으로 탐지합니다. EFS에서는 자동화된 안전 모니터링이 고객이 통제하는 인프라에 직접 저장된 데이터를 분석합니다.</p>

<p>EFS는 자격을 갖춘 고객을 대상으로 공개 베타로 제공되며, AWS AI Factories에서도 제공될 예정입니다. Amazon Bedrock에서는 AWS가 세이프가드를 운영합니다. 고객이 자체 Amazon S3 버킷을 연결하면 프롬프트와 응답은 AWS 경계 안, 고객이 통제하는 스토리지에 머물고, 탐지 결과(findings)는 고객 자신의 팀으로 전달됩니다. Anthropic도 AWS도 고객의 데이터를 보관하지 않습니다. 현재 EFS는 Claude Managed Agents 세션에는 적용되지 않습니다.</p>

<h2 id="other-ways-to-build-with-claude-and-aws">Claude와 AWS로 만드는 그 밖의 방법</h2>

<p>많은 기업은 누가 Claude와 함께 일할지를 기준으로 선택합니다. 제품을 만드는 개발자인지, 일상 업무를 하는 직원인지에 따라서입니다. 또 서비스를 AWS가 운영하기를 원하는지, Anthropic이 운영하기를 원하는지도 고려합니다. 고객은 필요가 바뀌면 여러 옵션을 조합해 쓸 수 있습니다.</p>

<ul>
  <li><strong>Claude on Amazon Bedrock</strong>: 개발자가 AWS 자체 서비스를 통해 Claude 모델로 무언가를 만듭니다. AWS를 데이터 처리자(data processor)로 두고 싶거나 추론을 지원되는 지역 안에서 실행하고 싶은 고객에게 적합하며, AWS GovCloud(US)의 일부 모델도 포함됩니다.</li>
  <li><strong>Claude Platform on AWS</strong>: 개발자가 Anthropic이 운영하는 Claude Platform 전체를 사용할 수 있습니다. 새 기능과 베타는 보통 네이티브 Claude Platform과 같은 날 제공됩니다.</li>
  <li><strong>AWS Marketplace의 Claude Enterprise</strong>: 기업은 엔터프라이즈 관리자 통제와 함께 Chat, Claude Cowork, Claude Code를 하나의 시트(seat)로 직원에게 제공할 수 있습니다.</li>
  <li><strong>Claude Desktop on Amazon Bedrock</strong>: 직원은 Chat, Claude Cowork, Claude Code를 포함한 Claude 데스크톱 앱에서 일하고, 요청은 회사 자체 AWS 계정의 Amazon Bedrock을 통해 실행됩니다.</li>
</ul>

<p>시작하려면 AWS 또는 Anthropic 어카운트 팀에 문의하세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
