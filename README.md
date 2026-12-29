# 🎭 히디니의 관극 아카이브

히디니(@near_n_dear_)의 X(트위터) 관극 후기 타래를 원문 그대로 보존하는 정적 아카이브입니다.

- 사이트: https://hjiniy6.github.io/Theatre-archive/
- 원문 계정: [@near_n_dear_](https://x.com/near_n_dear_)
- 저장소: https://github.com/Hjiniy6/Theatre-archive

## 구조

```
index.html          정적 페이지 (검색·연도/작품 필터·타래 펼침)
data/reviews.json   관극 후기 데이터
```

### data/reviews.json 스키마

```json
{
  "meta": {
    "source": "X @near_n_dear_",
    "owner": "히디니",
    "generated_at": "2026-12-29T01:30:00Z",
    "review_count": 121,
    "reply_count": 553,
    "date_range": ["2025-01-08", "2026-12-24"]
  },
  "reviews": [
    {
      "id": "2136096043356082376",
      "yymmdd": "261224",
      "date": "2026-12-24",
      "show": "슬립노모어 서울",
      "title": "슬립노모어 와 함께하는 크리스마스 이브🎄",
      "tags": ["슬립노모어", "서울"],
      "cast": "Macbeth 매트 · Lady Macbeth 펀 · Macduff 이형진 · …",
      "cast_source": "sheet",
      "root_url": "https://x.com/near_n_dear_/status/2136096043356082376",
      "root_text": "261224 슬립노모어 와 함께하는 크리스마스 이브🎄\n\n...",
      "root_time": "2026-12-24T13:45:58Z",
      "replies": [
        {
          "id": "2136096047546216542",
          "time": "2026-12-24T13:45:59Z",
          "url": "https://x.com/near_n_dear_/status/2136096047546216542",
          "text": "..."
        }
      ]
    }
  ]
}
```

## 수집 규칙

- 후기 첫 글은 `yymmdd` 6자리 날짜 토큰으로 시작하는 글(예: `261224 ...`). 이 규칙으로 2016년 1월 ~ 2026년 12월 전체(10일 날짜 배치)를 훑어 총 928편을 수록했습니다.
- 2016~2024년 807편은 첫 글만 먼저 수록한 상태입니다(셀프 답글 타래·캐스팅은 아직 미수록, `cast`·`cast_source`는 빈 문자열). 2025~2026년 121편은 첫 글 + 셀프 답글 553건 + 확인된 회차 캐스팅 107편을 포함합니다.
- 2016~2024년 `show`는 첫 줄의 작품명을 규칙 기반으로 다듬은 값입니다(붙여쓰기·이모지·‘낮/밤/마티네’ 같은 회차 표시 정리).
- 각 첫 글 아래에 달린 @near_n_dear_ 본인 답글을 `id` 기준 중복 제거 후 시간순(오래된 순)으로 `replies`에 넣습니다.
- 관극과 무관한 일상·여행 글·RT는 제외합니다.
- `time`은 UTC ISO 8601 표기이며, 화면에는 KST로 변환해 표시합니다.
- `date`는 `yymmdd`에서 변환한 공연 날짜(YYYY-MM-DD)입니다.
- `cast`는 그 회차의 캐스팅 문자열(`역할 배우 · 역할 배우 …`, 단독 출연 콘서트는 출연자 이름만)입니다. 확인된 회차만 채우고, 확인하지 못한 회차는 `""`로 둡니다(추측으로 채우지 않음).
- `cast_source`는 캐스팅 출처 구분입니다: `sheet`(캐스팅 시트) · `web`(공개 웹 캐스팅 기록) · `fixed`(출연자 고정) · `""`(미확인).
- 화면 검색창은 작품·날짜·후기 내용과 함께 `cast`(배우 이름)도 검색합니다.

## 새 후기 추가하기

1. `data/reviews.json`의 `reviews` 배열에 새 객체를 추가합니다(기존 객체와 같은 필드, `cast`·`cast_source` 포함).
2. 화면은 배열 순서와 무관하게 `date` 기준 최신순으로 정렬해 표시합니다.
3. `meta.review_count`, `meta.reply_count`, `meta.date_range`도 함께 갱신합니다.
4. 저장소의 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 자동 반영됩니다(1~2분 내).
