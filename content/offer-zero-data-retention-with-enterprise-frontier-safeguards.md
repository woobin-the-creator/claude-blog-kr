---
slug: "offer-zero-data-retention-with-enterprise-frontier-safeguards"
title: "Enterprise Frontier Safeguards로 자격을 갖춘 고객에게 데이터 무보존(Zero Data Retention)을 제공하세요"
nav: "EFS ZDR을 내 고객에게 · 퍼블릭 베타, Claude 위 제품에서 고객에게 ZDR+자동 안전 모니터링(Fable 5.2 등 최상위 모델), 100곳+·Fortune 100의 1/4과 개발, Blitzy·Harvey·Rogo 인용, 분류기는 요청 단위·모니터링은 여러 요청 패턴, 보장 3가지(무보존·사람 검토 없음·학습 안 함), 스토리지 관리 주체(고객 vs 우리)·S3/GCS, 고객별 User Profile, Safety Case·SIEM 연동, Claude Platform·AWS·Bedrock·Google Cloud(Foundry 예정)"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-17"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .quote-card { border:1px solid var(--line); border-radius: 8px; padding: 18px 20px; margin: 16px 0; }\n  .quote-card img.logo { height: 28px; width: auto; display:block; margin-bottom: 10px; }\n  .quote-card blockquote { border-left: none; padding: 0; margin: 0 0 8px; }\n  .quote-card .who { color: var(--muted); font-size: 0.88rem; }"
has_markdown: false
markdown_length: 0
html_length: 7621
---

<!-- rendered HTML -->
<header>
  <h1>Enterprise Frontier Safeguards로 자격을 갖춘 고객에게 데이터 무보존(Zero Data Retention)을 제공하세요</h1>
  <div class="meta">
    2026년 12월 17일
    · 카테고리: Product updates
    · 제품: Claude Platform
    · 읽는 시간: 2분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards">Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers by Anthropic</a>
    </span>
  </div>
</header>

<p class="lede">Claude 위에 제품을 만드는 회사는 이제 <a href="https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards">Enterprise Frontier Safeguards(EFS)</a>를 통해 자격을 갖춘 고객에게 데이터 무보존(zero data retention, ZDR)을 제공할 수 있습니다. 오늘부터 퍼블릭 베타로 이용할 수 있습니다. 여러분의 고객은 여러분의 제품 안에서 Claude Fable 5.2처럼 가장 뛰어난 모델을 <em>ZDR을 유지한 채로</em> 이용할 수 있고, 정교한 오용을 탐지하도록 돕는 자동 안전 모니터링(automated safety monitoring)도 함께 받게 됩니다.</p>

<p>저희는 Fortune 100 기업의 4분의 1을 포함해 100곳이 넘는 고객과 함께 EFS를 개발해 왔습니다. 이전까지 EFS ZDR은 회사 내부에서 Claude를 사용하는 경우에만 적용되었습니다. Blitzy, Grok Build, Harvey 같은 고객들은 프라이빗 베타에서 이를 <em>자기 고객</em>에게도 제공하기 위해 작업해 왔습니다. 이제 여러분도 Claude Platform 위에 만든 제품에서 고객에게 이를 제공할 수 있습니다. 그 제품이 코딩 에이전트든, 분석 도구든, 법무팀을 위한 계약서 검토 도구든, 금융팀을 위한 리서치 도구든 상관없습니다.</p>

<div class="quote-card">
  <img class="logo" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/offer-zero-data-retention-with-enterprise-frontier-safeguards/blitzy.svg" alt="Blitzy">
  <blockquote><p>“은행 고객에게 데이터 무보존은 선택 사항이 아닙니다. Enterprise Frontier Safeguards를 통해, 고객의 요구사항을 지키면서도 자격을 갖춘 고객에게 Claude의 가장 뛰어난 모델을 안전하게 제공할 길이 보입니다.”</p></blockquote>
  <div class="who">Sid Pardeshi, CTO</div>
</div>

<div class="quote-card">
  <img class="logo" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/offer-zero-data-retention-with-enterprise-frontier-safeguards/harvey.svg" alt="Harvey">
  <blockquote><p>“고객 기밀 유지와 보안은 법률 업무의 근간이며, 저희는 저희가 지원하는 팀들만큼이나 그 책임을 진지하게 받아들입니다. Enterprise Frontier Safeguards 덕분에 강력한 안전 통제와 데이터 무보존을 갖춘 프런티어 모델을 고객에게 제공할 수 있습니다.”</p></blockquote>
  <div class="who">John LaBarre, 최고법무책임자(Chief Legal Officer)</div>
</div>

<div class="quote-card">
  <img class="logo" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/offer-zero-data-retention-with-enterprise-frontier-safeguards/rogo.svg" alt="Rogo">
  <blockquote><p>“금융 기관에는 가장 뛰어난 AI 모델에 대한 접근과, 그 역량을 안전하게 배포할 수 있다는 확신이 모두 필요합니다. Anthropic과 함께 Enterprise Frontier Safeguards를 통해 고객에게 더 많은 프런티어 AI 역량을 제공하게 되어 기쁩니다.”</p></blockquote>
  <div class="who">Strib Walker, 제품 책임자(Head of Product)</div>
