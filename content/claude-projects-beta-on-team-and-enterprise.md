---
slug: "claude-projects-beta-on-team-and-enterprise"
title: "Claude 프로젝트, 이제 Team·Enterprise 플랜에서 베타로 제공"
nav: "Claude 프로젝트 Team·Enterprise 베타 · 대화 하나에서 코디네이터가 요청을 병렬 스레드로 분류·실행(웹·데스크톱·모바일), 지침·메모리 이어받기, 기존은 클래식 프로젝트(업그레이드 선택·생성자만), 활용 예 4가지(출시·티켓 패턴·전 저장소 lint·마이그레이션), HIPAA·ZDR·CMEK·Bedrock 조직 제외, Team은 12월 9일부터 기본 켜짐·Enterprise는 소유자가 켬, 한도 더 빨리 소진·가격 변동 없음"
main: "Claude blog"
cat: "Product updates"
date: "2026-11-30"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }"
has_markdown: false
markdown_length: 0
html_length: 4270
---

<!-- rendered HTML -->
<header>
  <h1>Claude 프로젝트, 이제 Team·Enterprise 플랜에서 베타로 제공</h1>
  <p>대화 하나를 시작하면 Claude가 작업을 병렬 스레드로 실행합니다.</p>
  <div class="meta">
    2026년 11월 30일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 읽는 시간 5분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise">Claude projects are now in beta on Team and Enterprise plans</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#what-changes-for-team-and-enterprise-members">Team·Enterprise 멤버에게 달라지는 점</a></li>
    <li><a href="#what-you-can-do-with-a-project">프로젝트로 할 수 있는 일</a></li>
    <li><a href="#what-admins-control">관리자가 제어하는 것</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<p><a href="https://claude.com/resources/articles/projects-redesigned">새롭게 디자인된 프로젝트 경험</a>을 Team 및 Enterprise 플랜에도 제공합니다. 각 프로젝트는 리서치와 문서 작성부터 코드까지, 원래라면 여러 채팅으로 나눠야 했을 작업을 대화 하나로 처리하게 해 줍니다.</p>

<p>요청이나 수정 사항이 생길 때마다 Claude에게 그대로 보내면, Claude가 각각을 별도의 <a href="https://code.claude.com/docs/en/claude-projects">스레드(thread)</a>로 분류해 병렬로 실행합니다. 새 작업은 프로젝트가 이미 알고 있는 내용을 바탕으로 진행되므로, 내가 내린 결정이 계속 이어집니다. 무엇이 끝났고 무엇에 내 손이 필요한지 한곳에서 볼 수 있습니다.</p>

<p>Claude 프로젝트는 웹과 데스크톱·모바일 앱에서 모두 작동하므로, 컴퓨터에서든 휴대폰에서든 어떤 스레드든 방향을 잡아 줄 수 있습니다.</p>

<figure><img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-projects-beta-on-team-and-enterprise/project-threads.png" alt="Claude가 출시 요청 하나에 답하며 프로젝트 안에서 스레드 세 개를 시작하는 화면"></figure>

<h2 id="what-changes-for-team-and-enterprise-members">Team·Enterprise 멤버에게 달라지는 점</h2>

<p>지금까지 프로젝트는 채팅을 파일 및 지침과 함께 묶어 두는 폴더였고, 각 채팅은 직접 시작해야 했습니다. 이제 새 프로젝트마다 코디네이터(coordinator)라고 부르는 메인 채팅이 있어, 여기에 작업을 설명하면 Claude가 스레드를 만들어 작업을 관리하고 완료까지 이끄는 일을 돕습니다.</p>

<p>진행 상황은 그 채팅에서 따라가도 되고, 아무 스레드나 열어 세부 사항을 직접 지시해도 됩니다. 새 스레드는 모두 프로젝트 지침을 바탕으로 출발하고, 클라우드 스레드는 프로젝트 메모리까지 활용하므로, 이미 무엇을 결정했는지 알고 있으며 노트북을 닫은 뒤에도 계속 작업합니다. 새 프로젝트는 Chat 탭과 Code 탭 양쪽에서 열 수 있으며, 다른 멤버와 공유되지 않습니다.</p>

<p>기존 프로젝트는 이제 클래식 프로젝트(classic projects)라고 부르며 지금처럼 계속 작동합니다. 따라서 멤버는 클래식 프로젝트를 여전히 만들 수 있고, 두 종류를 한 목록에서 볼 수 있습니다.</p>

