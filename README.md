# teamproject

팀 정적 사이트 프로젝트. GitHub에 푸시하면 AWS(S3 + CloudFront)로 자동 배포된다.

## 구성

- `.github/workflows/deploy.yml` — GitHub Actions 배포 워크플로 (OIDC로 AWS 역할 사용)
- `aws/iam-trust-policy.json` — GitHub OIDC 신뢰 정책
- `aws/iam-permissions-policy.json` — S3 쓰기 + CloudFront 무효화 최소 권한
- `SETUP.md` — AWS 콘솔 설정 및 값 채우기 안내

## 배포 설정

`SETUP.md`를 따라 AWS 리소스를 만들고, GitHub 저장소 Variables를 채운 뒤
`main`에 푸시하면 자동 배포된다.
