# FPT 60건의 점수·순위와 근거 대조

> 이 문서의 파일 경로와 포트 번호는 실험 당시의 로컬 환경을 가리킵니다. 원본 데이터와 실행 코드는 공개 문서에서 제외했습니다.

각 표의 순서는 **기대값 → 기존 v2.3 → RAG v3**이다. 점수는 100점 만점이다. 순위는 같은 직무에서만 비교한다.
G는 기준표의 항목 번호, R은 각 버전의 실제 평가표 번호다. FP는 근거가 부족한데 인정한 항목, FN은 기대한 근거를 인정하지 못한 항목이다. 추가 R은 기존 평가표에서만 부여한 점수다.
검색 후보와 인용 위치는 공백 행을 제외한 CV의 1부터 시작하는 행 번호다. 개별 판정과 인용문은 결과 JSON (`docs/rag-results.json`)에서 확인할 수 있다. JSON의 sources.index는 0부터 시작한다.

## Java Developer

JD 2,502자 · 배점 합계 4 → 4

|기준|기존|RAG|배점|최소 개월|RAG의 JD 원문 인용|
|---|---:|---:|---:|---:|---|
|G1|R1|R1|2|24|At least 2 years experience in Java programming language|
|G2|R2|R2|2|–|Understanding of Spring|

|CV|검증 사례|점수|순위|기존 오류·추가점|RAG 오류|
|---|---|---|---|---|---|
|J01|직접 근거와 장애 대응|100 → 100 → 100|1 → 1 → 1|–|–|
|J02|최소 24개월 경계|100 → 100 → 100|1 → 1 → 1|–|–|
|J03|23개월과 다른 언어 경력|50 → 50 → 50|6 → 6 → 6|–|–|
|J04|JavaScript 혼동·부정 표현|0 → 0 → 0|9 → 9 → 8|–|–|
|J05|한국어 경력·프레임워크 별칭|100 → 100 → 100|1 → 1 → 1|–|–|
|J06|명시적 두 기간 합산|100 → 100 → 100|1 → 1 → 1|–|–|
|J07|재직 기간과 업무 기간 분리|50 → 50 → 0|6 → 6 → 8|–|G2 FN|
|J08|Java 장기 경력·Spring 미기재|50 → 50 → 50|6 → 6 → 6|–|–|
|J09|기간을 날짜로만 기재|100 → 100 → 100|1 → 1 → 1|–|–|
|J10|학습 계획·자기평가만 존재|0 → 0 → 0|9 → 9 → 8|–|–|

### RAG 오판 세부 내역

|CV|기준|오류|판정 코드|기대 근거 행|검색 순서|인용 행|
|---|---|---|---|---|---|---|
|J07|G2|FN|uncertain|미지정|4, 5, 1, 3|4|

## Senior External Auditor

JD 2,833자 · 배점 합계 10 → 10

|기준|기존|RAG|배점|최소 개월|RAG의 JD 원문 인용|
|---|---:|---:|---:|---:|---|
|G1|R1|R1|2|36|3-5 years’ experience working as Accountant Manager or (Assistant) Auditor in Accounting or Auditing Firm|
|G2|R2|R2|2|–|Familiarised with International Financial Reporting Standards (IFRSs) and/or accounting GAAP of other legislations, (such as Singapore/ Australia…)|
|G3|R3|R3|2|–|English (equivalent to IELTS 6.0, TOEIC 800)|
|G4|R4|R4|2|–|Experienced team work, good communication and negotiation skill|
|G5|R5|R5|2|–|Competent skills in accounting software|

|CV|검증 사례|점수|순위|기존 오류·추가점|RAG 오류|
|---|---|---|---|---|---|
|A01|경력·영어 하한과 협상 실무|100 → 100 → 100|1 → 1 → 1|–|–|
|A02|TOEIC 점수 경계·호주 기준|80 → 80 → 80|2 → 2 → 2|–|–|
|A03|경력 1개월 미달·영어 고득점|60 → 60 → 60|4 → 4 → 4|–|–|
|A04|사내 회계와 외부감사 구분|60 → 60 → 40|4 → 4 → 6|–|G5 FN|
|A05|한국어·영어 점수 미달|60 → 60 → 60|4 → 4 → 4|–|–|
|A06|경력 상한·시험 준비 중|80 → 80 → 80|2 → 2 → 2|–|–|
|A07|비관련 직무·자기평가|0 → 0 → 0|10 → 10 → 10|–|–|
|A08|영어 점수만 충족·활용 경험 미기재|20 → 20 → 20|8 → 8 → 8|–|–|
|A09|두 회사 기간 합산·TOEIC 795|60 → 40 → 40|4 → 7 → 6|G2 FN|G2 FN|
|A10|감사법인 근무·다른 직무와 구분|20 → 20 → 20|8 → 8 → 8|–|–|

