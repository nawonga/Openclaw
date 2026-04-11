# OPS_NOTES

## 2026-04-11

### OpenClaw host Docker access enabled

운영 중인 OpenClaw compose 정의에 아래 mount를 추가했다.

```yaml
- /var/run/docker.sock:/var/run/docker.sock
- /usr/bin/docker:/usr/bin/docker:ro
```

### 목적
- OpenClaw 컨테이너 내부에서 host Docker daemon 제어
- Jarvis Docker 실험 런타임을 Alan이 직접 build/run/log 확인 가능하게 만들기 위함

### 검증
호스트에서 아래 명령으로 확인 완료:

```bash
docker exec -it openclaw-openclaw-gateway-1 /usr/bin/docker ps
```

정상적으로 host 컨테이너 목록이 출력되었음.

### 주의
이 설정은 OpenClaw에 매우 강한 권한을 부여한다.
운영상 편의성은 커지지만 보안적으로는 host Docker 제어 권한을 의미한다.
