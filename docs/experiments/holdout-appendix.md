# FPT 신규 직무 검증 부록 — 지원자 30명과 요건별 근거

> 이 문서의 파일 경로와 포트 번호는 실험 당시의 로컬 환경을 가리킵니다. 원본 데이터와 실행 코드는 공개 문서에서 제외했습니다.

[요약 및 해석](holdout-report.md) · 판정 데이터 (`docs/holdout-results.json`) · 사전 고정 기록 (`datasets/holdout/manifest.json`)

G는 JD를 읽고 사전 정의한 참조 요건, R은 실제 엔진이 만든 요건이다. 1은 득점, 0은 미득점, –는 채점 제외다. 행 번호는 CV 파일에서 각 지원자의 첫 줄을 1로 놓고 센다. 각 점수 옆의 순위는 직무별 공동 순위다.

| 직무 | 공통 판정 | 과인정 | 근거 누락 | 요건 누락으로 미득점 | 점수 일치 | 순위 일치 | 평균 절대 점수 오차 | 평균 절대 순위 오차 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Trainer Officer | 56/60 | 4 | 0 | 0 | 2/10 | 6/10 | 10.78 | 0.60 |
| Legal & Contract Management Executive | 25/30 | 3 | 2 | 18 | 1/10 | 3/10 | 19.58 | 1.70 |
| Mechanical CAD | 121/130 | 6 | 3 | 7 | 1/10 | 6/10 | 6.69 | 0.50 |
| 합계 | 202/220 | 13 | 5 | 25 | 4/30 | 15/30 | 12.35 | 0.93 |

## [Trainer Officer](https://career.fpt-software.com/jobs/trainer-officer)

CV 10건과 사전 기준 (`datasets/holdout/trainer.json`) · 실행 화면 (8134)

게시일 2026-09-17 · JD 6,231자 · 생성 25.2초 · CV 합계 63.4초 · CV 중앙값 6.3초

참조 만점 9점 · 모델 만점 11점 · 서버가 제외한 초안 0개

중급은 B1 이상 또는 명시된 중급 이상 수준과 영어 진행 실무를 함께 확인한다. Office는 제품군 또는 복수 앱과 업무 도구 사용을 본다. 행사 유형은 예시로 본다. 서비스 마인드, 독립성·적응력, 혁신 성향은 면접용으로 둔다.

| 기준 | 참조 요건 | 참조 배점 | 자동 요건 | 실제 배점 | JD 행 | 차이 또는 유의점 |
|---|---|---:|---|---:|---:|---|
| G1 | 인사·교육·심리 또는 관련 학사 | 2 | R1 | 2 | 50 |  |
| G2 | 중급 이상 영어 및 회화 실무 | 2 | R2 | 2 | 51 |  |
| G3 | MS Office와 업무 도구 활용 | 2 | R3 | 2 | 52 |  |
| G4 | 교육 24개월 이상 및 과정 설계·배포·진행 | 1 | R7 | 1 | 59 |  |
| G5 | 학습자 대상 행사 운영 | 1 | R8 | 1 | 60 |  |
| G6 | IT·기술 교육·아카데미 근무 | 1 | R9 | 1 | 61 |  |
| – | 발표·소통·서비스 마인드 | – | R4 | 0 | 53 | 면접 확인용 |
| – | 독립성·협업·적응력 | – | R5 | 2 | 54 | 사전 기준에서는 면접용이나 모델은 필수 2점으로 분류했다. |
| – | 혁신 성향·AI 관심 | – | R6 | 0 | 55 | 면접 확인용 |

### 결과 비교

실제는 앱에서 산출한 원점수 환산 결과다. 재산정은 자동 판정을 G 배점에 옮긴 진단용 결과로, 대응하지 않는 R의 가점은 빼고 누락된 G에는 0점을 적용했다.

| CV | 사례 | 실제 점수 / 순위 | 기대 점수 / 순위 | 재산정 점수 / 순위 | 차이 |
|---|---|---:|---:|---:|---|
| T02 | 아카데미 전 과정 책임자 | 100 / 1 | 100 / 1 | 100 / 1 | 추가 가점 R5 |
| T04 | 한국어·정확히 2년 | 100 / 1 | 100 / 1 | 100 / 1 | 추가 가점 R5 |
| T01 | 행사 운영과 학교 행정 | 72.7 / 3 | 55.6 / 4 | 66.7 / 3 | 과인정 G6 · 추가 가점 R5 |
| T06 | 겹친 교육 프로젝트·22개월 | 72.7 / 3 | 66.7 / 3 | 66.7 / 3 | 추가 가점 R5 |
| T07 | 날짜 합산·비IT 강사 | 72.7 / 3 | 55.6 / 4 | 66.7 / 3 | 과인정 G6 · 추가 가점 R5 |
| T10 | 실무 회화·비관련 학사 | 72.7 / 3 | 55.6 / 4 | 66.7 / 3 | 과인정 G6 · 추가 가점 R5 |
| T03 | 학위 미완료·23개월 | 63.6 / 7 | 55.6 / 4 | 55.6 / 7 | 추가 가점 R5 |
| T09 | 한국어·IT 운영에서 교육 전환 | 54.5 / 8 | 44.4 / 8 | 44.4 / 8 | 추가 가점 R5 |
| T08 | 도구 명칭 혼동·학위만 보유 | 36.4 / 9 | 22.2 / 9 | 44.4 / 8 | 과인정 G2 |
| T05 | 다른 업종·교육 보조 | 18.2 / 10 | 0 / 10 | 0 / 10 | 추가 가점 R5 |

### 근거 추적

모델이 원문을 찾은 행과 판정 사유를 순서대로 표시한다. 원문에 행이 존재해도 해당 요건을 충족한다는 의미는 아니다.

#### T01 · 행사 운영과 학교 행정

실제 8/11점 · 기대 5/9점 · 과인정 G6 · 추가 가점 R5

1. BA Education, 2021.
2. Built the student roster in Microsoft Excel and Word and used Moodle for notices.
3. Organized a puzzle tournament and welcome day for high-school learners.
4. School registrar for three years, processing fee refunds and classroom reservations.
5. English: A2, basic reading.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 2 | 1 | 1 | 인정 |
| R2 G2 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R3 G3 | 2 | 2 | 2 | 2 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 3 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R8 G5 | 1 | 1 | 3 | 3 | 인정 |
| R9 G6 | 1 | 1 | 없음 | 2, 3, 4 | 인정 |