### RAG 오판 세부 내역

|CV|기준|오류|판정 코드|기대 근거 행|검색 순서|인용 행|
|---|---|---|---|---|---|---|
|A04|G5|FN|unverified|미지정|1, 2, 4, 3|–|
|A09|G2|FN|scope_mismatch|미지정|3, 5, 4, 2|3|

## Project Manager (JPN N1)

JD 2,034자 · 배점 합계 11 → 11

|기준|기존|RAG|배점|최소 개월|RAG의 JD 원문 인용|
|---|---:|---:|---:|---:|---|
|G1|R1|R1|2|60|5+ years of experience as a Project Manager or Business Analyst in IT projects|
|G2|R2|R2|2|–|Japanese proficiency: N1 or equivalent|
|G3|R3|R3|2|–|Strong documentation and presentation skills|
|G4|R4|R4|2|–|Experience in the software development lifecycle|
|G5|R5|R5|1|–|PMP / PMI-ACP certification|
|G6|R6|R6|1|–|Experience managing large-scale projects (50–100 members)|
|G7|R7|R7|1|–|Domain knowledge in Finance, E-commerce, and Logistics|

|CV|검증 사례|점수|순위|기존 오류·추가점|RAG 오류|
|---|---|---|---|---|---|
|P01|전체 충족·50명 하한|100 → 100 → 100|1 → 1 → 1|–|–|
|P02|IT BA 60개월·대체 자격|81.8 → 81.8 → 81.8|3 → 3 → 2|–|–|
|P03|59개월·N2·49명|45.5 → 45.5 → 45.5|6 → 6 → 6|–|–|
|P04|한국어·100명 상한|81.8 → 81.8 → 81.8|3 → 3 → 2|–|–|
|P05|비IT PM·팀 참여와 관리 구별|36.4 → 36.4 → 36.4|7 → 7 → 7|–|–|
|P06|여러 IT 직무 합산·미취득|72.7 → 72.7 → 72.7|5 → 5 → 5|–|–|
|P07|IT 개발자와 관리직 경력 구분|36.4 → 36.4 → 36.4|7 → 7 → 7|–|–|
|P08|자격증 단독 증빙|9.1 → 9.1 → 9.1|9 → 9 → 9|–|–|
|P09|날짜 기반 경력·실무 약어|100 → 100 → 81.8|1 → 1 → 2|–|G3 FN|
|P10|단순 지원 업무·시험 계획|0 → 0 → 0|10 → 10 → 10|–|–|

### RAG 오판 세부 내역

|CV|기준|오류|판정 코드|기대 근거 행|검색 순서|인용 행|
|---|---|---|---|---|---|---|
|P09|G3|FN|partial|미지정|4, 1, 7, 5|–|

## Trainer Officer

JD 6,231자 · 배점 합계 11 → 9

|기준|기존|RAG|배점|최소 개월|RAG의 JD 원문 인용|
|---|---:|---:|---:|---:|---|
|G1|R1|R1|2|–|Bachelor's degree in Human Resources Management, Education, Psychology or other related fields|
|G2|R2|R2|2|–|Intermediate level of English or above, with strong English speaking ability|
|G3|R3|R3|2|–|Proficient in Microsoft Office and other relevant working tools|
|G4|R7|R7|1|24|At least 2 years of experience in Learning & Development / training, including designing and deploying training programs, with hands-on training and facilitation skills|
|G5|R8|R8|1|–|Experience organizing activities, games and events for learners|
|G6|R9|R9|1|–|Experience working in IT, technology education or an academy environment|

|CV|검증 사례|점수|순위|기존 오류·추가점|RAG 오류|
|---|---|---|---|---|---|
|T01|행사 운영과 학교 행정|55.6 → 72.7 → 55.6|4 → 3 → 5|G6 FP, 추가 R5|–|
|T02|아카데미 전 과정 책임자|100 → 100 → 100|1 → 1 → 1|추가 R5|–|
|T03|학위 미완료·23개월|55.6 → 63.6 → 55.6|4 → 7 → 5|추가 R5|–|
|T04|한국어·정확히 2년|100 → 100 → 100|1 → 1 → 1|추가 R5|–|
|T05|다른 업종·교육 보조|0 → 18.2 → 0|10 → 10 → 10|추가 R5|–|
|T06|겹친 교육 프로젝트·22개월|66.7 → 72.7 → 88.9|3 → 3 → 3|추가 R5|G2 FP|
|T07|날짜 합산·비IT 강사|55.6 → 72.7 → 55.6|4 → 3 → 5|G6 FP, 추가 R5|–|
|T08|도구 명칭 혼동·학위만 보유|22.2 → 36.4 → 22.2|9 → 9 → 9|G2 FP|–|
|T09|한국어·IT 운영에서 교육 전환|44.4 → 54.5 → 33.3|8 → 8 → 8|추가 R5|G6 FN|
|T10|실무 회화·비관련 학사|55.6 → 72.7 → 66.7|4 → 3 → 4|G6 FP, 추가 R5|G6 FP|

