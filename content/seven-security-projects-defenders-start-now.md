---
slug: "seven-security-projects-defenders-start-now"
title: "방어자가 지금 시작해야 할 7가지 보안 프로젝트"
nav: "방어자를 위한 7가지 장기 보안 프로젝트 · Anthropic 사이버보안 리드 Michael Moore, 에이전트가 쓸 수 있는 관측 가능성(로그 통합·OCSF 정규화·읽기 전용 컨텍스트), 늘 최신인 자산 지도, 회복력·유연성 인프라(불변 백업·워크로드 ID·이그레스 차단), 취약점·패치 기간 단축(EPSS·SSVC·사전 승인 변경·롤백), 모든 PR에 AI 보안 리뷰·위협 모델, 더 빠르고 겹치는 사고 대비(자동 격리·테이블탑), 양자내성암호(PQC) 전환 가속, 프로젝트별 소유자·예산·지표"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-18"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  figure video { width:100%; height:auto; border:1px solid var(--line); border-radius:8px; display:block; background:#000; }"
has_markdown: false
markdown_length: 0
html_length: 16031
---

<!-- rendered HTML -->
<header>
  <h1>방어자가 지금 시작해야 할 7가지 보안 프로젝트</h1>
  <div class="meta">
    2026년 12월 18일
    · 카테고리: Best practices
    · 제품: Claude Enterprise
    · 글쓴이: Michael Moore
    · 읽는 시간: 18분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/seven-security-projects-defenders-start-now">Seven security projects for defenders to start now by Anthropic</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede"><em>Anthropic 사이버보안 리드 Michael Moore가, AI를 활용한 공격에 맞서 계속 방어를 강화하기 위해 보안 팀이 지금 시작해야 할 일곱 가지 장기 프로젝트를 소개합니다.</em></p>

<p><em>방어자에게 우위를 주기(Giving defenders the advantage)</em> 시리즈의 <a href="https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition" target="_blank" rel="noopener noreferrer">첫 번째 글</a>에서는 방어자가 보안 공백을 찾아 메우기 위해 당장 할 수 있는 여섯 가지 단계를 다뤘습니다. 대부분은 보안 팀이 며칠이나 몇 주 안에 해낼 수 있는 일이었습니다. 이번에는 더 많은 투자가 필요한 작업을 공유합니다.</p>

<p>이 프로젝트들은 시간과 예산이 들고, 상당수는 보안 팀 바깥 팀들의 동의(buy-in)도 필요합니다. 새로운 아이디어는 하나도 없지만, 달라진 것은 무언가 잘못됐을 때 방어자에게 주어지는 시간입니다. 9월 <a href="https://www.anthropic.com/threat-intelligence-report-september-2026" target="_blank" rel="noopener noreferrer">위협 인텔리전스 보고서(threat intelligence report)</a>에서 저희는 탈취된 개발자 토큰 하나에서 시작해 대략 세 시간 만에 클라우드 환경 전체의 관리자 권한을 장악하기에 이른 침해 사례를 설명했습니다.</p>

<p>대부분의 보안 팀이 이미 취약점 수정에 깊이 매달려 있다는 걸 알고 있고, 여러 분기에 걸친 프로젝트 목록은 버겁게 느껴질 수 있습니다. 저희 경험으로는, 예전에 이런 프로젝트를 멈춰 세우곤 하던 작업의 상당 부분을 이제 AI가 맡을 수 있으며, 아래 각 절에서 그 지점을 짚어 드립니다. 각 프로젝트에는 지금 바로 할 수 있는 첫 단계가 있고, 일단 자리 잡으면 일상 업무도 더 쉬워집니다.</p>

<h2>1. 에이전트가 쓸 수 있는 관측 가능성(observability) 구축하기</h2>

<p><em>첫 단계: 사고 발생 후 첫 한 시간 안에 답이 필요할 질문 10개를 골라, 지금은 각각에 답하는 데 얼마나 걸리는지 재 보세요.</em></p>