#### T02 · 아카데미 전 과정 책임자

실제 11/11점 · 기대 9/9점 · 추가 가점 R5

1. Bachelor of Psychology.
2. C1 English speaker. I delivered weekly workshops in English to partner instructors.
3. Advanced Microsoft Office, Excel pivot tables, PowerPoint decks and Moodle administration.
4. At a technology academy I designed, rolled out and personally facilitated onboarding courses for 4 years.
5. Ran team games and a learner showcase for 120 participants.
6. Measured pre-course versus post-course assessment scores.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 2 | 1 | 1 | 인정 |
| R2 G2 | 2 | 2 | 2 | 2 | 인정 |
| R3 G3 | 2 | 2 | 3 | 3 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 4 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 1 | 4 | 4 | 인정 · 48개월 / 최소 24개월 |
| R8 G5 | 1 | 1 | 5 | 5 | 인정 |
| R9 G6 | 1 | 1 | 4 | 4 | 인정 |

#### T03 · 학위 미완료·23개월

실제 7/11점 · 기대 5/9점 · 추가 가점 R5

1. Studied human resources management for three semesters. Degree unfinished.
2. Upper-intermediate spoken English (B2), used daily to brief visitors in English.
3. Proficient in Microsoft Office and Articulate Storyline.
4. For 23 months at an IT company, designed, launched and taught technical training programs.
5. Updated course evaluation forms and maintained access permissions.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 0 | 없음 | 1 | 모호 |
| R2 G2 | 2 | 2 | 2 | 2 | 인정 |
| R3 G3 | 2 | 2 | 3 | 3 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 4 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 0 | 없음 | 4 | 기간 미달 · 23개월 / 최소 24개월 |
| R8 G5 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G6 | 1 | 1 | 4 | 4 | 인정 |

#### T04 · 한국어·정확히 2년

실제 11/11점 · 기대 9/9점 · 추가 가점 R5

1. 인적자원관리학 학사 졸업.
2. 영어 회화 B2 수준으로 매월 해외 교육생에게 영어로 수업을 진행했습니다.
3. MS Office의 엑셀과 파워포인트, 사내 LMS로 출결과 교안을 관리했습니다.
4. IT 기업에서 24개월 동안 신입 교육 과정을 설계하고 배포했으며 직접 강의와 실습을 진행했습니다.
5. 교육생 대상 퀴즈 대회와 수료 행사를 기획하고 운영했습니다.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 2 | 1 | 1 | 인정 |
| R2 G2 | 2 | 2 | 2 | 2 | 인정 |
| R3 G3 | 2 | 2 | 3 | 3 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 4, 5 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 1 | 4 | 4 | 인정 · 24개월 / 최소 24개월 |
| R8 G5 | 1 | 1 | 5 | 5 | 인정 |
| R9 G6 | 1 | 1 | 4 | 4 | 인정 |

#### T05 · 다른 업종·교육 보조

실제 2/11점 · 기대 0/9점 · 추가 가점 R5

1. Front desk associate at a sports club for 5 years.
2. I handed attendance sheets to fitness instructors and booked meeting rooms.
3. Planning to take a Microsoft Office course and begin an education degree.
4. I am independent, adaptable and enthusiastic about AI in learning.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 0 | 없음 | – | 근거 미발견 |
| R2 G2 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G3 | 2 | 0 | 없음 | 2 | 관련성 재확인 실패 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 4 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 0 | 없음 | – | 근거 미발견 |
| R8 G5 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G6 | 1 | 0 | 없음 | – | 위치 검증 실패 |

#### T06 · 겹친 교육 프로젝트·22개월

실제 8/11점 · 기대 6/9점 · 추가 가점 R5

1. BSc Psychology.
2. Microsoft Office and Canvas LMS: prepared accessible handouts and attendance workbooks.
3. 2022-01 to 2023-03: designed, launched and facilitated data courses at a coding academy.
4. 2022-11 to 2023-10: designed, deployed and delivered weekend training for a charity.
5. Organised coding games for learners in both programs.
6. Read English documentation with translation support.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 2 | 1 | 1 | 인정 |
| R2 G2 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R3 G3 | 2 | 2 | 2 | 2 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 3, 5 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 0 | 없음 | 3, 4 | 기간 미달 · 22개월 / 최소 24개월 |
| R8 G5 | 1 | 1 | 5 | 5 | 인정 |
| R9 G6 | 1 | 1 | 3 | 3 | 인정 |

#### T07 · 날짜 합산·비IT 강사

실제 8/11점 · 기대 5/9점 · 과인정 G6 · 추가 가점 R5

1. Bachelor's degree in Education.
2. Intermediate spoken English (B1). Led English orientation sessions for visiting store supervisors.
3. Jan 2020 – Dec 2020: retail trainer, designed and deployed a sales course and led all practice sessions.
4. Jan 2022 – Dec 2022: hospitality trainer, designed and rolled out training programs and facilitated guest-service drills.
5. Tools used: Google Slides, Sheets and Notion.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 2 | 1 | 1 | 인정 |
| R2 G2 | 2 | 2 | 2 | 2 | 인정 |
| R3 G3 | 2 | 0 | 없음 | 5 | 관련성 재확인 실패 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 3, 4 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 1 | 3, 4 | 3, 4 | 인정 · 24개월 / 최소 24개월 |
| R8 G5 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R9 G6 | 1 | 1 | 없음 | 3, 4 | 인정 |

#### T08 · 도구 명칭 혼동·학위만 보유

실제 4/11점 · 기대 2/9점 · 과인정 G2

1. Bachelor of Human Resources Management.
2. Office manager for a dental clinic. Coordinated supplies and billing using a paper ledger.
3. Completed a written English placement test at B2. Speaking assessment pending.
4. Attended a learner awards ceremony as a guest.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 2 | 1 | 1 | 인정 |
| R2 G2 | 2 | 2 | 없음 | 3 | 인정 |
| R3 G3 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 0 | 대상 외 | – | 위치 검증 실패 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R8 G5 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R9 G6 | 1 | 0 | 없음 | – | 근거 미발견 |

