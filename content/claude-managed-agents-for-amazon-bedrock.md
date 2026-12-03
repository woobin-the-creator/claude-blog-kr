---
slug: "claude-managed-agents-for-amazon-bedrock"
title: "Claude Managed Agents for Amazon Bedrock, 퍼블릭 프리뷰로 제공"
nav: "Claude Managed Agents for Amazon Bedrock 퍼블릭 프리뷰 · AWS가 운영(프롬프트·메모리·세션 기록은 AWS 안, 도구·실행 환경은 내 AWS 계정), IAM·CloudTrail·저장 암호화, AgentCore Runtime 세션별 컨테이너·S3 마운트·AgentCore Gateway로 MCP, 레거시 현대화·보안·연구·감사 활용, NRI·Ripple·KnowBe4·Above Security(모델 비용 41%↓), Bedrock vs Claude Platform on AWS vs 네이티브·셀프 호스팅, 추가 요금 없음"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-02"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }"
has_markdown: false
markdown_length: 0
html_length: 6668
---

<!-- rendered HTML -->
<header>
  <h1>Claude Managed Agents for Amazon Bedrock, 퍼블릭 프리뷰로 제공</h1>
  <p>Bedrock에서 이미 쓰고 있는 AWS 거버넌스 통제 아래에서 Claude로 에이전트를 만들고 배포하세요.</p>
  <div class="meta">
    2026년 12월 2일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Managed Agents
    · 읽는 시간 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock">Claude Managed Agents for Amazon Bedrock is now available in public preview</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#building-agents-with-claude-on-amazon-bedrock">Amazon Bedrock에서 Claude로 에이전트 만들기</a></li>
    <li><a href="#ways-to-use-claude-managed-agents-for-amazon-bedrock">Claude Managed Agents for Amazon Bedrock 활용 방법</a></li>
    <li><a href="#choosing-the-right-deployment-option-for-your-business">비즈니스에 맞는 배포 옵션 고르기</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<p>Claude Managed Agents for Amazon Bedrock이 이제 퍼블릭 프리뷰(public preview)로 제공됩니다. Bedrock 고객은 인프라와 데이터 처리를 AWS가 관리하는 환경에서 자율 에이전트를 만들 수 있습니다.</p>

<p>이번 출시로 AWS 고객은 <a href="https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws">Claude Platform on AWS</a>와 함께, Claude Managed Agents로 개발할 수 있는 또 하나의 방법을 갖게 됩니다.</p>

<h2 id="building-agents-with-claude-on-amazon-bedrock">Amazon Bedrock에서 Claude로 에이전트 만들기</h2>

<p><a href="https://claude.com/resources/articles/claude-managed-agents">Claude Managed Agents</a>는 에이전트를 대규모로 만들고 배포하기 위한 조합형(composable) API 모음으로, 오래 실행되는 에이전트를 프로덕션에 올리는 데 필요한 하네스(harness), 보안 통제, 인프라를 갖추고 있습니다. 하네스가 Claude에 맞게 조정되어 있어 도구 호출, 컨텍스트 처리, 재시도가 모델의 동작 방식과 맞아떨어집니다. 이제 Amazon Bedrock을 쓰는 팀은 이미 사용 중인 거버넌스와 인프라 아래에서 Claude Managed Agents로 개발할 수 있습니다.</p>

<h3>Bedrock 거버넌스</h3>

<p>Claude Managed Agents for Amazon Bedrock은 AWS가 운영합니다. 프롬프트, 출력, 에이전트 메모리, 세션 기록은 AWS 안에 머물고, 에이전트가 코드를 실행할 때 쓰는 도구와 환경은 고객 자신의 AWS 계정 안에 머뭅니다. 보안·컴플라이언스 팀은 평소의 Bedrock 검토 절차와 정책으로 에이전트를 관리할 수 있습니다. 저장 데이터 암호화(encryption at rest), IAM 정책, CloudTrail이 포함되어 있습니다.</p>

<h3>AWS 인프라</h3>

<p>Claude Managed Agents for Amazon Bedrock은 팀이 오늘날 개발에 쓰는 것과 같은 AWS 기본 구성 요소(primitives)를 그대로 물려받으므로, 기존 워크플로에 에이전트를 추가할 수 있습니다.</p>

<ul>
  <li>에이전트 도구는 고객 자신의 AWS 계정에 있는 AgentCore Runtime 샌드박스에서 실행되며, 세션마다 컨테이너가 하나씩 할당됩니다.</li>
  <li>에이전트는 Amazon S3 버킷에서 마운트한 파일을 사용할 수 있고, AgentCore Gateway를 통해 MCP 도구와 내부 시스템에 접근할 수 있습니다. AgentCore Gateway는 자격 증명을 보관하고 고객이 정의한 IAM 역할을 적용합니다.</li>
</ul>

<h2 id="ways-to-use-claude-managed-agents-for-amazon-bedrock">Claude Managed Agents for Amazon Bedrock 활용 방법</h2>

<p>Claude Managed Agents는 여러 시스템에 걸친, 오래 실행되는 복잡한 작업에 이상적입니다.</p>

<p>개발자는 다음과 같은 에이전트를 만들 수 있습니다.</p>

<ul>
  <li>코드베이스를 새 언어로 다시 작성하고, 로직을 리팩터링하거나 낡은 API를 교체해 레거시 시스템을 현대화합니다.</li>
  <li>인시던트를 관리하고, 취약점을 패치하고, 탐지 규칙을 작성해 위협으로부터 보호합니다.</li>
  <li>실험을 실행하고, 결과를 분석하고, 목표에 도달할 때까지 반복해 연구 속도를 높입니다.</li>
  <li>감사를 진행할 때 증거를 수집하고, 통제를 테스트하고, 고쳐야 할 사항을 보고합니다.</li>
