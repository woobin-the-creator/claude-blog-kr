---
slug: "make-widgets"
title: "Claude로 나만의 휴대폰 위젯 만들기"
nav: "Claude로 휴대폰 홈 화면 위젯 만들기(베타, Pro·Max·Ultra) · iPhone·iPad·Android, 원하는 내용·모양을 말하면 Claude가 제작·수정, 예시 프롬프트 4개(회의 준비·출시 카운트다운·스토어 주문(Android, 위젯 안 질문)·피클볼 스코어보드), 위젯당 연결 앱 1개 또는 승인한 웹사이트, 앱 닫혀도 15~60분마다 갱신(7일 미접속 시 일시 중지), 생성·위젯의 Claude 요청 모두 사용량 한도 포함, Android는 스크롤·직접 입력·배경화면 맞춤, 공유 불가·건강·금융 커넥터 대부분 미지원, iOS 26.4+·Android 12+"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-14"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 4514
---

<!-- rendered HTML -->
<header>
  <h1>Claude로 나만의 휴대폰 위젯 만들기</h1>
  <p>이제 Claude에게 iPhone, iPad, Android 홈 화면(Home Screen)용 맞춤 위젯을 만들어 달라고 요청할 수 있습니다. Pro, Max, Ultra 플랜에서 베타로 제공됩니다.</p>
  <div class="meta">
    2026년 12월 14일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude apps
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/make-widgets">Make your own phone widgets with Claude</a>
      (한글 번역본)</span>
  </div>
</header>

<p>이제 휴대폰에서 빠르게 확인하고 싶은 것들, 예를 들어 다음 회의를 위한 메모나 출시 전에 남은 작업 같은 것을 위한 나만의 위젯을 만들 수 있습니다. 무엇을 보고 싶은지, 어떻게 보였으면 하는지 Claude에게 말하세요. Claude는 연결한 앱에서 세부 정보를 가져올 수 있고, 바꾸고 싶은 부분이 있으면 그냥 요청하면 됩니다. 위젯이 마음에 들면 이미 쓰고 있는 앱들 옆, 홈 화면에 추가하세요.</p>

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/Vyf_xvsn4Os?rel=0&amp;playsinline=1&amp;modestbranding=1" title="Claude로 홈 화면 위젯을 만드는 데모 (Demo of making Home Screen widgets with Claude)"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen></iframe></div>
<p class="video-title">Claude로 홈 화면 위젯을 만드는 데모</p>

<h2 id="widgets-made-with-claude">Claude로 만든 위젯</h2>
<p>몇 가지 예시와 저희가 사용한 프롬프트를 소개합니다. 같은 프롬프트로 시작해 볼 수 있지만, 여러분의 위젯은 다르게 보일 수 있습니다.</p>

<p><strong>회의 준비.</strong> 다음 회의 전에 알아야 할 내용을 확인하고, 버튼 하나로 회의에 참여하세요.</p>
<blockquote>Make me a Home Screen widget with my next meeting, what I need to know for it, and a button to join.<br>
(다음 회의, 그 회의를 위해 알아야 할 내용, 참여 버튼이 있는 홈 화면 위젯을 만들어 줘.)</blockquote>
<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/make-widgets/meeting-prep.png" alt="24:56 후에 시작하는 Budget review 회의를 보여 주는 다음 회의 위젯. Join 버튼, 메모 두 개, 장소 Cedar + 화상이 표시됨." loading="lazy">
</figure>

<p><strong>출시 카운트다운.</strong> 팀의 다음 출시까지 남은 시간을 세고, 아직 남은 할 일을 확인하세요.</p>
<blockquote>Make me a Home Screen widget that counts down to our January 14 launch and lists what’s left: QA, the pricing page, and the press kit.<br>
(1월 14일 출시까지 카운트다운하고 남은 일, 즉 QA, 가격 페이지, 보도 자료 키트를 보여 주는 홈 화면 위젯을 만들어 줘.)</blockquote>
<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/make-widgets/launch-countdown.png" alt="31일 남음과 남은 작업 세 가지를 보여 주는 출시 카운트다운 위젯" loading="lazy">
</figure>

