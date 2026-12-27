---
layout: post
title: "cmux에서 Orca로 옮기며 든 생각"
category: essay
tags: ["gen-ai", "developer-tools"]
---

AI 개발 툴을 cmux에서 Orca로 옮겼다. cmux가 라이브러리라면 Orca는 프레임워크 같았다. 마음대로 할 수 있는 것은 줄었는데 신경 쓸 일도 같이 줄어서 지금은 만족하며 쓰고 있다. 터미널에서 Claude Code나 Codex를 쓰다가 전용 툴로 옮겨 볼까 고민하는 사람에게 참고가 되면 좋겠다. 기능을 하나씩 비교하기보다는 옮기면서 든 생각을 남긴다.

## cmux를 좋아했던 이유

cmux는 macOS용 터미널 앱이다. 세로 탭과 화면 분할이 있고 에이전트가 내 답을 기다리면 알림으로 알려 준다. 나는 원래 터미널에 익숙했고, 그 습관을 그대로 AI 개발에 가져올 수 있어서 좋았다. 화면도 친숙했다. 터미널을 필요한 만큼 열고 내가 편한 대로 배치하면 됐다. 쓰는 동안 큰 불만은 없었다.

<figure>
  <img src="/assets/img/from-cmux-to-orca-cmux-splits.jpg" alt="왼쪽에 세로 탭, 오른쪽에 세 칸으로 나뉜 터미널이 있는 cmux 화면">
  <figcaption>cmux의 세로 탭과 화면 분할. 터미널을 원하는 대로 나눠 배치한다. (이미지: cmux)</figcaption>
</figure>

<figure>
  <img src="/assets/img/from-cmux-to-orca-cmux-notification.jpg" alt="에이전트가 답을 기다리는 터미널 칸에 파란 테두리가 표시된 cmux 화면">
  <figcaption>에이전트가 내 답을 기다리는 칸은 파란 테두리로 표시된다. (이미지: cmux)</figcaption>
</figure>

## 옮기게 된 계기

그러다 cmux가 크게 바뀌었다. 홈페이지는 이제 cmux를 "the open-source multiplexer for agentic work"라고 소개한다. 터미널에 에이전트 채팅과 브라우저를 합치고, Chief라는 비서가 에이전트들을 조율하는 앱이 됐다.