<p>클래식 프로젝트 업그레이드는 선택 사항이며, 프로젝트를 만든 멤버만 할 수 있습니다. 다만 공유된 프로젝트를 비롯한 일부 프로젝트는 업그레이드할 수 없고, 사용자 지정 데이터 보존 설정을 쓰는 조직은 출시 시점에는 업그레이드할 수 없습니다. 업그레이드하면 원본은 보관(archive)되며 나중에 복원할 수 있지만, 새 프로젝트에서 한 작업이 원본으로 옮겨지지는 않습니다.</p>

<h2 id="what-you-can-do-with-a-project">프로젝트로 할 수 있는 일</h2>

<p>프로젝트는 원래라면 여러 채팅으로 나눴을 어떤 일에도 잘 맞습니다. 몇 가지 활용 예는 다음과 같습니다.</p>

<ul>
  <li><strong>출시 준비하기:</strong> Claude에게 출시 준비를 요청하면, 출시 페이지 제작, 지원 FAQ 작성, 공지 이메일 초안 작성을 각각 별도 스레드에서 진행합니다.</li>
  <li><strong>지원 티켓에서 패턴 찾기:</strong> 티켓 내보내기 파일을 올리고 가장 흔한 연동(integration) 실수 10가지를 요청하면, Claude가 이를 프로젝트 안에 정리해 두어 이후 스레드가 그 위에서 작업을 이어갈 수 있습니다.</li>
  <li><strong>모든 저장소를 한 번에 바꾸기:</strong> 모든 서비스를 새 lint 설정에 맞추라고 요청하면, Claude가 저장소마다 스레드를 하나씩 실행하고 각 스레드가 자체 pull request를 만듭니다.</li>
  <li><strong>마이그레이션 진행하기:</strong> 앱에서 지원이 중단된(deprecated) 라이브러리를 걷어내 달라고 요청하면, Claude가 작업을 프로젝트 지침을 따르는 여러 스레드로 나누고, 새로 발견된 버그는 같은 대화로 들어옵니다.</li>
</ul>

<h2 id="what-admins-control">관리자가 제어하는 것</h2>

<p>일부 조직은 프로젝트를 사용할 수 없습니다. HIPAA 대응(HIPAA-ready) 구성, 제로 데이터 보존(Claude Code 포함), 고객 관리 암호화 키(customer-managed encryption keys), 일부 사용자 지정 데이터 보존 설정을 쓰는 조직, 또는 Amazon Bedrock 같은 서드파티 제공업체를 통해 접근하는 조직이 여기에 해당합니다.</p>

<p>Project coordinator 설정이 순차적으로 배포되는 대로, 소유자(Owner)는 <a href="https://claude.ai/admin-settings/projects">Organization settings &gt; Projects</a>에서 프로젝트를 켤 수 있습니다. 자격이 되는 Team 조직은 소유자가 <em>Keep disabled</em>를 선택하지 않는 한 12월 9일부터 프로젝트가 기본으로 켜지기 시작합니다. Enterprise에서는 소유자가 켜기 전까지 프로젝트가 꺼진 상태로 유지됩니다.</p>

<p>프로젝트는 단일 채팅보다 플랜 사용 한도를 더 빨리 소진합니다. 사용량은 프로젝트를 만든 위치에 따라 청구되며(Chat 탭에서 만들면 Cowork로, Code 탭에서 만들면 Claude Code로), 두 플랜 모두 가격은 바뀌지 않습니다. Enterprise에서는 프로젝트를 만든 멤버가 새 프로젝트에 비용 코드 같은 프로젝트 태그(베타)를 일부 제한 아래 추가할 수 있으며, 11월 30일 이후 업그레이드된 프로젝트는 태그를 그대로 유지합니다.</p>

<h2 id="getting-started">시작하기</h2>

<p>소유자가 조직의 <a href="https://claude.ai/admin-settings/projects">프로젝트를 켜면</a>, 웹이나 Claude 데스크톱·모바일 앱의 사이드바에서 Projects를 열고 New project를 선택하세요. 설정 방법과 제한 사항은 <a href="https://code.claude.com/docs/en/claude-projects">Projects 문서</a>에서 확인할 수 있습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