<p>이 ID(identity)는 지난 30일 동안 무엇에 접근했나? 어떤 호스트들이 이 주소와 통신했나? 이 서비스의 소유자는 누구이고, 이걸 끄면 무엇이 망가지나?</p>

<p><a href="https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition" target="_blank" rel="noopener noreferrer">이전 글</a>에서 저희는 로그를 중앙에서 수집하고, 90일을 훌쩍 넘겨 보관하고, 에이전트에게 읽기 전용 접근 권한을 주라고 권했습니다. 더 긴 프로젝트는 그 데이터를 빠짐없고 접근 가능하게 만드는 일입니다.</p>

<p>Mandiant에 따르면 공격자들은 VPN이나 라우터처럼 보통 엔드포인트 탐지 및 대응(endpoint detection and response, EDR) 텔레메트리가 없는 엣지·코어 네트워크 장비를 <a href="https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026" target="_blank" rel="noopener noreferrer">의도적으로 노립니다</a>. 그런 장비의 로그를 하이퍼바이저, SaaS 애플리케이션, 빌드 시스템, 그리고 여러분이 운영하는 AI 에이전트의 로그와 함께 같은 파이프라인으로 모으세요.</p>

<p>그다음에는 데이터를 이해하고 분석하기 쉽게 만드세요. 가능하면 이벤트를 <a href="https://ocsf.io/" target="_blank" rel="noopener noreferrer">OCSF</a> 같은 공통 스키마로 정규화하고, 시계를 동기화해 이벤트를 UTC로 기록하고, 사용자·호스트·워크로드에 일관된 식별자를 쓰세요. 각 필드가 무엇을 뜻하는지 문서화하세요. 에이전트는 신입 분석가처럼, 문서화되지 않은 필드에서 잘못된 결론을 끌어낼 수 있습니다.</p>

<p>로그는 무슨 일이 일어났는지는 알려 주지만, 그게 중요한지는 알려 주지 않습니다. 분석가들이 머릿속에 지니고 다니는 컨텍스트, 즉 소스 코드, 자산 인벤토리(asset inventory), 서비스 소유권, 네트워크 토폴로지, 변경 기록, 과거 사고 보고서에 에이전트가 읽기 접근을 할 수 있게 하세요. 이렇게 합쳐진 접근 권한은 공격자에게도 값진 것이므로, 에이전트마다 자체 ID를 부여하고, 필요한 소스로만 범위를 제한하고, 로그에서 읽어 들이는 내용은 신뢰할 수 없는 입력으로 취급하세요. Anthropic에서는 사람 분석가가 <a href="https://claude.com/resources/articles/how-anthropic-uses-claude-cybersecurity" target="_blank" rel="noopener noreferrer">보안상 중요한 모든 로그</a>를 자연어로 조회할 수 있고, 각 조사마다 Claude가 정확히 무엇을 살펴봤는지 감사(audit)할 수 있습니다.</p>

<p>로그 자체도 침해되거나 변조될 수 있다는 점을 기억하세요. 관측 가능성 인프라는 가장 중요한 시스템만큼, 혹은 그 이상으로 강하게 보호하고, 그 인프라가 침해되거나 신뢰할 수 없게 됐을 때를 위한 대비책을 마련해 두세요.</p>

<h2>2. 늘 최신 상태로 유지되는 자산 지도(estate map) 만들기</h2>

<p><em>첫 단계: 지난주 알림(alert)에 나온 호스트·서비스·클라우드 계정 10개를 골라 자산 인벤토리에서 하나씩 찾아보세요. 그중 몇 개가 목록에 올라 있는지, 현재 소유자가 있는지, 자산의 기능이 설명돼 있는지, 무엇과 연결되는지가 나와 있는지 세어 보세요.</em></p>

