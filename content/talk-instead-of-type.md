---
slug: "talk-instead-of-type"
title: "더 많은 앱과 언어에서 Claude에게 타이핑 대신 말로 하세요"
nav: "타이핑 대신 말로 · 퀵 라이트(quick write, 베타): Mac·Windows·Linux 데스크톱 앱에서 켜면 거의 모든 앱에 단축키 누른 채 받아쓰기(“3시, 아니 4시”→“4시”)·두 번째 단축키로 초안 작성·선택 텍스트 수정, 단축키 누를 때만 듣고 스크린샷 없음·오디오 미저장(텍스트는 저장)·학습 미사용, Free·Pro·Max·Ultra(Team·Enterprise 아직), 터미널·비밀번호 칸 미지원 / 받아쓰기 60개 언어(23→)·음성 모드 50개 언어(15→) / 실시간 통역(live translation, iPhone·Android, Pro·Max·Ultra) / 음성 모드로 작업 맡기기(슬라이드·문서·스프레드시트, Pro·Max·Ultra·Team) / Apple Watch·CarPlay"
main: "Claude blog"
cat: "Product updates"
date: "2026-12-17"
author: "ai"
rev: 1
style_css: ":root { --fg:#1a1a1a; --muted:#666; --line:#e5e5e5; --accent:#c96442; --code-bg:#f6f6f4; }\n  * { box-sizing: border-box; }\n  body {\n    font-family: -apple-system, BlinkMacSystemFont, \"Segoe UI\", \"Apple SD Gothic Neo\",\n      \"Malgun Gothic\", sans-serif;\n    color: var(--fg); line-height: 1.75; max-width: 760px;\n    margin: 0 auto; padding: 48px 24px 96px; background:#fff;\n  }\n  header { border-bottom: 2px solid var(--line); padding-bottom: 24px; margin-bottom: 32px; }\n  h1 { font-size: 1.9rem; line-height: 1.35; margin: 0 0 12px; }\n  .meta { color: var(--muted); font-size: 0.9rem; }\n  .meta .orig { display:block; margin-top:6px; }\n  .meta a { color: var(--accent); text-decoration: none; }\n  h2 { font-size: 1.4rem; margin: 44px 0 8px; padding-top: 8px; }\n  h3 { font-size: 1.15rem; margin: 30px 0 8px; color:#000; }\n  p { margin: 0 0 16px; }\n  a { color: var(--accent); }\n  ul, ol { margin: 0 0 16px; padding-left: 22px; }\n  li { margin-bottom: 8px; }\n  blockquote { margin: 16px 0; padding: 8px 18px; border-left:3px solid var(--line);\n    color:#333; font-style: italic; }\n  hr { border: none; border-top: 1px solid var(--line); margin: 40px 0; }\n  code { background: var(--code-bg); padding: 2px 6px; border-radius: 4px;\n    font-family: \"SF Mono\", Menlo, Consolas, monospace; font-size: 0.88em; }\n  figure { margin: 24px 0; }\n  figure img { width: 100%; height: auto; border:1px solid var(--line); border-radius: 8px;\n    background:#fff; }\n  figure.hero img { border:none; max-width: 210px; display:block; margin: 0 auto 8px; }\n  figcaption { color: var(--muted); font-size: 0.85rem; text-align: center;\n    margin-top: 10px; line-height: 1.5; }\n  figcaption a { color: var(--accent); }\n  .video { position: relative; width: 100%; padding-top: 56.25%; margin: 24px 0 8px;\n    border-radius: 8px; overflow: hidden; background:#000; }\n  .video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }\n  .callout { background:#faf6f4; border-left:3px solid var(--accent);\n    padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; }\n  .callout strong { color: var(--accent); }\n  .lede { color:#333; font-size: 1.05rem; }\n  footer { margin-top: 64px; padding-top: 20px; border-top:1px solid var(--line);\n    color: var(--muted); font-size: 0.82rem; }\n  .quote-card { border:1px solid var(--line); border-radius: 8px; padding: 18px 20px; margin: 16px 0; }\n  .quote-card img.logo { height: 28px; width: auto; display:block; margin-bottom: 10px; }\n  .quote-card blockquote { border-left: none; padding: 0; margin: 0 0 8px; }\n  .quote-card .who { color: var(--muted); font-size: 0.88rem; }"
has_markdown: false
markdown_length: 0
html_length: 3939
---

