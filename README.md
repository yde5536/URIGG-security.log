# URIGG security.log

정보보안을 공부하며 남기는 개념 정리와 실습 기록.

블로그: [[urigg-security.tistory.com]](https://urigg-security.tistory.com)

시큐리티 허브: [[urigg.pages.dev]](https://urigg.pages.dev)

---

## 목차

### 리눅스 (Linux)

리눅스를 처음부터 정리하는 시리즈

- [[#1 - 개념과 파일 구조]](linux/01-개념과-파일구조.md)
- [[#2 - 권한과 사용자, 기초 명령어]](linux/02-권한-사용자-명령어.md)
- [[#3 - 실습 환경 구축 및 기초 명령어 실습]](linux/03-실습환경-기초명령어.md)
- [[#4 - 파일 내용 읽기]](linux/04-파일-내용-읽기.md)
- [[#5 - grep과 파이프]](linux/05-grep과-파이프.md)
- [[#6 - 로그 읽기]](linux/06-로그-읽기.md)
- #7 (작성 예정)

### 웹 해킹 (Web)

작성 예정

### 네트워크 (Network)

네트워크를 첫걸음부터 정리하는 시리즈

- [[#1 - 네트워크 개념과 구성 요소]](network/01-개념과-구성-요소.md)
- [[#2 - IP 주소]](network/02-IP-주소.md)
- [[#3 - 서브넷 마스크와 DHCP]](network/03-서브넷-마스크와-DHCP.md)
- #4 (작성 예정)

### 암호학 (Crypto)

작성 예정

### 자격증 (Certs)

리눅스마스터 2급 준비 기록

- [[리눅스마스터 2급 공부 계획 및 현황]](certs/linuxmaster-study/리눅스마스터2급-공부계획-및-현황.md)
- [[리눅스마스터 2급 오답노트]](certs/linuxmaster-study/리눅스마스터2급-오답노트.md)
- [[리눅스마스터 2급 상 복습 모의고사]](certs/linuxmaster-study/mock-exam-high/)
- [[리눅스마스터 2급 중·하 복습 모의고사]](certs/linuxmaster-study/mock-exam-mid-low/)
- [[리눅스마스터 2급 오답 총집합 모의고사]](certs/linuxmaster-study/mock-exam-wrong/)
- [[리눅스마스터 2급 오답 정리 노트]](certs/linuxmaster-study/리눅스마스터2급-오답정리노트.md)
- [[리눅스마스터 2급 2차 가채점]](certs/linuxmaster-exam/2604-2nd-grading.md)

리눅스마스터 2급 노트 (블로그 시리즈)

- [[#0 - 시작하며]](certs/linuxmaster-notes/00-시작하며.md)
- #1 (작성 예정)

### 커리큘럼 (Curriculum)

시리즈별 학습 커리큘럼

- [[리눅스 제로부터 커리큘럼]](curriculum/linux-curriculum.md)
- [[네트워크 첫걸음 커리큘럼]](curriculum/network-curriculum.md)
- [[보안 공부 로드맵]](curriculum/roadmap.md)
- [[파이썬 기초 커리큘럼]](curriculum/python-curriculum.md)
- [[대학 4년 커리큘럼 (모의해킹 진로)]](curriculum/university-curriculum.md)

---

## 폴더 구조

```
URIGG-security.log/
├── linux/      리눅스 기초
├── web/        웹 해킹        (예정)
├── network/    네트워크 기초
├── crypto/     암호학          (예정)
├── curriculum/ 학습 커리큘럼
│   ├── linux-curriculum.md    리눅스 제로부터 커리큘럼
│   ├── network-curriculum.md  네트워크 첫걸음 커리큘럼
│   ├── python-curriculum.md   파이썬 기초 커리큘럼
│   ├── roadmap.md             보안 공부 로드맵
│   └── university-curriculum.md  대학 4년 커리큘럼 (모의해킹 진로)
└── certs/      자격증
    ├── linuxmaster-study/  리눅스마스터 2급 공부 계획·오답노트
    │   ├── mock-exam-high/  상 복습 모의고사 문제지·정답표
    │   ├── mock-exam-mid-low/  중·하 복습 모의고사 문제지·정답표
    │   └── mock-exam-wrong/  오답 총집합 모의고사 문제지·정답표
    ├── linuxmaster-exam/   리눅스마스터 2급 시험 채점 기록
    └── linuxmaster-notes/  리눅스마스터 2급 노트 (블로그 시리즈)
```

---

이 저장소의 모든 실습은 개인 학습 환경(로컬 VM, WSL, TryHackMe 등 허가된 환경)에서 진행되었으며, 악의적 사용을 금함.
