# video-ui

하이라이트 스튜디오의 **화면**입니다. 영상을 올리고, 추천 장면을 보고, 사람이 검수하고, 숏폼을 만듭니다. 자체 DB 없이 video-api만 호출합니다.

![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat&logo=docker&logoColor=white)

<img src="docs/images/review.jpg" width="720" />

*검수 화면: 위 타임라인에서 컷을 고르면 그 구간만 재생하고, 컷과 대사를 통과·수정합니다.*

- **기간**: 2026.11 ~ 진행 중 · 개인 프로젝트
- **테스트**: 33개

## 하이라이트 스튜디오

| 레포 | 역할 |
| --- | --- |
| [video-analyzer](https://github.com/Video-local/video-analyzer) | 영상 분석, 장면 추천, 숏폼 렌더 (FastAPI) |
| [video-api](https://github.com/Video-local/video-api) | 결과 저장, 사람 검수, 장면 검색, 숏폼 요청 (Django REST) |
| **video-ui** (여기) | 화면: 영상 올리기, 추천 장면, 검수, 숏폼 만들기 (Django 템플릿) |

## 화면

| 화면 | 내용 |
| --- | --- |
| 내 영상 | 썸네일 카드, 분석 상태, 다음에 할 일 |
| 영상 올리기 | 장르(LoL, 드라마)를 고르고 분석 시작 |
| 추천 장면 | 추천 목록과 원본 구간 재생 |
| 숏폼 만들기 | 장면 고르기, 세로 미리보기, 만든 숏폼. 문장으로 장면 찾기, LoL은 조건으로, 드라마는 인물로도 고름 |
| 등장인물 | 드라마 얼굴과 배우 맞추기 |
| 검수 | 컷과 그 컷의 대사를 함께 통과·불통·수정, 드라마는 말한 사람 고르기 |

## 핵심 구현

- **검수 타임라인**: 영상 전체의 컷과 대사를 한 줄에 그리고, 고른 컷은 확대해서 대사 블록을 끌어 시간을 고침. 단축키로 컷 이동·판정
- **api 호출은 한 파일에만**: `web/api_client.py`에 모으고 함수마다 부르는 경로(`GET /경로`)를 적어, 화면과 api 스펙을 맞춰 보기 쉽게 함
- **목업 없음**: 목업 JSON을 두지 않고 항상 실제 api 응답으로 그림. 자바스크립트는 재생·타임라인처럼 꼭 필요한 곳에만

## 실행

video-api의 compose에 `ui` 서비스로 들어 있습니다.

```bash
cd ../video-api && docker compose up --build      # → http://localhost:8000
docker compose exec ui python manage.py test
```

화면별 상세 동작과 설정은 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)에 있습니다.
