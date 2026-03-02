## 1. 개요

SnapHaven 의 CI/CD 파이프라인은 코드 품질 검증부터 서버 무중단 배포까지의 전 과정을 자동화합니다. GitHub Actions 를 기반으로 Staging 과 Production 두 환경을 독립적으로 관리하며, EC2 서버의 메모리 한계를 고려한 **외부 빌드 전략**을 핵심으로 합니다.

**브랜치 전략**
```
feature/* → develop (Staging 자동 배포)
                ↓
             main (Production 자동 배포)
```

- `develop` 브랜치에 Push 또는 Merge 되면 Staging 서버에 자동 배포됩니다.
- `main` 브랜치에 Merge 되면 Production 서버에 자동 배포됩니다.
- 모든 배포는 서비스 중단 없이 무중단으로 처리됩니다.

---

## 2. 전체 파이프라인 구조

<div align="center">
<br/>
  <img width="1005" height="690" alt="CI_CD 파이프라인" src="https://github.com/user-attachments/assets/7c6e8d2e-cbef-4a83-98f7-9690b0764ddd" />
  <p>CI/CD 파이프라인 다이어그램</p>
<br/>
</div>

파이프라인은 **Staging** 과 **Production** 두 배포 흐름이 독립적으로 구성되며, 브랜치 전략에 따라 자동으로 트리거됩니다.

### Staging 배포 흐름 (develop 브랜치)
```
[1] Developer → Git Push → Branch: develop
[2] develop Push 감지 → Staging Workflow 트리거 (GitHub Actions)
        ↓
    의존성 설치 → 린트 → 타입 검사 → 빌드 (Build & Test)
        ↓
[3] SSH Deploy → Dev EC2 (Staging) → deploy.sh 실행 → PM2 reload
```

1. 개발자가 `feature/*` 브랜치 작업 완료 후 `develop` 브랜치에 Push 합니다.
2. `develop` Push 이벤트가 감지되면 Staging Workflow 가 자동으로 트리거됩니다.
3. GitHub Actions Runner 에서 빌드 및 검증을 수행한 뒤, SSH 를 통해 Dev EC2 (Staging) 에 접속합니다.
4. `deploy.sh` 를 실행하여 빌드 결과물을 교체하고 PM2 reload 로 무중단 재시작합니다.

### Production 배포 흐름 (main 브랜치)
```
[4] develop → Merge Request → Branch: main
[5] main Merge 감지 → Production Workflow 트리거 (GitHub Actions)
        ↓
    의존성 설치 → 린트 → 타입 검사 → 빌드 (Build & Test)
        ↓
[6] SSH Deploy → Prod EC2 (Production) → deploy.sh 실행 → PM2 reload
```

1. `develop` 브랜치의 변경사항을 `main` 브랜치로 Merge Request 합니다.
2. `main` Merge 이벤트가 감지되면 Production Workflow 가 자동으로 트리거됩니다.
3. GitHub Actions Runner 에서 빌드 및 검증을 수행한 뒤, SSH 를 통해 Prod EC2 (Production) 에 접속합니다.
4. `deploy.sh` 를 실행하여 빌드 결과물을 교체하고 PM2 reload 로 무중단 재시작합니다.

### 두 환경의 차이점

| 항목 | Staging (Dev EC2) | Production (Prod EC2) |
|---|---|---|
| 트리거 브랜치 | `develop` | `main` |
| 목적 | 기능 검증 및 통합 테스트 | 실서비스 운영 |
| 환경 변수 | Staging 용 `.env` | Production 용 `.env` |
| 도메인 | 내부 확인용 | `snaphaven-app.com` |

---

## 3. 외부 빌드 전략

### 배경

EC2 t2.medium (메모리 4GB) 환경에서 Next.js 와 Nest.js 를 동시에 빌드하면 Node.js 프로세스의 메모리 사용량이 4GB 를 초과하여 OOM(Out of Memory) Killer 가 인스턴스 자체를 강제 종료하는 문제가 발생했습니다. 이로 인해 배포 중 서비스가 완전히 중단되는 상황이 반복되었습니다.

> 상세 내용은 [트러블슈팅 기록 — EC2 OOM 빌드 문제](./트러블슈팅-기록) 를 참조하세요.

### 해결 방법

빌드 작업을 EC2 에서 분리하여 GitHub Actions Runner (Ubuntu 환경) 에서 수행합니다. EC2 서버는 빌드 결과물만 수신하여 프로세스를 재시작하는 역할만 담당합니다.
```
[GitHub Actions Runner]         [EC2 Server]
  npm run build         →  빌드 결과물 전송 (SCP)
  Artifact 업로드       →  deploy.sh 실행
                        →  PM2 reload (무중단)
```

이 방식으로 EC2 의 메모리 부담을 완전히 제거하고, 배포 중 서비스 가용성을 100% 유지합니다.
