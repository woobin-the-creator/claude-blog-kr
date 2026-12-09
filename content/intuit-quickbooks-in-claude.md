---
slug: "intuit-quickbooks-in-claude"
title: "QuickBooks 재무 플랫폼을 Claude 안으로"
nav: "QuickBooks in Claude·Intuit Accountant Suite 플러그인 · Intuit 협력, 거래 분류·계정 대사·청구서·연체 인보이스 독촉 초안, 저장 전 검토·승인, 총계정원장 읽기·쓰기(AI 파트너로 처음), 계정 설정(신규 62% 첫 주 은행 연결)·밀린 장부·규칙 학습·손익/현금 흐름, Accountant Suite는 회계사가 전 고객 관리(미국 베타), 변경마다 추적 ID, 8.5만+ 기업·재사용 80%·대사 12만+건, 미국 모든 Claude 플랜·Marketplace 설치"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-08"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 6371
---

<!-- rendered HTML -->
<header>
  <h1>QuickBooks 재무 플랫폼을 Claude 안으로</h1>
  <p><em>Intuit</em>의 QuickBooks 플러그인과 Accountant Suite 플러그인으로 사업자와 회계사가 Claude 안에서 장부를 관리하고, 변경 사항이 저장되기 전에 검토할 수 있습니다.</p>
  <div class="meta">
    2026년 12월 8일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude
    · 읽는 시간 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/intuit-quickbooks-in-claude">Bringing QuickBooks Financial Platform into Claude</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#what-you-can-do-with-quickbooks-in-claude">Claude 안의 QuickBooks로 할 수 있는 일</a></li>
    <li><a href="#you-stay-in-control-of-your-books-and-your-data">장부와 데이터의 통제권은 계속 여러분에게</a></li>
    <li><a href="#how-businesses-use-quickbooks-in-claude">기업들이 Claude 안의 QuickBooks를 쓰는 방식</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<p>오늘 Intuit과 협력해 소상공인과 그들을 돕는 회계사를 위해 만든 <a href="https://claude.ai/plugins/id/0be2c5a5-bebd-4f0d-b854-4637f5d25f16%40anthropic-plugin-directory">QuickBooks in Claude</a> 플러그인과 <a href="https://claude.ai/plugins/id/6e25549e-5a3e-491e-88c5-2ea0e502a4b1%40anthropic-plugin-directory">Intuit Accountant Suite</a> 플러그인을 출시합니다. QuickBooks 플러그인을 쓰면 사업자는 Claude에게 거래 분류, 계정 대사(reconciliation), 청구서(bill) 관리, 연체된 인보이스에 대한 독촉 메일 초안 작성을 맡기고, 변경 사항이 저장되기 전에 검토하고 승인할 수 있습니다. Intuit Accountant Suite 플러그인(베타)을 쓰면 회계사는 모든 고객의 장부를 한곳에서 관리하고 자기 회사의 실무 기준을 적용할 수 있습니다.</p>

<figure>
  <video controls muted playsinline loop autoplay preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/quickbooks-demo.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/quickbooks-demo-poster.jpg" aria-label="Claude에서 QuickBooks 플러그인을 추가하고 사용하는 과정을 보여 주는 데모 영상"></video>
</figure>

<p>기존 QuickBooks 커넥터(connector)는 보고서, 인보이스 발행, 급여 조회를 다룹니다. 새 플러그인은 여기에 더해 사업 거래의 원장 기록인 총계정원장(general ledger)에 대한 읽기·쓰기 권한을 제공합니다. Intuit이 고객이 AI 파트너를 통해 총계정원장에서 직접 작업할 수 있게 한 것은 이번이 처음입니다. QuickBooks in Claude 플러그인으로 수행한 작업은 QuickBooks에 기록되므로 모든 것이 한곳에 남습니다.</p>

<h2 id="what-you-can-do-with-quickbooks-in-claude">Claude 안의 QuickBooks로 할 수 있는 일</h2>

<p><strong>계정을 설정하세요.</strong> QuickBooks가 처음이라면 플러그인이 몇 분 만에 계정을 만드는 과정을 안내해 줍니다. 그다음 은행 계좌와 카드를 연결하고, Shopify, PayPal, Stripe, Square 같은 시스템에서 매출을 가져오도록 도와줍니다. Claude에서 시작한 QuickBooks 신규 고객 중 62%가 첫 주에 은행 계좌를 연결합니다.</p>

<p><strong>밀린 장부를 따라잡으세요.</strong> 몇 달치가 밀려 있다면 Claude에게 QuickBooks in Claude 플러그인으로 은행 피드를 훑어 밀린 거래를 분류하고, 거래를 인보이스·청구서와 맞추고, 계정을 은행 명세서와 대사하도록 요청할 수 있습니다.</p>

<p><strong>사업 방식을 가르치세요.</strong> 어떤 거래처가 늘 같은 카테고리로 들어간다면 Claude에게 그것을 규칙으로 기억하라고 말하세요. 각 규칙은 사용되기 전에 여러분이 승인합니다.</p>

<p><strong>돈을 받으세요.</strong> 누가 인보이스 대금을 늦게 내고 있는지 물으면 독촉 메일 초안을 써 줍니다. 급여와 청구서를 감당할 현금이 충분한지도 확인할 수 있습니다.</p>

