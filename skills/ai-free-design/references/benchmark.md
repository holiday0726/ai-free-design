# 금지 장식의 근거: Frontier Design Benchmark

- 출처: Contra Labs × BenchFlow, "Frontier Design: Evaluating AI on Real World Design Tasks", https://frontierdesign.contralabs.com/frontierdesign/blog
- 게시일 표시 없음. 푸터 연도 2026. 아래 수치와 모델 이름은 2026-12-21에 확인한 내용
- 절차: https://frontierdesign.contralabs.com/frontierdesign/methodology
- 루브릭: https://frontierdesign.contralabs.com/frontierdesign/rubric

## 용어

- 학습 데이터: 사람이 만든 페이지와 AI가 만든 페이지로 학습시킨 판별기(Slop Detector)의 데이터. 페이지 수는 글에 없음
- 사람 골든 디자인: 벤치마크가 과제마다 모은 사람 디자이너의 모범 결과물 19개

## 장식별 비율

모집단이 서로 다르므로 줄끼리 숫자를 바로 비교하지 않는다.

| 장식 | 모집단 | 비율 |
|---|---|---|
| 제목 위 작은 라벨 | 학습 데이터, 섹션 절반 이상에 라벨을 단 페이지 | AI 페이지 93%, 사람 페이지 11% |
| 섹션 제목 앞 번호 | 학습 데이터 | AI 페이지 17%, 사람 페이지 0개 |
| 섹션 제목 앞 번호 | 사람 골든 디자인 | 0개 |
| 헤드라인 한 단어 이탤릭 | 모델별 페이지 | Kimi K3.1 Pro 60%, GPT-6 Astra 53% |
| 헤드라인 한 단어 이탤릭 | 사람 골든 디자인 | 19개 가운데 1개 |
| 테두리 카드에 담긴 내용 | 모델별 페이지 | Gemini 4 Argon 92%, Gemini 4 Carbon 92%, Muse Spark 1.3 88% |
| 링크와 버튼 끝 가로 화살표 | 모델별 페이지 | Fable 5.2 88%, Opus 5.5 80%, Sonnet 5.5 90% |
| 링크와 버튼 끝 가로 화살표 | 다른 회사 모델 | 49% |
| 링크와 버튼 끝 대각선 화살표 | 모델별 페이지 | GPT-6 Astra 84%, GPT-6.1 Sol 92% |
| 링크와 버튼 끝 대각선 화살표 | 그 밖의 모델 | 15% |
| 제목 대부분이 짧은 대구 슬로건 | 모델별 페이지 | GPT-6.1 Sol 48%, 다른 회사 모델 2% |

- 테두리 카드의 92%는 AI 전체 값이 아니라 Gemini 두 모델의 값

## 절차와 루브릭

- 벤치마크의 사람 디자이너는 먼저 디자인 방향 세 가지를 담은 무드보드를 만들고, 피드백을 받은 뒤 사이트를 만듦
- 루브릭은 널리 알려진 디자인 원칙에서 고른 35개 기준을 구조, 시각 완성도, 내용과 사용 세 영역으로 묶음
- 이 스킬의 `checklist-35.md`는 루브릭 원문을 옮긴 것이 아님. 개수는 같지만 두 목록이 같은지는 확인하지 않음
