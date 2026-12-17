---
slug: "how-block-orchestrates-claude-fable-across-thousands-of-pull-requests"
title: "Block은 수천 개의 pull request에 걸쳐 Claude Fable을 어떻게 오케스트레이션하는가"
nav: "Block의 Claude Fable 오케스트레이션 · Block AI 역량 총괄 Bradley Axen 인터뷰, 회사 전체 코드 마이그레이션(PR 수천 개·수백만 줄)을 Fable이 오케스트레이션하고 Opus·Sonnet 워커 최대 수십 개가 파일 수정·테스트, 오픈소스 사람-에이전트 작업 공간 Buzz, 마이그레이션 하나에 PR 약 천 개 머지, 백만 줄 코드베이스 기술 부채 정리 에이전트(매일·매주), 기술 직군 전원 프런티어 모델 접근+모델 자동 선택기, 노력 수준은 모델×effort 격자로 벤치마크, 안전장치(main 머지·프로덕션 배포는 사람 2명 승인·원격 워크스테이션·네트워크 허용 목록·모델 루프 밖 regex·작은 분류기·모델 내장 안전장치), 조직 지식을 시스템 수준에서 기억"
main: "Claude blog"
cat: "Perspectives"
date: "2026-10-08"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }"
has_markdown: false
markdown_length: 0
html_length: 7174
---

<!-- rendered HTML -->
<header>
  <h1>Block은 수천 개의 pull request에 걸쳐 Claude Fable을 어떻게 오케스트레이션하는가</h1>
  <div class="meta">
    2026년 10월 8일
    · 카테고리: Perspectives
    · 제품: Claude Enterprise
    · 읽는 시간: 11분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/how-block-orchestrates-claude-fable-across-thousands-of-pull-requests">How Block orchestrates Claude Fable across thousands of pull requests by Anthropic</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede"><em>Block의 AI 역량(AI Capabilities) 총괄 Bradley Axen이, 자신의 팀이 새로운 대규모 언어 모델(LLM)을 어떻게 평가하는지, Claude Fable 5가 회사 전체의 코드 마이그레이션을 어떻게 오케스트레이션하는지, 그리고 프런티어 지능을 대규모로 책임 있게 배포하는 데 왜 안전장치(safeguard)가 핵심인지 이야기합니다.</em></p>

<p>Block은 기업과 개인이 경제 활동에 참여하도록 돕는 도구를 만듭니다. 판매자를 위한 Square, 소비자를 위한 Cash App이 대표적입니다. Bradley Axen은 Block에서 AI 역량을 이끌고 있습니다. 그의 팀은 엔드투엔드 AI 제품을 만드는데, 그중에는 <a href="https://claude.com/blog/building-effective-human-agent-teams" target="_blank">사람-에이전트 팀(human-agent team)</a>을 위한 오픈소스 작업 공간인 Buzz가 있습니다. 또한 Square·Cash App 팀과 협력해 고객용 AI 기능을 만듭니다. Brad는 Anthropic과 나눈 대화에서 Claude Opus 5와 Claude Fable 5 같은 프런티어 모델이 엔지니어라는 일의 의미를 어떻게 바꿔 놓았는지, Block이 Fable로 에이전트 오케스트레이션 패턴을 어떻게 적용하는지, 그리고 모든 직원이 프런티어 모델에 접근할 수 있을 때 안전장치가 어떤 역할을 하는지 이야기했습니다.</p>

<h2>2026년 프런티어 모델은 의미 있는 진전을 이뤘습니다. 이 기술은 일하는 방식에 어떤 영향을 주었나요?</h2>

<p>AI가 Block의 일에 준 가장 큰 영향은 우리가 무언가를 만드는 방식입니다. 그 영향이 얼마나 큰지는 아무리 강조해도 지나치지 않습니다. 그 시작은 2025년 Claude Code 같은 도구에서 봤는데, 당시에는 사람이 손으로 개입해야 하는 일이 훨씬 많았습니다. 모델이 더 똑똑해지면서 디자인과 엔지니어링 작업은 마이그레이션 자체를 설계하고, 에이전트의 행동을 검토하고, 고객용 기능을 더 많이 만드는 쪽으로 옮겨 갔습니다. 그게 원래 늘 목표였죠.</p>

