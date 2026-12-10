---
slug: "microsoft-purview-sensitivity-labels"
title: "Claude Enterprise, Microsoft Purview 민감도 레이블(MIP) 지원"
nav: "Microsoft Purview 민감도 레이블(MIP) 지원 · Microsoft 365 커넥터·Claude for Excel/PowerPoint/Word/Outlook에서 레이블 붙은 파일·이메일 차단(Entra 테넌트 연결·목록 하나, M365 접근 권한은 그대로), 추론 훅 파일 검사(베타)로 채팅·프로젝트 업로드 시 레이블·내용 기준 허용/거부(거부 파일은 저장·전달 안 함, 내용 전송은 별도 설정), Compliance API Activity Feed 업로드 이벤트에 레이블 ID(SIEM 알림), 보안 센터 GA(모범 사례 비교·증명·PDF 보고서·사용자 지정 역할), Admin·Compliance API 커넥터 조회(베타, HIPAA 제외)"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-09"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; }\n  .cust img.sq { height:52px; border-radius:50%; }"
has_markdown: false
markdown_length: 0
html_length: 5552
---

<!-- rendered HTML -->
<header>
  <h1>Claude Enterprise, Microsoft Purview 민감도 레이블(MIP) 지원</h1>
  <div class="meta">
    2026년 12월 9일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Enterprise, Claude apps
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/microsoft-purview-sensitivity-labels">Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#block-labeled-files">Microsoft 365 커넥터와 Claude for Microsoft 365에서 레이블이 붙은 파일·이메일 차단하기</a></li>
    <li><a href="#inference-hooks">추론 훅으로 채팅과 프로젝트에 업로드된 파일 검사하기</a></li>
    <li><a href="#compliance-api-labels">Compliance API에서 업로드된 파일의 레이블 확인하기</a></li>
    <li><a href="#security-center">보안 센터에서 보안 상태 점검하기</a></li>
    <li><a href="#connectors-api">Admin API와 Compliance API에서 조직의 커넥터 보기</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/microsoft-purview-sensitivity-labels/purview-labels.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/microsoft-purview-sensitivity-labels/purview-labels-poster.png" aria-label="Claude 조직 설정의 Microsoft Purview sensitivity labels 화면. 연결된 Microsoft Entra 테넌트(Acme) 아래에서 ‘Select labels to block’ 창을 열어 Confidential의 하위 레이블 All Employees와 Privileged를 골라 추가하자, 차단된 민감도 레이블 목록에 기존 Highly Confidential과 함께 두 레이블이 표시된다."></video>
  <figcaption>Claude 조직 설정의 Microsoft Purview 민감도 레이블 화면에서 차단할 레이블을 고르는 모습. 연결된 Microsoft Entra 테넌트 아래에서 Confidential의 하위 레이블(All Employees, Privileged)을 추가하면, 기존의 Highly Confidential과 함께 차단 목록에 올라갑니다. (원문 영상에는 캡션이 없어 화면 내용을 옮겨 적었습니다.)</figcaption>
</figure>

<p>Claude Enterprise가 이제 Microsoft Purview 민감도 레이블(sensitivity labels, MIP)을 지원합니다. 그래서 회사가 파일과 이메일에 이미 쓰고 있는 분류 체계를 직원들이 Claude를 쓰는 방식에도 그대로 적용할 수 있습니다. Microsoft 365 커넥터와 Claude for Microsoft 365에서 레이블이 붙은 콘텐츠를 차단할 수 있고, 추론 훅(inference hooks)으로 채팅과 프로젝트에 업로드되는 파일을 실시간으로 검사할 수 있으며, Compliance API에서 업로드된 파일의 레이블을 사후에 확인할 수 있습니다.</p>

<p>또한 Claude Enterprise용 보안 센터(security center)가 이제 정식 출시(GA)되었고, 관리자는 Admin API와 Compliance API를 통해 조직의 커넥터를 베타로 조회할 수 있습니다.</p>

<h2 id="block-labeled-files">Microsoft 365 커넥터와 Claude for Microsoft 365에서 레이블이 붙은 파일·이메일 차단하기</h2>

<p>이제 소유자(Owner)는 차단할 Microsoft Purview 민감도 레이블을 고를 수 있습니다. 조직 설정(Organization settings)에서 Microsoft Entra 테넌트를 연결하고 레이블을 고르면, Claude는 Microsoft 365 커넥터나 Claude for Excel, PowerPoint, Word, Outlook에서 그 레이블이 붙은 파일과 이메일을 다루지 않습니다. 목록 하나로 Microsoft 365 커넥터와 각 Office 앱의 추가 기능(add-in)을 모두 관리합니다.</p>