</ul>

<p>Claude Managed Agents for Amazon Bedrock은 어떤 산업에서든 쓸 수 있지만, 특히 공공 부문 팀은 이미 운영 중인 AWS 보안 통제 아래에서 직원 검토용 복지 수급 사례 준비, 문서 처리, IT 현대화 같은 작업에 에이전트를 투입하는 데 효과적이라는 것을 알게 될 것입니다.</p>

<p>얼리 액세스 고객으로는 Above Security, Ripple, Nomura Research Institute(NRI), KnowBe4가 있으며, 이들은 승인 단계가 포함된 작업을 비롯해 복잡하고 오래 실행되는 작업을 위한 에이전트를 만들고 테스트해 왔습니다.</p>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-managed-agents-for-amazon-bedrock/nri.svg" alt="NRI">
  <blockquote><p>“Claude Managed Agents for Amazon Bedrock 덕분에 IAM 역할, VPC 엔드포인트, 엔드포인트 정책처럼 이미 의존하고 있는 AWS 통제 안에서 고급 에이전트 플랫폼을 운영할 수 있습니다. 평가에서 에이전트는 인터넷 접속이 없는 폐쇄형 VPC에서 실행되었고, 사람의 승인이 필요한 비동기 업무 워크플로는 밤새 대기한 뒤에도 올바르게 재개되었습니다. 데이터 위치와 추론 실행 위치가 모두 중요한 산업에서는 이 서비스가 큰 영향을 미칠 것으로 기대합니다.”</p></blockquote>
  <p class="who">Yuki Kitamura, AI Solution Promotion Department 본부장(General Manager)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-managed-agents-for-amazon-bedrock/ripple.svg" alt="Ripple">
  <blockquote><p>“Ripple은 보안과 승인에 대한 통제를 유지하면서 소프트웨어 개발 속도를 높이기 위해 AI 에이전트를 엔지니어링 워크플로에 통합하고 있습니다. Claude Managed Agents for Amazon Bedrock으로 초기 테스트에서 시작해 예약된 릴리스 에이전트와 배포 후 리뷰 에이전트를 실행하기까지 며칠밖에 걸리지 않았습니다.”</p></blockquote>
  <p class="who">Zach Taylor, Senior Staff Engineer</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-managed-agents-for-amazon-bedrock/knowbe4.svg" alt="KnowBe4">
  <blockquote><p>“KnowBe4가 파는 것은 보안이므로, 우리 에이전트도 같은 기준을 충족해야 합니다. Claude Managed Agents for Amazon Bedrock에서는 Amazon Bedrock이 에이전트 루프를 운영하고 에이전트의 도구는 우리 자신의 AWS 계정 안에 머물며, 이 모든 것이 이미 쓰고 있는 IAM, VPC, 감사 통제와 함께 작동합니다. 초기 테스트에서 오케스트레이션을 직접 만들지 않고도 우리 소프트웨어 팩토리가 측정 가능한 수준으로 개선되었습니다.”</p></blockquote>
  <p class="who">Brandon Vicinus, Senior Director of Enablement Engineering</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-managed-agents-for-amazon-bedrock/above-security.svg" alt="Above Security">
  <blockquote><p>“가장 까다로운 에이전트 중 하나인 Discovery를 며칠 만에 Claude Managed Agents for Amazon Bedrock으로 옮겼습니다. 이미 AWS에 만들어 둔 도구를 모두 그대로 유지할 수 있었고, 모델 비용은 41% 낮추면서 정확도는 그대로 맞췄으며, 모든 세션이 AWS CloudTrail에 기록을 남깁니다.”</p></blockquote>
  <p class="who">Amir Boldo, CPTO, Above Security</p>
</div>

<h2 id="choosing-the-right-deployment-option-for-your-business">비즈니스에 맞는 배포 옵션 고르기</h2>

<p>AWS 고객은 Claude Managed Agents를 두 가지 방식으로 실행할 수 있습니다. 차이는 누가 서비스를 운영하고 데이터를 처리하느냐입니다.</p>

<p><strong>Claude Managed Agents for Amazon Bedrock</strong>은 AWS를 데이터 처리자(data processor)로 두어야 하거나, 추론을 지원되는 지역(geography) 안에서 실행하고 싶은 기업에 적합합니다. 서비스는 AWS가 운영합니다.</p>

<p><strong>Claude Platform on AWS의 Claude Managed Agents</strong>는 새 기능이 보통 출시 당일에 제공되는 Claude Platform 전체를 원하는 팀에 적합합니다. 서비스 운영과 데이터 처리는 Anthropic이 맡습니다. 접근과 청구는 고객의 AWS 계정을 통해 이루어지며, 사용량은 AWS 약정(commitments)에 포함됩니다.</p>

<p><strong>Claude Managed Agents는 네이티브 Claude Platform에서도 제공되며</strong>, 이 경우 인프라는 Anthropic이 운영합니다. 또한 비공개 베타(private beta)인 셀프 호스팅 Claude Managed Agents로 고객 자신의 환경에서 에이전트를 실행할 수도 있습니다.</p>

<h2 id="getting-started">시작하기</h2>

<p>Claude Managed Agents 자체에는 추가 요금이 없습니다. 에이전트의 사용량을 포함한 Claude 모델 사용에는 기존 Amazon Bedrock 요금을, 에이전트가 쓰는 AWS 리소스에는 기존 요금을 지불하며, 모두 고객의 AWS 계정으로 청구됩니다.</p>

<p>자세히 알아보고 첫 에이전트를 배포하려면 <a href="https://platform.claude.com/docs/en/managed-agents/amazon-bedrock">Claude Managed Agents 문서</a> 또는 <a href="https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html">Amazon Bedrock 문서</a>를 읽어 보세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