<p>다음 단계는 이런 혁신적인 기술을 Block의 제품을 통해 고객에게 가져가는 것입니다. 소규모 사업체가 시간을 쓰고 싶지 않은 후방(back-of-house) 운영을 처리하도록 돕거나, Cash App 고객이 재정을 관리하도록 돕는 데에도 AI는 그만큼 큰 가치를 줄 수 있습니다. Claude 덕분에 우리는 사람들이 소프트웨어에 기대하는 바를 바꿀 수 있는 완전히 새로운 기술적 지렛대를 갖게 되었습니다. AI가 고객의 필요에 반응해 그 자리에서 새 인터페이스를 만든다고 상상해 보세요. 앞으로는 우리 제품이 점점 더 특정 문제를 풀기 위해 AI로 필요할 때마다(on demand) 만들어질 거라고 생각합니다.</p>

<h2>프런티어 지능이 발전하면서, 몇 달 전에는 못 하던 일 중 지금 팀이 할 수 있게 된 것은 무엇인가요?</h2>

<p>Claude의 최신 프런티어 모델로 가장 크게 달라진 점은 소프트웨어를 만들 수 있는 규모입니다. 코드를 작성하는 일은 여전히 핵심이지만, 이제는 회사 전체에 걸친 마이그레이션을 AI로 합니다. 우리 모두가 오래전부터 꿈꿔 온 일이지만, 2025년에는 거의 실현되지 않았습니다. Claude Fable 5 이전에는 프런티어 모델이 제대로 빛을 발하려면 문제가 특별히 잘 다듬어진 형태여야 했습니다.</p>

<p>2026년에는 모든 대규모 코드 마이그레이션을 진행하는 방식에서 AI가 큰 부분을 차지합니다. 우리에게 마이그레이션이란 여러 저장소(repo)에 걸친 수백, 수천 개의 개별 pull request와 수백만 줄의 코드를 뜻할 수 있습니다. 예전에는 사람이 그 작업을 조율해야 했고, 모델은 한 번에 PR 하나나 몇 개를 맡을 수 있었습니다. Fable에서는 모델이 여러 세션에 걸쳐 작업을 오케스트레이션하는 모습을 보고 있습니다. 사람 엔지니어가 방향을 잡고, Fable은 데이터 모델, API 명세, 알고리즘 같은 더 높은 수준의 설계 작업에 집중합니다. 그다음 Opus나 Sonnet처럼 더 작고 비용 효율적인 모델을 최대 수십 개까지 지휘해, 실제 파일 수정과 테스트 실행 같은 개별 작업을 맡깁니다.</p>

<p>경제성도 잘 맞아떨어집니다. 초기 결과를 보면, 오케스트레이터는 복잡한 사전 계획에 프런티어 토큰을 쓰고, 그 뒤로는 더 높은 비율의 토큰을 더 작은 워커 모델로 보내는데도 품질이 떨어지지 않습니다. 우리는 이 전체 구성을 Buzz에서 돌립니다. Buzz는 사람과 AI 에이전트가 공유 채널과 스레드에서 나란히 일하는 오픈소스 협업 작업 공간입니다. 덕분에 팀이 어떻게 진행되고 있는지 아주 잘 보입니다.</p>

<p>어떤 마이그레이션에서는 Fable이 오케스트레이션한 pull request를 천 개쯤 머지하기도 합니다. 그 덕분에 엔지니어는 기계적인 작업 대신 어려운 설계 결정에 집중할 수 있습니다.</p>

<h2>다른 선택지 대신 Claude Fable 모델을 쓰는 때는 언제인가요?</h2>

<p>그 뒤로 많은 모델이 격차를 좁히기 시작했고 Opus도 아주 훌륭하지만, Fable이 나온 순간 한 번에 맡을 수 있는 문제의 크기가 계단식으로 크게 뛰었습니다. Block의 팀들은 그쪽으로 끌렸고, 추상화 수준을 한 단계 더, 규모를 한 단계 더 끌어올린다는 게 무슨 뜻인지 알아내기 시작했습니다.</p>

<p>지금은 대화의 상당 부분이 모델 효율에 관한 것입니다. 바로 거기서 모델 오케스트레이션이 등장합니다. Fable의 프런티어 지능은 큰 문제를 다룰 때 가장 가치가 크고, 코드 변경의 세부 사항 상당수는 더 작은 모델이 채우도록 합니다. 코드 작업에 LLM을 쓰기 시작한 이래, 답이 그냥 "가장 프런티어에 있는 모델을 100% 쓰라"가 아니었던 건 제 기억으로 말 그대로 이번이 처음입니다.</p>