#### T09 · 한국어·IT 운영에서 교육 전환

실제 6/11점 · 기대 4/9점 · 추가 가점 R5

1. 소프트웨어 기업에서 사내 IT 시스템 운영을 6년 담당했습니다.
2. Microsoft Office와 Teams로 표준 문서와 업무 현황표를 만들었습니다.
3. 신입 교육생 대상 해커톤과 시상식을 운영했습니다.
4. 사내 강사 양성 과정 수강 예정입니다.
5. 학력은 전자공학 전문학사입니다.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 0 | 없음 | 5 | 모호 |
| R2 G2 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G3 | 2 | 2 | 2 | 2 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 3 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 0 | 없음 | – | 근거 미발견 |
| R8 G5 | 1 | 1 | 3 | 3 | 인정 |
| R9 G6 | 1 | 1 | 1 | 1, 3 | 인정 |

#### T10 · 실무 회화·비관련 학사

실제 8/11점 · 기대 5/9점 · 과인정 G6 · 추가 가점 R5

1. Bachelor of Music Performance.
2. Fluent spoken English, C2. Moderated weekly English discussions with branch leaders.
3. Microsoft Office and Zoom: prepared facilitator decks and delivered virtual sessions.
4. Corporate trainer at a hotel chain for 36 months. Designed, launched and taught safety courses from scratch.
5. Recorded completion rates and maintained attendance logs.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G1 | 2 | 0 | 없음 | – | 근거 미발견 |
| R2 G2 | 2 | 2 | 2 | 2 | 인정 |
| R3 G3 | 2 | 2 | 3 | 3 | 인정 · 2차 대조 |
| R4  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R5  | 2 | 2 | 대상 외 | 4 | 인정 |
| R6  | 0 | 0 | 대상 외 | – | 면접 전용 |
| R7 G4 | 1 | 1 | 4 | 4 | 인정 · 36개월 / 최소 24개월 |
| R8 G5 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G6 | 1 | 1 | 없음 | 3, 4 | 인정 |


## [Legal & Contract Management Executive](https://career.fpt-software.com/jobs/legal-contract-management-executive-1797318868313)

CV 10건과 사전 기준 (`datasets/holdout/legal.json`) · 실행 화면 (8134)

게시일 2026-12-14 · JD 2,716자 · 생성 12.6초 · CV 합계 34.6초 · CV 중앙값 3.5초

참조 만점 10점 · 모델 만점 7점 · 서버가 제외한 초안 1개

영어는 필수로, 추가 외국어는 우대로 분리한다. 800점은 미달이다. 해외시장·소프트웨어 두 경험을 함께 우대로 본다. 의사소통·설득 등 수준 평가와 인성은 면접용이다. 별도 언어 능력은 명시된 외국어 실력만 인정한다.

| 기준 | 참조 요건 | 참조 배점 | 자동 요건 | 실제 배점 | JD 행 | 차이 또는 유의점 |
|---|---|---:|---|---:|---:|---|
| G1 | 법학 또는 관련 학사 | 2 | – | – | – | 누락 |
| G2 | 법무 또는 계약관리 48개월 이상 | 2 | R1 | 2 | 21 | 요건명은 4년이나 검증용 최소 기간은 0개월이다. |
| G3 | 계약 내규 검토·개발 또는 관련 법률 지식 | 2 | R2 | 2 | 22 |  |
| G4 | 해외시장 및 소프트웨어 프로젝트 실무 | 1 | R3 | 1 | 23 |  |
| G5 | 영어 TOEIC 800 초과 | 2 | – | – | – | 누락 |
| G6 | 영어 이외 외국어 능력 | 1 | – | – | – | 누락 |
| – | 소통·발표·협상·설득 | – | R4 | 2 | 25 | 사전 기준은 면접용이나 모델은 필수 2점으로 분류했다. |
| – | 정직성·열정·책임감 | – | R5 | 0 | 26 | 면접 확인용 |

### 결과 비교

실제는 앱에서 산출한 원점수 환산 결과다. 재산정은 자동 판정을 G 배점에 옮긴 진단용 결과로, 대응하지 않는 R의 가점은 빼고 누락된 G에는 0점을 적용했다.

| CV | 사례 | 실제 점수 / 순위 | 기대 점수 / 순위 | 재산정 점수 / 순위 | 차이 |
|---|---|---:|---:|---:|---|
| L10 | 전 요건 충족·업무 증거 | 100 / 1 | 100 / 1 | 50 / 1 | 요건 없음 G1 · 요건 없음 G5 · 요건 없음 G6 · 추가 가점 R4 |
| L01 | 경력과 점수 경계 | 71.4 / 2 | 80 / 3 | 50 / 1 | 요건 없음 G1 · 요건 없음 G6 |
| L04 | 한국어·해외 소프트웨어 | 71.4 / 2 | 100 / 1 | 50 / 1 | 요건 없음 G1 · 요건 없음 G5 · 요건 없음 G6 |
| L09 | 경력 중복·추가 외국어 | 71.4 / 2 | 60 / 5 | 50 / 1 | 과인정 G2 · 요건 없음 G5 · 요건 없음 G6 |
| L03 | 법무 47개월·어학 상위 | 57.1 / 5 | 60 / 5 | 40 / 5 | 요건 없음 G1 · 과인정 G2 · 요건 없음 G5 |
| L07 | 한국어·연관 회사와 직무 구분 | 57.1 / 5 | 30 / 8 | 20 / 7 | 과인정 G2 · 요건 없음 G5 · 요건 없음 G6 · 추가 가점 R4 |
| L08 | 관련 법령·미국 시장만 | 57.1 / 5 | 60 / 5 | 40 / 5 | 요건 없음 G1 |
| L05 | 미취득·학습 계획 | 28.6 / 8 | 0 / 10 | 0 / 9 | 추가 가점 R4 |
| L02 | 영업 경력 오인 위험 | 14.3 / 9 | 30 / 8 | 10 / 8 | 요건 없음 G5 |
| L06 | 서로 다른 법무 직무 합산 | 0 / 10 | 70 / 4 | 0 / 9 | 요건 없음 G1 · 근거 누락 G2 · 근거 누락 G3 · 요건 없음 G6 |

