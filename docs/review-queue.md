# 원문 변경 검토 큐

자동 생성 — 2026-11-23. `node scripts/check-sources.mjs --write` 가 만든다.

출처 12건 · 변경 5 · 접근 불가 0 · 동일 7 · 최초 기록 0

| 심각도 | 절차 | 출처 | 상태 | 원문 |
|---|---|---|---|---|
| 높음 · 절차가 달라질 수 있음 | bank-account | easylaw-bank | 원문 변경됨 | [외국인유학생 > 국내 생활 > 금융 거래 > 은행 이용 등](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=2853&ccfNo=3&cciNo=2&cnpClsNo=1) |
| 높음 · 절차가 달라질 수 있음 | health-insurance | easylaw-nhis | 원문 변경됨 | [외국인유학생 > 국내 생활 > 의료 > 국민건강보험 가입](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=2853&ccfNo=3&cciNo=5&cnpClsNo=1) |
| 높음 · 절차가 달라질 수 있음 | mobile-phone | easylaw-phone | 원문 변경됨 | [외국인유학생 > 국내 생활 > 통신 및 우편 > 휴대전화 등 가입](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=2853&ccfNo=3&cciNo=4&cnpClsNo=1) |
| 높음 · 절차가 달라질 수 있음 | part-time-work | easylaw-parttime | 원문 변경됨 | [외국인유학생 > 국내 생활 > 유학 중 아르바이트 > 시간제 취업(아르바이트)](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=2853&ccfNo=3&cciNo=6&cnpClsNo=1) |
| 높음 · 절차가 달라질 수 있음 | support-desks | easylaw-nhis-contacts | 원문 변경됨 | [외국인유학생 > 국내 생활 > 의료 > 국민건강보험 가입](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=2853&ccfNo=3&cciNo=5&cnpClsNo=1) |

### bank-account / easylaw-bank

- 판단 근거: 기간·기한, 기한, 제재, 제도 변경
- 영향받을 수 있는 칸: documents, terms
- 실제로 바뀐 줄:
  - `생활법령 포털 | 찾기쉬운 생활법령`
  - `이 누리집은 대한민국 공식 전자정부 누리집입니다.`
  - `회원가입`
  - `Korean (한국어)`
  - `English`

### health-insurance / easylaw-nhis

- 판단 근거: 기간·기한, 기한, 제재, 제도 변경
- 영향받을 수 있는 칸: terms, deadline
- 실제로 바뀐 줄:
  - `생활법령 포털 | 찾기쉬운 생활법령`
  - `이 누리집은 대한민국 공식 전자정부 누리집입니다.`
  - `회원가입`
  - `Korean (한국어)`
  - `English`

### mobile-phone / easylaw-phone

- 판단 근거: 기간·기한, 기한, 제재, 비용, 제출 서류, 제도 변경
- 영향받을 수 있는 칸: terms
- 실제로 바뀐 줄:
  - `생활법령 포털 | 찾기쉬운 생활법령`
  - `이 누리집은 대한민국 공식 전자정부 누리집입니다.`
  - `회원가입`
  - `Korean (한국어)`
  - `English`

### part-time-work / easylaw-parttime

- 판단 근거: 기간·기한, 기한, 제재, 비용, 제출 서류, 제도 변경
- 영향받을 수 있는 칸: documents, terms
- 실제로 바뀐 줄:
  - `생활법령 포털 | 찾기쉬운 생활법령`
  - `이 누리집은 대한민국 공식 전자정부 누리집입니다.`
  - `회원가입`
  - `Korean (한국어)`
  - `English`

### support-desks / easylaw-nhis-contacts

- 판단 근거: 기간·기한, 기한, 제재, 제도 변경
- 실제로 바뀐 줄:
  - `생활법령 포털 | 찾기쉬운 생활법령`
  - `이 누리집은 대한민국 공식 전자정부 누리집입니다.`
  - `회원가입`
  - `Korean (한국어)`
  - `English`

## 검토하는 법

1. 원문을 열어 무엇이 바뀌었는지 확인한다.
2. 규칙 YAML의 내용을 고친다.
3. 그 출처의 `checked_on` 을 오늘로, `next_check_on` 을 90일 뒤로 바꾸고 `changed_at` 을 지운다.
4. `changed_at` 을 지우지 않으면 화면에 계속 "확인 필요"가 남는다. 그게 의도한 동작이다.
