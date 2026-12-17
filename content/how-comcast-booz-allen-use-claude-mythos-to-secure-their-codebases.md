---
slug: "how-comcast-booz-allen-use-claude-mythos-to-secure-their-codebases"
title: "Comcast와 Booz Allen은 Claude Mythos로 어떻게 익스플로잇 체인을 찾고 코드베이스를 지키는가"
nav: "Comcast·Booz Allen의 Claude Mythos 보안 활용 · Project Glasswing·확장된 사이버 검증 프로그램(CVP), 단일 취약점보다 익스플로잇 체인(사소한 약점 연결)이 추적하기 어렵다, Comcast 258개 핵심 시스템·약 1억 7천만 줄 평가에서 공개 플랫폼 인증 우회 취약점 발견·악용 전 수정, Noopur Davis “발견은 쉬워졌고 검증이 새 병목”·발견 사항→취약점→악용 가능 구분, 조기 접근으로 이해 1년 단축, Booz Allen 짧은 평가 기간·코드·설정·아이덴티티·배포 경계 넘는 추론(Sahil Sanghvi), 부팅 코드 잠금/삭제 보안 키 미보호 사례(두 언어·두 프로그램에 걸친 설정 추적), 분석가 1명이 12일에 138개 저장소·프로덕션 시스템 8개 검토(Brad Medairy), 사이버 킬 체인 자율 수행·지속적 검토 필요"
main: "Claude blog"
cat: "Perspectives"
date: "2026-10-06"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 5718
---

<!-- rendered HTML -->
<header>
  <h1>Comcast와 Booz Allen은 Claude Mythos로 어떻게 익스플로잇 체인을 찾고 코드베이스를 지키는가</h1>
  <div class="meta">
    2026년 10월 6일
    · 카테고리: Perspectives
    · 읽는 시간: 9분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/how-comcast-booz-allen-use-claude-mythos-to-secure-their-codebases">How Comcast and Booz Allen use Claude Mythos to find exploit chains and secure their codebases by Anthropic</a>
    </span>
  </div>
</header>

<p class="lede">Comcast와 Booz Allen의 보안팀은 Project Glasswing을 통해 Claude Mythos급 모델을 사용해, 기존 스캐너가 놓친 취약점을 찾아내고 검증하고 고쳤습니다.</p>

<p>올해 초 Anthropic은 <a href="https://www.anthropic.com/glasswing" target="_blank">Project Glasswing</a>을 출시했습니다. 세계의 핵심 인프라를 지키는 방어자들이 자신의 코드베이스를 보호하는 데 한발 앞서 나갈 수 있도록 하는, 제한된 접근 프로그램입니다. 이번 주에는 <a href="https://www.anthropic.com/news/cyber-verification-program" target="_blank">사이버 검증 프로그램(Cyber Verification Program, CVP)</a>의 새롭게 확장된 버전을 출시했습니다. 자격을 갖춘 보안 전문가에게 고급 사이버 역량과 완화된 차단 분류기(blocking classifier)를 제공하는 프로그램입니다.</p>

<p><a href="https://www.anthropic.com/glasswing" target="_blank">Project Glasswing</a>의 일환으로, 핵심 인프라를 방어하는 조직들은 자신들이 지키는 시스템에 Claude Mythos 모델을 투입했습니다. 이들 조직 전반에서 하나의 주제가 드러났습니다. 기존 사이버보안 도구는 개별 취약점을 고립된 상태로는 찾아낼 수 있지만, 공격자가 각각은 사소한 여러 약점을 엮어 심각한 결과로 이어지는 경로를 만드는 익스플로잇 체인(exploit chain)은 추적하기가 훨씬 어렵다는 것입니다. Claude Mythos 같은 모델은 코드, 설정(configuration), 실제 애플리케이션 동작을 하나로 이어 맞춰 줍니다. 그래서 조직은 평범한 단일 파일 버그뿐 아니라, 구성 요소들이 상호작용할 때만 나타나는 정교한 시스템 간 취약점까지 잡아낼 수 있습니다.</p>

<p>이 프로그램에 참여한 Comcast와 Booz Allen의 보안 리더들과, Claude Mythos급 모델이 그들의 환경에서 무엇을 찾아냈는지, 그리고 그것이 팀이 공격을 방어하는 방식을 어떻게 바꾸고 있는지 이야기를 나눴습니다.</p>

<h2>Comcast: 발견 사항과 실제로 악용 가능한 취약점을 구분하기</h2>