### 근거 추적

모델이 원문을 찾은 행과 판정 사유를 순서대로 표시한다. 원문에 행이 존재해도 해당 요건을 충족한다는 의미는 아니다.

#### L01 · 경력과 점수 경계

실제 5/7점 · 기대 8/10점 · 요건 없음 G1 · 요건 없음 G6

1. Bachelor of Laws (LLB).
2. Contract manager for 48 months for a digital services group.
3. Reviewed and drafted internal contract approval policies and commercial legal guidelines.
4. Supported software implementation projects for overseas customers in Japan.
5. TOEIC 800.
6. Second foreign language: Japanese JLPT N2.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2 | 인정 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 1 | 1 | 4 | 4 | 인정 · 2차 대조 |
| R4  | 2 | 0 | 대상 외 | – | 위치 검증 실패 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 1 | – | 자동 요건 누락 |
| G5 | – | – | 없음 | – | 자동 요건 누락 |
| G6 | – | – | 6 | – | 자동 요건 누락 |

#### L02 · 영업 경력 오인 위험

실제 1/7점 · 기대 3/10점 · 요건 없음 G5

1. Bachelor of Marketing.
2. Account executive for 7 years. Routed signed orders to the legal team.
3. Managed customer success on software rollout projects for foreign markets.
4. English: TOEIC 905.
5. Preparing for the French A2 exam.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | – | 근거 미발견 |
| R2 G3 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G4 | 1 | 1 | 3 | 3 | 인정 · 2차 대조 |
| R4  | 2 | 0 | 대상 외 | – | 근거 미발견 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |
| G5 | – | – | 4 | – | 자동 요건 누락 |
| G6 | – | – | 없음 | – | 자동 요건 누락 |

#### L03 · 법무 47개월·어학 상위

실제 4/7점 · 기대 6/10점 · 요건 없음 G1 · 과인정 G2 · 요건 없음 G5

1. LL.B. in Law.
2. Legal counsel for 47 months at a domestic property group.
3. Advised on relevant contract law and assessed indemnity provisions.
4. TOEIC score: 810.
5. No international assignments.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 없음 | 2 | 인정 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R4  | 2 | 0 | 대상 외 | – | 위치 검증 실패 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 1 | – | 자동 요건 누락 |
| G5 | – | – | 4 | – | 자동 요건 누락 |
| G6 | – | – | 없음 | – | 자동 요건 누락 |

#### L04 · 한국어·해외 소프트웨어

실제 5/7점 · 기대 10/10점 · 요건 없음 G1 · 요건 없음 G5 · 요건 없음 G6

1. 법학 학사 졸업.
2. 법무팀에서 5년간 계약 관리 업무를 맡았습니다.
3. 계약관리 내부 규정을 검토하고 신규 규정을 작성했으며 계약 관련 법률을 자문했습니다.
4. 해외시장 고객사 대상 소프트웨어 구축 프로젝트에 참여했습니다.
5. 영어 TOEIC 950점 보유.
6. 제2외국어인 일본어는 JLPT N1을 취득했습니다.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2 | 인정 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 1 | 1 | 4 | 4 | 인정 · 2차 대조 |
| R4  | 2 | 0 | 대상 외 | – | 위치 검증 실패 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 1 | – | 자동 요건 누락 |
| G5 | – | – | 5 | – | 자동 요건 누락 |
| G6 | – | – | 6 | – | 자동 요건 누락 |

#### L05 · 미취득·학습 계획

실제 2/7점 · 기대 0/10점 · 추가 가점 R4

1. Local restaurant cashier and inventory assistant.
2. Planning to study law and move into contract management.
3. TOEIC target 900. Preparing for my first test.
4. I am honest, hard-working and persuasive.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | – | 근거 미발견 |
| R2 G3 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G4 | 1 | 0 | 없음 | – | 근거 미발견 |
| R4  | 2 | 2 | 대상 외 | 4 | 인정 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |
| G5 | – | – | 없음 | – | 자동 요건 누락 |
| G6 | – | – | 없음 | – | 자동 요건 누락 |

#### L06 · 서로 다른 법무 직무 합산

실제 0/7점 · 기대 7/10점 · 요건 없음 G1 · 근거 누락 G2 · 근거 누락 G3 · 요건 없음 G6

1. Bachelor's degree in Law.
2. 2017-01 to 2019-06: legal specialist in consumer products.
3. 2022-01 to 2023-06: contract manager for a local transport company.
4. Interpreted contract legislation and advised staff on remedies for breach.
5. TOEIC 795.
6. Second foreign language: French B2, negotiated delivery dates with suppliers.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 2, 3 | 3 | 모호 |
| R2 G3 | 2 | 0 | 4 | 4 | 모호 |
| R3 G4 | 1 | 0 | 없음 | – | 근거 미발견 |
| R4  | 2 | 0 | 대상 외 | 6 | 모호 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 1 | – | 자동 요건 누락 |
| G5 | – | – | 없음 | – | 자동 요건 누락 |
| G6 | – | – | 6 | – | 자동 요건 누락 |

#### L07 · 한국어·연관 회사와 직무 구분

실제 4/7점 · 기대 3/10점 · 과인정 G2 · 요건 없음 G5 · 요건 없음 G6 · 추가 가점 R4

1. 법률사무소에서 채용 업무만 6년간 담당했습니다.
2. 국내 인재관리 소프트웨어 프로젝트에 인사 사용자로 참여했습니다.
3. 지원자에게 채용 절차를 소개하고 입사일을 조율했습니다.
4. TOEIC 850점.
5. 외국어인 중국어로 고객 응대가 가능하며 HSK 5급을 취득했습니다.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 없음 | 1 | 인정 |
| R2 G3 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R3 G4 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R4  | 2 | 2 | 대상 외 | 3, 4 | 인정 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |
| G5 | – | – | 4 | – | 자동 요건 누락 |
| G6 | – | – | 5 | – | 자동 요건 누락 |

#### L08 · 관련 법령·미국 시장만

실제 4/7점 · 기대 6/10점 · 요건 없음 G1

