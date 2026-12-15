---
slug: "introducing-reseller-program"
title: "Claude 파트너 네트워크 리셀러 프로그램을 소개합니다"
nav: "Claude 파트너 네트워크 리셀러 프로그램 · 일본·한국 먼저 출시, 초기 파트너 9곳(일본 Classmethod·KDDI iret·NEC·NRI·Serverworks, 한국 삼성SDS·LG CNS·메가존클라우드·SK AX), 리셀러=판매·상업 관계 보유 vs 서비스 파트너=배포·구축, 현지 언어·통화·기존 계약으로 구매, 일본 Claude 기업 고객 2025년 10월 이후 10배, LG CNS 20년 된 건설사 PM 시스템 7개월 재구축, Partner Academy 인증·Anthropic 지원 기술 지원·계약 1건·인보이스 1장·Amazon Bedrock 재판매(약정 클라우드 지출 활용), 직접·Bedrock·Google Cloud·Microsoft Foundry 구매도 유지, 파트너 9곳 인용, 파트너 지원 1억 달러"
main: "Claude blog"
cat: "Enterprise"
date: "2026-12-14"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 7684
---

<!-- rendered HTML -->
<header>
  <h1>Claude 파트너 네트워크 리셀러 프로그램을 소개합니다</h1>
  <p>Anthropic의 전용 리셀러 프로그램(reseller program)은 기업이 공인 파트너와 현지 언어·통화로 함께 일할 수 있도록 돕습니다.</p>
  <div class="meta">
    2026년 12월 14일
    · 카테고리: <a href="https://claude.com/resources/enterprise-announcements">Enterprise</a>
    · 읽는 시간: 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/introducing-reseller-program">Introducing the reseller program for the Claude Partner Network</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#what-this-means-for-partners-and-businesses">파트너와 기업에 주는 의미</a></li>
    <li><a href="#partner-testimonials">파트너들의 말</a></li>
    <li><a href="#what-s-next">앞으로의 계획</a></li>
  </ol>
</div>

<p>기업들은 오래전부터 믿을 수 있는 현지 파트너의 도움을 받아 새로운 기술을 도입해 왔습니다. 더 많은 기업이 AI를 프로덕션(production)에 투입하면서, 깊은 기술 전문성을 갖추고 든든한 지원을 받는 파트너가 필요해졌습니다.</p>

<p>오늘 Anthropic은 <a href="http://claude.com/partners">Claude 파트너 네트워크(Claude Partner Network)</a>의 리셀러 프로그램을 발표합니다. 첫 출시 국가는 일본과 한국이며, 초기 파트너는 9곳입니다. 일본에서는 Classmethod, KDDI iret, NEC Corporation, Nomura Research Institute, Serverworks가, 한국에서는 삼성SDS(Samsung SDS), LG CNS, 메가존클라우드(Megazone Cloud), SK AX가 참여합니다.</p>

<p>리셀러(reseller)는 고객에게 Claude를 판매하고 상업적 관계(계약·거래)를 직접 맡습니다. 서비스 파트너(services partner)는 고객이 Claude를 배포하고 Claude로 무언가를 만들도록 돕습니다. 두 역할을 모두 하는 파트너도 많습니다. Anthropic은 전용 리셀러 프로그램을 제공해, 기업이 현지 언어와 통화로, 그리고 이미 거래하고 있는 공인 파트너와 맺은 기존 계약을 통해 파트너와 일할 수 있도록 돕겠습니다.</p>

<p>일본에서만 해도 Claude를 쓰는 기업 수가 2025년 10월 이후 10배로 늘었고, 일본과 한국의 파트너들은 가장 정교한 Claude 배포 사례 몇 가지를 만들어 냈습니다. 예를 들어 출시 <a href="https://claude.com/customers/lg-cns">파트너</a> 중 한 곳은 한 건설사의 20년 된 프로젝트 관리 시스템을 7개월 만에 새로 구축했습니다.</p>

<blockquote>
  <p>“일본 기업들은 오랫동안 신뢰하는 현지 파트너와 함께 성장해 왔습니다. 이번 리셀러 프로그램으로 파트너들은 고객이 이미 맺고 있는 계약을 통해, 고객의 언어와 통화로 Claude를 제공할 수 있습니다. 파트너들과 함께 더 많은 일본 조직이 Claude를 안전하게 업무에 활용하도록 돕기를 기대합니다.”</p>
  <p>— Hidetoshi Tojo, Anthropic 집행임원(Executive Officer)·일본 총괄(Head of Japan)</p>