<p>많은 자산 인벤토리가 불완전하거나, 오래됐거나, 에이전트가 쉽게 접근할 수 없습니다. 이는 공격이 진행되는 동안 시간을 잡아먹습니다. 대응자는 조치하기 전에 침해된 시스템이 무엇이고 어디에 닿을 수 있는지부터 파악해야 하기 때문입니다. 이미 그 답을 갖고 있는 대응자는 훨씬 빠르게 움직일 수 있습니다.</p>

<p>그 답을 준비해 두려면 자산에 대한 완전하고 최신인 지도를 만드세요. 공격자가 노리거나, 침투 경로로 쓰거나, 조직 내부에서 수평 이동(lateral movement)에 쓸 수 있는 모든 것을 포함하세요. 서버와 워크스테이션뿐 아니라 네트워크 장비와 운영 기술(operational technology, OT) 장비도 반드시 넣으세요. 각 자산마다 그것이 무엇인지, 누가 소유하는지, 무슨 일을 하는지, 어떤 데이터를 담고 있는지, 다른 모든 것과 어떻게 연결되는지 기록하세요. OT의 경우 CISA와 파트너 기관들이 낸 <a href="https://www.ic3.gov/CSA/2025/250813.pdf" target="_blank" rel="noopener noreferrer">자산 인벤토리 가이드</a>가 좋은 출발점입니다.</p>

<p>지도를 에이전트가 관리하게 해서 늘 최신으로(evergreen) 유지하세요. 그러면 환경이 바뀌어도 정확하게 유지됩니다. 에이전트는 클라우드 계정, ID 공급자(identity provider), EDR, 네트워크 스캔, 코드 저장소의 데이터를 대조해 맞추고, 조사 과정에서 알게 된 내용으로 지도를 갱신할 수 있습니다.</p>

<p>복잡한 시스템을 만들거나 살 필요는 없습니다. 에이전트가 지도를 만들어 클라우드 오브젝트 스토어, git 저장소, 데이터베이스처럼 이미 갖고 있는 인프라에 저장할 수 있습니다. 이미 인벤토리 시스템이 있다면, 모든 자산 유형을 충분히 자세하게 다루는지, 그리고 에이전트가 접근할 수 있는지 확인하세요. 핵심 인프라 바깥의 장소에 버전 관리되는 지도 백업본을 두세요. 지도는 공격자에게 다음에 어디로 가야 할지 알려 줄 수 있으므로, 안전하게 보호하고 누가, 무엇이 읽을 수 있는지 제한하세요.</p>

<h2>3. 회복력(resilience)과 유연성을 갖춘 인프라 설계하기</h2>

<p><em>첫 단계: 중요한 서비스 하나를 골라, 프로덕션 ID 공급자나 침입자가 갖고 있을 수 있는 어떤 자격 증명(credential)도 쓰지 않고 처음부터 다시 구축하는 데 얼마나 걸리는지 알아보세요.</em></p>

<p>일부 공격은 결국 뚫고 들어올 것이므로, 목표는 침입자가 갈 수 있는 범위와 복구에 걸리는 시간을 제한하는 것입니다.</p>

<p>공격자들도 이 점을 잘 압니다. Mandiant는 랜섬웨어 운영자들이 백업 인프라, ID 서비스, 가상화 관리 평면(management plane)을 <a href="https://services.google.com/fh/files/misc/m-trends-2026-executive-edition-en.pdf" target="_blank" rel="noopener noreferrer">적극적으로 노리고 있다</a>는 사실을 발견했습니다. 불변(immutable) 백업을 별도의 관리 도메인에 두고, 그 자격 증명은 프로덕션 디렉터리에 의존하지 않게 하고, 정해진 일정에 따라 전체 복원을 테스트하세요.</p>

<p>피해 반경(blast radius)을 제한하기 위해, 저희는 서비스 간의 모든 요청을 마치 인터넷에서 온 것처럼 인증하고 인가하라고 <a href="https://claude.com/blog/preparing-your-security-program-for-ai-accelerated-offense" target="_blank" rel="noopener noreferrer">권장합니다</a>. 서비스를 워크로드 ID로 격리하고 네트워크 분할(segmentation)은 최후의 방어선으로 두며, 이그레스(egress)는 기본적으로 차단해서 침해된 호스트가 데이터를 보낼 곳이 거의 없게 하세요. 여러분이 배포하는 에이전트에도 같은 기준을 적용해, 자체 ID와 좁은 권한, 샌드박스를 갖추게 하세요.</p>