<p>글로벌 미디어·기술 기업인 Comcast는 258개의 비즈니스 핵심 시스템과 약 1억 7천만 줄의 코드를 대상으로 한 평가에서 Claude Mythos Preview를 사용해, 외부에 공개된 플랫폼의 심각한 인증 취약점을 찾아냈습니다. 이 문제는 공격자가 인증 통제를 우회하게 할 수 있었던 것으로, 악용된 흔적이 관찰되기 전에 해결되었습니다.</p>

<p>Comcast의 EVP 겸 최고정보보안·제품개인정보보호책임자(Chief Information Security and Product Privacy Officer)인 Noopur Davis는 이렇게 말했습니다. “발견은 점점 빨라지고 있습니다. 발견은 점점 쉬워지고 있습니다. 발견 사항의 양은 엄청납니다. 이 많은 발견 사항을 검증하는 일이 새로운 병목입니다.”</p>

<p>이 발견은 개별 파일이나 구성 요소를 따로 평가하는 대신 복잡한 소프트웨어 생태계 전체를 가로질러 추론하는 Claude Mythos Preview의 능력에서 나왔습니다. 이 취약점은 결함 있는 구성 요소 하나 때문에 생긴 것이 아니었습니다. 따로 검토했을 때는 모두 올바르게 보였던 여러 시스템과 가정들이 상호작용하면서 생겨난 것이었습니다. Claude Mythos Preview는 코드, 설정, 애플리케이션 동작에 걸쳐 맥락을 유지함으로써, 서로 상호작용하는 여러 구성 요소에 걸쳐 나타나 기존 방식으로는 탐지하기 어려운 보안 허점을 찾아냈습니다.</p>

<p>Davis는 “프런티어 AI 모델 덕분에 대규모로 발견 사항을 만들어 내기가 훨씬 쉬워지고 있습니다”라고 말했습니다. “하지만 발견 사항은 검증을 통해 근본적인 문제가 확인된 뒤에야 취약점이 되고, 취약점은 대상 환경에서 실제로 악용될 수 있을 때에만 악용 가능한 취약점이 됩니다.”</p>

<p>Comcast 엔지니어들은 실행 중인 애플리케이션을 대상으로 이 발견 사항을 검증했고, 근본적인 보안 문제에 실제로 도달할 수 있음을 확인했습니다. 이어서 팀은 근본 원인을 추적하고, 수정 조치를 적용하고, 수정되기 전에 이 취약점이 악용된 적이 없음을 확인했습니다. 이 발견은 더 넓게 관찰된 패턴을 대표하는 사례였습니다. Claude Mythos급 모델이 찾아낸 가장 영향력이 큰 문제 중 일부는 개별 코딩 오류가 아니라, 복잡한 소프트웨어 환경 전반에 걸친 미묘한 상호작용에서 나왔다는 것입니다.</p>

<p>“조기 접근 덕분에 프런티어 AI 모델의 보안 역량에 대한 우리의 이해가 아마 1년쯤 앞당겨졌을 겁니다.” Davis는 이렇게 말했습니다. “Anthropic이 이 프로그램을 중심으로 만들어 온 커뮤니티에 정말 감사합니다. 참여자들이 배운 교훈을 공유할 수 있게 해 주고, 그 덕분에 더 넓은 생태계에도 도움이 되니까요.”</p>

<h2>Booz Allen: 익스플로잇 체인을 하나로 꿰어 맞추기</h2>

<p>Booz Allen은 국방, 민간, 국가안보, 상업 분야의 임무를 위한 기술을 만들고 배포하며, 이 회사의 사이버 부문은 AI로 무장한 공격자와 전통적인 사이버 방어 사이의 속도 격차를 좁히는 일을 합니다. 여기에는 레드팀(red-team) 훈련을 수행하고, AI를 활용하는 공격자와 맞서는 고객을 위해 방어 체계를 구축하는 일이 포함됩니다.</p>

<p>Booz Allen의 보안 평가는 정해진 기간 동안 진행되며, 엔지니어가 그 기간 안에 읽을 수 있는 소스 코드, 설정, 컴파일된 소프트웨어의 양에는 한계가 있습니다. 단순히 범위를 넓힌다고 이 격차가 메워지지는 않습니다. 실제 공격은 보통 코드, 설정, 아이덴티티(identity), 배포 설정에 걸친 작은 약점들을 엮어서 이뤄지는데, 대규모 소프트웨어 포트폴리오 전반에서 이런 연결 고리를 손으로 추적하는 일은 숙련된 운영자에게도 느리기 때문입니다.</p>

<p>Booz Allen은 Claude Mythos Preview를 사용해, 짧은 평가 기간에 보통 가능한 것보다 훨씬 많은 소프트웨어를 검토하고, 익스플로잇 체인으로 엮일 수 있는 약점들을 찾아냈습니다.</p>