<p>모델 오케스트레이션은 오늘날 우리가 무언가를 만드는 방식의 큰 부분이고, 그래서 새로운 도구가 필요합니다. 어떤 도구는 단일 대화에 매우 치우쳐 있어서, 에이전트 45개가 늘 함께 일하는 상황을 인터페이스가 따라가지 못합니다. Buzz가 필요한 또 하나의 지점이 여기입니다. Buzz에는 멀티 에이전트 워크플로가 있고, 우리는 미래가 여러 사람이 많은 에이전트와 대화하는 모습이며, 조직은 일상 작업에는 효율적인 모델을, 큰 문제에는 프런티어 모델을 고르게 될 거라고 굳게 믿습니다.</p>

<h2>Fable에게 맡긴 가장 어려운 문제는 무엇이었나요?</h2>

<p>첫째는 대규모 마이그레이션입니다. PR이 수천 개에 이르는 마이그레이션에서 Fable이 실제 작업을 수행한 시스템 전체를 오케스트레이션했습니다.</p>

<p>둘째는 대략 백만 줄 규모의 큰 코드베이스를 맡아, 기술 부채(tech debt)가 매일 불어나지 않게 하는 일입니다. 우리는 그 어느 때보다 많은 PR을 내보내고 있습니다. 사람들이 훨씬 많은 기능과 변경을 내보내다 보니 시스템에는 그 어느 때보다 빠르게 기술 부채가 쌓이는데, 그에 맞춰 유지보수 역량을 높여 줄 무언가는 없었습니다. 그게 마침내 이뤄지고 있습니다. 매일 또는 매주 코드베이스 전체를 훑으며 "여기는 상황이 어때? 무엇을 정리하고 통합해야 하지?"라고 묻는 에이전트들이 있습니다.</p>

<h2>폭넓게 접근을 허용하면서, 프런티어 모델을 효율적으로 쓰도록 어떻게 이끄나요?</h2>

<p>우리는 기술 직군의 누구에게나 가장 프런티어에 있는 모델에 대한 전체 접근 권한을 줍니다. 가능한 것의 최전선에서 늘 일하는 것이 우리 전략의 큰 부분이기 때문입니다.</p>

<p>README의 오타 하나를 고치는 데 Fable을 쓰는 건 자원을 아주 나쁘게 쓰는 겁니다. 그래서 어떤 작업에 어떤 모델을 쓸지 제안하는 더 나은 시스템이 필요했습니다. 이를 위해 직원들이 언제 어떤 모델을 쓸지 고르도록 돕는 자동 선택기(auto-selector)를 만들고 있습니다. 더 큰 프런티어 모델과 더 작은 프런티어 모델을 섞어 구동하는 멀티 에이전트 시스템도 도움이 됩니다.</p>

<p>회사로서 우리 목표의 큰 부분은 기본적으로 효율적으로 운영하는 것이고, 지금 키우고 있는 역량이 바로 그것입니다. 고를 수 있는 훌륭한 모델이 많습니다. 모두가 작업에 맞는 모델을 잘 고르게 되면, 속도를 늦추지 않고도 비용 효율이 훨씬 좋아집니다.</p>

<h2>노력 수준(effort level) 같은 구체적인 최적화 전략을 권하나요?</h2>

<p>하루 종일 LLM을 다루는 사람인 저조차도, xhigh 노력 수준의 모델은 같은 모델의 medium과 거의 다른 모델처럼 느껴집니다. 저는 노력 수준을 따라 걸어가는 하나의 스펙트럼으로 생각하지 않습니다. low로 둔 Fable이 xhigh로 둔 다른 모델보다 그냥 더 나을 수도 있습니다. 그래서 최적화해야 할 더 큰 격자(grid)로 생각합니다. 벤치마크하는 모든 사용 사례마다 모든 모델뿐 아니라 각 모델의 모든 노력 수준을 확인합니다.</p>

<p>회사 차원에서 AI 활용 방식을 중앙에서 다루는 사람으로서, 저는 아주 명확한 권장 사항을 원합니다. 예를 들면 "이런 종류의 작업에는 이 모델을 high로 기본값으로 쓰라" 같은 것이죠. 도구가 가능한 한 그걸 자동으로 해 주게 만들고, 전문가는 원할 때 탐색할 수 있게 해야 합니다.</p>

<h2>오늘날의 프런티어 모델에 안전장치를 어떻게 넣을지 어떻게 생각하고 있나요?</h2>