<!-- rendered HTML -->
<header>
  <h1>더 많은 앱과 언어에서 Claude에게 타이핑 대신 말로 하세요</h1>
  <div class="meta">
    2026년 12월 17일
    · 카테고리: Product updates
    · 제품: Claude apps
    · 읽는 시간: 4분
    <span class="orig">원문:
      <a href="https://claude.com/resources/articles/talk-instead-of-type">Talk instead of type with Claude in more apps and languages by Anthropic</a>
    </span>
  </div>
</header>

<p class="lede">컴퓨터의 거의 모든 앱에서 받아쓰기(dictation)를 하고, Claude에게 글쓰기 도움을 받고, 대화를 소리 내어 통역하세요.</p>

<p>오늘 Claude 데스크톱 앱에서 퀵 라이트(quick write)를 베타로 출시합니다. 퀵 라이트를 사용하면 컴퓨터의 거의 모든 앱이나 웹사이트에서 타이핑 대신 말로 입력하거나, Claude에게 무언가를 대신 쓰거나 고쳐 달라고 할 수 있습니다. 또한 다른 언어를 쓰는 사람과 여러분 사이를 소리 내어 통역해 주는 실시간 통역(live translation)을 베타로 출시하고, 음성 모드(voice mode)와 받아쓰기에서 지원하는 언어도 늘립니다. 이번 업데이트는 이번 주 초 웹과 데스크톱에서 베타로 출시한 <a href="https://claude.com/changelog/voice-conversations-in-claude-code">Claude Code의 음성 대화</a>에 이어지는 것입니다.</p>

<p>무언가를 타이핑하는 것보다 소리 내어 말하는 편이 더 쉬울 때가 많습니다. 특히 무엇을 전달하고 싶은지 아직 정리하는 중이라면 더욱 그렇습니다. 이제 여러분이 일하는 더 많은 곳에서 그렇게 할 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/talk-instead-of-type/quick-write.gif" alt="퀵 라이트로 Claude에게 이메일 답장 초안을 맡긴 뒤, 팀 채팅에서 메시지를 받아쓰는 모습">
</figure>

<h2>거의 모든 앱에서 퀵 라이트 사용하기</h2>

<p>Mac, Windows, Linux용 Claude 데스크톱 앱에서 퀵 라이트를 켜면 다른 앱에서도 사용할 수 있습니다. 이메일이나 동료에게 보내는 메시지처럼 글을 쓰고 싶은 곳을 클릭한 다음, 키보드 단축키를 누른 채로 말하기 시작하면 됩니다. 텍스트가 바로 그 자리에 나타나므로 Claude에서 복사해 올 필요가 없습니다. Claude는 여러분이 한 말을 다듬어 줄 수도 있어서, “3시에 만나요, 아니 그냥 4시로 하죠”는 “4시에 만나요”가 됩니다.</p>

<p>표현에 도움이 필요하면 두 번째 단축키를 사용해 필요한 것을 Claude에게 말하세요. 예를 들어 “목요일 괜찮다고 전해 줘, 그런데 2시로 할 수 있을지 물어봐 줘”라고 말하면 됩니다. Claude가 답장 초안을 작성하면 여러분이 확인하고 보내면 됩니다. 텍스트를 선택한 뒤 Claude에게 바꿔 달라고 요청할 수도 있습니다. 예를 들어 문단을 더 짧게 하거나 더 친근하게 만들 수 있습니다.</p>