</div>

<h2>고객에게 ZDR 제공하기</h2>

<p>기존(legacy) ZDR을 안전하게 제공하기 위해, 저희는 그동안 개별 요청을 오용 여부로 선별하는 <a href="https://www.anthropic.com/research/next-generation-constitutional-classifiers">분류기(classifier)</a>에 의존해 왔습니다. 하지만 정교한 공격은 대개 여러 쿼리에 걸쳐 이루어지기 때문에, 요청 하나만 놓고 보면 무해해 보일 수 있습니다. 이런 공격을 잡아내기 위해 저희는 자동 안전 모니터링이라는 추가 방어 계층을 사용합니다. 이 계층은 여러 요청에 걸친 오용 패턴을 살핍니다. EFS를 통해 Anthropic은 고객 데이터를 전혀 저장하지 않고도 자동 안전 모니터링을 제공할 수 있습니다. 대신 자동 안전 모니터링은 전적으로 여러분의 고객이나 여러분의 회사가 통제하는 인프라에 저장된 데이터를 분석합니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/offer-zero-data-retention-with-enterprise-frontier-safeguards/legacy-vs-efs-zdr.png" alt="기존 ZDR과 EFS ZDR 비교. 둘 다 Claude 정렬(alignment)과 실시간 분류기를 사용하지만, EFS ZDR만 자동 안전 모니터링을 추가해 여러 요청에 나뉜 공격을 탐지하고 검토용 케이스를 생성한다.">
  <figcaption>기존 ZDR과 EFS ZDR 비교. 둘 다 Claude 정렬(alignment)과 실시간 분류기를 사용하지만, EFS ZDR만 자동 안전 모니터링을 추가해 여러 요청에 나뉜 공격을 탐지하고 검토용 케이스를 만듭니다.</figcaption>
</figure>

<p>자동 안전 모니터링은 기업이 심각한 피해로 이어질 수 있는 의도적인 오용(예: 공격적 사이버 작전)을 탐지하도록 도울 수 있습니다. 또한 사용자의 의도를 넘어서는 행동을 하는 에이전트를 탐지하는 데도 도움이 됩니다.</p>

<p>EFS에서는 여러분의 고객이나 여러분의 회사가 입력과 출력을 위한 스토리지를 직접 마련하며, 데이터가 그곳에 전달되고 나면 Anthropic도 클라우드 제공업체도 사본을 보관하지 않습니다. 이를 통해 다음을 보장합니다.</p>

<ul>
  <li><strong>데이터 무보존.</strong> Anthropic도 클라우드 제공업체도 여러분 고객의 데이터를 보관하지 않습니다. 스토리지 소유자(여러분의 고객 또는 여러분의 회사)가 접근 정책과 감사 로깅(audit logging)을 구성하고, 자체 키로 안전 데이터를 암호화합니다.</li>
  <li><strong>Anthropic이나 클라우드 제공업체의 사람 검토 없음.</strong> 저장된 입력과 출력에는 자동 안전 모니터링과 스토리지 소유자만 접근합니다.</li>
  <li><strong>여러분의 데이터로 절대 학습하지 않습니다.</strong> 입력과 출력은 자동 안전 모니터링에만 쓰이며, 모델이나 분류기 학습에는 결코 쓰이지 않습니다.</li>
</ul>

<p>EFS ZDR을 제공하려면 여러분의 회사와 고객 모두 자격을 갖춰야 합니다. 자격 요건에 대한 자세한 내용은 <a href="https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility">문서</a>를 참고하세요.</p>

<p>여러분이나 고객이 아직 자격을 갖추지 못했다면 <a href="https://claude.com/form/enterprise-frontier-safeguards">관심 등록</a>을 하거나 담당 어카운트 팀과 이야기해 보세요. 그동안 해당 고객은 기본 <a href="https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models">데이터 보존 정책</a>에 따라 여러분의 제품에서 Claude의 가장 뛰어난 모델을 사용할 수 있습니다.</p>

<h2>작동 방식</h2>

<p>EFS ZDR에서는 누가 스토리지를 관리할지 여러분이 정하고, 고객마다 User Profile을 하나씩 할당합니다. 그러면 자동 안전 모니터링이 오용을 살피고, 잠재적 위험을 Safety Case로 표시해 스토리지 소유자가 검토하도록 합니다.</p>

<h3>스토리지와 검토를 누가 관리할지 정하기</h3>

<p>스토리지를 관리하고 Safety Case에 대응할 주체는 두 가지 중에서 고를 수 있습니다.</p>

