---
affiliation: 한국건설기술연구원
duties_label: true
layout: description
notion_section: project
one_liner: 운영 DB·이미지 저장소 이관과 Node·nginx 보안 패치
period_end: null
period_start: '2026-11-23'
project_learnings: ''
project_name: 도로 포트홀 관리 시스템(ROAD PMS) 운영 이관 · 서버 보안 패치
role:
- Back-End Developer
- Infra
skills:
- Node.js
- Express
- pm2
- Oracle
- Redis
- Docker
- Nginx
- Linux
team_members: 개발자 1명
---

Project Description
도로 포트홀 관리 시스템(ROAD PMS)의 운영 DB와 이미지 저장소를 이관하고, 운영 서버의 Node·nginx 보안 패치를 맡았습니다.

담당 업무
- **운영 DB 이관**
  - Oracle 운영 DB를 다른 서버의 Docker 컨테이너로 이관
  - 매일 새벽 Data Pump 자동 백업과 별도 디스크 복사본(7일 보관) 구성
- **이미지 저장소 증설**
  - mergerfs로 디스크 2개를 하나로 묶어 저장 공간 확장
  - 업로드 날짜 기준으로 기존·신규 저장소를 나누는 경로 분기를 BE에 추가
- **Node 런타임 업그레이드**
  - 서비스 4개(pm2)를 Node 16에서 26으로 업그레이드
  - 업그레이드 뒤 2차 AI 탐지 결과가 저장되지 않던 오류 수정
- **보안 패치**
  - 공개된 CVE를 서버별 nginx·Node 버전과 대조해 패치 적용
  - 관리 도구(redisinsight) 이미지를 패치 버전으로 교체하고 쓰지 않는 Node 16 제거
- **전환 점검**
  - 전환 뒤 백업·컨테이너·업로드 건수·오류 로그를 확인하는 점검 절차 작성

### 프로젝트 상세 내용

**사용 기술 및 솔루션**
- 언어·런타임: JavaScript, Node.js 26
- 프레임워크: Express
- 데이터·인프라: Oracle, Redis, Docker, nginx, pm2, mergerfs
- 서버: Linux

### 프로젝트를 통해 얻은 것

**운영 중인 서비스를 멈추지 않고 옮기는 방법**
운영 DB와 이미지 저장소를 옮기면서, 되돌릴 방법(백업·기존 설정 보관)을 먼저 마련하고 전환 뒤 확인할 항목을 미리 정해 두면 짧은 중단만으로 이관할 수 있다는 것을 배웠습니다. 전환 다음 날에는 백업 결과·업로드 건수·오류 로그를 숫자로 대조해 정상 여부를 판단했습니다.
---
**런타임 업그레이드는 실제 동작까지 확인해야 끝난다**
Node 16에서 26으로 올린 뒤 2차 AI 탐지 결과가 저장되지 않는 오류를 겪으면서, 버전을 올리는 것만으로는 부족하고 의존 패키지와 실제 데이터 저장까지 확인해야 한다는 것을 배웠습니다. 이후에는 패키지를 미리 설치해 두고 기존 폴더를 백업으로 남긴 뒤 전환하는 순서를 지켰습니다.
