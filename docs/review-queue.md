# 원문 변경 검토 큐

자동 생성 — 2026-11-16. `node scripts/check-sources.mjs --write` 가 만든다.

출처 12건 · 변경 7 · 접근 불가 0 · 동일 5 · 최초 기록 0

| 심각도 | 절차 | 출처 | 상태 | 원문 |
|---|---|---|---|---|
| 중간 · 내용 확인 필요 | alien-registration | hikorea-176 | 원문 변경됨 | [외국인등록 대상 및 시기](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=176&PARENT_ID=139) |
| 중간 · 내용 확인 필요 | alien-registration | hikorea-177 | 원문 변경됨 | [외국인등록시 제출서류](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=177&PARENT_ID=139) |
| 중간 · 내용 확인 필요 | alien-registration | hikorea-178 | 원문 변경됨 | [외국인등록증 발급/재발급/교부](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=178&PARENT_ID=139) |
| 중간 · 내용 확인 필요 | arc-reissue | hikorea-178b | 원문 변경됨 | [외국인등록증 발급/재발급/교부](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=178&PARENT_ID=139) |
| 중간 · 내용 확인 필요 | arc-reissue | hikorea-196 | 원문 변경됨 | [외국인등록사항 변경 신고의무](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=196&PARENT_ID=146) |
| 중간 · 내용 확인 필요 | part-time-work | hikorea-187 | 원문 변경됨 | [체류자격외활동허가 절차/방법](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=187&PARENT_ID=142) |
| 중간 · 내용 확인 필요 | residence-report | hikorea-197 | 원문 변경됨 | [체류지변경 신고의무](https://www.hikorea.go.kr/info/InfoDatail.pt?CAT_SEQ=197&PARENT_ID=146) |

### alien-registration / hikorea-176

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

### alien-registration / hikorea-177

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

### alien-registration / hikorea-178

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

### arc-reissue / hikorea-178b

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

### arc-reissue / hikorea-196

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

### part-time-work / hikorea-187

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

### residence-report / hikorea-197

- 판단 근거: 본문이 바뀌었습니다
- 실제로 바뀐 줄:
  - `취업비자(E-7) 안내 길잡이`

## 검토하는 법

1. 원문을 열어 무엇이 바뀌었는지 확인한다.
2. 규칙 YAML의 내용을 고친다.
3. 그 출처의 `checked_on` 을 오늘로, `next_check_on` 을 90일 뒤로 바꾸고 `changed_at` 을 지운다.
4. `changed_at` 을 지우지 않으면 화면에 계속 "확인 필요"가 남는다. 그게 의도한 동작이다.
