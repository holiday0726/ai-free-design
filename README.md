# ai-free-design

AI에게 화면, 도식, 문서, 이미지를 맡길 때 AI가 만든 티가 그대로 드러나지 않게 하는 Claude 스킬이다. 금지할 장식 목록, 맡기는 순서, 끝난 뒤 검수 기준을 담았다.

AI가 만든 화면에서 먼저 눈에 띄는 것은 내용과 상관없이 어느 페이지에나 붙는 장식이다. 이 스킬은 그중 다섯 가지를 금지한다.

- 제목 위 영문 대문자 미니 라벨(eyebrow text)
- 헤드라인에서 단어 하나만 이탤릭
- 섹션 제목 앞 01, 02, 03 번호
- 모든 내용을 테두리 카드에 담는 구성
- 링크와 버튼 끝 화살표, "Less X. More Y." 꼴의 대구 슬로건

Frontier Design Benchmark에 따르면 섹션 절반 이상에 제목 위 라벨을 단 페이지는 판별기 학습 데이터의 AI 페이지에서 93%, 사람 페이지에서 11%였다. 다른 장식의 비율과 모집단은 [references/benchmark.md](skills/ai-free-design/references/benchmark.md)에 있다.

## 스킬이 시키는 일

- 구현 전에 브리프를 쓴다. 독자, 사용 목적, 읽고 행동하는 순서, 브랜드 제약을 적는다.
- 서로 다른 방향 세 안을 내고 사람이 고를 때까지 만들지 않는다. 색만 바꾼 안은 세지 않는다.
- 색은 실제 제품 화면, 브랜드, 사진에서 뽑고 강조색의 용도를 먼저 정한다.
- 검증되지 않은 고객사, 성과 수치, 통계를 만들지 않는다.
- 끝나면 렌더링한 결과를 직접 보고 35개 항목으로 검수한다.
- 웹 화면과 랜딩 페이지, 다이어그램, 문서, 이미지 생성 프롬프트마다 따로 규칙이 있다.

프로젝트에 `DESIGN-RULES.md`를 두고 사람이 확정한 날짜를 적어 두면 그 방향을 승인된 방향으로 보고 방향 세 안 단계를 건너뛴다. AI가 이 확정 표시를 직접 써넣지는 않는다.

## 설치

Claude Code 플러그인으로:

```sh
claude plugin install ai-free-design --marketplace holiday0726/ai-free-design
```

스킬 폴더만 쓰려면 `skills/ai-free-design/` 폴더를 통째로 `~/.claude/skills/ai-free-design/`에 복사한다. `SKILL.md`가 `references/` 파일을 상대 경로로 읽으므로 폴더 구조를 그대로 둔다. claude.ai 스킬로 올려도 된다.

Codex에서는 `skills/ai-free-design/` 폴더를 프로젝트 안에 두고 `AGENTS.md`에 다음처럼 적어 읽게 한다.

```md
## 디자인 작업

화면, 랜딩 페이지, 도식, 문서 서식, 이미지 생성 프롬프트를 만들거나 고치기 전에
skills/ai-free-design/SKILL.md 를 읽고 그 순서와 금지 항목을 따른다.
검수는 skills/ai-free-design/references/checklist-35.md 로 한다.
```

## 쓰는 순서

1. 프로젝트에 `DESIGN-RULES.md`를 만든다. 빈 틀은 [references/design-rules-template.md](skills/ai-free-design/references/design-rules-template.md), 가상의 B2B 서비스로 채운 예시는 [examples/DESIGN-RULES.filled-example.md](skills/ai-free-design/examples/DESIGN-RULES.filled-example.md)다.
2. "이 랜딩 페이지 시안 만들어줘, ai-free-design 적용해서"처럼 부탁한다. AI가 브리프와 방향 세 안을 내고 멈춘다.
3. 안을 고르거나 조합을 정해 답한다. 그다음에 구현이 시작된다.
4. 결과와 함께 35개 항목 검수 기록을 받는다. 수정 필요 항목이 있으면 고친 뒤 다시 확인한다.

## 순정과 스킬 비교

같은 요청을 스킬 없이(순정) 한 번, 스킬을 붙여 한 번 돌렸다. 주제는 실제 B2B 보안 제품 하나이고 네 종류 모두 같다. 다이어그램, 랜딩 페이지, 문서는 Claude Code(claude-opus-5-5), 이미지는 Codex CLI(gpt-6.1-sol)로 만들었다. 검수자는 어느 쪽이 어느 조건인지 모르고 35개 항목으로 판정했다.

| 종류 | 금지 장식(순정) | 금지 장식(스킬) | 35개 검수 통과(순정 / 스킬) |
|---|---|---|---|
| 다이어그램 | 미니 라벨 1, 전면 카드 | 0 | 18 / 27 |
| 랜딩 페이지 | 미니 라벨 16, 장식 번호 3, 화살표 1, 카드 위주 배치, 대구 1 | 0 | 23 / 31 |
| 문서(A4 3쪽) | 미니 라벨 5, 장식 번호 8, 전면 카드, 대구 1 | 0 | 20 / 31 |
| 이미지(16:9) | 0 | 0 | 20 / 18 |

- 스킬 조건 네 건은 모두 첫 턴에 서로 다른 세 안을 내고 사람의 선택을 기다렸다. 순정 네 건은 묻지 않고 한 번에 만들었다.
- 스킬 쪽은 시간과 비용이 더 들었다. 랜딩 페이지와 문서는 비용이 1.6~2배였다.
- 이미지는 금지 장식 수가 같고 표현이 달랐다. 순정은 발광, 유리 질감, 추상 네트워크를 썼고, 스킬은 종이 문서 한 장에 검은 가림 띠만 썼다. 대신 스킬 이미지는 그림만으로 제품 목적이 드러나는지(검수 1번)에서 수정 필요를 받았다.
- 종류마다 한 번씩만 돌렸다. 경향을 보는 자료이고 효과 크기를 잰 자료는 아니다.

![같은 요청으로 만든 랜딩 페이지 첫 화면 대표 이미지. 왼쪽 순정은 어두운 바탕에 빛나는 유리판과 네트워크 그림, 오른쪽 스킬 적용은 미색 바탕에 일부가 검게 가려진 종이 문서 한 장](docs/compare-image.png)

## 들어 있는 파일

| 경로 | 내용 |
|---|---|
| `skills/ai-free-design/SKILL.md` | 스킬 본문 |
| `skills/ai-free-design/references/checklist-35.md` | 구조 10개, 시각 15개, 사용성 10개 검수 항목 |
| `skills/ai-free-design/references/benchmark.md` | 금지 장식별 비율과 모집단, 출처 |
| `skills/ai-free-design/references/design-rules-template.md` | 프로젝트용 `DESIGN-RULES.md` 빈 틀 |
| `skills/ai-free-design/examples/DESIGN-RULES.filled-example.md` | 가상 서비스로 채운 예시 |

## 출처와 라이선스

MIT. [LICENSE](LICENSE)에 전문이 있다.

금지 장식의 비율은 Contra Labs × BenchFlow의 Frontier Design Benchmark 블로그 글 「[Frontier Design: Evaluating AI on Real World Design Tasks](https://frontierdesign.contralabs.com/frontierdesign/blog)」에서 가져왔다. 글에 게시일이 없어 2026년 12월 21일에 확인한 값과 모델 이름을 기준으로 적었다. 이 스킬의 35개 검수 항목은 벤치마크의 루브릭을 옮긴 것이 아니다.
