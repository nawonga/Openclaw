# openclaw-deploy

OpenClaw 운영 배포 정의를 git으로 관리하기 위한 저장소입니다.

## 목적
- 운영 중인 OpenClaw Docker Compose 정의를 프로젝트 경로에서 관리
- 변경 이력 git commit으로 추적
- Raspberry Pi 장애 시 원격 git에서 배포 정의 복구
- OpenClaw/Alan이 직접 수정·커밋 가능한 구조 확보

## 원격 저장소
- GitHub: https://github.com/nawonga/Openclaw

## 현재 운영 기준
- Compose working dir: `/root/openclaw`
- 운영 컨테이너: `openclaw-openclaw-gateway-1`
- 이미지: `ghcr.io/openclaw/openclaw:latest`

## 현재 반영된 주요 변경
- OpenClaw 컨테이너 내부에서 host Docker 제어 가능하도록 mount 추가
  - `/var/run/docker.sock:/var/run/docker.sock`
  - `/usr/bin/docker:/usr/bin/docker:ro`

## 운영 원칙
- `/root/openclaw/docker-compose.yml` 는 런타임 위치
- 이 저장소는 배포 정의의 관리/백업/기록 위치
- 실제 운영 반영 전에는 여기서 먼저 수정·커밋
- 민감정보는 commit하지 않음

## 다음 목표
- 이 저장소 기준으로 compose 배포 흐름 정리
- Jarvis Docker 실험 런타임 연동
