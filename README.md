# city-atelier-img-3

[city-atelier](https://github.com/polos0117/city-atelier)(도시 공방)의 **셋째** 그림 저장소다(2026-12-08 열림 — 사용자 「img-2 구조 똑같이 세워서 저장소 연결 변경해줘」). **새 그림(webp)은 여기 `img/` 에 올린다.**
첫 저장소 [city-atelier-img](https://github.com/polos0117/city-atelier-img)(0 번)와 둘째 [city-atelier-img-2](https://github.com/polos0117/city-atelier-img-2)(1 번)는 닫혔다 — 이미 있는 이름의 교체만. **기록(`records/`) · 잠금 · 바탕 그림 · 화풍 비교 · 지구본 모형은 첫 저장소 그대로다.**

## 왜 하나 더 두나

GitHub Pages 사이트 한 개는 1 GB 까지다. 앞 저장소의 그림은 지우지도 옮기지도 않는다 — 옛 주소가 그대로 산다.

어느 그림이 어느 저장소에 있는지는 등록기가 `city-atelier` 의 `data/img.json` 에 `"where": {"<파일>": 2}` 로 적고,
화면(`lib/img.js` 의 `BASES`)이 그 번호로 주소를 고른다: `https://polos0117.github.io/city-atelier-img-3/img/<파일>`.

## 자리

```
img/<도시>_<세계>_<화풍>_f.webp           세계 그림 — 파일 이름 규칙은 첫 저장소 README · 코드 저장소 IMAGE_RULES.md 와 같다
img/<도시>_<세계>_<화풍>_f_casualN.webp   일상컷 N(90 = 캐릭터만의 컷)
img/<도시>_<세계>_<화풍>_vista.webp       전경
img/thumb/<같은 이름>                     목록용(긴 변 512, webp 72). 워크플로가 만든다 — 손으로 넣지 않는다
```

같은 이름을 두 저장소에 두지 않는다(등록기가 멈춘다). 원본 PNG 는 올리지 않는다(`.gitignore`). 덮어쓰기 · 강제 push 는 하지 않는다.

## 올리는 법

1. webp(품질 90, 1024×1536)를 이 저장소 `img/` 에, 기록은 **첫 저장소** `city-atelier-img` 의 `records/<도시>/` 에 넣고 각각 일반 push 한다. 썸네일은 만들지 않는다.
2. `썸네일` 워크플로(`.github/workflows/thumbs.yml`)가 코드 저장소의 `tools/make-thumbs.py` 로 `img/thumb/` 를 만들어 되커밋하고, 코드 저장소에 `repository_dispatch`(`images-updated`)를 보내 `그림 등록` 을 깨운다 — 이 저장소의 Actions 비밀 `CODE_REPO_TOKEN`(Fine-grained token, 저장소 city-atelier 하나, Contents: Read and write)으로.
3. Pages(Settings → Pages → main · / root)를 켜 둔다.

규칙의 정본은 코드 저장소 [IMAGE_RULES.md](https://github.com/polos0117/city-atelier/blob/main/IMAGE_RULES.md) · [docs/IMAGE_AUTOMATION.md](https://github.com/polos0117/city-atelier/blob/main/docs/IMAGE_AUTOMATION.md) 다.