내가 쓰던 버전은 [클래식](https://cmux.com/classic)이라는 이름으로 남았고 지금도 내려받을 수 있다. 하지만 나는 클래식이라는 이름을 구버전으로 관리하겠다는 뜻으로 받아들였다. 앞으로 더 발전하지는 않을 것 같았다. cmux가 그렇게 발표한 것은 아니고 내 짐작이다.

새 버전도 써 봤는데 자잘한 버그가 많았다. 입력이 안 먹힐 때가 있었고, 스크롤을 올려도 계속 같은 자리에 머물기도 했다. 내가 써 봤을 때의 이야기라 지금은 고쳐졌을 수도 있다.

클래식에 머물자니 멈춘 툴을 쓰는 것 같았고, 새 버전으로 가자니 어차피 새 툴을 익혀야 했다. 그렇다면 굳이 cmux일 이유가 없었다. 이참에 비슷한 툴인 Orca를 써 보고 비교해 보기로 했다.

## Orca로 일하는 방식

Orca는 여러 코딩 에이전트를 나란히 돌리는 데스크톱 앱이다. 요즘은 주로 오픈소스인 LiteLLM에 기여하거나, 오픈소스의 구조를 시각화하면서 공부하는 데 쓴다.

<figure>
  <img src="/assets/img/from-cmux-to-orca-orca-overview.jpg" alt="왼쪽에 봇과 프로젝트 목록, 가운데에 에이전트 대화, 오른쪽에 변경된 코드가 있는 Orca 화면과 모바일 앱">
  <figcaption>Orca의 전체 화면. 왼쪽에 봇과 프로젝트가 나뉘어 있다. (이미지: Orca)</figcaption>
</figure>

처음 켜면 프로젝트, 워크스페이스, 탭, 봇, 자동화 같은 개념이 한꺼번에 나온다. 그래도 익히기는 수월했다. 앱이 가진 기능이 화면에 잘 드러나 있어서 눌러 보는 것만으로 무엇을 할 수 있는지 알 수 있었다.

가장 편한 것은 워크스페이스다. 워크스페이스는 기본적으로 git worktree 하나에 대응한다. worktree는 한 저장소에서 브랜치마다 작업 폴더를 따로 두는 git 기능이다. 에이전트에게 worktree를 쓰라고 매번 지시하지 않아도 작업이 알아서 나뉜다.

<figure>
  <img src="/assets/img/from-cmux-to-orca-orca-worktree.jpg" alt="프로젝트와 에이전트를 골라 새 worktree를 만드는 Orca의 대화창">
  <figcaption>worktree를 만드는 화면. 프로젝트와 에이전트를 고르면 작업 공간이 생긴다. (이미지: Orca)</figcaption>
</figure>

작업은 봇에게 말을 걸면서 시작한다. 봇이 워크스페이스에서 일을 진행하고, 깊게 파고들고 싶은 작업이 있으면 그 워크스페이스로 들어가 대화를 이어 간다. PR을 만드는 작업과 시각화하며 공부하는 작업을 내가 따로 관리하지 않아도 됐다.

<figure>
  <img src="/assets/img/from-cmux-to-orca-orca-bots.jpg" alt="Scout라는 봇이 버그 수정 작업 두 개를 시작하고 결과를 정리해 질문하는 Orca 화면">
  <figcaption>봇이 작업을 나눠 시작하고, 결정이 필요하면 나에게 묻는다. (이미지: Orca)</figcaption>
</figure>

맥에서 돌아가는 작업을 휴대폰과 연결해 볼 수 있는 것도 좋다.

<figure>
  <img src="/assets/img/from-cmux-to-orca-orca-mobile.jpg" alt="휴대폰의 Orca 앱에서 에이전트에게 PR을 열라고 답하는 화면">
  <figcaption>휴대폰에서 에이전트에게 답하는 화면. (이미지: Orca)</figcaption>
</figure>

## 아쉬운 점

우선 앱이 무겁다. 그리고 하나에 집중하기가 cmux보다 어렵다. Orca는 프로젝트라는 단위가 분명하고 왼쪽에 프로젝트 목록이 늘 보인다. 한 프로젝트만 신경 쓰고 싶을 때도 다른 것들이 눈에 들어온다. 프로젝트나 봇을 새 창으로 여는 기능이 있지만 권장하는 사용법은 아닌 듯한 느낌을 받았다.

cmux에는 이런 단위가 뚜렷하지 않았다. 그래서 터미널을 자유롭게 열어 내 방식대로 구조를 만들 수 있었다. Orca는 쓰는 방식을 좀 더 제한한다.

## 라이브러리와 프레임워크

라이브러리는 내가 짠 구조 안에서 필요할 때 꺼내 쓴다. 프레임워크는 구조가 먼저 있고 내가 거기에 맞춘다. cmux와 Orca의 차이가 딱 그랬다.

내가 편하다고 느낀 것과 아쉽다고 느낀 것은 같은 데서 나왔다. Orca가 작업을 나누는 방식을 정해 두었기 때문에 worktree를 챙기지 않아도 됐고, 같은 이유로 화면을 내 마음대로 꾸리기는 어려웠다.

나는 터미널의 자유로움을 좋아했다. 그런데 막상 옮겨 보니 그 자유에는 작업을 직접 나누고 관리하는 일도 딸려 있었다. 지금 내가 하는 일에는 그 일을 툴에 맡기는 쪽이 더 잘 맞는다.

아직 Orca를 다 써 본 것은 아니다. 여러 작업을 동시에 돌리거나 에이전트에게 긴 작업을 반복해서 맡겨 보지는 않았다. 다음에는 그걸 해 볼 생각이다. 그때도 정해진 구조가 편할지, 아니면 답답해질지 궁금하다.

## 이미지 출처

직접 찍은 화면이 아니라 각 프로젝트의 공개 저장소에 있는 소개 이미지다. cmux 이미지는 크기와 파일 형식을, Orca 전체 화면 이미지는 크기를 바꿨다.

- cmux: [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux/tree/main/docs/assets), © Manaflow, Inc., [GPL-3.0-or-later](https://github.com/manaflow-ai/cmux/blob/main/LICENSE)
- Orca: [stablyai/orca](https://github.com/stablyai/orca/tree/main/docs/assets), © Lovecast Inc., [MIT License](https://github.com/stablyai/orca/blob/main/LICENSE)