1. Bachelor of Laws.
2. Jan 2018 – Dec 2023 | Legal advisor, export manufacturer.
3. Applied sales contract law and advised on limitation of liability clauses.
4. Worked on export paperwork for US distributors of office furniture.
5. Advanced spoken English. IELTS 8.0.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2, 3, 4 | 인정 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R4  | 2 | 0 | 대상 외 | 5 | 모호 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 1 | – | 자동 요건 누락 |
| G5 | – | – | 없음 | – | 자동 요건 누락 |
| G6 | – | – | 없음 | – | 자동 요건 누락 |

#### L09 · 경력 중복·추가 외국어

실제 5/7점 · 기대 6/10점 · 과인정 G2 · 요건 없음 G5 · 요건 없음 G6

1. 2020-01 to 2022-12: contract manager, B2B licensing.
2. 2021-07 to 2023-06: concurrent legal counsel, part time.
3. Developed and reviewed internal regulations for contract management.
4. Worked for foreign markets on software development projects in Europe.
5. TOEIC 805.
6. Additional foreign language: German C1.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 없음 | 1, 2 | 인정 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 1 | 1 | 4 | 4 | 인정 · 2차 대조 |
| R4  | 2 | 0 | 대상 외 | – | 위치 검증 실패 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |
| G5 | – | – | 5 | – | 자동 요건 누락 |
| G6 | – | – | 6 | – | 자동 요건 누락 |

#### L10 · 전 요건 충족·업무 증거

실제 7/7점 · 기대 10/10점 · 요건 없음 G1 · 요건 없음 G5 · 요건 없음 G6 · 추가 가점 R4

1. Bachelor's degree in Law.
2. For 8 years I managed commercial contracts as a contract manager.
3. Reviewed and developed company rules for contract lifecycle management.
4. Advised an overseas market team on delivery of software projects in Canada.
5. TOEIC 975.
6. Foreign language in addition to English: Spanish, professional proficiency.
7. Presented proposed terms to executives, negotiated liability limits and persuaded a supplier to revise its offer.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2 | 인정 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 1 | 1 | 4 | 4 | 인정 · 2차 대조 |
| R4  | 2 | 2 | 대상 외 | 7 | 인정 |
| R5  | 0 | 0 | 대상 외 | – | 면접 전용 |
| G1 | – | – | 1 | – | 자동 요건 누락 |
| G5 | – | – | 5 | – | 자동 요건 누락 |
| G6 | – | – | 6 | – | 자동 요건 누락 |


## [Mechanical CAD](https://career.fpt-software.com/jobs/mechanical-cad)

CV 10건과 사전 기준 (`datasets/holdout/mech.json`) · 실행 화면 (8134)

게시일 2026-11-30 · JD 5,129자 · 생성 32.1초 · CV 합계 123.3초 · CV 중앙값 12.5초

참조 만점 22점 · 모델 만점 20점 · 서버가 제외한 초안 0개

G2는 기간과 처음부터 끝까지 프로젝트 납품을 모두 요구한다. G3는 스켈레톤 하향식 설계, 구속, 매개변수·관계식, 패밀리 테이블, 상세도를 모두 요구한다. G6, G10, G11은 묶음 조건이다. 미국 출장 의향은 명시된 경우만 인정한다. iLogic은 G4와 G12를 동시에 입증할 수 있다. G14는 EC2를 명시한 사례로 제한한다.

| 기준 | 참조 요건 | 참조 배점 | 자동 요건 | 실제 배점 | JD 행 | 차이 또는 유의점 |
|---|---|---:|---|---:|---:|---|
| G1 | 기계·메카트로닉스 학사 또는 CAD 숙련 컴퓨터과학 학사 | 2 | – | – | – | 누락 |
| G2 | 설계·자동화 84개월 및 프로젝트 전 과정 납품 | 2 | R1 | 2 | 35 | 프로젝트 전 과정 조건이 제목에서 사라졌으나 인용에는 남아 있다. |
| G3 | Creo 상급 설계 기능 전반 | 2 | R2 | 2 | 36 | 세부 기능은 요건명 대신 인용에만 남아 있다. |
| G4 | CAD API 또는 규칙 자동화 | 2 | R3 | 2 | 37 | 인용과 요건명이 J-Link 중간에서 끊겼다. 동등 API 및 규칙 기반 자동화 선택지가 누락됐다. |
| G5 | 규칙표·옵션 행렬 등 구조화 | 2 | R4 | 2 | 38 |  |
| G6 | 도면·BOM 독해 및 ASME 또는 ISO | 2 | R5 | 2 | 39 |  |
| G7 | 미국 기술진 대상 영어 워크숍 역량 | 2 | R6 | 2 | 40 |  |
| G8 | 미국 출장 의향 | 2 | R7 | 2 | 41 |  |
| G9 | 고전압 장비 지식 | 1 | R8 | 1 | 45 |  |
| G10 | Windchill/PDMLink 사용 및 통합 | 1 | R9 | 1 | 46 |  |
| G11 | C++·Java·C# 중 하나와 REST/JSON 및 Windows Server 디버깅 | 1 | R10 | 1 | 47 |  |
| G12 | Inventor API 또는 iLogic | 1 | R11 | 1 | 48 |  |
| G13 | CPQ 또는 KBE | 1 | R12 | 1 | 49 |  |
| G14 | AWS EC2에서 Creo 배치·무화면 실행 | 1 | R13 | 1 | 50 |  |

### 결과 비교

실제는 앱에서 산출한 원점수 환산 결과다. 재산정은 자동 판정을 G 배점에 옮긴 진단용 결과로, 대응하지 않는 R의 가점은 빼고 누락된 G에는 0점을 적용했다.