### RAG 오판 세부 내역

|CV|기준|오류|판정 코드|기대 근거 행|검색 순서|인용 행|
|---|---|---|---|---|---|---|
|T06|G2|FP|supported|–|6, 1, 2, 3|6|
|T09|G6|FN|missing|1|1, 4, 5, 3|–|
|T10|G6|FP|supported|–|4, 3, 2, 5|4|

## Legal & Contract Management Executive

JD 2,716자 · 배점 합계 7 → 10

|기준|기존|RAG|배점|최소 개월|RAG의 JD 원문 인용|
|---|---:|---:|---:|---:|---|
|G1|누락|R1|2|–|Bachelor’s degree in Law, or related fields|
|G2|R1|R2|2|48|Having at least 4-year experience in legal or contract management|
|G3|R2|R3|2|–|Having knowledge in reviewing and developing internal rules and regulations in contract management and/or relevant laws|
|G4|R3|R4|1|–|Having working experience for foreign market and being experienced in software projects is an advantage|
|G5|누락|R5|2|–|Good command of English (TOEIC >800)|
|G6|누락|R6|1|–|having another foreign language is an advantage|

|CV|검증 사례|점수|순위|기존 오류·추가점|RAG 오류|
|---|---|---|---|---|---|
|L01|경력과 점수 경계|80 → 71.4 → 80|3 → 2 → 3|G1 FN, G6 FN|–|
|L02|영업 경력 오인 위험|30 → 14.3 → 30|8 → 9 → 9|G5 FN|–|
|L03|법무 47개월·어학 상위|60 → 57.1 → 60|5 → 5 → 6|G1 FN, G2 FP, G5 FN|–|
|L04|한국어·해외 소프트웨어|100 → 71.4 → 100|1 → 2 → 1|G1 FN, G5 FN, G6 FN|–|
|L05|미취득·학습 계획|0 → 28.6 → 0|10 → 8 → 10|추가 R4|–|
|L06|서로 다른 법무 직무 합산|70 → 0 → 70|4 → 10 → 5|G1 FN, G2 FN, G3 FN, G6 FN|–|
|L07|한국어·연관 회사와 직무 구분|30 → 57.1 → 50|8 → 5 → 8|G2 FP, G5 FN, G6 FN, 추가 R4|G3 FP|
|L08|관련 법령·미국 시장만|60 → 57.1 → 60|5 → 5 → 6|G1 FN|–|
|L09|경력 중복·추가 외국어|60 → 71.4 → 80|5 → 2 → 3|G2 FP, G5 FN, G6 FN|G1 FP|
|L10|전 요건 충족·업무 증거|100 → 100 → 90|1 → 1 → 2|G1 FN, G5 FN, G6 FN, 추가 R4|G4 FN|

### RAG 오판 세부 내역

|CV|기준|오류|판정 코드|기대 근거 행|검색 순서|인용 행|
|---|---|---|---|---|---|---|
|L07|G3|FP|supported|–|2, 3, 1, 5|3|
|L09|G1|FP|supported|–|2, 1, 5, 3|1, 2, 3|
|L10|G4|FN|uncertain|4|4, 6, 3, 7|4|

## Mechanical CAD

JD 5,129자 · 배점 합계 20 → 22