<p>유연성은 방어 강화(hardening)만큼 중요합니다. 인프라가 코드로 정의되고 검증된(known-good) 이미지로 빌드된다면, 조사에 필요한 증거를 확보한 뒤 의심스러운 호스트를 정리하는 대신 교체할 수 있습니다. 자격 증명의 수명이 짧고 교체(rotation)가 자동화돼 있다면 빠르게 교체할 수 있습니다. 서명 키, CA 루트, 제3자가 보관하는 시크릿은 따로 계획하세요. 공급업체의 접근 차단, 기능 비활성화, 서비스를 기능 축소(degraded) 모드로 운영하기처럼, 비상시에 쓰고 싶을 스위치를 미리 만들고 테스트해 두세요.</p>

<p>다시 구축할 수 없는 레거시 시스템은 격리하고, 면밀히 모니터링하고, 교체 날짜를 정해 두세요. 한때 비용 때문에 정당화하기 어려웠던 마이그레이션도 <a href="https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects" target="_blank" rel="noopener noreferrer">다시 검토해 볼 만합니다</a>. 모델이 오래된 코드를 읽고, 문서화하고, 빠져 있는 테스트를 작성하고, 마이그레이션이나 재작성이 그 테스트를 통과하도록 하는 일을 점점 더 효율적으로 해내고 있기 때문입니다.</p>

<h2>4. 취약점 대응과 패치 기간 단축하기</h2>

<p><em>첫 단계: 최근의 치명적(critical) 취약점 20개를 골라, 공개 시점부터 프로덕션에서 수정이 검증되기까지 시간이 어디에 쓰였는지 지도로 그려 보세요. 실제로 작업한 시간과, 소유자·승인·테스트 환경·유지보수 시간대를 기다리며 보낸 날들을 구분하세요.</em></p>

<p>Verizon의 최신 <a href="https://www.verizon.com/business/resources/T343/reports/2026-dbir-data-breach-investigations-report.pdf" target="_blank" rel="noopener noreferrer">데이터 유출 조사 보고서(Data Breach Investigations Report)</a>에 따르면, 조직들은 2025년 자사 환경에서 발견된 CISA 알려진 악용 취약점(Known Exploited Vulnerabilities) 가운데 26%만 완전히 해결했으며, 이는 전년도의 38%보다 낮아진 수치입니다. 완전 해결까지 걸린 시간의 중앙값은 32일에서 43일로 늘었습니다. 저희도 <a href="https://www.anthropic.com/research/glasswing-initial-update" target="_blank" rel="noopener noreferrer">Project Glasswing</a>에서 같은 압박을 관찰했습니다. 진척 속도가 취약점을 얼마나 빨리 검증하고, 공개하고, 패치할 수 있느냐에 묶여 있었습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/seven-security-projects-defenders-start-now/glasswing-findings-funnel.png" alt="순서도: 후보 발견 60,727건, 유지관리자에게 보고된 5,279건, 2026년 12월 5일 기준 패치된 1,424건." loading="lazy">
</figure>

<p><em>2026년 12월 5일 기준, Claude 모델은 오픈소스 소프트웨어에서 60,727건의 후보 취약점을 찾아냈습니다. Anthropic은 그중 5,279건을 유지관리자(maintainer)에게 보고했고, 1,424건이 패치됐습니다.</em> <em><a href="https://red.anthropic.com/2026/cvd/" target="_blank" rel="noopener noreferrer">출처</a>.</em></p>