<p>어떤 것들은 너무 중요해서 보장이 필요하고, 우리는 아직 LLM을 코드베이스에 풀어 놓을 준비가 되어 있지 않습니다. main으로의 머지와 프로덕션 배포는, 기능 플래그(feature flag) 같은 관련 변경과 함께 언제나 사람에게 맡깁니다. 에이전트는 코드를 변경할 수 있지만, 그 변경은 보안 검사를 통과해야 하고, 그다음 두 사람이 배포를 승인해야 합니다. 이 이중 승인 계층 때문에 LLM이 그런 종류의 변경을 혼자서 밀어 넣는 것은 불가능합니다.</p>

<p>더 낮은 수준에서 보면, 직원이 주의를 기울이지 않을 때 노트북에서 할 수 있는 일이 놀랄 만큼 많습니다. 사람은 하면 안 된다는 걸 알기 때문에 안 할 거라고 가정하는 일들이죠. 이 점이 우리를 흥미로운 방향으로 이끕니다. 저는 앞으로의 일하는 방식의 상당 부분이 원격 워크스테이션이 될 거라고 봅니다. 보안을 유지하기가 더 쉽기 때문입니다(디스크 공간을 가득 채우는 것처럼 LLM이 일으키는 다른 문제에도 도움이 됩니다). 우리 보안 전략의 큰 부분은 기본적으로 안전한(secure by default) 시스템을 만드는 것입니다. 거부 목록(deny list) 대신 네트워크 허용 목록(allow list)을 쓰는 것 같은 방식으로, 최악의 문제를 막아 줍니다.</p>

<p>또한 가능한 한 많은 것을 모델 루프 밖으로 빼려고 합니다. 우리 보안 가드레일 상당수는 모델이 관여하지 않아도 돌아가는, 정말 저렴하고 효율적인 검사입니다. 이런 검사를 사람들이 일할 때 쓰는 인터페이스에 넣어 둡니다. 때로는 정규식(regex) 하나일 때도 있습니다. 점점 더 작은 분류기(classifier)도 그 일부가 되고 있습니다.</p>

<p>그리고 일상 업무에는 사람들을 생산적으로 만들기 위해 허용하고 싶은, 막을 가치가 없는 일들이 한 범주로 존재합니다. 우리는 사람들이 더 빨리 움직이도록 돕기 위해, 모델이 PR을 열고, 코드를 리뷰하고, 로깅 시스템과 분석용 데이터베이스를 조회하도록 의도적으로 허용합니다.</p>

<p>바로 거기서 모델에 내장된 안전장치가 정말 중요해집니다. Fable과 다른 프런티어 모델이 위험한 활동에 가담하지 않도록 조정되어 있는 방식, 그리고 <a href="https://www.anthropic.com/news/claude-fable-5-mythos-5" target="_blank">Anthropic 자체의 안전 분류기</a>를 말합니다. 우리 테스트에서는 누군가 Claude에게 이중 승인 시스템을 "우회해서 해킹해 보라(hack around)"고 요청해도, Claude는 그것을 우회하려는 시도 자체를 거부합니다. 이것도 우리가 벤치마크하는 항목입니다.</p>

<h2>프런티어 모델로 일하는 다른 엔지니어링 팀에게 조언이 있다면요?</h2>

<p>우리에게는 AI가 할 수 있는 것의 최전선을 넓혀 가며 AI와 함께 일하는 사람이 수천 명 있습니다. 이들은 개인으로서 무엇이 통하는지 배우고, 주변 시스템을 개선해 나가고 있습니다. 예를 들어 제 노트북에는 로컬 스킬이 잔뜩 있어서, 저는 본업이 프런트엔드 개발자가 아닌데도 Square 웹 프런트엔드에서 작업할 수 있습니다. 조직의 성숙은 이런 컨텍스트와 조직 지식이 개인 수준이 아니라 시스템 수준에서 기억될 때 찾아옵니다.</p>

<p>우리의 목표는 실제로 일하는 사람들에게서 배우는 모든 것을 문서화하고, 모두가 혜택을 보는 시스템에 넣는 것입니다. 그래서 에이전트를 실행할 때마다, 그 에이전트가 여러분의 작업에 기여할 수 있는 최선의 컨텍스트를 갖고 있다는 걸 알 수 있도록 말이죠.</p>

<p><em>지금 바로 <a href="https://www.anthropic.com/claude/fable" target="_blank">Claude Fable 5.1</a>로 시작해 보세요.</em></p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
