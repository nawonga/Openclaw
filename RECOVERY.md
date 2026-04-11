# RECOVERY

## 장애 시 복구 목표
- OpenClaw Docker Compose 정의 복구
- 프로젝트 mount 구조 복구
- host Docker access mount 복구

## 현재 운영 정보
- 운영 compose 위치: `/root/openclaw/docker-compose.yml`
- 관리 저장소 위치: `/home/nawonga/Projects/openclaw-deploy`
- 원격 저장소: `https://github.com/nawonga/Openclaw`

## 기본 복구 절차
1. 원격 저장소 clone
2. `compose/docker-compose.yml` 기준으로 운영 compose 재배치
3. `.env` / secrets 수동 복원
4. `docker compose up -d`
5. Telegram 응답 / gateway health / docker access 확인

## 민감정보
- 실제 토큰/키/json 인증파일은 git에 넣지 않는다.
- 별도 백업 또는 수동 복원 절차를 유지한다.