<p>저희는 인터넷에 노출된 시스템의 치명적 결함은 패치가 나온 뒤 24시간 안에, 그 밖에 악용되고 있거나 도달 가능한(reachable) 취약점은 며칠 안에 패치하기를 권장합니다. 그 목표에 이르는 방법이 패치만은 아닙니다. <a href="https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition" target="_blank" rel="noopener noreferrer">이전 글</a>에서 설명했듯이, 설정 변경이나 보안 태세(security posture) 변경만으로 취약점을 완화할 수 있는 경우도 있습니다.</p>

<p>사람들에게 더 빨리 일하라고 요구해서 거기에 도달할 수 있는 조직은 거의 없습니다. 프로세스가 바뀌어야 합니다.</p>

<ul>
  <li>모든 자산과 저장소에 소유자를 지정해서, 발견 사항이 자동으로 전달되게 하세요.</li>
  <li><a href="https://www.first.org/cvss/" target="_blank" rel="noopener noreferrer">CVSS</a> 점수만으로 우선순위를 정하지 말고, <a href="https://www.first.org/epss/" target="_blank" rel="noopener noreferrer">EPSS</a>와 <a href="https://www.cisa.gov/resources-tools/resources/stakeholder-specific-vulnerability-categorization-ssvc" target="_blank" rel="noopener noreferrer">SSVC</a> 같은 입력을 활용해 여러분 환경에서의 악용 여부와 도달 가능성을 기준으로 정하세요.</li>
  <li>OS 업데이트, 의존성 보안 수정, 베이스 이미지 재빌드처럼 사전 승인되는 변경 유형을 합의해 두고, 변경 위원회(change board) 같은 느린 절차 없이 배포되게 하세요.</li>
  <li>일상적인 의존성 업데이트에서는 버전을 고정(pin)하고, 새 릴리스를 도입하기 전에 적당한 기간을 기다려서 침해된 패키지를 자동으로 배포하는 일이 없게 하세요. 업그레이드 전에는 소프트웨어 구성 분석(Software Composition Analysis, SCA) 도구로 의존성의 알려진 위험을 스캔하세요.</li>
  <li>자동화된 테스트, 카나리 배포, 빠른 롤백에 투자하세요. 팀이 패치를 망설이는 건 장애가 두렵기 때문이고, 이를 해결하는 방법은 잘못된 패치를 싸게 잡아내고 되돌릴 수 있게 만드는 것입니다. 위에서 권장한 회복력 작업이 여기서 결정적입니다. 빠르게 롤백하거나 다시 구축할 수 있다면, 에이전트가 더 많은 패치를 배포하도록 자신 있게 맡길 수 있습니다.</li>
  <li>실행 중인 시스템에서 수정을 검증하세요. 닫힌 티켓은 취약점이 사라졌다는 증거가 아닙니다.</li>
</ul>

<p>AI는 발견 사항의 중복을 제거하고 검증하며, 빠져 있는 테스트를 작성하고, 수정안을 제안하는 식으로 각 단계에서 도움을 줄 수 있습니다. 위험이 낮은 시스템부터 시작해, 수정이 얼마나 자주 유효하게 유지되는지 측정하고, 근거가 뒷받침하는 만큼 범위를 넓히세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/seven-security-projects-defenders-start-now/defenders-loop.png" alt="방어자의 순환: 위협 모델과 샌드박스가 발견, 검증, 분류(triage), 패치의 순환을 뒷받침한다." loading="lazy">
</figure>

<p><em>위협 모델과 샌드박스에 대한 한 번의 투자가 발견, 검증, 분류(triage), 패치로 이어지는 반복 순환을 뒷받침합니다. <a href="https://claude.com/resources/articles/using-llms-to-secure-source-code" target="_blank" rel="noopener noreferrer">출처</a>.</em></p>