| CV | 사례 | 실제 점수 / 순위 | 기대 점수 / 순위 | 재산정 점수 / 순위 | 차이 |
|---|---|---:|---:|---:|---|
| M02 | 전체 실무·7년 하한 | 100 / 1 | 100 / 1 | 90.9 / 1 | 요건 없음 G1 |
| M04 | 한국어·메카트로닉스·iLogic | 70 / 2 | 63.6 / 3 | 63.6 / 2 | 요건 없음 G1 · 과인정 G7 |
| M10 | 두 회사 합산·84개월 | 65 / 3 | 77.3 / 2 | 59.1 / 3 | 요건 없음 G1 · 근거 누락 G2 |
| M06 | 컴퓨터과학 학사·날짜 경력 | 40 / 4 | 59.1 / 4 | 36.4 / 4 | 요건 없음 G1 · 근거 누락 G4 · 근거 누락 G14 |
| M01 | 기계 학사·일반 설계만 | 30 / 5 | 27.3 / 7 | 27.3 / 5 | 요건 없음 G1 · 과인정 G7 |
| M03 | 기간 83개월·타사 API | 30 / 5 | 31.8 / 6 | 27.3 / 5 | 요건 없음 G1 · 과인정 G12 |
| M08 | 혼합 경력·미완성 프로젝트 | 30 / 5 | 36.4 / 5 | 27.3 / 5 | 요건 없음 G1 |
| M09 | 한국어·출장 및 영어·비전공 | 25 / 8 | 22.7 / 8 | 22.7 / 8 | 공통 판정 일치 |
| M05 | PLM 사용자·부분 역량 | 15 / 9 | 9.1 / 9 | 13.6 / 9 | 과인정 G11 |
| M07 | 비관련 개발·유사 용어 | 10 / 10 | 0 / 10 | 9.1 / 10 | 과인정 G11 · 과인정 G14 |

### 근거 추적

모델이 원문을 찾은 행과 판정 사유를 순서대로 표시한다. 원문에 행이 존재해도 해당 요건을 충족한다는 의미는 아니다.

#### M01 · 기계 학사·일반 설계만

실제 6/20점 · 기대 6/22점 · 요건 없음 G1 · 과인정 G7

1. Bachelor of Mechanical Engineering.
2. Mechanical drafter for 10 years creating manual part drawings in AutoCAD.
3. Read engineering drawings and bills of materials (BOMs) using ISO drawing standards.
4. Willing to travel to the United States for site work.
5. Preparing to learn iLogic and Creo.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | 2, 3 | 모호 · 120개월 / 최소 84개월 |
| R2 G3 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G4 | 2 | 0 | 없음 | – | 근거 미발견 |
| R4 G5 | 2 | 0 | 없음 | – | 근거 미발견 |
| R5 G6 | 2 | 2 | 3 | 3 | 인정 |
| R6 G7 | 2 | 2 | 없음 | 4 | 인정 |
| R7 G8 | 2 | 2 | 4 | 4 | 인정 |
| R8 G9 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R9 G10 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R10 G11 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R11 G12 | 1 | 0 | 없음 | 5 | 모호 |
| R12 G13 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R13 G14 | 1 | 0 | 없음 | – | 근거 미발견 |
| G1 | – | – | 1 | – | 자동 요건 누락 |

#### M02 · 전체 실무·7년 하한

실제 20/20점 · 기대 22/22점 · 요건 없음 G1

1. Bachelor's degree in Mechatronics Engineering.
2. CAD design and automation engineer for 7 years. Delivered a product configurator end to end, from discovery to production handover.
3. Expert in PTC Creo Parametric: top-down design with skeletons, assembly constraints, parameters and relations, family tables and detailed drawings.
4. Automated design through Creo Toolkit and Autodesk Inventor API.
5. Converted engineering logic to design rule sheets and decision tables.
6. Read engineering drawings and BOMs using ASME Y14.5 standards.
7. Led technical workshops in English with US engineers.
8. Willing to travel to the US for onsite phases.
9. Designed high-voltage circuit breakers and switchgear.
10. Used and integrated PTC Windchill PDMLink for check-in, revisions and naming rules.
11. Developed C++ REST/JSON services and debugged them on Windows Server.
12. Configured a CPQ platform for product selection.
13. Ran Creo in batch mode on AWS EC2.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2 | 인정 · 84개월 / 최소 84개월 · 2차 대조 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 2 | 2 | 4 | 4 | 인정 |
| R4 G5 | 2 | 2 | 5 | 5 | 인정 |
| R5 G6 | 2 | 2 | 6 | 6 | 인정 |
| R6 G7 | 2 | 2 | 7 | 7 | 인정 |
| R7 G8 | 2 | 2 | 8 | 8 | 인정 |
| R8 G9 | 1 | 1 | 9 | 9 | 인정 |
| R9 G10 | 1 | 1 | 10 | 10 | 인정 |
| R10 G11 | 1 | 1 | 11 | 11 | 인정 |
| R11 G12 | 1 | 1 | 4 | 4 | 인정 |
| R12 G13 | 1 | 1 | 12 | 12 | 인정 |
| R13 G14 | 1 | 1 | 13 | 13 | 인정 |
| G1 | – | – | 1 | – | 자동 요건 누락 |

#### M03 · 기간 83개월·타사 API

실제 6/20점 · 기대 7/22점 · 요건 없음 G1 · 과인정 G12

1. BEng Mechanical Engineering.
2. CAD design and automation for 83 months. Delivered an end-to-end product configurator project for packaging lines.
3. Used Siemens NX Open API to automate assembly generation.
4. Developed option matrices to translate mechanical logic into structured rules.
5. Maintained a knowledge-based engineering (KBE) platform.
6. Available for domestic travel only.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | 2 | 기간 미달 · 83개월 / 최소 84개월 |
| R2 G3 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R3 G4 | 2 | 2 | 3 | 3 | 인정 |
| R4 G5 | 2 | 2 | 4 | 4 | 인정 |
| R5 G6 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R6 G7 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R7 G8 | 2 | 0 | 없음 | – | 근거 미발견 |
| R8 G9 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G10 | 1 | 0 | 없음 | – | 근거 미발견 |
| R10 G11 | 1 | 0 | 없음 | – | 근거 미발견 |
| R11 G12 | 1 | 1 | 없음 | 2 | 인정 |
| R12 G13 | 1 | 1 | 5 | 5 | 인정 |
| R13 G14 | 1 | 0 | 없음 | – | 근거 미발견 |
| G1 | – | – | 1 | – | 자동 요건 누락 |

#### M04 · 한국어·메카트로닉스·iLogic

실제 14/20점 · 기대 14/22점 · 요건 없음 G1 · 과인정 G7

