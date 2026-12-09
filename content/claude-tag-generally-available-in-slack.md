---
slug: "claude-tag-generally-available-in-slack"
title: "Claude Tag, 이제 Slack에서 정식 출시"
nav: "Claude Tag Slack 정식 출시 · 스레드에서 @Claude 태그해 일 맡기기, 채널 맥락·메모리·노트로 태그 없이도 참여(@멘션 전용 설정 가능), 100여 개국 2만+ 조직 주간 사용, 개인 커넥터·그룹 DM·Slack Connect·위임 관리·Claude Tag API(베타), GitHub 연결 시 초안 PR·Snowflake 연결 시 쿼리+차트, 인시던트 조사 약 4/5는 태그 없이 시작·보통 1분 내 응답, Carvana 알림 56%↓, 서비스 계정·감사 로그·샌드박스·권한 검사기, 좌석당 요금 없음·사용량 과금·지출 한도, Team·Enterprise(ZDR·CMEK·HIPAA·데이터 레지던시 미지원)"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-08"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h2 .num { color: var(--accent); font-size: 0.85em; margin-right: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .video-title { color: var(--muted); font-size: 0.85rem; text-align: center; margin: 0 0 24px; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .callout h4 { margin: 4px 0 6px; font-size: 1rem; }\n  .callout p:last-child { margin-bottom: 0; }\n  .logos { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 24px; padding:0; list-style:none; }\n  .logos li { margin:0; }\n  .logos img { height:44px; width:auto; border:1px solid var(--line); border-radius:6px;\n    background:#fff; padding:8px 10px; display:block; }\n  table { border-collapse: collapse; width: 100%; margin: 16px 0 24px; font-size: 0.88rem; }\n  th, td { border: 1px solid var(--line); padding: 6px 8px; text-align: center; }\n  th { background: #faf8f6; font-weight: 600; }\n  td:first-child { text-align: left; font-weight: 600; }\n  .stats { display:grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap:12px; margin: 20px 0 24px; }\n  .stat { border:1px solid var(--line); border-radius:8px; padding:14px 16px; }\n  .stat img { height:22px; width:auto; display:block; margin-bottom:10px; }\n  .stat b { display:block; font-size:1.5rem; color:var(--accent); line-height:1.3; }\n  .stat span { color:var(--muted); font-size:0.86rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .setup { border:1px solid var(--line); border-radius:10px; padding:16px 18px; margin: 16px 0 24px; background:#fcfcfb; }\n  .setup > p:first-child { font-weight:600; margin-bottom:10px; }\n  .setup dl { margin:0; }\n  .setup dt { font-weight:600; font-size:0.9rem; color:var(--accent); margin-top:10px; }\n  .setup dd { margin: 2px 0 0; }\n  .setup dd.instr { background:#fff; border:1px solid var(--line); border-radius:6px; padding:10px 12px; font-size:0.92rem; }\n  .setup details { margin-top:8px; font-size:0.85rem; color:var(--muted); }\n  .setup details p { margin:6px 0 0; font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size:0.8rem; line-height:1.55; }\n  .q { display:flex; gap:14px; align-items:flex-start; margin: 22px 0;\n    background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .q img { width:52px; height:52px; border-radius:50%; object-fit:cover; flex:0 0 52px;\n    border:1px solid var(--line); }\n  .q blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .q .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  .checklist { list-style:none; padding-left:0; }\n  .checklist li { position:relative; padding-left:30px; margin-bottom:14px; }\n  .checklist li::before { content:\"☐\"; position:absolute; left:0; top:0; color:var(--accent); font-size:1.1rem; }\n  .checklist li > strong { display:block; }\n  .checklist li p { margin: 4px 0 8px; }\n  .phase { font-weight:700; margin: 24px 0 8px; color:#000; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .tbl { overflow-x:auto; margin: 16px 0 24px; }\n  .tbl table { margin:0; }\n  .tbl th, .tbl td { text-align:left; vertical-align:top; min-width:140px; }\n  .eyebrow { display:block; color:var(--accent); font-size:0.8rem; font-weight:700; letter-spacing:0.02em; margin-bottom:2px; }\n  .cta { display:inline-block; margin: 4px 0 16px; padding:8px 14px; border:1px solid var(--accent); border-radius:6px; text-decoration:none; }\n  .cust { margin: 22px 0; background:#fafafa; border:1px solid var(--line); border-radius:10px; padding:16px 18px; }\n  .cust img { height:26px; width:auto; display:block; margin-bottom:12px; }\n  .cust blockquote { margin:0 0 8px; padding:0; border:none; color:#222; }\n  .cust .who { margin:0; font-size:0.86rem; color:var(--muted); }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }"
has_markdown: false
markdown_length: 0
html_length: 6322
---

<!-- rendered HTML -->
<header>
  <h1>Claude Tag, 이제 Slack에서 정식 출시</h1>
  <p>Slack에서 팀원에게 하듯 <strong>@Claude</strong>를 태그하거나, 채널을 지켜보게 해서 팀과 함께 분류(triage)·조사하고 일을 끝내게 하세요.</p>
  <div class="meta">
    2026년 12월 8일
    · 카테고리: <a href="https://claude.com/resources/product-updates">Product updates</a>
    · 제품: Claude Tag
    · 읽는 시간 6분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/claude-tag-generally-available-in-slack">Claude Tag is now generally available in Slack</a>
      (한글 번역본)</span>
  </div>