<p>패치가 아예 없는 때도 있을 겁니다. VulnCheck에 따르면 2025년에 처음 악용이 확인된 취약점 가운데 <a href="https://www.vulncheck.com/blog/state-of-exploitation-2026" target="_blank" rel="noopener noreferrer">거의 29%</a>가 CVE가 공개된 당일이나 그 이전에 이미 공격받고 있었습니다. 기능 비활성화든, 접근 제한이든, 시스템을 오프라인으로 내리는 것이든, 몇 시간 안에 적용할 수 있는 완화 조치가 무엇인지 미리 정해 두세요. 공급업체에 수정을 얼마나 빨리 내놓는지 물어보고, 그 답을 계약서에 명시하세요.</p>

<h2>5. 모든 변경에 AI 보안 리뷰와 위협 모델링 의무화하기</h2>

<p><em>첫 단계: 여러분 코드에서 발견된 최근 취약점 10개를 골라, 그 취약점을 들여온 풀 리퀘스트(pull request)에 에이전트 리뷰를 돌려 보세요. </em>에이전트가 잡아낸 개수가, 리뷰를 의무화했다면 그 작업 중 얼마를 막을 수 있었는지를 보여 줍니다.</p>

<p>4월에 저희는 <a href="https://claude.com/blog/preparing-your-security-program-for-ai-accelerated-offense" target="_blank" rel="noopener noreferrer">CI에 AI 코드 리뷰를 추가하고</a>, 확신도가 높은 보안 발견 사항이 있으면 머지를 막으라고 권했습니다. 다른 에이전트가 작성한 것까지 포함해 모든 풀 리퀘스트에 에이전트 보안 리뷰를 의무화하고, 코드형 인프라(infrastructure as code)와 파이프라인 설정도 대상에 넣으세요. 먼저 몇몇 저장소에서 권고(advisory) 모드로 돌리며 개발자들이 발견 사항을 신뢰할 때까지 조정하고, 그다음 예외 경로를 기록으로 남기는 필수 검사(required check)로 전환하세요.</p>

<p>저장소마다 위협 모델을 두고, 그 모델에 영향을 주는 변경이 있으면 같은 풀 리퀘스트에서 위협 모델도 갱신하세요. 많은 팀이 설계 시점에 위협 모델링을 한 번 하고 끝내는데, 코드가 바뀌면서 그 문서는 낡아 갑니다. 아직 위협 모델이 없다면 <a href="https://claude.com/marketplace/plugins/claude-security" target="_blank" rel="noopener noreferrer">Claude Security 플러그인</a>(베타)이 코드를 읽고 검토용 초안을 만들어 줄 수 있습니다.</p>

<p>에이전트는 각 변경을 위협 모델과 비교해, 모델이 다루지 않는 새로운 진입점, 데이터 흐름, 의존성, 신뢰 경계(trust boundary)를 표시하고, 작성자가 승인할 갱신안 초안을 만들 수 있습니다. 최신 위협 모델은 리뷰하는 에이전트에게도 어떤 발견 사항이 중요한지 가려낼 컨텍스트를 줍니다.</p>

<h2>6. 더 빠르고 겹쳐서 일어나는 사고에 대비하기</h2>

<p><em>첫 단계: 사고 대응 계획에서 사람이 직접 조치해야 하는 단계를 나열하세요. 각 단계마다, 미리 결정해 둘 수 있는지, 당직자에게 위임할 수 있는지, 아니면 에이전트가 준비해 두고 사람은 승인이나 거부만 하면 되게 할 수 있는지 물어보세요.</em></p>

<p>많은 계획이 한 번에 사고 하나, 그리고 체계를 갖추는 데 하루 이틀의 여유를 전제합니다. Palo Alto Networks Unit 42가 조사한 사례 중 <a href="https://www.paloaltonetworks.com/resources/research/unit-42-incident-response-report" target="_blank" rel="noopener noreferrer">가장 빠른 4분의 1</a>에서는 공격자가 최초 접근부터 데이터 유출(exfiltration)까지 72분 만에 도달했습니다. CrowdStrike는 2025년에 범죄 침입자들이 처음 침해한 시스템에서 다른 시스템으로 옮겨 가는 데 <a href="https://www.crowdstrike.com/en-us/press-releases/2026-crowdstrike-global-threat-report/" target="_blank" rel="noopener noreferrer">평균 29분</a>이 걸렸고, 가장 빠른 경우는 27초였다는 사실을 발견했습니다. 누군가 티켓을 열어 보기도 전에, 심각도 낮은 알림이 심각한 사고로 번질 수 있습니다.</p>