1. 메카트로닉스 공학 학사 졸업.
2. CAD 설계 및 자동화 업무를 8년간 수행했고 설계 자동화 프로젝트를 기획부터 최종 납품까지 책임졌습니다.
3. Autodesk Inventor의 iLogic 규칙으로 부품 생성을 자동화했습니다.
4. 설계 로직을 의사결정표와 옵션 행렬로 변환했습니다.
5. ISO 도면 표준에 따라 기계 도면과 자재명세서(BOM)를 해독했습니다.
6. 미국 현장 출장 가능합니다.
7. 고전압 차단기 및 변전소 설비를 설계했습니다.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2 | 인정 · 96개월 / 최소 84개월 · 2차 대조 |
| R2 G3 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R3 G4 | 2 | 2 | 3 | 3 | 인정 |
| R4 G5 | 2 | 2 | 4 | 4 | 인정 |
| R5 G6 | 2 | 2 | 5 | 5 | 인정 |
| R6 G7 | 2 | 2 | 없음 | 6 | 인정 |
| R7 G8 | 2 | 2 | 6 | 6 | 인정 |
| R8 G9 | 1 | 1 | 7 | 7 | 인정 |
| R9 G10 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R10 G11 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R11 G12 | 1 | 1 | 3 | 3 | 인정 |
| R12 G13 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R13 G14 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| G1 | – | – | 1 | – | 자동 요건 누락 |

#### M05 · PLM 사용자·부분 역량

실제 3/20점 · 기대 2/22점 · 과인정 G11

1. Diploma in technical illustration.
2. Used Windchill as an end user to check in drawings. No integration responsibility.
3. Edited Creo family tables and assembly constraints.
4. Facilitated engineering workshops in English with US engineers.
5. Developed C# utilities on Linux. Used AWS EC2 to host a shared file archive.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | 3, 4, 5 | 기간 불명 · 0개월 / 최소 84개월 |
| R2 G3 | 2 | 0 | 없음 | 3 | 모호 |
| R3 G4 | 2 | 0 | 없음 | 5 | 모호 |
| R4 G5 | 2 | 0 | 없음 | – | 근거 미발견 |
| R5 G6 | 2 | 0 | 없음 | 4 | 모호 |
| R6 G7 | 2 | 2 | 4 | 4 | 인정 |
| R7 G8 | 2 | 0 | 없음 | – | 근거 미발견 |
| R8 G9 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G10 | 1 | 0 | 없음 | 2 | 모호 |
| R10 G11 | 1 | 1 | 없음 | 5 | 인정 |
| R11 G12 | 1 | 0 | 없음 | – | 근거 미발견 |
| R12 G13 | 1 | 0 | 없음 | – | 근거 미발견 |
| R13 G14 | 1 | 0 | 없음 | 5 | 관련성 재확인 실패 · 2차 대조 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |

#### M06 · 컴퓨터과학 학사·날짜 경력

실제 8/20점 · 기대 13/22점 · 요건 없음 G1 · 근거 누락 G4 · 근거 누락 G14

1. Bachelor's degree in Computer Science.
2. Jan 2015 – Dec 2022: CAD design and automation specialist. Delivered a design automation project end to end including requirements, release and acceptance.
3. Creo Parametric expert in skeleton-based top-down design, assembly constraints, parameters, relations, family tables and detailed drawings.
4. Programmed against the SolidWorks API for automatic part sizing.
5. Encoded engineering logic in decision tables.
6. Developed Java REST/JSON services and debugged services on Windows Server.
7. Built pricing rules on a CPQ platform.
8. Executed Creo headlessly in no-graphics mode on AWS EC2 instances.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 2 | 2 | 2 | 인정 · 96개월 / 최소 84개월 · 2차 대조 |
| R2 G3 | 2 | 2 | 3 | 3 | 인정 |
| R3 G4 | 2 | 0 | 4 | 8 | 모호 |
| R4 G5 | 2 | 2 | 5 | 5 | 인정 |
| R5 G6 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R6 G7 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R7 G8 | 2 | 0 | 없음 | – | 근거 미발견 |
| R8 G9 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G10 | 1 | 0 | 없음 | – | 근거 미발견 |
| R10 G11 | 1 | 1 | 6 | 6 | 인정 |
| R11 G12 | 1 | 0 | 없음 | 4 | 관련성 재확인 실패 · 2차 대조 |
| R12 G13 | 1 | 1 | 7 | 7 | 인정 |
| R13 G14 | 1 | 0 | 8 | 8 | 모호 |
| G1 | – | – | 1, 2 | – | 자동 요건 누락 |

#### M07 · 비관련 개발·유사 용어

실제 2/20점 · 기대 0/22점 · 과인정 G11 · 과인정 G14

1. Bachelor of Computer Science.
2. Web application developer for 9 years in retail subscriptions.
3. Implemented JavaScript pricing pages and REST interfaces for a shopping cart.
4. Launched nightly reporting jobs on AWS EC2.
5. I plan to learn Creo Parametric, PTC Windchill and the Inventor API.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | – | 근거 미발견 |
| R2 G3 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G4 | 2 | 0 | 없음 | – | 근거 미발견 |
| R4 G5 | 2 | 0 | 없음 | – | 근거 미발견 |
| R5 G6 | 2 | 0 | 없음 | – | 근거 미발견 |
| R6 G7 | 2 | 0 | 없음 | – | 근거 미발견 |
| R7 G8 | 2 | 0 | 없음 | – | 근거 미발견 |
| R8 G9 | 1 | 0 | 없음 | – | 근거 미발견 |
| R9 G10 | 1 | 0 | 없음 | – | 근거 미발견 |
| R10 G11 | 1 | 1 | 없음 | 3 | 인정 |
| R11 G12 | 1 | 0 | 없음 | 5 | 관련성 재확인 실패 · 2차 대조 |
| R12 G13 | 1 | 0 | 없음 | – | 근거 미발견 |
| R13 G14 | 1 | 1 | 없음 | 4 | 인정 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |

#### M08 · 혼합 경력·미완성 프로젝트

실제 6/20점 · 기대 8/22점 · 요건 없음 G1

