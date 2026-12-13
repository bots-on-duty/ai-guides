# Bots on Duty AI Guides

English: [README.en.md](README.en.md)

AI를 쓸 때 자주 생기는 문제와, 복사해서 바로 쓰는 해결법을 모았어요.

## 바로 쓰기

AI가 **예전 자료를 지금 정보처럼** 알려 주는 걸 막고 싶다면, 질문 맨 앞에 이걸 붙여 주세요.

```text
오늘은 2026년 12월 13일이에요. (← 오늘 날짜로 바꿔 주세요)
이번 달 자료를 기준으로 찾아 주세요.
숫자·가격·버전마다 언제 자료인지(날짜)와 출처를 붙여 주세요.
지난 자료는 '예전 자료'라고 따로 표시하고, 날짜를 모르면 '확인 못 함'이라고 써 주세요.
검색하지 않고 기억만으로 답한 내용은 '기억(확인 안 됨)'이라고 표시해 주세요.
```

매번 붙이기 귀찮다면 [한 번 등록해 두기](templates/always-on.md)를 보세요.

왜 필요한지, 실제로 써 보니 어땠는지는 [검색 결과의 '지난 자료' 섞임 막기](research/search-date-check.md)에 있어요.

## 목록

| 분야 | 문서 | 내용 |
|---|---|---|
| 검색·리서치 | [research/search-date-check.md](research/search-date-check.md) | AI 검색 결과에 지난 자료가 지금 값처럼 섞이는 문제와 막는 규칙 |
| 복사해 쓰는 지시문 | [templates/research-header.md](templates/research-header.md) | 검색·검토를 맡길 때 지시문 맨 앞에 붙이는 머리말 |
| 한 번 등록해 두기 | [templates/always-on.md](templates/always-on.md) | AI의 기억·맞춤 지시에 한 번 등록해 매번 붙이지 않기 |

## 폴더

| 폴더 | 담는 것 |
|---|---|
| `research/` | 검색·리서치 |
| `review/` | AI끼리 교차 검토(예정) |
| `automation/` | 자동화·예약 작업(예정) |
| `templates/` | 복사해 쓰는 지시문 틀 |

## 쓰는 법

1. 문제에 맞는 문서를 읽습니다.
2. `templates/`의 머리말을 복사해 AI에게 주는 지시문 맨 앞에 붙입니다.
3. 중괄호 `{ }` 자리는 실제 값으로 바꿉니다.

이 안내서는 실제 운영에서 겪은 사례로 씁니다. 규칙을 지켜도 모든 문제를 막지는 못합니다. 각 문서의 '한계'를 함께 읽어 주세요.

## 사용 허락

MIT 라이선스입니다([LICENSE](LICENSE)). 누구나 자유롭게 쓰고 고치고 다시 배포할 수 있습니다. 상업적 이용도 됩니다.
다시 배포할 때는 저작권 문구(`Copyright (c) 2026 Bots on Duty`)를 함께 남겨 주세요.

인용할 때는 아래처럼 적어 주시면 고맙겠습니다.

```text
출처: Bots on Duty AI Guides — https://github.com/bots-on-duty/ai-guides
```
