# 모의해킹·취약점 진단 포트폴리오

격리된 대학 인프라·쇼핑몰 환경에서 레드팀으로 웹 입력점부터 내부 권한까지 공격 경로를 재현하고, 요청·응답과 서버·관제 기록으로 실제 영향을 확인함. 확인한 원인을 조치 항목으로 정리하고 직접 만든 진단 도구의 누락·오탐을 보완함.

**조원준** · 모의해킹·취약점 진단 · [teammate.jun@gmail.com](mailto:teammate.jun@gmail.com)

| 구분 | 내용 |
| --- | --- |
| 학력 | 단국대학교 소프트웨어학과 졸업 (2026.02) |
| 교육 | 메가스터디 AI 캠퍼스 「[정보보안] 취약점분석 등 정보보안 전문가 취업캠프」 (2026.03 ~ 2026.10, 7개월) |
| 자격 | 정보처리기사 (2026.12), 리눅스마스터 2급 (2026.12), 네트워크관리사 2급 (2026.06) |
| 면허 | 자동차운전면허 1종 보통 (2021.11) |
| 공격·진단 | Kali Linux, Nmap, Hydra, Wireshark, Python(Scapy) |
| 시스템·네트워크 | Rocky Linux, Ubuntu, Windows Server, GNS3, VMware, Cisco 라우팅·스위칭 기초 |
| 로그·관제 | ModSecurity, MariaDB 감사 로그, auditd, Splunk, ELK |

## 대표 결과

- [대학 인프라 — 관리 단말 SYSTEM 권한 상승·과도한 DB 계정 권한으로 테스트 학생 성적 5건 변경 확인](projects/03-campus-pentest/README.md#주요-결과)
- [쇼핑몰 웹 — SQL Injection(CWE-89) 인증 우회·테스트 회원 데이터 노출 확인](projects/02-web-pentest/README.md#주요-결과)
- [웹·가상화 점검 도구 — 인증 탐지 오탐 개선·웹 회귀 테스트 19개 통과](projects/infrastructure-security-audit/README.md#주요-결과)

## [대학 인프라 모의침투와 취약점 진단](projects/03-campus-pentest/README.md)

**역할** 모의침투 시나리오 검증 · 권한·영향 분석 · 진단 도구 검증 (레드팀)\
**기간** 2026.09.21 ~ 2026.10.07

관리 단말·학사 DB의 권한을 분석하고 서버와 관제 기록에서 실제 영향을 확인함. 연구 파일 접근과 장비 응답 상태를 점검하고 Hoya의 원격 기능과 웹 검사 오류를 검증함.

- 쓰기 가능한 예약 작업 참조 파일의 SYSTEM 실행(CWE-732·T1053.005)과 학사 DB 서비스 계정의 과도한 권한(CWE-269) 확인
- 파일 서비스 접근과 네트워크 응답 상실 범위 구분
- Hoya 원격 기능 검증과 POST 검사·저장형 입력 판정 보완

**[프로젝트 요약 보기](projects/03-campus-pentest/README.md)**

## [쇼핑몰 웹 모의해킹과 취약점 진단](projects/02-web-pentest/README.md)

**역할** 웹 모의해킹 · 취약점 영향 분석 · 입력점 수집 자동화 (레드팀)\
**기간** 2026.08.03 ~ 2026.08.14

쇼핑몰에서 인증·검색·후기·업로드 기능의 취약점을 검증함. 웹 응답과 보안 로그에서 영향을 대조하고, Holymoly에서 빠지던 인증 처리 주소를 수집 목록에 반영함.

- SQL Injection(CWE-89)의 인증 우회·회원 데이터 노출 확인
- 파일 업로드(CWE-434)의 수용과 웹 서버 실행 여부 구분
- 직접 제작한 Holymoly의 인증 처리 주소 누락 수정

**[프로젝트 요약 보기](projects/02-web-pentest/README.md)**

## [주요정보통신기반시설 기준 웹·가상화 점검 도구](projects/infrastructure-security-audit/README.md)

**역할** 점검 기준 적용 · 오탐 분석 · 판정 근거 검토\
**기간** 2026.08.04

웹·가상화 점검 조건과 파일별 증적 형식을 정의함. 실제 인증 코드와 일반 문자열을 구분하고, ESXi의 항목별 오류를 공통 연결 실패로 좁힘.

- 선택한 웹 점검 항목의 코드 패턴 분석과 인증·세션 오탐 보정
- 파일 경로·줄 번호·JSON 증적을 통한 판정 근거 검토
- ESXi HTTPS API·XenServer SSH 수집 구분과 패키지·TLS 오류 분석

**[프로젝트 요약 보기](projects/infrastructure-security-audit/README.md)**

## 주요 경험

- **웹 모의해킹** — SQL Injection(CWE-89) 인증 우회·회원 데이터 노출, 저장형 XSS(CWE-79)를 이용한 외부 입력 페이지 유도, 파일 업로드(CWE-434)를 통한 웹 서버 명령 실행, 로그인 반복 대입(CWE-307) 확인
- **내부 침투·권한 상승** — 일반 사용자가 수정할 수 있는 예약 작업 참조 파일(CWE-732)로 SYSTEM 권한 실행(ATT&CK T1053.005) 확인, 과도한 DB 서비스 계정 권한(CWE-269)으로 학사 데이터 변경 확인
- **공격·탐지 기록 대조** — 웹 접근·ModSecurity·DB 감사·auditd·Splunk·ELK 기록을 공격 시각과 대조해 요청 도착과 실제 영향 구분
- **취약점 원인·조치 분석** — 입력 처리(Prepared Statement·출력 인코딩), 업로드 파일 실행 통제, 계정 권한 분리 단위의 조치 항목 도출

## 직접 만든 진단 도구

코드는 비공개이며 구조와 판정 방식은 각 프로젝트 요약·상세에 정리함.

- **Holymoly (Python)** — 로그인 세션을 유지한 채 내부 URL과 HTML 폼을 수집함. 화면 주소와 폼 처리 주소(`action`)를 구분해 요청 구조로 저장하고, 기준 응답과 검사 응답의 DB 오류·이스케이프되지 않은 반사를 비교해 SQL Injection·XSS 후보를 기록함. 자동 후보와 개별 재현 결과를 구분함. [쇼핑몰 웹 모의해킹](projects/02-web-pentest/README.md)
- **Hoya (Spring Boot·Python·원격 에이전트)** — 웹 콘솔에서 점검 작업을 등록하면 로컬 엔진 또는 상호 인증서로 연결된 원격 에이전트가 실행함. Rocky Linux·Ubuntu·Windows에서 명령 응답과 파일 왕복 전송(SHA-256 일치)을 검증함. 저장형 입력은 값 전송 뒤 재조회에서 다시 나타나는지로 판정함. 구현에 AI 코딩 도구를 활용하고 요구사항·판정 기준 정의와 결과 검증을 담당함. [대학 인프라 모의침투](projects/03-campus-pentest/README.md)
- **Web.py·VH.py (Python)** — 주요정보통신기반시설 기준의 선택 항목을 웹 소스·서버 설정과 ESXi(HTTPS API)·XenServer(SSH) 설정에 적용함. 탐지 위치를 파일 경로·줄 번호·일치 코드의 JSON 증적으로 남기고, 문서·일반 문자열 오탐을 회귀 테스트로 확인함. 구현에 AI 코딩 도구를 활용함. [웹·가상화 점검 도구](projects/infrastructure-security-audit/README.md)