<ul>
  <li><strong>고객이 관리.</strong> 고객이 자체 클라우드 계정에 안전 데이터를 저장하고, 고객의 팀이 케이스를 검토합니다. 설정이 더 많이 필요하지만 고객이 더 많은 통제권을 가집니다. 여러분의 팀은 Safety Case만 볼 수 있으며, 여기에는 고객의 입력과 출력이 포함되지 않습니다. 이 방식에서는 고객이 EFS ZDR을 갖게 됩니다.</li>
  <li><strong>여러분이 관리.</strong> 여러분의 팀이 고객을 대신해 안전 데이터를 저장하고 케이스를 검토하므로, 고객별 설정이 줄어듭니다. 여러분의 팀은 표시된(flagged) 입력과 출력에 접근할 수 있습니다. 이 방식에서는 여러분의 회사가 EFS ZDR을 갖게 됩니다.</li>
</ul>

<p>어느 방식이든 스토리지 소유자는 자체 계정의 Amazon S3나 Google Cloud Storage를 사용할 수 있으며, 스토리지·읽기·쓰기·키 작업과 모든 네트워크 전송에 대해 평소처럼 해당 클라우드 제공업체로부터 비용이 청구됩니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/offer-zero-data-retention-with-enterprise-frontier-safeguards/efs-zdr-architecture.png" alt="Claude 위에 만든 제품을 위한 EFS ZDR 아키텍처. 자동 안전 시스템이 고객 또는 여러분의 클라우드 계정에 있는 스토리지에 안전 데이터를 쓰고, 모니터링을 위해 읽는다. 스토리지 소유자가 Safety Case를 검토한다. Anthropic은 안전 관련 연락과 모니터링 메타데이터만 받으며, 입력·출력·발췌는 절대 받지 않는다.">
  <figcaption>Claude 위에 만든 제품을 위한 EFS ZDR 아키텍처. 자동 안전 시스템이 고객 또는 여러분의 클라우드 계정에 있는 스토리지에 안전 데이터를 쓰고, 모니터링을 위해 이를 읽습니다. 스토리지 소유자가 Safety Case를 검토합니다. Anthropic은 안전 관련 연락(safety correspondence)과 모니터링 메타데이터만 받으며, 입력·출력·발췌는 절대 받지 않습니다.</figcaption>
</figure>

<h3>고객마다 User Profile 할당하기</h3>

<p><a href="https://platform.claude.com/docs/en/manage-claude/user-profiles">User Profile</a>은 고객마다 부여하는 ID로, 고객을 대신해 보내는 모든 요청에 함께 보내서 저희가 여러분 고객들의 트래픽을 서로 구분할 수 있게 합니다. 여기에 고객 이름을 넣을 필요는 없으며, 이름을 저희에게 보낼 필요도 없습니다. 여러분이 어떤 고객이 자격을 갖췄는지 표시한 뒤, 그 고객의 요청을 EFS 워크스페이스로 라우팅하면 됩니다. 저희가 사용 정책(Usage Policy)에 따라 오용에 조치해야 하는 경우가 생기더라도, User Profile 덕분에 조직 전체가 아니라 해당 고객 한 곳만 제한할 수 있습니다. 회사 내부에서 Claude를 사용할 때는 User Profile이 필요하지 않습니다.</p>

<h3>Safety Case 검토하기</h3>

<p>자동 안전 모니터링이 위험을 발견하면, 구현 방식에 따라 고객 또는 여러분의 팀이 검토할 Safety Case를 생성합니다. 스토리지를 관리하는 고객은 자신의 클라우드 스토리지에서 케이스에 접근할 수 있습니다. 여러분은 API(지원되는 경우)를 통해 케이스를 읽거나, 스토리지를 직접 관리한다면 클라우드 스토리지에서 읽을 수 있습니다. Safety Case는 보안 정보 및 이벤트 관리(SIEM) 시스템과 연동할 수도 있습니다. 표시된 입력과 출력에는 스토리지를 관리하는 팀만 접근할 수 있습니다. Anthropic이나 클라우드 제공업체의 누구도 입력과 출력을 보지 않습니다.</p>

<h2>시작하기</h2>

<p>네이티브 Claude Platform, Claude Platform on AWS, Amazon Bedrock, Claude on Google Cloud에서 퍼블릭 베타로 자격을 갖춘 고객에게 EFS ZDR을 제공할 수 있습니다. Microsoft Foundry 지원도 곧 추가됩니다.</p>

<p>EFS ZDR을 제공할 자격을 갖춘 회사에는 시작 방법 안내와 함께 알림이 갈 예정입니다. EFS 설정 방법은 <a href="https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms">개발자 문서</a>를, 아키텍처 동작 방식은 <a href="https://trust.anthropic.com/resources?s=a7lwkeieqk3ggz29k954j&amp;name=enterprise-frontier-safeguards:-technical-overview">보안 백서</a>를 읽어 보세요. Accenture, KPMG, PwC 같은 <a href="https://partnerhub.claude.com/directory/">컨설팅 파트너</a>를 통해 EFS를 배포할 수도 있습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