</blockquote>

<blockquote>
  <p>“한국 기업들은 AI를 시험하는 단계에서 사업 전반에 실제로 투입하는 단계로 빠르게 넘어가고 있습니다. 리셀러 파트너들은 자기 산업과 고객을 잘 압니다. 이 프로그램은 그들에게 교육과 지원을 제공해, 더 많은 한국 조직이 자신 있게 Claude를 도입하도록 돕습니다.”</p>
  <p>— KiYoung Choi, Anthropic 한국 대표(Representative Director of Korea)</p>
</blockquote>

<h2 id="what-this-means-for-partners-and-businesses">파트너와 기업에 주는 의미</h2>

<p>새 리셀러 프로그램은 Claude 파트너 네트워크의 전담 지원과 교육을 통해 현지 파트너가 더 빠르게 성장하도록 돕습니다. 기업은 Anthropic이 교육하고 인증하며 지원하는 파트너를 찾아 함께 일할 수 있습니다.</p>

<ul>
  <li><strong>인증(Certification)</strong>: 파트너의 직원들은 <a href="https://anthropic.skilljar.com/claude-certified-architect-foundations-access-request">Anthropic Partner Academy</a>에서 Claude에 대한 실질적인 전문성을 쌓고 인증을 받을 수 있습니다. 인증은 고객에게 그 파트너가 Claude를 자기 회사에 맞게 제대로 활용하게 해 줄 수 있다는 확신을 줍니다.</li>
  <li><strong>체계적인 지원(Structured support)</strong>: 파트너가 고객에게 기술 지원을 제공하고, Anthropic이 이를 뒷받침합니다.</li>
  <li><strong>간단한 청구(Simple invoicing)</strong>: 파트너는 계약 하나, 인보이스(invoice) 하나로 현지 통화로 고객에게 Claude를 직접 판매합니다.</li>
  <li><strong>통합 아키텍처(Unified architecture)</strong>: 파트너는 Amazon Bedrock 기반의 Claude를 재판매할 수 있습니다. 자신에게 가장 잘 맞는 아키텍처로 구축할 수 있고, 고객은 이미 약정한 클라우드 지출(committed cloud spend)을 활용할 수 있습니다.</li>
</ul>

<p>Claude 파트너 네트워크를 확장하면 기업과 파트너 모두에게 선택지가 넓어집니다. 기업은 지금처럼 Anthropic에서 직접, 또는 Amazon Bedrock, Google Cloud, Microsoft Foundry를 통해 Claude를 구매할 수도 있습니다. 파트너에게 재판매는 고객을 지원하는 또 하나의 방법이 됩니다.</p>

