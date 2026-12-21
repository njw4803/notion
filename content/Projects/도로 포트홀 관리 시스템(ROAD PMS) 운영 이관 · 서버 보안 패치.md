---
affiliation: 한국건설기술연구원
duties_label: true
layout: description
notion_section: project
one_liner: 운영 DB·이미지 저장소 이관과 Node·nginx 보안 패치
period_end: '2026-12-18'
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

**운영 중인 서비스를 안전하게 옮기는 순서**
운영 DB와 이미지 저장소를 이관하면서 가장 먼저 한 일은 되돌릴 방법을 마련하는 것이었습니다. 백업과 기존 설정을 남겨 두고 전환 뒤 확인할 항목을 미리 정해 두니, 짧은 중단만으로 이관을 마칠 수 있었습니다. 전환 다음 날에는 백업 결과·업로드 건수·오류 로그를 하나씩 대조해, 짐작이 아닌 숫자로 정상 여부를 확인했습니다.
---
**버전을 올린 뒤 실제 동작까지 확인하기**
Node를 16에서 26으로 올린 직후 2차 AI 탐지 결과가 저장되지 않는 오류가 발생했습니다. 이 일을 겪으며 런타임 업그레이드는 버전 교체로 끝나는 것이 아니라, 의존 패키지가 맞는지와 데이터가 실제로 저장되는지까지 확인해야 끝난다는 것을 알게 되었습니다. 그 뒤로는 패키지를 미리 설치하고 기존 폴더를 백업으로 남긴 다음 전환하는 순서로 작업했습니다.
