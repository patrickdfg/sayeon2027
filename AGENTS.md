# 작업 규칙 (2027년 자료 저장소)

- 공통 규칙은 `patrickdfg/sayeon` 저장소의 `AGENTS.md` 를 따른다. 여기에는 다른 점만 적는다.
- 저장소가 공개다. **평문 원고를 올리지 않는다.** `python tools/inbox_crypt.py <저장소 바깥>/N.json work-upload/N.json.enc` 로 잠근 것만 올린다(암호 필요 없음, 작업표의 `year` 는 2027).
- 육성은 `recording-upload/N.m4a` 로 올리고 커밋 글에 `[원본]` 또는 `[소리크기]` 를 적는다.
- 편 번호는 1부터 새로 시작한다. 파일 이름은 2026년과 같은 꼴(`audio/N.mp3`, `audio/N.m4a`)이고 저장소가 달라 겹치지 않는다.
- 비밀값은 `SAYEON_PASS`(sayeon 과 같은 값), `GEMINI_API_KEY` 둘이다.
- 새 사연 알림은 여기서 보내지 않는다. 게시할 때 `latest.json` 에 마지막 편 번호를 적으면 sayeon 저장소의 `push-notify-2027.yml` 이 15분마다 보고 보낸다.
- `tools/`·`crypt.json`·`inbox-key.json` 은 sayeon 저장소의 사본이다. 고칠 때는 둘을 같이 맞춘다. 이 저장소가 맡은 해는 `year.txt` 에 있다.
- 녹음본(Gemini 목소리)의 소리 기준은 2027-01-01 에 확정했다. `patrickdfg/sayeon` 의 `AGENTS.md` "녹음본 소리 확정" 표를 따르고, 사용자가 말하기 전에는 바꾸지 않는다.