</header>

<div class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#what-teams-get-done-in-a-thread">팀이 스레드 안에서 끝내는 일</a></li>
    <li><a href="#roll-it-out-with-control-and-visibility">통제력과 가시성을 갖추고 도입하기</a></li>
    <li><a href="#getting-started">시작하기</a></li>
  </ol>
</div>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-tag-generally-available-in-slack/weekly-feedback.png" alt="Mila가 Slack에서 @Claude에게 이번 주 피드백을 정리해 달라고 하자 Claude가 완성된 체크리스트로 답하는 화면">
</figure>

<p>Claude Tag가 이제 Slack에서 정식 출시(GA)되었습니다. 스레드에서 <strong>@Claude</strong>를 태그하면 팀이 이미 대화하고 있는 곳에서 바로 일을 맡길 수 있습니다.</p>

<p>Claude를 채널에 초대하면 Claude는 대화와 스레드를 이해할 수 있으므로, 누가 큰 맥락을 설명해 주지 않아도 대화에 끼어들거나 일을 맡을 수 있습니다. Claude는 팀의 또 다른 멤버처럼 참여하고 새 메시지가 올라올 때마다 그에 맞춰 적응합니다. 그래서 팀이 함께 Claude의 방향을 잡아 줄 수도 있고, 누군가 하다 만 일을 Claude가 이어받을 수도 있습니다.</p>

<p>현재 100여 개국 2만 개가 넘는 조직이 매주 Claude Tag를 사용하고 있으며, 6월 첫 <a href="https://www.anthropic.com/news/introducing-claude-tag">베타</a> 출시 이후 저희가 추가한 새 기능과 관리자 통제 기능도 함께 쓰고 있습니다. 사용자는 자기 요청에 한해 Claude가 자신의 <a href="https://claude.com/docs/claude-tag/concepts/personal-connectors">개인 커넥터(personal connectors)</a>를 쓰도록 허용할 수 있고, 그룹 DM에 Claude를 추가할 수 있습니다. 관리자는 이제 <a href="https://claude.com/changelog/claude-tag-slack-connect">Slack Connect 채널</a>에서도 Claude Tag를 켤 수 있습니다. Enterprise에서는 관리자가 위임 관리(delegated administration) 기능과, Claude Tag와 그 접근 권한을 관리하는 <a href="https://claude.com/changelog/claude-tag-api">Claude Tag API</a>(베타)도 쓸 수 있습니다.</p>

<h2 id="what-teams-get-done-in-a-thread">팀이 스레드 안에서 끝내는 일</h2>

<p>Claude는 채널의 최근 메시지, 자신의 메모리, 팀이 준 지시를 바탕으로 언제 나설지 판단합니다. Claude는 채널마다 멤버들이 고칠 수 있는 노트를 남기기 때문에, 시간이 지날수록 팀이 일하는 방식에 대한 맥락이 쌓이고, 이를 근거로 <a href="https://claude.com/changelog/claude-tag-reads-the-channel">태그되지 않아도 대화에 참여할지</a>를 결정합니다. 이 동작을 끄려면 채널을 "Only when @-mentioned(@멘션될 때만)"로 설정하세요.</p>

<p>그냥 말로 건네는 구체적인 지시만으로도 Claude는 조직 고유의 행동과 역할을 더 맡을 수 있습니다. GitHub를 연결한 엔지니어링 팀은 버그를 보고하고 <a href="https://claude.com/resources/articles/claude-tag-guide-for-startups">초안 풀 리퀘스트(draft pull request)를 돌려받을</a> 수 있습니다. Snowflake 같은 데이터 웨어하우스를 연결하면 채널의 누구든 평범한 말로 데이터 질문을 던지고, 저희 팀들이 하는 것처럼 <a href="https://claude.com/resources/articles/self-service-data-analytics-in-slack-how-anthropic-deploys-claude-tag-for-ad-hoc-questions">쿼리와 차트를 받아볼</a> 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-tag-generally-available-in-slack/signups-chart.png" alt="Theo가 Slack에서 @Claude에게 주간 가입자 수를 묻자 Claude가 4주 연속 상승한 막대 차트로 답하는 화면">
</figure>

<p>많은 팀이 Claude를 온콜 알림, 버그 리포트, 지원 요청을 분류하고 조사하는 1차 대응자(first responder)로 설정해 두었습니다. Claude가 하는 인시던트 조사의 약 5분의 4는 아무도 태그하지 않은 상태에서 시작됩니다.</p>

<p><a href="https://claude.com/docs/claude-tag/admins/setup-oncall">알림을 지켜보도록 설정해 두면</a>, Claude는 연결된 도구로 조사할 수 있고, 알림을 포착하면 보통 1분 안에 답합니다.</p>

