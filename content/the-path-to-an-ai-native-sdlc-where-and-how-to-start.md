---
slug: "the-path-to-an-ai-native-sdlc-where-and-how-to-start"
title: "AI 네이티브 SDLC로 가는 길: 어디서, 어떻게 시작할까"
nav: "AI 네이티브 SDLC 시작하기 · Louis Claxton, 플레이북 후속편 “어떻게 시작하나요?”, 사전 조건 6가지(매주 실제 업무에 Claude Code·Stripe 1,370명 무설정 배포, 저장소 지도+짧은 CLAUDE.md·Claude Ship은 GitHub+Team/Enterprise·ZDR/HIPAA/CMEK 불가, 텔레메트리, 샌드박스 권한 프롬프트 84%↓, 명령 하나로 테스트·검증 스킬·MCP, DRI+챔피언), 1단계 목표(속도 1·품질 1, 예: 30일 내 티켓→배포 중앙값 20→15일·회귀율 유지, Claude Code 팀 PR 2배·되돌림 40%↓, Intercom, Salesforce effective output, 위험 3등급 탐색/일상/핵심, Claude Approvals 분류기, Block “병합·배포는 사람”, /eval-builder 작은 평가 세트, 책임자 5역할), 2단계 병목(단계별 대기 측정 표, 크롤·워크·런, 단계별 흔한 문제·진행 표: intent.md·spec.md·auto 모드·/verify·/ship·PR Steward·Claude Security·Claude Tag), 3단계 해결(워크숍 체크리스트 6개, 섀도 모드 먼저, 30일 2×2 판정, 표준 공유·관리형 설정), 다음 병목은 테스트·CI, FAQ 7개(마크다운 이전·코드 안 읽기·레거시·모노레포·여러 저장소·여러 팀)"
main: "Claude blog"
cat: "Best practices"
date: "2026-12-17"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: left;\n    margin-top: 10px; line-height: 1.6; }\n  .lede { color:#333; font-size: 1.05rem; }\n  .toc { border:1px solid var(--line); border-radius:8px; padding:14px 18px; margin: 16px 0 24px; }\n  .toc p { margin:0 0 6px; font-weight:600; }\n  .toc ol { margin:0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 20px 0; }\n  .callout .label { color: var(--accent); font-weight: 600; font-size: 0.85rem;\n    text-transform: uppercase; letter-spacing: .03em; }\n  .callout h3 { margin: 4px 0 8px; }\n  .callout p:last-child { margin-bottom: 0; }\n  .tbl { overflow-x:auto; margin: 20px 0 20px; }\n  table { border-collapse: collapse; width: 100%; font-size: 0.93rem; }\n  th, td { border-bottom: 1px solid var(--line); padding: 8px 12px; text-align: left; vertical-align: top; }\n  th { border-bottom: 2px solid #d1cfc5; font-weight: 600; }\n  td p { margin: 0 0 8px; }\n  td p:last-child { margin-bottom: 0; }\n  .checklist { list-style: none; padding-left: 0; }\n  .checklist li { padding-left: 28px; position: relative; }\n  .checklist li::before { content: \"☐\"; position: absolute; left: 4px; top: 0; color: var(--accent); }\n  .related { list-style: none; padding-left: 0; }\n  .related li { border:1px solid var(--line); border-radius:8px; padding:10px 14px; }\n  .related .d { color: var(--muted); font-size: 0.82rem; display:block; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 29514
---

<!-- rendered HTML -->
<header>
  <h1>AI 네이티브 SDLC로 가는 길: 어디서, 어떻게 시작할까</h1>
  <div class="meta">
    2026년 12월 17일
    · 카테고리: Best practices
    · 글쓴이: Louis Claxton
    · 읽는 시간: 16분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start">The path to an AI-native SDLC: where and how to start</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede">Claude Code로 AI 네이티브 SDLC(소프트웨어 개발 수명 주기)를 만들기 시작하는 방법: 사전 조건을 갖춘 뒤, 목표를 정하고, 가장 오래 기다리는 단계를 찾고, 병목 하나를 해결하는 세 단계.</p>

<nav class="toc">
  <p>목차</p>
  <ol>
    <li><a href="#before-you-begin-the-pre-requisites">시작하기 전에: 사전 조건</a></li>
    <li><a href="#step-1-agree-on-your-overall-targets">1단계: 전체 목표에 합의하기</a></li>
    <li><a href="#step-2-find-your-bottleneck">2단계: 병목 찾기</a></li>
    <li><a href="#step-3-fix-the-bottleneck-you-picked">3단계: 고른 병목 해결하기</a></li>
    <li><a href="#your-reward-for-all-this-hard-work-a-new-bottleneck">이 모든 수고의 보상은? 새로운 병목</a></li>
    <li><a href="#acknowledgements">감사의 말</a></li>
    <li><a href="#addendum-frequent-questions">부록: 자주 묻는 질문</a></li>
  </ol>
</nav>

<p>Claude.com에서 가장 많이 읽힌 글인 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook" target="_blank" rel="noopener noreferrer">AI 네이티브 SDLC 플레이북(AI-native SDLC playbook)</a>은 각 단계(계획, 설계, 구축, 테스트, 배포, 유지보수)가 AI로 완전히 뒷받침될 때 기업의 소프트웨어 개발 수명 주기가 어떤 모습인지에 대한 포괄적이고 실용적인 청사진을 제시합니다. 목표는 한 단계에서 얻은 가속이 다른 단계에서 막히지 않도록 하는 것입니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/01-work-waits.gif" alt="작업이 SDLC 여섯 단계를 거쳐 흐르는 애니메이션 다이어그램. 구축(Build) 단계에서는 코드가 몇 분 만에 작성되지만, 배포(Deploy) 단계에서 리뷰 대기열, 변경 심의 위원회(change board), 릴리스 창 때문에 며칠씩 기다린다." loading="lazy">
  <figcaption><em><strong>한 단계만 빨라져서는 충분하지 않습니다.</strong> AI 지원 코딩은 더 많은 작업을 움직이게 하지만, 그 작업은 코드 리뷰와 릴리스 증빙 단계에서 밀려 쌓입니다.</em></figcaption>
</figure>

<p>이 플레이북은 빠르게 움직이는 <a href="https://claude.dev/blog/solving-code-review-at-anthropic/" target="_blank" rel="noopener noreferrer">Anthropic에서의 경험</a>과, 야심 찬 전환을 진행 중인 대규모 규제 산업 기업들과 함께한 작업을 바탕으로 작성되었습니다. 거버넌스와 감사 가능성(auditability)은 각 단계의 필수 구성 요소였습니다.</p>

<p>발행 이후 두 가지 이유로 이 가이드를 더 확장하게 되었습니다.</p>
<ol>
  <li>성숙도, 기술 부채, 예산, 조직 구조가 서로 다른 더 많은 팀과 함께 일하게 되었습니다.</li>
  <li><a href="https://claude.com/product/claude-ship" target="_blank" rel="noopener noreferrer">Claude Ship</a>을 출시하고 <a href="https://claude.com/product/claude-security" target="_blank" rel="noopener noreferrer">Claude Security</a>를 크게 업데이트했습니다. 이로써 팀이 구축부터 유지보수까지의 프로세스를 간소화하기 위해 도입할 수 있는 선택지가 더 늘어났습니다.</li>
</ol>

<p>최종 상태를 이해하기에는 원래 글과 무료 <a href="https://academy.claude.com/courses/ai-native-sdlc-playbook" target="_blank" rel="noopener noreferrer">Claude Academy 강좌</a>가 여전히 가장 좋은 자료입니다. 이 글은 이 주제에 관해 기술 리더와 비즈니스 리더에게서 가장 자주 들은 질문, 즉 “어떻게 시작해야 하나요?”를 더 깊이 다룹니다.</p>

<p>이 진화를 위한 사전 조건과, 의미 있는 진전을 보여 주고(그리고 그 진전을 계속 쌓아 갈 수 있도록) 어디서 시작할지 정하는 세 단계를 다루겠습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/02-three-steps.png" alt="Claude Code를 처음 쓰는 단계에서 AI 네이티브 SDLC까지 가는 세 단계 다이어그램. 시작하기 전에: 팀의 습관으로 만들기. 1단계: 목표에 합의하기. 2단계: 병목 찾기. 3단계: 고른 병목 해결하기. 첫 변경이 배포된 뒤에는 병목 하나를 없애고 다음 병목을 찾는다." loading="lazy">
</figure>

<p>모든 것을 한꺼번에 바꿀 필요는 없습니다. 작업이 가장 오래 기다리는 단계를 찾아 한 팀과 함께 해결한 다음, 다음 단계로 넘어가세요. 사전 조건부터 시작해 보겠습니다.</p>

<h2 id="before-you-begin-the-pre-requisites">시작하기 전에: 사전 조건</h2>

<p>적어도 한 팀에 대해 다음 문장들이 사실이라면 1단계를 시작할 준비가 된 것입니다.</p>

<p><strong>1. 팀이 매주 실제 업무에 Claude Code를 사용한다</strong>. <strong>다시 말해 구축(build) 단계가 가장 먼저 시작됩니다.</strong> Claude Code를 처음 도입한다면 설정을 쉽게 만드세요. <a href="https://claude.com/customers/stripe" target="_blank" rel="noopener noreferrer">Stripe는 Claude Code를 엔지니어 1,370명에게 배포</a>했는데, 모든 개발자의 컴퓨터에서 바로 작동하는 무설정(zero-configuration) 방식이었습니다.</p>

<p><strong>2. 에이전트가 코드베이스와 티켓 시스템을 읽고 확인할 수 있다.</strong> Claude가 전체 맥락을 가지고 작업하기 쉬운 저장소(repo)부터 시작하세요. 예를 들어 수정·병합을 거친 저장소 지도(repo map)와 짧은 공용 <code>CLAUDE.md</code>가 있는 저장소입니다. 그곳의 모든 세션을 추적할 수 있도록 해 두어야 이후 단계에서 반복 개선에 쓸 평가(eval)를 만들 수 있습니다. 또한 Claude는 코딩 팀이 쓰는 도구에 연결할 수 있어야 합니다. 사내 도구든 서드파티 플러그인이든 마찬가지입니다.</p>

<p>여러 기능이 여러분의 스택에서 어떻게 작동하는지도 검토해야 합니다. 예를 들어 <a href="https://claude.com/resources/articles/code-review-is-now-generally-available" target="_blank" rel="noopener noreferrer">Code Review</a>는 <a href="https://claude.com/product/claude-ship" target="_blank" rel="noopener noreferrer">Claude Ship</a>의 일부이며, GitHub 저장소와 Claude Team 또는 Enterprise 플랜이 필요합니다. Claude Ship은 데이터 무보존(Zero Data Retention), HIPAA 구성, 고객 관리형 암호화 키(customer-managed encryption keys)와 함께 쓸 수 없습니다. 팀이 Claude를 직접 쓰는지 클라우드 제공업체를 통해 쓰는지 파악하세요. 무엇이 반드시 사내 네트워크 안에 머물러야 하는지 확인하세요. 일부 기능은 <a href="https://code.claude.com/docs/en/feature-availability" target="_blank" rel="noopener noreferrer">제공업체에 따라 달라지므로</a>, 도구를 고르기 전에 이 부분을 결정하세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/03-claude-ship.gif" alt="Claude Ship 애니메이션 다이어그램. Code Review가 PR에서 문제를 찾고, PR Steward(베타)가 수정 사항을 푸시하며, Claude Approvals(베타)가 팀 정책에 따라 승인해 PR이 병합 준비 상태가 된다." loading="lazy">
</figure>

<p><strong>3. Claude Code 세션이 이미 모니터링하고 있는 시스템으로</strong> <a href="https://code.claude.com/docs/en/monitoring-usage" target="_blank" rel="noopener noreferrer"><strong>텔레메트리를 내보낸다</strong></a><strong>.</strong> 팀별 사용량, 비용, 도구 실패를 볼 수 있습니다. 이 데이터는 병목을 찾고, 비즈니스 케이스를 만들고, 기술적 문제를 빠르게 잡는 데 도움이 됩니다.</p>

<p><strong>4. 에이전트에게 더 많은 자율성을 주기 전에, 에이전트가 접근할 수 있는 범위에 제한을 둔다</strong>. Claude Code의 샌드박스는 셸 명령이 쓸 수 있는 위치와 접속할 수 있는 사이트를 제한합니다. 사내 사용에서 샌드박스는 <a href="https://www.anthropic.com/engineering/how-we-contain-claude" target="_blank" rel="noopener noreferrer">권한 확인 프롬프트를 84% 줄였습니다</a>. Anthropic 엔지니어들은 원격 가상 머신(VM)에서 코딩하며, 그곳에서 에이전트는 <a href="https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle" target="_blank" rel="noopener noreferrer">승인된 목적지 목록에만</a> 접속할 수 있습니다. <a href="https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents" target="_blank" rel="noopener noreferrer">코딩 에이전트 보안을 위한 기업 가이드(The enterprise guide to securing coding agents)</a>에 자세한 모범 사례가 있습니다.</p>

<p><strong>5. 기술적으로 성공할 준비가 되어 있다.</strong> 테스트와 빌드가 명령 하나로 실행되어 Claude가 스스로 작업을 확인할 수 있습니다. 손으로 반복하는 코드 점검이 있다면 그것을 <a href="https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills" target="_blank" rel="noopener noreferrer">검증 스킬(verification skill)</a>로 만드세요. Claude가 팀이 설계한 도구, 예를 들어 <a href="https://code.claude.com/docs/en/mcp" target="_blank" rel="noopener noreferrer">MCP 서버</a>를 통해 적어도 하나의 사내 시스템을 조회할 수 있어야 합니다. 이렇게 하면 Claude가 여러분의 스택, 회사, 도메인에 대한 내부 지식을 갖게 됩니다.</p>

<p><strong>6. 직접 책임자(DRI, directly responsible individual)</strong> 또는 특정 팀이 도입을 책임지고, 고위 리더 한 명이 전체 이니셔티브의 챔피언 역할을 맡기로 동의했다.</p>

<h2 id="step-1-agree-on-your-overall-targets">1단계: 전체 목표에 합의하기</h2>

<p>엔지니어링, 보안, 제품, 릴리스 조직이 같은 목표와 원하는 결과에 맞춰져 있어야 합니다. 그렇지 않으면 팀들이 서로 엇갈린 방향으로 일하기 시작할 수 있습니다. 단계별 목표를 따로 둘 수도 있지만, 전체 목표는 노력과 범위를 집중시키는 데 도움이 됩니다.</p>

<h3>측정할 수 있는 목표를 정하세요</h3>

<p>속도에 관한 숫자 하나와 품질에 관한 숫자 하나를 고르세요. 첫 번째 숫자는 병목을 찾아 주고, 두 번째 숫자는 늘어난 속도가 최종 결과물의 무결성을 깎아서 나온 것이 아님을 보장합니다.</p>

<div class="callout">
  <span class="label">예시</span>
  <h3>효과적인 목표 설정의 예</h3>
  <p>앞으로 30일 동안, 티켓 생성부터 배포까지 걸리는 일수의 중앙값을 20일에서 15일로 줄이되, 회귀율(되돌린 PR 수를 병합된 전체 PR 수로 나눈 값)은 늘어나지 않게 한다.</p>
</div>

<p>Claude Code 팀의 목표는 <a href="https://claude.dev/blog/solving-code-review-at-anthropic/" target="_blank" rel="noopener noreferrer">대부분의 PR이 (작성자를 포함해) 많아야 한 사람만 관여한 채로 병합되도록</a> 하면서, 되돌림(revert)이나 장애가 늘어나지 않게 하는 것이었습니다.</p>

<p>6월부터 9월까지 Claude Code 코드베이스에 병합된 PR은 두 배 넘게 늘었고, 되돌려야 했던 비율은 40% 넘게 떨어졌습니다.</p>

<p><a href="https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe" target="_blank" rel="noopener noreferrer">Intercom</a>은 조금 다른 속도·품질 지표를 썼습니다. R&amp;D 전체 인원의 평균 병합 PR 수와, 코드 변경으로 인한 장애로 발생한 다운타임입니다.</p>

<div class="callout">
  <span class="label">참고</span>
  <h3>PR을 지표로 쓸 때의 장단점</h3>
  <p>PR은 대부분의 팀이 쉽게 구할 수 있는 지표이고 생산성의 방향을 짐작하게 해 주지만, 완벽하지는 않습니다. 속도 측면에서는 전달된 코드의 가치를 더 잘 측정하려는 유효 산출량(effective output) 같은 지표에 집중하기 시작하는 조직이 늘고 있습니다. 예를 들어 Salesforce가 Stanford와 함께 만든 <a href="https://www.salesforce.com/news/stories/agentic-shift-for-salesforce-engineers/" target="_blank" rel="noopener noreferrer">유효 산출량(effective output)</a> 지표는 각 커밋의 품질, 복잡도, 노력을 살펴봅니다.</p>
</div>

<h3>위험 수준을 정하세요</h3>

<p>조직마다 위험을 측정하고 감내하는 방식이 다릅니다. 이 단계가 꼭 필요한 이유는, 품질 목표와 마찬가지로 어떤 병목을 제거할 수 있는지에 필요한 제약을 걸어 주기 때문입니다.</p>

<p>시니어 엔지니어와 통제 책임자(control owner)에게 최근 변경들을 탐색(exploration), 일상(routine), 핵심(critical)의 세 목록으로 근거와 함께 분류해 달라고 하세요. 이상적으로는 업계 규제와 영향 범위에 대한 검토, 그리고 과거 장애·이슈·되돌림·후속 수정(fix-forward) 데이터를 바탕으로 결정해야 합니다.</p>

<p>뻔한 말일 수 있지만, 팀이 더 많은 변경을 더 적은 사람 승인으로 처리하는 방향으로 옮기려 하지 않는다면 병목은 그대로 남습니다. 이것이 명시적인 목표가 되어야 합니다. 하지만 흔한 오해는 이것이 기업이 더 많은 위험을 떠안는다는 뜻이라는 것입니다.</p>

<p>모든 변경이 같은 수준의 리뷰를 받는다면 병목은 그대로 남습니다. 목표는 리뷰어가 가장 위험한 변경에 집중하게 하고, 데이터가 뒷받침하는 만큼 위험이 낮은 변경의 리뷰를 가볍게 하는 것입니다.</p>

<p>그곳에 이르는 출발점은 더 강력한 안전장치입니다. 변경을 모니터링하는 가드레일을 마련하고, 승인을 줄이기 전에 AI로 리뷰어의 부담을 줄이세요(예: 코드 리뷰).</p>

<p><a href="https://claude.dev/blog/our-prs-doubled-every-45-days/" target="_blank" rel="noopener noreferrer">우리 PR은 45일마다 두 배로 늘었다. 코드 리뷰는 이렇게 따라잡았다(Our PRs doubled every 45 days. Here's how code review kept up)</a>에서 설명했듯이, Claude Code 팀은 제품과 위험에 대한 설명을 바탕으로 위험한 변경을 식별하는 분류기(classifier)를 사용했습니다(현재 베타인 <a href="https://code.claude.com/docs/en/approvals-classifiers" target="_blank" rel="noopener noreferrer">Claude Approvals</a>로 이 작업을 할 수 있습니다). 또한 위험을 더 작은 구성 요소에 격리하기 위해 Claude Code CLI의 시작 경로(startup path)를 줄이기 시작하는 등의 설계 선택도 했습니다.</p>

<div class="callout">
  <span class="label">참고</span>
  <h3>여전히 사람이 모든 변경을 승인할 수 있습니다</h3>
  <p>이 목록은 그 사람이 얼마나 꼼꼼히 봐야 하는지를 알려 줍니다. 같은 마이그레이션이라도 어떤 코드베이스에서는 위험이 낮고 다른 코드베이스에서는 위험이 높을 수 있습니다. 3단계에서 위험이 낮은 변경이 더 적은 승인으로도 안전한지 시험해 볼 수 있습니다.</p>
  <p>예를 들어 Block은 마이그레이션 한 번에 에이전트가 조율한 풀 리퀘스트(PR) 천 개를 병합할 수도 있습니다. 그러나 Block의 AI 역량 책임자는 이렇게 말합니다. <a href="https://claude.com/resources/articles/how-block-orchestrates-claude-fable-across-thousands-of-pull-requests" target="_blank" rel="noopener noreferrer">“main 브랜치로의 병합과 프로덕션 배포는 항상 사람에게 맡깁니다.”</a></p>
</div>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/04-risk-tiers.png" alt="팀 코드의 위험 등급 세 가지를 위험이 낮은 것부터 높은 것 순으로 보여 주는 다이어그램. 탐색(프로토타입, 일회용 스크립트 등): 사람은 결과물을 리뷰한다. 일상(작고 테스트가 잘 된 변경 등): 사람은 테스트 결과와 발견 사항을 리뷰한다. 핵심(결제, 인증 등): 사람은 스펙부터 릴리스까지 모든 단계를 리뷰한다." loading="lazy">
</figure>

<h3>작은 평가 세트를 만드세요</h3>

<p>평가(eval)는 팀에게 무엇이 올바른 결과인지를 정의하는 테스트 케이스입니다. 저장소에서 찾아보세요. 저희는 장애를 일으켰던 과거 PR과 그 되돌림·후속 수정을 바탕으로 <a href="https://claude.dev/blog/solving-code-review-at-anthropic/#how-we-make-the-reviewer-better" target="_blank" rel="noopener noreferrer">리뷰어의 평가 세트를 만들었습니다</a>. 그 코드를 아는 엔지니어들이 각 버그를 확인했습니다. <a href="https://code.claude.com/docs/en/eval-builder" target="_blank" rel="noopener noreferrer"><code>/eval-builder</code></a>(베타)는 여러분의 PR로 평가 세트를 만드는 것을 도와줍니다. 다음부터 시작하세요.</p>
<ul>
  <li>장애, 되돌림, 후속 수정</li>
  <li>리뷰에서 놓친 버그</li>
  <li>실제 문제를 찾아낸 리뷰 코멘트</li>
</ul>

<p>세션 기록(transcript)을 저장하고 있다면, Claude에게 그것을 보여 주고 평가하려는 스킬이나 워크플로를 엔지니어들이 실제로 어떻게 썼는지 물어보세요. Claude는 사람들이 맡긴 과제, 사람들이 Claude를 바로잡은 지점, 관련된 모델·설정·비용을 뽑아낼 수 있습니다. 바로잡은 지점들은 좋은 테스트 케이스가 됩니다.</p>

<p>작은 표본을 첫 평가 세트로 쓰세요. Claude의 작업을 여러분의 코드와 리뷰어를 기준으로 시험하세요. 이 단계는 짧게 끝내세요.</p>

<h3>책임자를 지정하세요</h3>

<p>대부분의 조직에는 다음이 필요합니다.</p>
<ul>
  <li>엔지니어링, 보안, 보증(assurance)을 아우르는 <strong>임원 스폰서</strong>. 이 사람은 우선순위에 대한 DRI이며, 모든 팀에 하나의 접근 방식을 적용하기로 동의합니다.</li>
  <li>스펙과 의도(intent)를 책임지는 <strong>프로덕트 오너</strong>. 의도는 무엇을 만들지를 서술합니다.</li>
  <li>리뷰 정책을 작성하는 <strong>테크 리드</strong>.</li>
  <li>처음부터 함께하는 <strong>보안 리드</strong>. Claude Code의 <a href="https://code.claude.com/docs/en/claude-security" target="_blank" rel="noopener noreferrer">보안 도구</a>는 현재 쓰고 있는 스캐너에 더해 실행됩니다. 관리형 제품을 쓸 수 없더라도 이 관행은 그대로 적용됩니다. /security-review와 오픈소스 보안 리뷰 GitHub Action을 직접 실행할 수 있습니다.</li>
  <li>승인 게이트를 구축하고 운영하는 <strong>플랫폼 엔지니어와 릴리스 또는 변경 관리자(change manager)</strong>.</li>
</ul>

<h2 id="step-2-find-your-bottleneck">2단계: 병목 찾기</h2>

<p>이 단계를 마치면 책임자와 기준선(baseline)이 정해진 병목 하나를 찾아냈어야 합니다.</p>

<h3>현재 상태를 지도로 그리고 가장 긴 대기를 찾으세요</h3>

<p>팀이 만들어 내는 작업이 아이디어에서 프로덕션까지 가는 경로를 파악하세요. 각 단계에 대해 지난 한 달에서 석 달 사이의 데이터를 모으세요.</p>

<div class="tbl">
<table>
  <thead>
    <tr><th>단계</th><th>시간 측정 구간</th><th>데이터 출처</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>계획(Plan)</strong></td><td>요청 생성 → 요구사항 승인</td><td>트래커</td></tr>
    <tr><td><strong>설계(Design)</strong></td><td>요구사항 승인 → 스펙 승인</td><td>트래커 또는 설계 문서</td></tr>
    <tr><td><strong>구축 및 테스트(Build and test)</strong></td><td>구축 준비 완료 → PR 리뷰 준비 완료</td><td>트래커와 PR 기록</td></tr>
    <tr><td><strong>배포: CI</strong></td><td>CI 트리거 → 최종 결과(대기열 시간과 재실행 포함)</td><td>CI 기록</td></tr>
    <tr><td><strong>배포: 리뷰</strong></td><td>PR 리뷰 준비 완료 → 필수 승인 완료</td><td>PR 기록</td></tr>
    <tr><td><strong>배포: 릴리스</strong></td><td>PR 병합 → 프로덕션 반영</td><td>PR 기록과 배포 로그</td></tr>
    <tr><td><strong>유지보수(Maintain)</strong></td><td>문제 감지 → 수정 사항 프로덕션 반영</td><td>장애 트래커와 배포 로그</td></tr>
  </tbody>
</table>
</div>

<p>대기가 가장 긴 단계를 찾으세요. 그 단계에 매주 시간을 따로 낼 수 있는, 의지 있는 책임자가 있는지 확인하세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/05-longest-wait.png" alt="어느 단계를 먼저 고칠지 묻는 차트. 변경 하나에 걸린 20일 중 15일이 대기였다: 계획 2일, 설계 2일, 구축 대기 없음, 테스트 1일, 배포 리뷰 7일(가장 긴 대기), 배포 릴리스 3일. 두 번째 열은 각 단계에서 에이전트가 얼마나 일하는지를 크롤·워크·런 척도로 보여 주며, 배포 리뷰가 한 단계 올라간다." loading="lazy">
</figure>

<p>그런 다음 현재 어느 성숙도 단계에 있는지, 그리고 원하는 최종 상태가 무엇인지 정하세요. 일반적으로는 다음과 같습니다.</p>
<ul>
  <li><strong>크롤(Crawl)</strong>: 사람이 프롬프트를 쓴다</li>
  <li><strong>워크(Walk)</strong>: 사람이 승인한다</li>
  <li><strong>런(Run)</strong>: 사람이 한도와/또는 정책을 정한다</li>
</ul>

<h3>문제를 진단하고 AI 네이티브 해결책을 계획하세요</h3>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/06-who-does-what.png" alt="AI 네이티브 SDLC에서 누가 무엇을 하는지 보여 주는 다이어그램. Claude는 의도 초안을 쓰고, 스펙을 작성하고, 계획한 뒤 코드를 쓰고, 테스트를 돌려 실패를 고치고, 모든 PR을 리뷰하고, 장애를 진단한다. 사람은 의도를 수락하고, 스펙을 승인하고, 계획을 승인하고, 결과를 확인하고, PR과 릴리스를 승인하고, 무엇을 고칠지 결정한다. 프로덕션 이슈는 다시 계획으로 피드백된다." loading="lazy">
</figure>

<p>각 단계와 해결책의 구현 세부 사항은 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook" target="_blank" rel="noopener noreferrer">AI 네이티브 SDLC 플레이북</a>에 있지만, 큰 그림으로 보면 다음과 같습니다.</p>

<div class="tbl">
<table>
  <thead>
    <tr><th>단계</th><th>흔한 문제</th><th>권장 진행 방식</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>계획(Plan)</strong></td>
      <td>고객과 현장에서 나온 아이디어를 포함해, 아이디어가 프로덕트 오너가 결정하기 전에 맥락을 잃거나 멈춰 버립니다.</td>
      <td>
        <p><strong>크롤</strong>: 프로덕트 오너가 Claude와 함께 PRD 초안을 씁니다.</p>
        <p><strong>워크</strong>: 사람이 관리되는(governed) 스킬을 사용해 Claude에게 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s1" target="_blank" rel="noopener noreferrer"><code>intent.md</code></a> 초안을 요청합니다. 프로덕트 오너가 수락하거나 종료합니다.</p>
        <p><strong>런</strong>: 제품 조직이 의도(intent)가 어떤 모습이어야 하는지 정의하고, 그 정의를 플러그인으로 배포합니다. 프로덕트 오너가 비즈니스 맥락과 요구사항을 가져오면 Claude가 intent.md 초안을 자동으로 작성하고, 이것이 git 저장소의 기능 브랜치에 병합되어 Claude Code가 기준 정보(source of truth)로 참조합니다.</p>
      </td>
    </tr>
    <tr>
      <td><strong>설계(Design)</strong></td>
      <td>
        <p>계획과 설계 단계 사이에서 시간과 세부 사항이 사라집니다. 보안, 컴플라이언스, 브랜드, UX 평가가 오래 걸리는데도 나중에 문제가 여전히 생깁니다.</p>
        <p>팀이 시험해 볼 무언가가 생기기도 전에 어떻게 작동해야 하는지 논의하는 데 너무 많은 시간을 씁니다.</p>
      </td>
      <td>
        <p><strong>크롤</strong>: 엔지니어가 Claude와 함께 설계 문서를 만듭니다. 보안, 컴플라이언스, 개인정보 영향 평가는 따로 진행됩니다.</p>
        <p><strong>워크</strong>: Claude가 수락된 <code>intent.md</code>를 트리거로 삼아, 요구사항과 설계를 함께 다루는 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s2" target="_blank" rel="noopener noreferrer"><code>spec.md</code></a> 하나를 작성합니다. Claude는 스펙을 쓰면서 보안, 컴플라이언스, 개인정보 팀이 관리하는 정책을 적용합니다.</p>
        <p><strong>런</strong>: Claude Code의 경우 <a href="https://claude.com/resources/articles/running-an-ai-native-engineering-org" target="_blank" rel="noopener noreferrer">이제 계획을 더 많이</a> PR과 프로토타입에서 하고 설계 문서에서는 덜 합니다. 많은 사내 사용자가 프로토타입을 써 보고, 저희는 그 피드백에 따라 움직입니다. Claude가 출시를 저위험으로 평가하면, 팀이 자기 프로젝트의 보안 리뷰를 스스로 승인할 수 있습니다.</p>
      </td>
    </tr>
    <tr>
      <td><strong>구축(Build)</strong></td>
      <td>
        <p>엔지니어가 각 단계를 안내하고 승인해야 해서 한 번에 몇 개의 작업밖에 관리하지 못합니다.</p>
        <p>코드 품질과 일관성이 들쭉날쭉합니다.</p>
      </td>
      <td>
        <p><strong>크롤:</strong> 엔지니어가 코드를 쓰기 전에 Claude와 접근 방식에 합의합니다. 어떤 파일이 바뀌고 어떤 테스트를 돌릴지도 포함됩니다. Claude가 작업하는 동안 각 편집과 명령을 리뷰합니다.</p>
        <p><strong>워크:</strong> Claude가 공용 스킬, 훅(hook), 잘 관리된 <code>CLAUDE.md</code>를 사용해 auto 모드에서 <code>spec.md</code>를 바탕으로 구축합니다.</p>
        <p><strong>런:</strong> 엔지니어가 <a href="https://claude.com/resources/articles/projects-redesigned" target="_blank" rel="noopener noreferrer">여러 세션을 동시에</a> 실행하며, 각 세션은 <a href="https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents" target="_blank" rel="noopener noreferrer">여러분이 정한 한도 안에서</a> 자기만의 환경에서 돌아가고, 완료의 정의(definition of done)가 명확합니다.</p>
      </td>
    </tr>
    <tr>
      <td><strong>테스트(Test)</strong></td>
      <td>결함이 늦게 발견되어 사람들이 Claude의 작업을 여러 번 확인해야 합니다.</td>
      <td>
        <p><strong>크롤</strong>: 엔지니어가 PR을 열기 전에 몇 가지 점검을 돌리지만, 일관적이거나 체계적이지 않습니다.</p>
        <p><strong>워크</strong>: <code>CLAUDE.md</code>가 Claude에게 작업이 끝났다고 말하기 전에 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s4" target="_blank" rel="noopener noreferrer">빌드, 테스트, 린트(lint)</a>를 돌리라고 지시합니다. Claude는 문제를 고치고 결과를 보여 줍니다. Claude가 막히거나 결정이 필요할 때 엔지니어가 개입합니다.</p>
        <p><strong>런</strong>: PR이 열리기 전에 Claude는 버그를 찾는 <code>/code-review</code>, 변경이 앱에서 작동하는지 확인하는 <code>/verify</code> 같은 스킬로 <a href="https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills" target="_blank" rel="noopener noreferrer">검증 루프(verification loops)</a>도 사용합니다. <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s4" target="_blank" rel="noopener noreferrer">평가(Evals)</a>는 실제 과제를 사용해 Claude 설정의 변경이 작업을 더 좋게 만드는지 나쁘게 만드는지 보여 줍니다.</p>
      </td>
    </tr>
    <tr>
      <td><strong>배포(Deploy)</strong></td>
      <td>
        <p>필요 이상으로 많은 테스트를 돌리거나 작업이 가용 머신을 기다리느라 CI가 오래 걸립니다.</p>
        <p>사람이 리뷰할 수 있는 것보다 PR이 더 많습니다.</p>
      </td>
      <td>
        <p><strong>크롤:</strong> CI가 모든 PR에 같은 테스트를 돌립니다. 엔지니어가 동료의 PR을 직접, 그리고 Claude와 함께 리뷰합니다. 작성자가 수정한 뒤 다시 리뷰를 요청합니다.</p>
        <p><strong>워크:</strong> Claude가 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s5" target="_blank" rel="noopener noreferrer">CI 실패 진단을 돕고</a> 팀의 <code>REVIEW.md</code>를 사용해 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s5" target="_blank" rel="noopener noreferrer">모든 PR을 리뷰합니다</a>. 엔지니어는 <a href="https://code.claude.com/docs/en/ship-command" target="_blank" rel="noopener noreferrer"><code>/ship</code></a> 같은 슬래시 명령으로 PR을 열고, Claude가 리뷰 코멘트와 실패한 점검을 처리하게 합니다. 코드 오너가 모든 PR을 승인합니다. 릴리스 관리자가 승인할 때까지 훅이 Claude의 Bash 배포 명령을 막습니다.</p>
        <p><strong>런:</strong> 팀이 <a href="https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic" target="_blank" rel="noopener noreferrer">테스트 영향 분석(test impact analysis)</a>으로 PR마다 돌릴 테스트를 고릅니다. <a href="https://claude.dev/blog/the-work-after-you-open-a-pr/" target="_blank" rel="noopener noreferrer">PR Steward</a>(베타)가 리뷰 피드백과 실패한 CI 점검을 처리합니다. <a href="https://code.claude.com/docs/en/approvals" target="_blank" rel="noopener noreferrer">Claude Approvals</a>(베타)가 팀이 정한 규칙과 위험 수준을 사용해 각 변경을 누가 승인해야 하는지, 그리고 언제 Claude가 승인할 수 있는지를 결정합니다.</p>
      </td>
    </tr>
    <tr>
      <td><strong>유지보수(Maintain)</strong></td>
      <td>
        <p>긴급 장애가 누군가 대응해 주기를 기다립니다.</p>
        <p>새로운 취약점이 스캔과 스캔 사이에 발견됩니다.</p>
      </td>
      <td>
        <p><strong>크롤:</strong> 사람이 경보와 장애가 들어오는 대로 대응합니다. 보안 스캔은 릴리스나 감사 전에 돌립니다.</p>
        <p><strong>워크:</strong> 지표가 정상 범위를 벗어나면 스크립트가 읽기 전용 권한으로 <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s6" target="_blank" rel="noopener noreferrer">Claude를 시작합니다</a>. Claude가 조사해 <code>intent.md</code>를 작성하면, 서비스 오너나 온콜 엔지니어가 문제를 지금 고칠지, 일정을 잡을지, 기각할지 결정합니다. <a href="https://claude.com/product/claude-security" target="_blank" rel="noopener noreferrer">Claude Security</a>(베타)가 정기적으로 코드를 스캔하고, 발견 사항을 확인하고, 사람이 리뷰할 패치를 제안합니다.</p>
        <p><strong>런:</strong> 심각한 문제의 경우 Claude가 리뷰용 PR을 열거나 사전 승인된 런북(runbook)을 시작할 수 있습니다. <a href="https://claude.com/resources/articles/ai-ci-cd-on-call" target="_blank" rel="noopener noreferrer">Claude Tag</a>가 Slack에서 장애에 가장 먼저 대응합니다. 사람은 Claude를 안내하고 그 행동을 승인합니다. 팀은 고친 장애마다, 그리고 발견한 취약점 유형마다 평가를 하나씩 추가합니다.</p>
      </td>
    </tr>
  </tbody>
</table>
</div>

<h2 id="step-3-fix-the-bottleneck-you-picked">3단계: 고른 병목 해결하기</h2>

<p>여러분의 코드와 통제(control)를 사용해, 고른 해결책을 실제 변경 하나에 적용하세요. 이 단계를 마치면 그 변경이 프로덕션에 반영되어 있고, 결과를 기준선과 비교할 수 있습니다.</p>

<h3>새 프로세스를 준비하세요</h3>

<p>한 가지 방법은 팀이 함께 기능 하나를 만드는 워크숍입니다. 일부 항목은 워크숍보다 오래 걸리므로 다음 항목들은 일찍 시작하세요.</p>

<ul class="checklist">
  <li>프로덕트 오너가 참석한 상태에서, 기존 저장소에 있는 핵심 기능 하나. 기능이 여덟 개 들어 있는 제품 요구사항 문서(PRD)는 너무 큽니다. 한 사람이 할 변경은 팟(pod, 4~6명으로 이뤄진 그룹)에게는 너무 작습니다.</li>
  <li>마스킹 처리한 실제 시스템 입력 예시, 그리고 기대 결과가 있는 인수(acceptance) 케이스 최소 10개</li>
  <li>저장소 안에 있는 정책과 표준, 각각 이름이 명시된 책임자 포함</li>
  <li>모든 참가자의 저장소·CI 접근 권한, 그리고 프로덕션에 배포할 방법</li>
  <li>여러분의 도구와 시스템에 대한 보안, 싱글 사인온(SSO), 커넥터 승인</li>
  <li>모두 현장 참석. 원격으로 참여하면 한 사람이 화면을 공유하게 되고 병렬 작업이 멈춥니다.</li>
</ul>

<p>워크숍 이틀 전에 이 목록을 함께 점검하세요. 문서나 테스트 케이스가 빠져 있다면 사용 사례를 바꾸세요. 워크숍 중에 그것들을 만들 시간은 없습니다.</p>

<h3>변경을 실행하세요</h3>

<p>고른 단계에 대해 2단계의 진행 방식을 따르세요. 각 단계를 손으로 프롬프트한 다음, 안정적으로 작동하는 단계를 자동화하세요. 정책을 강제하기 전에 먼저 스킬로 작성하세요. 예외가 없는 규칙마다 훅을 사용하세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/07-shadow-mode.png" alt="자동화하기 전에 에이전트를 시험하는 세 가지 방법 다이어그램. 손으로: 과거 버그를 잡아낼 때까지 각 단계를 직접 프롬프트한다. 섀도 모드로: 리뷰어가 잡아내는 심각한 문제를 하나도 놓치지 않을 때까지 Claude가 행동 없이 리뷰한다. 자동화: 사람이 승인하기 전에 Claude가 리뷰하고, 되돌림이 늘면 멈춘다." loading="lazy">
</figure>

<p><strong>새 에이전트는 먼저 섀도 모드(shadow mode)로 실행하세요.</strong></p>
<ol>
  <li>평가 세트로 채점합니다.</li>
  <li>행동은 하지 않은 채 실제 변경을 평가하게 합니다.</li>
  <li>그 결과를 팀의 결정과 비교합니다.</li>
</ol>

<p>Anthropic에서 새 AI 리뷰어는 <a href="https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle" target="_blank" rel="noopener noreferrer">섀도 모드로 시작하며</a>, 사람들이 그 리뷰어를 신뢰하게 될 때까지 그 코멘트를 사람이 승인합니다. <a href="https://code.claude.com/docs/en/claude-ship" target="_blank" rel="noopener noreferrer">Claude Approvals</a>(베타)에는 같은 목적을 위한 관찰 전용(observe-only) 모드가 있습니다. 섀도 모드는 첫 변경이 배포된 뒤에도 계속할 수 있습니다. 규칙, 스킬, 모델을 바꿀 때마다 평가 세트를 다시 돌리세요.</p>

<h3>비교하고 확장하세요</h3>

<p>결과를 기준선과 비교하고 차이를 기록하세요. 그런 다음 되돌림을 그대로 유지하면서 속도 목표를 달성했다면 더 많은 팀을 추가하세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/the-path-to-an-ai-native-sdlc-where-and-how-to-start/08-pilot-grid.png" alt="라이브 30일 후 파일럿이 효과가 있었는지 확인하는 2×2 그리드. 15일 안에 배포되고 되돌림 비율이 오르지 않음: 더 많은 팀으로 확대. 15일 안에 배포되지만 되돌림 비율이 오름: 놓친 버그에 대한 테스트 추가. 더 오래 걸리고 되돌림 비율이 오르지 않음: 병목을 다시 점검. 더 오래 걸리고 되돌림 비율이 오름: 섀도 모드로 돌아가기." loading="lazy">
</figure>

<p><strong>첫 팀들이 만든 표준을 공유하세요.</strong> 그 팀들이 하나의 프레임워크에 합의하면, 리더는 그것을 지지하고 새 팀이 도입하도록 도와야 합니다. 하나의 표준이 없으면 팀마다 다른 방법을 쓰게 됩니다.</p>

<p>모든 팀에 같은 의도(intent) 형식, 리뷰 정책, 승인 게이트를 사용하세요. 그 한도 안에서 팀은 일하는 방식을 스스로 정하고 표준 변경을 제안합니다.</p>

<p>배운 것을 회사 전체가 쓸 수 있는 곳에 기록하세요. 이를 위해 개인 노트북의 설정을 공용 스킬, 플러그인, 관리형 설정(managed settings)으로 옮기세요.</p>

<p>공용 플러그인에는 명확한 책임자를 두세요. 서로 다른 팀의 엔지니어 두세 명이 내용을 승인하고 최신 상태로 유지하는 방식을 권합니다. 최소한 <a href="https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start" target="_blank" rel="noopener noreferrer">설정과 플러그인에 대한 권한을 한 사람에게 주세요</a>. <a href="https://code.claude.com/docs/en/plugins/org" target="_blank" rel="noopener noreferrer">관리형 설정(Managed settings)</a>으로 모든 사람에게 플러그인을 설치할 수 있습니다.</p>

<h2 id="your-reward-for-all-this-hard-work-a-new-bottleneck">이 모든 수고의 보상은? 새로운 병목</h2>

<p>병목 하나를 해결하면 새로운 병목이 나타나는 경우가 많습니다. 저희 부최고정보보안책임자(Deputy CISO)는 자신의 경험상 이런 변화를 겪는 엔지니어링 팀에게 가장 고통스러운 병목은 테스트와 CI라고 <a href="https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle" target="_blank" rel="noopener noreferrer">씁니다</a>.</p>

<p>그렇다고 여러분의 노력이 헛된 것은 아닙니다. 병목 하나하나가 AI 네이티브 SDLC로의 진화를 완성하는 데 한 걸음 더 가까워지는 것입니다.</p>

<h2 id="acknowledgements">감사의 말</h2>

<p><em>이 가이드를 검토하고 기여해 준 Andrei Korchagin, Bernard Park, Morgan Westlee Lunt, Tom Deaney, Akshay Surve에게 감사드립니다.</em></p>

<hr>

<h2 id="addendum-frequent-questions">부록: 자주 묻는 질문</h2>

<h3>이미 다른 도구로 작업을 추적하고 있습니다. 모든 것을 git 안의 마크다운으로 옮겨야 하나요?</h3>

<p>아니요. 지금 쓰는 도구와 마크다운을 함께 쓸 수 있습니다. 스펙이나 티켓 같은 각 산출물마다 기준 정보(source of truth)를 하나 정하고 두 사본을 링크로 연결하세요. 각 기록에서 해당 커밋으로 가는 링크부터 시작하세요.</p>

<h3>언젠가는 코드를 읽지 않게 될까요?</h3>

<p>일부 코드는 아마 그럴 것입니다. 오늘날 어셈블리를 읽는 엔지니어는 거의 없고, 일부 소스 코드도 같은 길을 갈 수 있습니다. 모두에게 맞는 정답은 없습니다. 각 조직과 팀이 자신의 필요에 따라 결정해야 합니다.</p>

<h3>코드베이스를 에이전트가 읽고 확인하기 쉽게 만들려면 어떻게 하나요?</h3>

<p>에이전트에게는 두 가지가 필요합니다. 코드에 대한 맥락, 그리고 작업이 올바른지 보여 주는 테스트·린트 규칙 같은 결정론적(deterministic) 점검입니다. 코드베이스 유형에 맞는 방식을 고르세요.</p>

<p>팀이 자주 바꾸는 현대적인 앱이라면, Claude에게 저장소를 읽고 지도 초안을 쓰게 하세요. 저장소 오너가 이를 수정·병합해 이후 단계에서 쓰게 합니다. 지도에는 다음이 들어가야 합니다.</p>
<ul>
  <li>코드의 주요 영역</li>
  <li>각 영역을 빌드하고 테스트하는 방법</li>
  <li>팀의 컨벤션</li>
  <li>새 엔지니어가 흔히 겪는 문제</li>
</ul>

<p>레거시 앱과 모노레포에는 지도만으로 충분하지 않을 수 있습니다. 최신 기술 문서와 비기술 문서를 위키처럼 Claude가 접근할 수 있는 곳에 두세요. 여기에는 다음이 포함될 수 있습니다.</p>
<ul>
  <li>API 문서</li>
  <li>비즈니스 규칙과 로직</li>
  <li>핵심 워크플로가 실행되는 방식</li>
</ul>

<p>테스트 명령이 얼마나 걸리는지도 측정하세요. 약 2분보다 오래 걸린다면, 바꾸려는 영역에 대해 더 빠른 부분 집합을 찾으세요.</p>

<h3>코드베이스가 수십 년 됐습니다. 어디서 시작하나요?</h3>

<p>저희가 보는 경우 중 가장 어려운 경우입니다. 가장 취약한 시스템에서 시작하지 마세요. 테스트 커버리지, 온콜 분류(triage), 마이그레이션 하나처럼 작은 과제로 시작하세요. <a href="https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects" target="_blank" rel="noopener noreferrer">AI 기반 코드 현대화 준비</a>에 관한 저희 가이드가 더 큰 작업을 다룹니다.</p>

<h3>아주 큰 모노레포 하나를 쓰고 있습니다. Claude Code가 거기서도 작동하나요?</h3>

<p>네. 하지만 저장소가 클수록 더 신중한 설정이 필요합니다.</p>
<ul>
  <li>패키지나 하위 시스템 하나로 시작하세요. 그 디렉터리에서 Claude를 실행하면 로컬 <code>CLAUDE.md</code>와 공용 루트 파일을 불러옵니다.</li>
  <li>영역마다 자체 테스트·린트 명령을 두세요.</li>
  <li>생성된 코드와 vendored 코드를 읽지 못하게 막으세요.</li>
  <li>코드 인텔리전스 플러그인을 추가해 Claude가 파일 스캔 없이 심볼을 찾을 수 있게 하세요.</li>
  <li>변경이 여러 패키지에 걸치면 먼저 계획하고 한 세션 안에서 진행하세요.</li>
  <li>공용 설정에는 책임자를 한 명 두세요.</li>
</ul>

<p>설정은 <a href="https://code.claude.com/docs/en/large-codebases" target="_blank" rel="noopener noreferrer">대규모 코드베이스 가이드</a>에 있습니다. 도입과 책임 분담은 <a href="https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start" target="_blank" rel="noopener noreferrer">대규모 코드베이스에 관한 저희 글</a>에서 다룹니다.</p>

<h3>작업이 여러 저장소와 도구에 흩어져 있습니다. Claude는 필요한 것을 어떻게 찾나요?</h3>

<p>리뷰를 조정하기 전에, 변경 하나가 사용하는 시스템들에 Claude를 연결하세요.</p>
<ol>
  <li>실제 변경 하나를 고르세요. 저장소, 트래커, 설계 문서처럼 그 변경에 관한 정보가 있는 모든 곳을 나열하세요.</li>
  <li>현재 접근 규칙 아래에서 Claude가 각 위치를 조회하게 하세요.</li>
  <li>시니어 엔지니어가 답할 수 있는 질문으로 Claude를 시험하세요. 답이 틀리면 도구를 고치거나 오래된 문서를 없애세요.</li>
</ol>

<h3>변경 하나가 여러 서비스와 팀에 걸치면 어떻게 하나요?</h3>

<p>스펙에는 책임자를 한 명 두세요. 각 팀은 스펙에 링크하면서 팀의 책임을 서술하는 하위 스펙(sub-spec)을 씁니다. 구축을 시작하기 전에 하위 스펙들을 비교해 빈틈과 중복을 찾으세요. <a href="https://claude.com/resources/articles/the-ai-native-sdlc-playbook" target="_blank" rel="noopener noreferrer">플레이북</a>은 의도가 여러 저장소에 걸칠 때만 전용 intent 저장소를 두라고 권합니다.</p>

<hr>

<h2>계속 둘러보기</h2>
<p>Claude로 무언가를 만드는 팀을 위한 더 많은 제품 소식과 모범 사례를 살펴보세요. <a href="https://claude.com/resources" target="_blank" rel="noopener noreferrer">모든 자료 보기</a></p>
<ul class="related">
  <li><span class="d">아티클 · 2026년 12월 17일</span><a href="https://claude.com/resources/articles/how-teams-evaluate-new-models" target="_blank" rel="noopener noreferrer">새 모델을 평가하는 방법: 여섯 팀에게서 배운 네 가지 모범 사례 (How to evaluate new models: four best practices from six teams)</a><br>Optiver, Rogo, Deloitte, Walleye Capital, Factory, Box가 실제 업무로 평가를 만들고 품질과 비용 사이에서 알맞은 균형을 찾는 방법.</li>
  <li><span class="d">아티클 · 2026년 12월 16일</span><a href="https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts" target="_blank" rel="noopener noreferrer">Claude Code 팀은 아티팩트를 이렇게 씁니다 (How the Claude Code team uses Artifacts)</a><br>어떤 아티팩트는 짧은 기간 동안 목적을 다하고, 어떤 아티팩트는 팀이 계속 돌아오는 오래가는 도구가 됩니다. Claude Code 팀이 둘을 구분하고 오래가는 것을 최신으로 유지하는 방법입니다.</li>
  <li><span class="d">아티클 · 2026년 12월 16일</span><a href="https://claude.dev/blog/rethinking-claude-code-best-practices/" target="_blank" rel="noopener noreferrer">Claude Code 모범 사례 다시 생각하기 (Rethinking Claude Code best practices)</a><br>저희 모범 사례는 프롬프트에서 여러분의 설정으로 옮겨 갔습니다. 더 안전하고, 과제에서 벗어나지 않으며, 점검을 통과하는 코드로 끝나는 장시간 세션을 설정하는 방법입니다.</li>
  <li><span class="d">아티클 · 2026년 12월 8일</span><a href="https://claude.dev/blog/our-prs-doubled-every-45-days/" target="_blank" rel="noopener noreferrer">우리 PR은 45일마다 두 배로 늘었다. 코드 리뷰는 이렇게 따라잡았다 (Our PRs doubled every 45 days. Here's how code review kept up.)</a><br>어떤 변경에 사람 리뷰어가 필요한지 결정하는 방법: Claude Code CLI와 Claude 앱 전반에서 일곱 배가 넘는 변경을 반영하는 동안 되돌림은 약 3분의 2 줄었습니다.</li>
</ul>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