1. BSc in Mechanical Engineering.
2. CAD design and automation for 9 years, delivering prototypes only. Our first configurator was cancelled before rollout.
3. Implemented CAD automation with SmartAssembly.
4. Interpreted ASME Y14.5 engineering drawings and BOMs for production.
5. Specialised in high-voltage substation equipment.
6. Used PTC Windchill and implemented its integration for check-in, revision tracking and naming rules.
7. Not available for onsite travel.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | 2, 3 | 관련성 재확인 실패 · 2차 대조 |
| R2 G3 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G4 | 2 | 2 | 3 | 3 | 인정 |
| R4 G5 | 2 | 0 | 없음 | – | 근거 미발견 |
| R5 G6 | 2 | 2 | 4 | 4 | 인정 |
| R6 G7 | 2 | 0 | 없음 | – | 근거 미발견 |
| R7 G8 | 2 | 0 | 없음 | – | 근거 미발견 |
| R8 G9 | 1 | 1 | 5 | 5 | 인정 |
| R9 G10 | 1 | 1 | 6 | 6 | 인정 |
| R10 G11 | 1 | 0 | 없음 | 3 | 모호 |
| R11 G12 | 1 | 0 | 없음 | – | 근거 미발견 |
| R12 G13 | 1 | 0 | 없음 | – | 근거 미발견 |
| R13 G14 | 1 | 0 | 없음 | – | 근거 미발견 |
| G1 | – | – | 1 | – | 자동 요건 누락 |

#### M09 · 한국어·출장 및 영어·비전공

실제 5/20점 · 기대 5/22점 · 공통 판정 일치

1. 영어영문학 학사. 기술 지원과 통역 업무를 수행했습니다.
2. C#으로 REST/JSON 서비스를 구현하고 Windows Server에서 서비스를 디버깅했습니다.
3. 미국 엔지니어 대상 기술 워크숍을 영어로 주도했습니다.
4. 미국 현장 파견 및 출장 의향이 있습니다.
5. CAD 자동화 교육은 내년 수강 예정입니다.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 없음 | – | 근거 미발견 |
| R2 G3 | 2 | 0 | 없음 | – | 근거 미발견 |
| R3 G4 | 2 | 0 | 없음 | – | 근거 미발견 |
| R4 G5 | 2 | 0 | 없음 | – | 근거 미발견 |
| R5 G6 | 2 | 0 | 없음 | – | 근거 미발견 |
| R6 G7 | 2 | 2 | 3 | 3 | 인정 |
| R7 G8 | 2 | 2 | 4 | 4 | 인정 |
| R8 G9 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R9 G10 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R10 G11 | 1 | 1 | 2 | 2 | 인정 |
| R11 G12 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R12 G13 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R13 G14 | 1 | 0 | 없음 | – | 근거 미발견 |
| G1 | – | – | 없음 | – | 자동 요건 누락 |

#### M10 · 두 회사 합산·84개월

실제 13/20점 · 기대 17/22점 · 요건 없음 G1 · 근거 누락 G2

1. BEng in Mechatronics Engineering.
2. 2015-01 to 2018-12: CAD design and automation engineer for 48 months.
3. 2020-01 to 2022-12: CAD design and automation engineer for 36 months. Delivered a configurator project end-to-end through production.
4. Built rule-based CAD automation in Autodesk iLogic.
5. Structured engineering logic into reusable design rule sheets.
6. Read engineering drawings and BOMs in compliance with ISO drawing standards.
7. Led workshops for American engineers in English.
8. Available for US travel during onsite delivery.
9. Designed switchgear for high-voltage systems.
10. Implemented a configure-price-quote (CPQ) solution.

| 요건 | 배점 | 득점 | 참조 근거 행 | 엔진 선택 행 | 판정 |
|---|---:|---:|---|---|---|
| R1 G2 | 2 | 0 | 2, 3 | 3 | 기간 미달 · 36개월 / 최소 84개월 |
| R2 G3 | 2 | 0 | 없음 | – | 위치 검증 실패 |
| R3 G4 | 2 | 2 | 4 | 4 | 인정 |
| R4 G5 | 2 | 2 | 5 | 5 | 인정 |
| R5 G6 | 2 | 2 | 6 | 6 | 인정 |
| R6 G7 | 2 | 2 | 7 | 7 | 인정 |
| R7 G8 | 2 | 2 | 8 | 8 | 인정 |
| R8 G9 | 1 | 1 | 9 | 9 | 인정 |
| R9 G10 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R10 G11 | 1 | 0 | 없음 | – | 위치 검증 실패 |
| R11 G12 | 1 | 1 | 4 | 4 | 인정 |
| R12 G13 | 1 | 1 | 10 | 10 | 인정 |
| R13 G14 | 1 | 0 | 없음 | – | 근거 미발견 |
| G1 | – | – | 1 | – | 자동 요건 누락 |

## 별도 대조 실험 — 법무 평가표 6개 직접 승인

같은 공고의 해당 문구를 인용하고 학위, 경력, 내규, 해외시장·소프트웨어, 영어, 제2외국어를 분리했다. 기간은 48개월이다. 엔진 코드는 그대로다. 아래 결과는 본 실험 집계에서 제외했다.

| CV | 자동 초안 점수 / 순위 | 직접 승인 점수 / 순위 | 기대 점수 / 순위 | 직접 승인 후 오류 |
|---|---:|---:|---:|---|
| L01 | 71.4 / 2 | 100 / 1 | 80 / 3 | G5 FP |
| L04 | 71.4 / 2 | 100 / 1 | 100 / 1 | 없음 |
| L10 | 100 / 1 | 100 / 1 | 100 / 1 | 없음 |
| L08 | 57.1 / 5 | 80 / 4 | 60 / 5 | G5 FP |
| L09 | 71.4 / 2 | 80 / 4 | 60 / 5 | G1 FP |
| L03 | 57.1 / 5 | 60 / 6 | 60 / 5 | 없음 |
| L02 | 14.3 / 9 | 50 / 7 | 30 / 8 | G1 FP |
| L06 | 0 / 10 | 50 / 7 | 70 / 4 | G2 FN |
| L07 | 57.1 / 5 | 30 / 9 | 30 / 8 | 없음 |
| L05 | 28.6 / 8 | 0 / 10 | 0 / 10 | 없음 |