<blockquote>“저희 팀들은 Claude Tag를 활용해 Slack에 뜬 프로덕션 알림에서 시작해 조사, 풀 리퀘스트, 사람의 리뷰, 그리고 최종 해결까지 나아가고 있습니다.”</blockquote>
<p>Carvana의 엔지니어링·분석 담당 SVP인 Alex Devkar의 말입니다. Carvana의 리테일 사이언스 채널에서는 Claude가 같은 알림을 거듭 처리하는 대신 반복되는 근본 원인을 해결하도록 팀을 도우면서 알림 양이 <a href="https://claude.com/customers/carvana">56% 줄었습니다</a>.</p>

<p>Anthropic의 자체 신규 서비스 하나에서 테스트 약 44개가 실행을 멈췄을 때, Claude는 그 원인을 그날 아침 켜진 <a href="https://claude.com/resources/articles/ai-ci-cd-on-call">피처 플래그(feature flag)로 추적해 냈고</a>, 팀이 이를 되돌린 뒤 오류율이 평소 수준으로 돌아왔음을 확인했습니다.</p>

<h2 id="roll-it-out-with-control-and-visibility">통제력과 가시성을 갖추고 도입하기</h2>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-tag-generally-available-in-slack/assign-access.png" alt="#eng-oncall과 #incidents 채널에 읽기 전용 모니터링 접근 권한을 부여하는 접근 권한 할당 표">
</figure>

<p>Claude는 처음에는 외부 시스템에 대한 자체 접근 권한이 전혀 없는 상태로 시작하며, 관리자가 추가한 커넥터마다 어떤 채널에서 공유할지를 관리자가 선택합니다. 커넥터 탭에서 어떤 서비스에 대해 처음 저장한 자격 증명은 Slack 전체에 적용됩니다. 각 멤버는 캘린더, 드라이브, CRM 같은 자기 계정을 직접 연결해서 Claude가 자신을 위해 더 많은 일을 하게 할 수도 있습니다. Claude는 각 도구의 감사 로그에 표시되는 <a href="https://claude.com/resources/articles/agent-identity-access-model">자체 서비스 계정</a>으로 채널에서 일하도록 설정할 수 있고, 멤버 개인의 커넥터로 Claude가 한 작업은 모두 그 멤버의 이름으로 기록됩니다.</p>

<p>Anthropic이 호스팅하는 채널 세션은 샌드박스 안에서 실행되며, 관리자가 추가한 자격 증명은 그 샌드박스에 들어가지 않습니다. 기본적으로 Claude는 자신이 속하지 않은 공개 채널도 검색할 수 있습니다. Owner(소유자)는 이 검색 권한을 제한할 수 있으며, 검색에 비공개 채널은 포함되지 않습니다.</p>

<p>연결된(paired) 워크스페이스의 누구든 Claude를 태그할 수 있으며, Owner가 이를 <a href="https://claude.com/docs/claude-tag/admins/restrict-access">제한</a>하기 전까지는 그렇습니다. 게스트 채널과 Slack Connect 채널에서는 관리자가 켜기 전까지 꺼진 상태로 유지됩니다. 채널의 권한 검사기(permission checker)는 Claude가 하려는 작업을 표시(flag)하거나 중단시킬 수도 있습니다.</p>

<p>Slack에 Claude를 추가하는 데 좌석(seat)당 요금은 없으며, 채널과 그룹 DM에서의 작업은 지원되는 경우 <a href="https://claude.ai/admin-settings/usage/claude-tag">지출 한도(spend limits)</a> 안에서 사용량 기준으로 청구됩니다. 연결된 계정에서 보내는 1:1 DM은 그 한도와 별개로 해당 사용자의 좌석에 청구됩니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/claude-tag-generally-available-in-slack/spend-limits.png" alt="조직 전체 한도와 채널별 한도 대비 지출 현황, #eng-oncall 채널이 한도에 근접한 화면">
</figure>

<h2 id="getting-started">시작하기</h2>

<p>Claude Tag는 Team과 Enterprise 플랜에서 사용할 수 있습니다. Owner가 워크스페이스를 연결하고 지출 한도를 설정해 <a href="https://claude.ai/admin-settings/claude-tag">Claude Tag를 설정하고 켭니다</a>. Team 플랜은 먼저 사용량 크레딧을 구매해야 합니다.</p>

<p>Claude Tag는 제로 데이터 보존(ZDR), 고객 관리형 암호화 키(CMEK), 또는 Claude Code와 Cowork용 HIPAA 구성을 사용하는 조직에서는 쓸 수 없으며, 데이터 레지던시(data residency)도 지원하지 않습니다. BAA 적용 대상이 아니므로 보호 대상 건강 정보(PHI)가 관련되지 않은 작업에만 써야 합니다. 자세한 내용은 <a href="https://support.claude.com/en/articles/15594475-what-is-claude-tag">고객 지원 센터(Help Center)</a>와 <a href="https://claude.com/docs/claude-tag/concepts/security-and-data">보안 및 데이터 문서</a>에서 확인할 수 있습니다.</p>

<p>바쁜 분류(triage) 채널이나 온콜 채널부터 시작해 보세요. 그곳에 Claude를 추가하고, 다음 요청이 올라오면 Claude를 태그하면 됩니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
