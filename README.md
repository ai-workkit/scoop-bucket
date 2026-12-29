# ai-workkit/scoop-bucket

[깨비(Kkaebi)](https://github.com/ai-workkit/kkaebi) 터미널의 [Scoop](https://scoop.sh) 버킷입니다.

```powershell
scoop bucket add kkaebi https://github.com/ai-workkit/scoop-bucket
scoop install kkaebi/kkaebi
```

- `kkaebi`·`btctl` 명령과 시작 메뉴의 Kkaebi 바로가기가 생깁니다.
- 올리기: `scoop update kkaebi`
- 윈도우 x86_64. 실행 파일은 코드 서명이 없어 SmartScreen이 처음에 막을 수 있습니다("추가 정보" → "실행").
- 목록 파일(`bucket/kkaebi.json`)은 깨비 저장소의 `packaging/scoop/kkaebi.json`을 릴리스 파일로 채운 것입니다.

2026-12-29에 조직 이름이 `ai-workkit`으로 바뀌었습니다(저장소는 2026-12-23에 `dj258255`에서 옮겨 왔습니다). 그 전에 받은 버킷은 새 주소로 한 번 바꾸세요: `scoop bucket rm kkaebi` 뒤 `scoop bucket add kkaebi https://github.com/ai-workkit/scoop-bucket`. 지금은 GitHub가 옛 주소를 넘겨 주지만, 옛 조직 이름을 다른 사람이 쓰게 되면 넘김이 끊깁니다.