<p><strong>사업 현황을 파악하세요.</strong> 손익(profit and loss)이나 현금 흐름(cash flow)을 요청한 다음, 이상해 보이는 부분을 파고드세요. "이번 달 비용이 왜 늘었지?"는 시작하기 좋은 질문입니다.</p>

<p><strong>고객의 장부를 관리하세요.</strong> Intuit Accountant Suite 플러그인을 쓰면 회계사는 자기 회사의 기준을 적용해 모든 고객을 한곳에서 관리할 수 있습니다. Claude는 거래 분류나 명세서 대사 같은 반복 업무를 돕고, 회계사는 변경 사항이 저장되기 전에 승인합니다. 이 플러그인은 오늘부터 미국에서 베타로 제공됩니다.</p>

<h2 id="you-stay-in-control-of-your-books-and-your-data">장부와 데이터의 통제권은 계속 여러분에게</h2>

<p>일은 Claude가 하고, 변경 사항은 저장되기 전에 여러분이 검토하고 승인합니다. 추적 가능한 ID가 각 변경을 그 배경이 된 대화와 연결해 주므로, Claude가 무엇을 제안했고 여러분이 무엇을 승인했는지 확인할 수 있습니다. 장부는 QuickBooks에 그대로 남습니다. Claude와 무엇을 공유할지는 여러분이 정하고, 언제든 플러그인 연결을 끊을 수 있습니다.</p>

<h2 id="how-businesses-use-quickbooks-in-claude">기업들이 Claude 안의 QuickBooks를 쓰는 방식</h2>

<p>자연 유입만으로 85,000곳이 넘는 기업이 QuickBooks in Claude를 사용했고, 그중 80%가 재사용자입니다. 많은 곳이 이를 사업 재무 관리에 쓰고 있으며, 고객들이 완료한 대사(reconciliation)는 120,000건이 넘습니다. 대사는 장부를 은행 거래 내역과 맞추는 월간 작업으로, 정확성이 생명입니다.</p>

<div class="cust">
  <img class="sq" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/fierce-cheer.png" alt="Fierce Cheer">
  <blockquote><p>“Claude에게 QuickBooks를 어떻게 시작하는지 물었더니 바로 설정을 마칠 수 있었어요. 몇 주는 걸릴 줄 알았던 장부 이전을 이틀 만에 끝냈고, 제 부기 담당자가 모든 게 정확하고 아주 훌륭하다는 걸 확인해 줬습니다.”</p></blockquote>
  <p class="who">Ashley Springer, Fierce Cheer 대표</p>
</div>
<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/privado-advisors.png" alt="Privado Advisors">
  <blockquote><p>“제 승인하에 Claude가 QuickBooks에서 데이터 입력과 거래 대사를 도와준 덕분에, 고객이 정말 가치 있게 여기는 서비스, 즉 고객의 재무를 분석하고 논의하며 계속 성장하고 발전하기 위한 다음 단계를 조언하고 함께 전략을 짜는 일에 더 많은 시간을 쓸 수 있게 됐습니다. 제가 일하는 방식이 근본적으로 바뀌었어요.”</p></blockquote>
  <p class="who">Robert Rosario, Privado Advisors 대표</p>
</div>
<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/the-watering-haul.png" alt="The Watering Haul">
  <blockquote><p>“QuickBooks in Claude를 발견했을 때 판도가 완전히 바뀌었어요. 이제는 제 사업을 더 잘 통제하고 있다고 느껴요. 장부와 재무를 직접 꾸려 갈 자신감을 줬거든요. 장부를 너무 부담스럽지 않게 곧바로 정리하는 가장 쉬운 방법입니다.”</p></blockquote>
  <p class="who">Casey Belitz, The Watering Haul 공동 대표</p>
</div>
<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/jain-and-company.png" alt="Jain &amp; Company">
  <blockquote><p>“QuickBooks in Claude로 2년치 밀린 부기를 하루 만에 끝냈습니다. 그렇지 않았다면 몇 주는 걸렸을 거예요.”</p></blockquote>
  <p class="who">Rahul Jain, Jain &amp; Company 대표</p>
</div>
<div class="cust">
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/intuit-quickbooks-in-claude/connecticut-zoo.png" alt="Connecticut Zoological Society">
  <blockquote><p>“전체적으로 플러그인 덕분에 작업이 약 두 배 빨라졌습니다. QuickBooks에서 지난 4년치 총계정원장(GL)을 뽑아 Claude가 돌려준 결과와 비교했더니 둘이 정확히 일치했어요.”</p></blockquote>
  <p class="who">Muhammad Adnan Lari, Connecticut Zoological Society 선임 회계사</p>
</div>

<h2 id="getting-started">시작하기</h2>

<p>Intuit QuickBooks in Claude는 오늘부터 미국에서 모든 Claude 플랜에 제공됩니다. <a href="https://claude.com/marketplace">Claude Marketplace</a>에서 설치한 다음, QuickBooks 계정을 연결하거나 새로 만드세요. 일부 기능은 QuickBooks 플랜에 따라 달라집니다. <a href="https://support.claude.com/en/articles/18795823">설정 가이드</a>에서 과정을 차근차근 안내합니다.</p>

<p>이렇게 물어보세요.</p>
<ul>
  <li>"11월 장부 좀 정리해 줘."</li>
  <li>"이번 달 급여를 감당할 수 있을까?"</li>
  <li>"나한테 돈 줄 게 남은 고객이 누구야?"</li>
</ul>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