<p>Booz Allen의 AI 엔지니어링 부사장 Sahil Sanghvi는 이렇게 말했습니다. “Mythos는 고립된 코드 문제만 찾는 게 아니라 경계를 넘나들며 추론하는 능력이 놀라웠습니다. 애플리케이션 동작, 설정, 아이덴티티, 권한(permission), 배포 맥락을 하나로 연결해 일관된 보안 가설을 세우는 데 도움을 줬습니다.” 작업은 그의 팀이 예상한 것보다 더 빠르게 발견에서 수정 단계로 넘어갔습니다. 모델이 수정안의 초안을 작성하고, 영향받은 시스템을 담당하는 엔지니어들을 위해 증거를 정리하는 일을 도왔기 때문입니다.</p>

<p>한 사례에서 Claude Mythos급 모델은 기기가 처음 전원이 켜질 때, 운영체제가 로드되기 전에 실행되는 코드에서 결함을 찾아냈습니다. 이 코드는 기기가 스스로를 잠가야 하는지 아니면 데이터를 지워야 하는지 결정하는데, 그 판단을 기기에 저장된 보안 키를 사용해 내립니다. 그런데 이 키가 보호되지 않은 채로 방치되어 있었습니다. 그래서 이 키가 통제해야 할 바로 그 운영체제가 공격자가 제어하는 키로 바꿔치기한 뒤, 기기가 신뢰할 명령을 주입할 수 있었습니다. 공격자는 잠금 또는 삭제 단계를 무기한 미룰 수 있었고, 분실·도난되거나 침해된 기기가 스스로 차단되어야 할 때에도 완전히 접근 가능한 상태로 유지할 수 있었습니다.</p>

<p>시스템이 이 키를 잠글 기회는 여러 번 있었지만, 매번 놓쳤습니다. 키가 처음 저장될 때, 키를 보호했을 설정이 꺼져 있었습니다. 키를 하드웨어에 기록하는 코드는 그 설정을 바로잡지 않고 그대로 넘겼습니다. 나중에 키를 잠글 수 있었던 별도의 안전장치는 한 번도 켜지지 않았습니다. Claude는 이 하나의 설정을 서로 다른 두 언어로 작성된 두 개의 프로그램에 걸쳐 따라간 다음, 어떤 것도 키를 잠그지 않는다는 사실을 확인함으로써 이 취약점을 찾아냈습니다.</p>

<p>Booz Allen의 국가 사이버보안 부문 사장(President of National Cybersecurity) Brad Medairy는 이렇게 말했습니다. “Mythos는 후보 목록을 빠르게 대량으로 만들어 낼 수 있지만, 팀은 여전히 발견 사항을 검증하고, 시스템 전반에 반복되는 패턴의 중복을 제거하고, 문제를 올바른 담당자에게 넘겨야 합니다. 분석가 한 명이 12일 동안 138개 저장소(repository)에 걸친 프로덕션 시스템 8개를 검토했습니다. Mythos가 없었다면, 그 규모의 포트폴리오 검토는 더 큰 팀으로도 몇 달이 걸렸을 겁니다.”</p>

<p>Booz Allen에게 이는 보안 검토를 운영하는 다른 방식을 가리킵니다. 판단이 필요한 결정은 운영자가 계속 내리고, 모델은 그들이 감시할 수 있는 포트폴리오의 범위를 넓혀 주는 방식입니다.</p>

<p>“우리 연구에 따르면 프런티어 모델은 사이버 킬 체인(cyber kill chain) 전체를 자율적으로 수행할 능력이 있습니다.” Medairy는 이렇게 말했습니다. “조직은 이 속도를 따라잡으려면 지속적인 사이버보안 검토와 방어를 운영해야 합니다.”</p>

<h2>앞으로의 계획</h2>

<p>Claude Mythos 수준의 역량을 갖춘 모델이 일상적인 보안 업무의 일부가 되면서, 조직은 숙련된 공격자가 하듯 자신의 시스템을 들여다볼 수 있게 됩니다. 코드, 설정, 레거시 구성 요소가 어떻게 상호작용하는지 추적하고, 다른 누군가가 뚫고 들어올 길을 찾기 전에 그 사이의 틈을 메우는 것이죠. 우리는 방어자가 이 역량을 먼저 갖도록 Project Glasswing을 만들었고, 핵심 소프트웨어를 운영하는 더 많은 조직이 이를 활용할 수 있도록 새로운 사이버 검증 프로그램(CVP)을 통해 접근을 계속 확대할 것입니다.</p>

<p><a href="https://www.anthropic.com/news/cyber-verification-program" target="_blank">사이버 검증 프로그램(CVP)에 대해 더 알아보세요.</a></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