<h2 id="partner-testimonials" style="font-size:1.15rem">파트너들의 말</h2>
<p style="color:var(--muted);font-size:0.9rem">원문에서는 아래 9개 파트너의 인용문이 슬라이드(캐러셀)로 표시됩니다. 여기서는 원문 슬라이드 순서대로 나열했습니다.</p>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/classmethod.png" alt="Classmethod">
  <blockquote><p>“Claude 인증을 받은 직원이 500명이 넘고, 우리 스스로도 매일 업무에 Claude를 씁니다. 더 많은 일본 기업이 Claude를 안전하게 도입하고 실제 성과를 거두도록 돕기를 기대합니다.”</p></blockquote>
  <p class="who">Satoshi Yokota, CEO</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/kddi.svg" alt="KDDI">
  <blockquote><p>“멀티클라우드 AI 전문성과 사내에서 직접 Claude를 도입하며 검증한 인사이트를 결합해, 고객이 AI 주도 개발과 AI 에이전트로 사내에서 Claude를 확대해 나갈 수 있도록 힘을 실어 드리겠습니다.”</p></blockquote>
  <p class="who">Shugo Takagi, 대표이사 사장(President and Representative Director)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/nec.svg" alt="NEC">
  <blockquote><p>“NEC는 Anthropic과 함께 일본 기업과 공공 부문 고객이 Claude로 AI를 프로덕션에 투입하도록 돕고 있습니다. 우리는 시스템 통합(SI)·보안 전문성에, 스스로 첫 번째 고객이 되는 ‘Client Zero’ 실천의 일환으로 전사에서 Claude를 쓰며 얻은 교훈을 결합합니다.”</p></blockquote>
  <p class="who">Toshifumi Yoshizaki, Corporate Senior Executive Vice President 겸 COO(집행임원)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/nri.svg" alt="NRI">
  <blockquote><p>“2023년부터 Claude의 안전성과 성능을 높이 평가해 온 NRI는 문서 검토 시간을 절반으로 줄였고, 전사적인 Claude Code 도입으로 개발 생산성을 높였으며, 많은 고객을 지원해 왔습니다. 이 프로그램을 통해 고객의 사업 확장을 가속하겠습니다.”</p></blockquote>
  <p class="who">Takahiko Inaba, 전무이사(Senior Managing Director)·AI 총괄·AX 이노베이션 센터장(Division Manager, Center for AX Innovation)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/serverworks.svg" alt="Serverworks">
  <blockquote><p>“우리는 클라우드 초창기부터 고객의 IT 인프라 현대화를 도와 왔고, AI가 그보다 더 큰 전환점을 가져오고 있다고 믿습니다. 이제 Claude 파트너 네트워크의 공인 리셀러로서 구매부터 안전한 배포, 일상적인 활용까지 고객과 함께합니다.”</p></blockquote>
  <p class="who">Ryo Ooishi, 대표이사 사장(Representative Director, President)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/megazone-cloud.svg" alt="Megazone Cloud">
  <blockquote><p>“Anthropic Claude 파트너 네트워크 리셀러 프로그램 합류는 우리가 Claude를 배포하며 쌓아 온 실전 경험과 클라우드 기술에 대한 깊은 전문성을 반영합니다. 각 고객의 환경과 요구에 맞춰 기업이 Claude를 도입하고 최대한 활용하도록 돕겠습니다.”</p></blockquote>
  <p class="who">Chul-min Kim, ISV 사업부 리더(ISV Business Unit Leader)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/samsung-sds.png" alt="Samsung SDS">
  <blockquote><p>“Claude 파트너 네트워크의 리셀러가 된 것은 Anthropic과의 협력에서 새로운 단계를 뜻합니다. Claude와 삼성SDS의 산업 전문성을 결합해 한국의 AI 도입 확대를 돕겠습니다.”</p></blockquote>
  <p class="who">Jenna Lee, 부사장(Executive Vice President)·파트너전략팀장(Head of Partner Strategy Team)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/lg-cns.png" alt="LG CNS">
  <blockquote><p>“Claude 파트너 네트워크 리셀러 프로그램 합류로 LG CNS는 고객의 AI 전환(AI transformation)을 더 탄탄하게 지원하게 됩니다. 에이전틱 AI(agentic AI)와 에이전틱 코딩(agentic coding)에 초점을 맞춰, 여러 산업과 기업의 고객에게 계속 Claude를 제공하겠습니다.”</p></blockquote>
  <p class="who">Taehoon Kim, 부사장(Executive Vice President)·AI클라우드사업부장(Head of AI Cloud Business Division)</p>
</div>

<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/introducing-reseller-program/sk-ax.svg" alt="SK AX">
  <blockquote><p>“AI의 진짜 가치는 적합한 AI를 적합한 비즈니스 요구에 맞추는 데서 나옵니다. 우리는 Anthropic과 함께 고객이 Claude를 효과적으로 쓰도록 돕고, 고객의 AI 환경을 처음부터 끝까지(end-to-end) 지원합니다.”</p></blockquote>
  <p class="who">Gunil Son, 최고고객책임자(Chief Client Officer)</p>
</div>

<h2 id="what-s-next">앞으로의 계획</h2>

<p>앞으로 몇 달 동안 리셀러 프로그램에 더 많은 파트너와 국가를 추가할 예정입니다.</p>

<p>Anthropic은 어떤 파트너든 Claude 사업(Claude practice)을 일굴 수 있도록, 그리고 고객이 Claude를 업무에 들여올 자격 있는 파트너를 찾을 수 있도록 Claude 파트너 네트워크를 만들었습니다.</p>

<p>Anthropic은 파트너 교육, 전담 기술 지원, 공동 마케팅을 지원하기 위해 1억 달러를 투입하기로 약속했습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
