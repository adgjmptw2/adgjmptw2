# 김정현

풀스택 개발자 · Node.js · TypeScript · React

온라인 게임 이터널 리턴의 전적 사이트 [ERCraft](https://ercraft.net)를 혼자 만들어 2026년 7월부터 운영하고 있습니다. 기획부터 화면, 서버, DB, 배포, 문의 대응까지 직접 맡고 있습니다.

- 포트폴리오: https://adgjmptw2.github.io
- 이메일: rlawjdgus2900@gmail.com

## 쓰는 기술

| 분야 | 기술 |
|---|---|
| 화면 | React, TypeScript, TanStack Query, Tailwind CSS |
| 서버 | Node.js, Fastify, Prisma, MySQL |
| Python | 리플레이 분석 서버, 게임사 공식 API 라이브러리, 카톡 원격 비서 |
| 배포 | Cloudflare Pages, Cloudflare Tunnel, GitHub Actions |
| 그 밖에 | C#(Windows 도구, 게임 모드), LLM API |

코드는 Claude Code와 Codex로 쓰고, 바뀐 부분은 테스트와 실제 화면으로 확인한 뒤 배포합니다.

## ERCraft

이터널 리턴은 한 경기에 최대 24명이 겨룹니다. ERCraft에서 플레이어 닉네임을 검색하면 게임사 공식 API에서 경기 기록을 받아 성적과 분석을 보여 줍니다.

- 하루 평균 사용자 1,466명 (GA4, 2026.10.20–30 중 점검일을 뺀 10일)
- 검색 요청 32만 건, 기록 갱신 요청 20만 건 (서버 기록, 2026.8.2–10.31)
- MySQL에 저장한 경기 기록 315만 건

운영 코드는 비공개입니다. 초기 버전은 [ERCraft-main](https://github.com/adgjmptw2/ERCraft-main)에 있습니다.

## 공개 프로젝트

| 저장소 | 내용 |
|---|---|
| [eternal-return-api](https://github.com/adgjmptw2/eternal-return-api) | ERCraft에서 게임사 공식 API를 다루던 코드를 떼어 낸 라이브러리. TypeScript는 [npm](https://www.npmjs.com/package/eternal-return-api), Python은 [PyPI](https://pypi.org/project/eternal-return-api/)에 공개. GitHub Actions에서 Node 18·20·22·24로 테스트 |
| [ERCraft-Replay](https://github.com/adgjmptw2/ERCraft-Replay) | 이터널 리턴의 리플레이 파일(지난 경기를 다시 볼 수 있는 기록 파일)을 해석해 이동, 전투, 스킬 사용을 분석하는 도구 |
| [kakao-ai-agent](https://github.com/adgjmptw2/kakao-ai-agent) | 카톡 '나와의 채팅'으로 집 PC의 Claude Code, Codex, Gemini에 일을 시키는 원격 비서 |
| [ai-chatroom-ercraft](https://github.com/adgjmptw2/ai-chatroom-ercraft) | 여러 AI가 한 방에서 대화하는 채팅방. [Moris-kr/ai-chatroom](https://github.com/Moris-kr/ai-chatroom)을 바탕으로 생활·관전 기능, 말투 조정, 기억 범위 제한을 더함 |
| [sanboid-auto-story](https://github.com/adgjmptw2/sanboid-auto-story) | 생존 게임 '프로젝트 좀보이드'의 스토리 모드를 서버에서 자동으로 진행하는 애드온. Steam 창작마당 구독자 899명 (2026.11.07) |
| [MINE-Discord-Bot](https://github.com/adgjmptw2/MINE-Discord-Bot) | 음악 재생과 서버 코인 기능이 있는 디스코드 봇 |
| [EROptimizer](https://github.com/adgjmptw2/EROptimizer) | 이터널 리턴 PC 설정을 한 번에 바꾸는 Windows 콘솔 도구 |
| [WinDirCleaner](https://github.com/adgjmptw2/WinDirCleaner) | 파일을 지우지 않고 드라이브 용량을 항목별로 보여 주는 WPF 앱 |

## 리썰 컴퍼니 모드

협동 공포 게임 리썰 컴퍼니의 모드를 모드 공유 사이트 Thunderstore에 14개 올렸고, 누적 다운로드는 98,831회입니다 (2026.11.07). [Thunderstore 페이지](https://thunderstore.io/c/lethal-company/p/MINE9289/)

- 직접 만든 모드: [NearHorizen](https://github.com/adgjmptw2/NearHorizen)(시야 거리를 줄여 FPS 개선), [MergeScrap](https://github.com/adgjmptw2/MergeScrap)(배 안에 모아 둔 폐품 아이템을 합쳐 정리), [LCGoldScrapConfig](https://github.com/adgjmptw2/LCGoldScrapConfig)(다른 모드의 설정 애드온)
- 기존 모드를 고친 버전: [LCBetterSprayPaintFork](https://github.com/adgjmptw2/LCBetterSprayPaintFork)(스프레이 색 3개 추가, 다운로드 47,211회)
- 한국어 번역판: [LC-LateGameUpgradesKR](https://github.com/adgjmptw2/LC-LateGameUpgradesKR), [BrutalCompanyMinusExtraRebornKR](https://github.com/adgjmptw2/BrutalCompanyMinusExtraRebornKR) 등