<p>퀵 라이트는 단축키를 누르고 있는 동안에만 듣고, 스크린샷을 찍지 않습니다. 여러분이 선택하지 않은 창 속 텍스트를 Claude가 읽어야 할 때는 먼저 물어봅니다. 단, 해당 앱이나 사이트에 대해 항상 허용하도록 설정했다면 묻지 않습니다. 오디오는 저장되지 않지만, 여러분의 요청과 다듬어진 받아쓰기 내용은 <a href="https://support.claude.com/en/articles/18981055">텍스트로 저장됩니다</a>. 여러분이 받아쓰거나 요청한 내용은 안전 검토 대상으로 표시되지 않는 한 저희 모델 학습에 사용되지 않습니다.</p>

<p>이 기능은 Free, Pro, Max, Ultra 플랜에서 베타로 이용할 수 있으며, Team과 Enterprise에서는 아직 이용할 수 없습니다. 터미널이나 비밀번호 입력란에서는 작동하지 않습니다. IT 팀이 컴퓨터를 관리한다면 IT 팀이 이 기능을 허용해야 할 수도 있습니다.</p>

<h2>가장 편한 언어로 말하기</h2>

<p>이제 모든 플랜에서 <a href="https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile">60개 언어</a>로 받아쓰기를 할 수 있고(기존 23개), 음성 모드에서는 <a href="https://support.claude.com/en/articles/11101966-use-voice-mode">50개 언어</a>로 대화할 수 있습니다(기존 15개). 영어 외 언어는 베타입니다.</p>

<p>실시간 통역을 사용하면 여러분과 다른 언어를 쓰는 사람이 휴대폰 한 대를 함께 쓰고, Claude가 두 사람 모두를 위해 소리 내어 통역해 줍니다. iPhone과 Android에서 Pro, Max, Ultra 플랜에 베타로 제공되며, 음성 모드가 지원하는 50개 언어 모두에서 사용할 수 있습니다. 상대방에게 Claude가 통역하고 있다는 사실을 알려 주시고, Claude가 실수할 수 있으니 중요한 내용은 다시 확인하세요.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/talk-instead-of-type/live-translation.png" alt="휴대폰에서 실시간 통역을 사용하는 화면. 위쪽 절반에는 프랑스어, 아래쪽 절반에는 영어로 대화가 표시됨">
</figure>

<h2>음성 모드로 일 끝내기</h2>

<p>예전에는 음성 모드가 주로 대화용이었습니다. 이제는 프레젠테이션 만들기, 문서 작성, 스프레드시트 업데이트 같은 작업을 Claude에게 맡기고, Claude가 작업하는 동안 계속 대화할 수도 있습니다.</p>

<p>예를 들어 “내일 고객을 만나. 지난 몇 번의 통화에서 내가 적어 둔 메모를 찾아서 슬라이드 좀 만들어 줘.”라고 말할 수 있습니다. 이 기능은 Pro, Max, Ultra, Team 플랜에서 이용할 수 있습니다.</p>

<figure>
  <img src="https://woobin-the-creator.github.io/claude-blog-kr/posts/assets/talk-instead-of-type/voice-mode-tasks.png" alt="통화 메모를 찾아 슬라이드를 만들어 달라는 음성 요청과, 그 주위를 둘러싼 메모와 완성된 슬라이드">
</figure>

<h2>시작하기</h2>

<p>퀵 라이트를 사용해 보려면 Claude 데스크톱 앱을 다운로드하거나 업데이트한 뒤 설정(Settings)에서 켜세요. <a href="https://support.claude.com/en/articles/18981055">퀵 라이트에 대해 더 알아보기</a>.</p>

<p>실시간 통역을 사용하려면 iPhone이나 Android 휴대폰의 Claude 앱을 업데이트하고, 채팅을 시작한 다음 “프랑스어를 쓰는 사람과 대화하도록 도와줘”처럼 Claude에게 요청하세요. <a href="https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch">Apple Watch</a>에서, 또는 차 안에서 CarPlay로 Claude와 대화할 수도 있습니다.</p>

<footer>
  이 글은 Claude 공식 블로그 원문을 한국어로 옮긴 비공식 번역본입니다.
  내용의 정확한 의미는 위 원문 링크를 함께 참고하세요.
</footer>