<p><strong>스토어 주문.</strong> Android에서는 스토어 주문 목록을 스크롤하며 살펴보고, 주문에 대해 Claude에게 질문할 수 있습니다.</p>
<blockquote>Make me a Home Screen widget with the orders in my store’s spreadsheet where I can ask questions about them.<br>
(내 스토어 스프레드시트의 주문을 보여 주고, 그 주문들에 대해 질문할 수 있는 홈 화면 위젯을 만들어 줘.)</blockquote>
<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/make-widgets/store-orders.gif" alt="Android의 스토어 주문 위젯: 목록이 스크롤된 뒤, “What sold best today”라고 입력하자 위젯 안에 답이 표시됨." loading="lazy">
</figure>

<p><strong>피클볼 스코어보드.</strong> 레트로 스코어보드로 승패 기록을 관리하세요.</p>
<blockquote>Make me a Home Screen widget with a retro scoreboard to track my pickleball wins and losses.<br>
(내 피클볼 승패를 기록하는 레트로 스코어보드 홈 화면 위젯을 만들어 줘.)</blockquote>
<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/make-widgets/pickleball-scoreboard.png" alt="4승 2패를 보여 주는 피클볼 스코어보드 위젯" loading="lazy">
</figure>

<h2 id="how-widgets-work">위젯이 작동하는 방식</h2>
<p>어떤 위젯은 앱이나 다른 정보에 접근해야 하므로, Claude는 보통 먼저 권한을 요청합니다. 각 위젯은 Claude에 연결한 앱 하나, 또는 여러분이 승인한 웹사이트를 사용할 수 있습니다. 위젯은 Claude를 사용할 수도 있습니다. 예를 들어 회의를 위해 알아야 할 내용을 뽑아내는 식입니다.</p>
<p>위젯은 Claude 앱이 닫혀 있어도 계속 업데이트되며, 보통 15~60분마다 새로 고쳐집니다. 앱을 7일 동안 열지 않으면, 다시 열 때까지 Claude와 연결된 앱에서 오는 업데이트가 일시 중지됩니다. 위젯 생성은 플랜의 사용량 한도(usage limits)에 포함되며, 위젯이 Claude에 보내는 요청도 앱이 닫혀 있을 때조차 사용량에 포함됩니다. 한도를 넘으면, 사용량 크레딧(usage credits)을 켜 두었을 경우 크레딧을 사용합니다.</p>
<p>Android에서는 목록을 스크롤하고, 위젯에 직접 입력하고, 위젯을 배경화면에 맞출 수도 있습니다.</p>
<p>위젯은 베타 단계이므로 Claude가 처음부터 위젯을 제대로 만들지 못할 수도 있습니다. 아직 위젯은 공유할 수 없으며, 대부분의 건강·금융 커넥터(connector)는 지원되지 않습니다.</p>

<h2 id="getting-started">시작하기</h2>
<p>Claude 앱을 업데이트한 뒤, Claude에게 홈 화면 위젯을 만들어 달라고 요청하세요. 위젯을 쓰려면 iOS 26.4 이상 또는 Android 12 이상이 필요합니다. 자세한 내용은 <a href="https://support.claude.com/en/articles/18999074" target="_blank" rel="noopener noreferrer">iOS</a>용 및 <a href="https://support.claude.com/en/articles/18999073" target="_blank" rel="noopener noreferrer">Android</a>용 고객센터(Help Center) 문서를 참고하세요.</p>
<p>iPhone에서 위젯을 추가하려면 홈 화면을 길게 누른 다음 편집(Edit) &gt; 위젯 추가(Add Widget) &gt; Claude를 탭하세요. Widgets로 스와이프한 뒤 위젯 추가(Add Widget)를 탭합니다. 그런 다음 선택(Choose)을 탭하고 내 위젯을 고르세요.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