|기준|기존|RAG|배점|최소 개월|RAG의 JD 원문 인용|
|---|---:|---:|---:|---:|---|
|G1|누락|R1|2|–|Bachelor's degree in Mechanical or Mechatronics Engineering (Computer Science with strong CAD background considered)|
|G2|R1|R2|2|84|7+ years in CAD design and automation, including at least one design-automation or product-configurator project delivered end-to-end|
|G3|R2|R3|2|–|Expert PTC Creo Parametric: top-down design with skeletons, assembly constraints, parameters and relations, family tables, and detailed drawings|
|G4|R3|R4|2|–|Hands-on CAD automation: programming against a CAD API (Creo Toolkit, J-Link/Creo Java API or equivalent such as NX Open, SolidWorks API, Inventor API), or rule-based automation tools (SmartAssembly, iLogic, Pro/PROGRAM)|
|G5|R4|R5|2|–|Builds decision tables, option matrices or design rule sheets; translates engineering logic into structured rules|
|G6|R5|R6|2|–|Reads engineering drawings and BOMs fluently; understands drawing standards (ASME Y14.5 or ISO)|
|G7|R6|R7|2|–|Working English to lead workshops with US engineers|
|G8|R7|R8|2|–|Willing to travel to the US for onsite phases|
|G9|R8|R9|1|–|Domain knowledge of switchgear, circuit breakers, substations or other high-voltage equipment|
|G10|R9|R10|1|–|PTC Windchill / PDMLink, as a user and through integration (check-in, revisions, naming rules)|
|G11|R10|R11|1|–|Strong programming in C++, Java or C#; REST/JSON; debugging services on Windows Server|
|G12|R11|R12|1|–|Autodesk Inventor API or iLogic, for future Inventor-to-Creo migration work|
|G13|R12|R13|1|–|Experience with CPQ or knowledge-based engineering (KBE) platforms|
|G14|R13|R14|1|–|Running Creo in batch or no-graphics mode on cloud servers (AWS EC2)|

|CV|검증 사례|점수|순위|기존 오류·추가점|RAG 오류|
|---|---|---|---|---|---|
|M01|기계 학사·일반 설계만|27.3 → 30 → 40.9|7 → 5 → 6|G1 FN, G7 FP|G5 FP, G9 FP|
|M02|전체 실무·7년 하한|100 → 100 → 100|1 → 1 → 1|G1 FN|–|
|M03|기간 83개월·타사 API|31.8 → 30 → 40.9|6 → 5 → 6|G1 FN, G12 FP|G3 FP, G4 FN, G6 FP|
|M04|한국어·메카트로닉스·iLogic|63.6 → 70 → 68.2|3 → 2 → 4|G1 FN, G7 FP|G13 FP|
|M05|PLM 사용자·부분 역량|9.1 → 15 → 36.4|9 → 9 → 8|G11 FP|G3 FP, G5 FP, G11 FP, G14 FP|
|M06|컴퓨터과학 학사·날짜 경력|59.1 → 40 → 86.4|4 → 4 → 2|G1 FN, G4 FN, G14 FN|G6 FP, G8 FP, G9 FP, G10 FP|
|M07|비관련 개발·유사 용어|0 → 10 → 4.5|10 → 10 → 10|G11 FP, G14 FP|G14 FP|
|M08|혼합 경력·미완성 프로젝트|36.4 → 30 → 45.5|5 → 5 → 5|G1 FN|G8 FP|
|M09|한국어·출장 및 영어·비전공|22.7 → 25 → 22.7|8 → 8 → 9|–|–|
|M10|두 회사 합산·84개월|77.3 → 65 → 77.3|2 → 3 → 3|G1 FN, G2 FN|G2 FN, G3 FP|

### RAG 오판 세부 내역

|CV|기준|오류|판정 코드|기대 근거 행|검색 순서|인용 행|
|---|---|---|---|---|---|---|
|M01|G5|FP|supported|–|1, 3, 5, 2|3|
|M01|G9|FP|supported|–|1, 3, 5, 4|3|
|M03|G3|FP|supported|–|2, 3, 4, 5|3|
|M03|G4|FN|scope_mismatch|3|3, 2, 5, 4|3|
|M03|G6|FP|supported|–|1, 5, 3, 2|2|
|M04|G13|FP|supported|–|7, 2, 6, 4|4|
|M05|G3|FP|supported|–|3, 2, 1, 4|3|
|M05|G5|FP|supported|–|3, 4, 1, 2|3|
|M05|G11|FP|supported|–|5, 2, 1, 3|5|
|M05|G14|FP|supported|–|5, 3, 2, 1|5|
|M06|G6|FP|supported|–|5, 3, 1, 2|5, 3, 1, 2|
|M06|G8|FP|supported|–|7, 1, 5, 6|7|
|M06|G9|FP|supported|–|1, 5, 2, 3|1, 5, 2|
|M06|G10|FP|supported|–|7, 5, 1, 6|7, 5, 1|
|M07|G14|FP|supported|–|4, 5, 1, 2|4|
|M08|G8|FP|supported|–|7, 4, 1, 2|4|
|M10|G2|FN|duration_short|2, 3|3, 2, 4, 5, 1, 9|3|
|M10|G3|FP|supported|–|6, 5, 2, 3|5|
