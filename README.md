# 김정현

풀스택 개발자 · Node.js · TypeScript · React

온라인 게임 이터널 리턴의 전적 사이트 [ERCraft](https://ercraft.net)를 혼자 만들어 2026년 7월부터 운영하고 있습니다. 기획부터 화면, 서버, DB, 배포, 문의 대응까지 직접 맡고 있습니다.

- 포트폴리오: https://adgjmptw2.github.io
- 이메일: rlawjdgus2900@gmail.com

## 운영 중인 서비스: ERCraft

이터널 리턴은 한 경기에 최대 24명이 겨룹니다. ERCraft에서 플레이어 닉네임을 검색하면 게임사 공식 API에서 경기 기록을 받아 성적과 분석을 보여 줍니다.

- 하루 평균 사용자 1,268명 (GA4, 2026.11)
- 검색 요청 32만 건, 기록 갱신 요청 20만 건 (서버 기록, 2026.8.2–10.31)
- MySQL에 저장한 경기 기록 315만 건 (2026.10.31)

화면은 React와 TypeScript, 서버는 Node.js(Fastify)와 Prisma, MySQL로 만들고 Cloudflare Pages와 Tunnel로 배포합니다. 경기 분석과 게임 정보 챗봇에는 LLM API를 씁니다.

운영 코드는 비공개입니다. 초기 버전은 [ERCraft-main](https://github.com/adgjmptw2/ERCraft-main)에 있습니다.

## 쓰는 기술

| 분야 | 기술 |
|---|---|
| 화면 | React, TypeScript, TanStack Query, Tailwind CSS |
| 서버 | Node.js, Fastify, Prisma, MySQL, Python |
| Windows | C#, Win32 API, ETW |
| Android | Kotlin, Jetpack Compose, Room, Hilt |
| 배포·인프라 | Cloudflare Pages · Workers · D1 · Tunnel, GitHub Actions |
| AI | LLM API (Tool Calling, RAG) |

개발에는 Claude Code와 Codex를 씁니다. 바뀐 코드는 직접 검토하고, 테스트와 실제 화면으로 확인한 뒤 배포합니다.

## 공개 프로젝트

| 저장소 | 내용 | 기술 |
|---|---|---|
| [eternal-return-api](https://github.com/adgjmptw2/eternal-return-api) | ERCraft에서 게임사 공식 API를 다루던 코드를 떼어 낸 라이브러리. [npm](https://www.npmjs.com/package/eternal-return-api)과 [PyPI](https://pypi.org/project/eternal-return-api/)에 공개, GitHub Actions에서 Node 18·20·22·24로 테스트 | TypeScript, Python |
| [lagwatch](https://github.com/adgjmptw2/lagwatch) | 게임이 끊길 때 원인을 찾는 Windows 트레이 프로그램 '렉 감시'. CPU와 램을 누가 쓰는지 보여 주고, 경기마다 언제 왜 끊겼는지 Windows 이벤트 추적(ETW)으로 기록. 한국어·영어 지원, [최신 버전 다운로드](https://github.com/adgjmptw2/lagwatch/releases/latest) | C#, Win32 API |
| [gabyeop](https://github.com/adgjmptw2/gabyeop) | 체중·식단 기록 안드로이드 앱 '가볍게'. Google 로그인과 동기화 서버(Cloudflare Workers + D1)를 붙임 | Kotlin, Jetpack Compose, Room |
| [ERCraft-Replay](https://github.com/adgjmptw2/ERCraft-Replay) | 이터널 리턴의 리플레이 파일(지난 경기를 다시 볼 수 있는 기록 파일)을 해석해 이동, 전투, 스킬 사용을 분석하는 도구 | Python |
| [discord-card-kr](https://github.com/adgjmptw2/discord-card-kr) | 디시인사이드, 네이버 블로그, 치지직 같은 한국 사이트 링크가 디스코드에서 제목과 그림이 담긴 카드로 보이게 하는 서비스 | JavaScript, Cloudflare Workers |
| [kakao-ai-agent](https://github.com/adgjmptw2/kakao-ai-agent) | 카톡 '나와의 채팅'으로 집 PC의 Claude Code, Codex, Gemini에 일을 시키는 원격 비서 | Python |
| [ai-chatroom-ercraft](https://github.com/adgjmptw2/ai-chatroom-ercraft) | 여러 AI가 한 방에서 대화하고 식사와 게임을 함께하는 채팅방. 방장은 대화에 끼어들거나 AI들이 지내는 집을 구경할 수 있음. [Moris-kr/ai-chatroom](https://github.com/Moris-kr/ai-chatroom)을 바탕으로 말투 조정, 기억 범위 제한 등을 더함 | JavaScript |
| [sanboid-auto-story](https://github.com/adgjmptw2/sanboid-auto-story) | 생존 게임 '프로젝트 좀보이드'의 스토리 모드를 서버에서 자동으로 진행하는 애드온. Steam 창작마당 구독자 1,191명 (2026.12.04) | Python, Lua |
| [MINE-Discord-Bot](https://github.com/adgjmptw2/MINE-Discord-Bot) | 음악 재생과 서버 코인 기능이 있는 디스코드 봇 | TypeScript |
| [EROptimizer](https://github.com/adgjmptw2/EROptimizer) | 이터널 리턴 PC 설정을 한 번에 바꾸는 Windows 콘솔 도구 | C# |
| [WinDirCleaner](https://github.com/adgjmptw2/WinDirCleaner) | 파일은 지우지 않고 드라이브 용량을 항목별로 보여 주는 Windows 앱 | C#, WPF |

## 오픈소스 기여

- 병합
  - [KnifeLemon/Filee #2048](https://github.com/KnifeLemon/Filee/pull/2048) — 파일 변환기. 글꼴을 설치해도 프로그램을 다시 켜기 전까지 계속 "없음"으로 나오던 문제 수정
  - [KnifeLemon/Filee #2075](https://github.com/KnifeLemon/Filee/pull/2075) — #2048 후속. 변환 두 개가 동시에 돌 때 생길 수 있는 경쟁 조건 3가지 수정, 없는 글꼴이 든 문서가 이어져도 글꼴 목록은 3초에 한 번만 다시 읽게 함
  - [shanselman/gputaskman #162](https://github.com/shanselman/gputaskman/pull/162) — GPU 작업 관리자. GPU마다 VRAM 줄의 남은 양·공유 메모리 표시 위치가 어긋나던 문제 수정
  - [krezio/roomy #25](https://github.com/krezio/roomy/pull/25) — C 드라이브 정리 프로그램. 스캔 결과 문구가 틀리게 나오던 문제 수정
  - [shanselman/gputaskman #145](https://github.com/shanselman/gputaskman/pull/145) — Windows 10 22H2와 RTX 2080 SUPER에서 직접 돌려 본 확인 기록을 문서에 추가
- 리뷰 대기
  - [turkerdev/fastify-type-provider-zod #331](https://github.com/turkerdev/fastify-type-provider-zod/pull/331) — API 문서를 만들 때 응답의 headers·example 같은 필드가 빠지던 문제 수정

## 리썰 컴퍼니 모드

협동 공포 게임 리썰 컴퍼니의 확장 기능(모드)을 공유 사이트 Thunderstore에 14개 올렸고, 누적 다운로드는 107,569회입니다 (2026.12.04). [Thunderstore 페이지](https://thunderstore.io/c/lethal-company/p/MINE9289/)

- 직접 만든 모드: [NearHorizen](https://github.com/adgjmptw2/NearHorizen)(시야 거리를 줄여 프레임 개선), [MergeScrap](https://github.com/adgjmptw2/MergeScrap)(모아 둔 아이템을 하나로 합쳐 정리), [LCGoldScrapConfig](https://github.com/adgjmptw2/LCGoldScrapConfig)(다른 모드의 설정 애드온)
- 기존 모드를 고친 버전: [LCBetterSprayPaintFork](https://github.com/adgjmptw2/LCBetterSprayPaintFork)(스프레이 색 3개 추가, 다운로드 52,445회)
- 한국어 번역판: [LC-LateGameUpgradesKR](https://github.com/adgjmptw2/LC-LateGameUpgradesKR), [BrutalCompanyMinusExtraRebornKR](https://github.com/adgjmptw2/BrutalCompanyMinusExtraRebornKR) 등