<p>어떤 격리(containment) 조치를 자동으로 실행할지, 어떤 조치를 당직 대응자가 혼자 취할 수 있는지, 어떤 조치에 에스컬레이션이 필요한지 정하고 문서화하세요. 세션 폐기나 노트북 격리는 되돌리기 쉬워서 자동화하기 좋은 후보입니다. 매출을 내는 시스템을 내리는 건 비즈니스 결정이며, 비즈니스 쪽이 사고가 나기 전에 기준치를 기록해 두고 그 결정을 내려야 합니다.</p>

<p>임원이 추가 숙고 없이 쉽게 판단할 수 있도록, 미리 할 수 있는 일은 다 해 두세요. 에이전트는 증거 수집, 타임라인 구성, 업데이트 초안 작성에 잘 맞습니다. 주요 격리 결정, 공개(disclosure), 고객에게 무엇을 알릴지는 여전히 사람이 맡아야 합니다.</p>

<p>대응에 쓰는 도구를 잃는 상황에도 대비하세요. 대역 외(out-of-band) 커뮤니케이션 수단, 비상용(break-glass) 계정, 런북과 연락처 목록의 오프라인 사본을 마련하세요. 사고 대응 전문 업체와 외부 법률 자문과 리테이너(retainer) 계약을 맺어 두고, 통지 기한을 파악해 두세요. 대응에 AI를 쓴다면 사고 데이터에 쓰도록 승인돼 있는지 확인하고, 지금 바로 Anthropic 사이버 검증 프로그램(Cyber Verification Program)의 <a href="https://www.anthropic.com/news/cyber-verification-program" target="_blank" rel="noopener noreferrer">Defense Access</a>를 신청하세요.</p>

<p>사고 대응에 관여하는 핵심 인력과 함께 연습 훈련을 하세요. 앞선 가이드에서 저희는 <a href="https://claude.com/blog/preparing-your-security-program-for-ai-accelerated-offense" target="_blank" rel="noopener noreferrer">같은 주에 사고 다섯 건이 터지는</a> 테이블탑(tabletop) 훈련을 제안했는데, 지금도 그게 맞는 훈련이라고 생각합니다. 법무, 커뮤니케이션, 그리고 어려운 결정을 내려야 할 임원들을 포함하고, 핵심 공급업체나 여러분의 ID 공급자가 침해당하는 시나리오도 넣으세요. <a href="https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages" target="_blank" rel="noopener noreferrer">CISA의 테이블탑 훈련 패키지</a>와 <a href="https://csrc.nist.gov/pubs/sp/800/61/r3/final" target="_blank" rel="noopener noreferrer">NIST SP 800-61 Rev. 3</a>가 좋은 출발점입니다.</p>

<h2>7. 양자내성암호(post-quantum cryptography)로의 전환 앞당기기</h2>

<p><em>첫 단계: 양자내성암호(PQC) 마이그레이션의 소유자를 지정하고, 키 교환과 서명을 모두 포괄하는 인벤토리 작업을 시작하세요.</em></p>

<p>이달 초 미국 정부는 조직들에 가능한 한 빨리 NIST의 양자내성 표준으로 옮겨 가라고 촉구했고, 저희도 업계의 다른 이들과 함께 그 지침을 <a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography" target="_blank" rel="noopener noreferrer">강력히 지지했습니다</a>. <a href="https://www.anthropic.com/news/joint-statement-cryptography" target="_blank" rel="noopener noreferrer">OpenAI와의 공동 성명</a>에 더 자세한 배경이 있으며, 저희 자체 마이그레이션을 2027년 상반기로 앞당기고 중요한 시스템은 그보다 일찍 마치겠다는 계획도 담겨 있습니다.</p>