<p>Claude가 Microsoft 365 커넥터를 통해 차단된 파일이나 이메일을 열려고 하면, Claude는 콘텐츠 대신 안내 문구를 받습니다. 추가 기능에서는 사용자에게 해당 문서나 이메일에는 Claude를 사용할 수 없다는 메시지가 표시됩니다. 레이블을 차단해도 Microsoft 365에서 누군가의 접근 권한이 바뀌지는 않습니다.</p>

<p>레이블 차단은 Microsoft가 보고하는 레이블에 의존하며 모든 파일이나 모든 사용 환경(surface)을 다루지는 않습니다. 그러니 <a href="https://support.claude.com/en/articles/18549037-block-files-and-email-from-claude-by-sensitivity-label">Help Center</a>에서 그 한계를 자세히 확인하세요.</p>

<h2 id="inference-hooks">추론 훅으로 채팅과 프로젝트에 업로드된 파일 검사하기</h2>

<p><a href="https://support.claude.com/en/articles/16059458-inference-hooks-overview">추론 훅(Inference hooks)</a>은 조직이 이미 쓰고 있는 데이터 보안 도구에 Claude를 연결합니다. 현재 베타인 파일 검사(file checks) 기능을 쓰면, 누군가 채팅이나 프로젝트에 파일을 첨부할 때 — 통합된 Claude 환경(unified Claude experience)의 채팅을 포함해 — 사용 중인 도구가 그 파일의 Microsoft Purview 민감도 레이블이나 내용을 기준으로 파일을 허용하거나 거부할 수 있습니다. 거부된 파일은 저장되지 않고 Claude에게 전달되지도 않습니다.</p>

<p>규칙은 여러분의 도구에서 직접 정합니다. 기존 추론 훅 고객에게는 파일 검사가 기본적으로 꺼져 있고, 파일 내용 전송은 별도 설정이라서 파일 자체를 보내지 않고도 레이블만 검사할 수 있습니다. 파일 검사가 모든 파일이나 모든 Claude 사용 환경을 다루지는 않습니다. 무엇이 검사되고 무엇이 검사되지 않는지는 <a href="https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks">문서</a>를 참고하세요.</p>

<h2 id="compliance-api-labels">Compliance API에서 업로드된 파일의 레이블 확인하기</h2>

<p>사용자가 파일을 업로드한 뒤에도 팀이 레이블을 확인할 수 있습니다. Word, Excel, PowerPoint, PDF 파일의 경우, Compliance API의 Activity Feed에 기록되는 업로드 이벤트에 이제 파일에서 읽어 낸 민감도 레이블의 ID가 포함될 수 있습니다. 모든 레이블이나 모든 업로드가 대상인 것은 아닙니다. ID는 업로드 이벤트의 새 필드에 나타나므로, 새 엔드포인트 없이 SIEM이 같은 피드에서 읽어 갈 수 있습니다. 예를 들어 Highly Confidential 레이블의 ID에 알림을 걸어 둘 수 있습니다.</p>

<h2 id="security-center">보안 센터에서 보안 상태 점검하기</h2>

<p>민감도 레이블 외에도, 보안 센터가 이제 Claude Enterprise 고객에게 정식 출시되었습니다. 보안 센터는 조직의 Claude Enterprise 설정을 Anthropic의 구성 모범 사례와 비교합니다. 각 통제 항목(control)의 상태를 확인하고, Claude가 직접 확인할 수 없는 통제 항목에 대해서는 증명(attestation)을 기록하고, PDF 보고서를 내려받을 수 있습니다. 역할 기반 접근 제어(RBAC)를 사용하면 이제 보안 감사자 같은 사용자 지정 역할을 만들어, 소유자로 지정하지 않고도 해당 사용자가 보안 센터를 볼 수 있게 할 수 있습니다. 보안 센터에 대해 <a href="https://support.claude.com/en/articles/18246629-review-your-organization-s-security-posture-with-the-security-center">자세히 알아보세요</a>.</p>

<h2 id="connectors-api">Admin API와 Compliance API에서 조직의 커넥터 보기</h2>

<p>이제 관리자는 Admin API와 Compliance API를 사용해 조직의 각 커넥터가 어떻게 구성되어 있는지, 누가 만들었는지, 누가 마지막으로 수정했는지 확인할 수 있습니다. 이 기능은 Claude Enterprise에서 베타로 제공되며, HIPAA 대응(HIPAA-ready) 조직은 제외됩니다.</p>

<h2 id="getting-started">시작하기</h2>

<p>레이블 차단은 Claude Enterprise에서 정식 출시되었고, <a href="https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration">파일 검사</a>, <a href="https://platform.claude.com/docs/en/manage-claude/compliance-content-data#sensitivity-labels">Compliance API</a>의 레이블 ID, <a href="https://platform.claude.com/docs/en/api/beta/organization/connectors">커넥터 조회</a>는 베타이며 조직에 따라 제공 여부가 다릅니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
