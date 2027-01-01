# 작업 규칙 — 2027년 성령말씀 저장소 (모든 AI 공통)

Claude·ChatGPT·Codex·Gemini 등 **어떤 AI 든 이 문서만 보고 2027년 글과 녹음을 올릴 수 있게** 적었다.
더 자세한 배경은 `patrickdfg/sayeon` 저장소의 `AGENTS.md` 에 있다. 서로 다르면 이 저장소 일은 이 문서가 이긴다.

## 어디에 넣나

| 무엇 | 저장소 | 넣는 곳 |
| --- | --- | --- |
| **2027년 성령 말씀 글** | `patrickdfg/sayeon2027` (여기) | `work-upload/<번호>.json.enc` |
| **2027년 성령 말씀 육성(m4a)** | `patrickdfg/sayeon2027` (여기) | `recording-upload/<번호>.m4a` |
| 2027년 수요·주일 말씀(hwp+mp3) | `patrickdfg/malsseum2027` | `mal-upload/<묶음>/` |
| 2026년까지의 성령 말씀 | `patrickdfg/sayeon` | 같은 폴더 이름 |
| 2026년까지의 수요·주일 말씀 | `patrickdfg/malsseum` | 같은 폴더 이름 |

- 이 저장소는 2027년 것만 받는다. 번호는 1부터 새로 센다. 원고에 연도가 없으면 사용자에게 묻는다.
- `audio/`, `audio/sync.json`, `sayeon.json.enc`, `latest.json` 은 **로봇(Actions)이 만든다. 직접 넣거나 고치지 않는다.**
- 화면 파일은 여기 없다. 앱은 `patrickdfg/sayeon` 이 맡고 2027 탭이 이 저장소 자료를 읽는다.

## 글 올리기 (사용자가 "2027년 성령 말씀 N" 원고를 주면)

1. `git pull origin main`. `audio/N.mp3` 나 `work-upload/N.json.enc` 가 이미 있으면 멈추고 묻는다.
2. **저장소 바깥** 임시 폴더에 `N.json` 을 만든다.
   ```json
   {"category":"sayeon","year":2027,"no":2,"title":"성령 말씀 2",
    "content":"1문단 1줄\n1문단 2줄\n\n2문단 1줄\n\n3문단 1줄","topic_changes":[3]}
   ```
   - 첫 줄 `2027년 성령 말씀 N` 은 제목이라 `content` 에서 뺀다.
   - 글자·맞춤법·줄바꿈을 고치지 않는다. 원고의 빈 줄이 문단 경계다.
   - `topic_changes` 는 원고를 읽고 **내용이 완전히 새로 시작되는 문단 번호**를 적는다(1부터 세고 1번은 적지 않는다).
     물음과 대답, "그러니"처럼 받아 이어 가는 문단은 넣지 않는다. 모두 이어지면 `[]`.
3. 검사하고 잠근다(암호 필요 없음, `pip install cryptography`).
   ```bash
   python tools/validate_job.py <임시>/N.json
   python tools/inbox_crypt.py <임시>/N.json work-upload/N.json.enc
   ```
4. `work-upload/N.json.enc` **하나만** 커밋해 main 에 올린다. 커밋 글 예: `2027년 성령 말씀 N 원고 등록`. 원고 내용은 커밋 글에 적지 않는다.
5. 로봇이 글 추가 → 녹음본 만들기 → -16 LUFS → 문단 시간표 → 배포까지 한다. 알림은 sayeon 저장소가 15분마다 보고 **사용자들의 폰에 실제로 보낸다.**
6. 확인한다: Actions `Work 원고 자동 게시` 성공, 작업표가 지워짐, `audio/N.mp3` 생김, Pages 배포 성공.

이 명령을 돌릴 수 없는 환경이면 평문으로 올리지 말고 앱의 올리기(`https://patrickdfg.github.io/sayeon/upload/`)를 권한다.

## 육성 올리기 (m4a)

글이 먼저 올라가 있어야 한다. `recording-upload/N.m4a` 를 올리고 커밋 글에 **`[원본]`** 을 꼭 적는다(로봇이 음량만 -16 으로 맞춘다).
이미 -16·64kbps 모노로 맞춘 파일이면 `[소리크기]`. 표시가 없으면 잡음 제거가 돌아 소리가 달라진다. 이미 육성이 있는 편은 묻는다.

## 녹음본 소리 기준 (2027-01-01 사용자 확정)

로봇이 저절로 이 기준으로 만든다. **사용자가 말하기 전에는 바꾸지 않는다.** 기준 소리는 `audio/1.mp3` 다.

| 항목 | 기준 |
| --- | --- |
| 목소리 | Gemini 3.8 Flash-Lite TTS `ko-kr-storyteller-1`. 바로 곁에서 이야기하듯 가깝고 부드럽고 따뜻하게, 천천히 또박또박. 안 되면 현수(edge-tts) |
| 문장 사이 | 0.7~0.9초 |
| 문단 사이 | 이어지면 1.0초, 내용이 완전히 바뀌면 1.8초(`topic_changes`), 목록이 없으면 어림 |
| 숨소리 | 말 앞의 들숨은 지운다 |
| 소리 크기 | -16 LUFS, 꼭대기 -1 dBFS 이하 |
| 하지 않는 것 | 소리 늘리기(테이프 늘어진 느낌), 음색 조정(먹먹하고 멀게 들림), 에코 |

설정은 `tools/make_tts.py`(목소리·낭독 지침)와 `tools/pauses.py`(쉼·숨소리)에 있다. 낭독 지침에 "숨을 고르고" 같은 말은 쓰지 않는다.
Gemini 는 무료 한도(하루 약 10회) 때문에 한 편에 한 번만 부르고, 앱·브라우저에서 실시간으로 부르지 않는다.

한 편을 다시 녹음할 때는 사용자가 말한 경우에만, 그 편의 `tts` 항목을 지우고 `work-upload/tts/request.json` 에 `{"number": N}` 을 올린다(`SAYEON_PASS` 가 있는 환경에서만 할 수 있다).

## 꼭 지킬 것

- **저장소와 Actions 기록이 모두 공개다.** 평문 원고를 올리지 않고, 기록에 원고 글을 찍지 않는다.
- 비밀번호(`SAYEON_PASS`)·`GEMINI_API_KEY`·토큰을 채팅·파일·커밋에 쓰지 않고, 사용자에게 채팅으로 달라고 하지도 않는다. 둘은 저장소 비밀값에 들어 있다.
- 이미 올라간 편·음성을 덮어쓰지 않는다(교체는 사용자가 분명히 말할 때만 `"replace": true`). 강제 푸시 금지.
- 실패하면 원인만 알리고 우회하지 않는다. 확인하지 않은 것을 했다고 하지 않는다. 소리를 듣지 못했으면 "수치로만 확인"이라고 쓴다.
- 보고는 짧은 한국어로: 편 번호, 작업 결과, 배포 결과, 확인하지 못한 것.

## 도구를 고칠 때

`tools/`·`crypt.json`·`inbox-key.json` 은 sayeon 저장소의 사본이다(`validate_job.py` 는 그 저장소의 `skills/` 것). 고칠 때는 둘을 같이 맞춘다. 맡은 해는 `year.txt` 에 있다.