<p><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" target="_blank" rel="noopener noreferrer">NSA의 지침</a>은 국가 안보 시스템(National Security Systems)을 대상으로 쓰였지만, 어떤 보안 팀에게든 좋은 출발점입니다. 애플리케이션, 인프라, 공급업체 전반에서 암호를 어디에 쓰고 있는지 인벤토리를 만드는 것부터 시작하고, 그다음 위험을 평가하고, 우선순위를 정하고, 변경하세요. 에이전트는 코드와 설정에서 암호 라이브러리, 알고리즘, 인증서를 스캔해 검색 작업의 상당 부분을 맡을 수 있고, 시스템이 바뀌어도 인벤토리를 최신으로 유지할 수 있습니다.</p>

<p><a href="https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final" target="_blank" rel="noopener noreferrer">암호 민첩성(crypto agility)</a>에 관한 NIST의 문서는 큰 재작업 없이 알고리즘을 바꿔 끼울 수 있는 시스템으로 전환하는 방법을 다루는데, 이는 좋은 생각입니다. 암호의 상당 부분은 여러분이 구매한 제품 안에 들어 있으므로, 공급업체에도 일정을 물어보세요.</p>

<p>이 작업은 이 글의 다른 프로젝트들에 달려 있습니다. 좋은 인벤토리, 자동화된 인증서·키 교체, 그리고 프로덕션으로 가는 빠르고 안전한 경로가 모두 마이그레이션 기간을 줄여 줍니다.</p>

<h2>지금 시작하세요</h2>

<p>이 프로젝트들은 모두 시간이 걸리고, 바로 그 때문에 지금 시작해야 합니다. 각 프로젝트에 지정된 소유자, 예산 항목, 추적할 지표를 하나씩 정하세요.</p>

<ol>
  <li><strong>관측 가능성: </strong>사고 대응 질문 10개에 답하는 데 걸리는 시간.</li>
  <li><strong>자산 지도:</strong> 소유자가 검증되고 최근에 갱신된 자산의 비율.</li>
  <li><strong>회복력:</strong> 중요한 서비스를 처음부터 다시 구축하는 데 걸리는 시간.</li>
  <li><strong>패치:</strong> 공개 시점부터 프로덕션에서 수정이 검증되기까지 걸린 시간의 중앙값.</li>
  <li><strong>보안 리뷰:</strong> 필수 에이전트 리뷰와 최신 위협 모델을 갖춘 저장소의 비율.</li>
  <li><strong>사고 대응:</strong> 가장 최근의 실제 사고나 실전 훈련에서 첫 알림부터 격리까지 걸린 시간.</li>
  <li><strong>PQC:</strong> 암호 인벤토리가 포괄하는 시스템의 비율.</li>
</ol>

<p>숫자가 마음에 들지 않더라도 지금 어디에 서 있는지 측정하고, 그 결과를 경영진과 이사회에 공유하세요. 여러분 자신의 기준선(baseline)이 대개 예산 요청에서 가장 유용한 근거가 됩니다.</p>

<p>저희는 장기적으로 AI가 <a href="https://www.anthropic.com/news/anthropic-cyber-mission" target="_blank" rel="noopener noreferrer">방어에 유리하게</a> 작용할 것이라는 낙관을 유지합니다. 에이전트가 얼마나 도움이 될지는 에이전트가 닿을 수 있는 데이터와 여러분이 변경을 얼마나 안전하게 배포할 수 있는지에 달려 있으며, 이 일곱 가지 프로젝트는 그 둘을 모두 개선하는 것을 목표로 합니다.</p>

<p><em>여러분 조직에서 무엇을 시도해 봤는지, 무엇이 효과가 있었고 무엇이 없었는지, 어디에 아직 지원이 필요한지 듣고 싶습니다. 담당 어카운트 팀에 연락하시거나 <a href="mailto:cyber-defenders@anthropic.com">cyber-defenders@anthropic.com</a>으로 메일을 보내 주세요.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
