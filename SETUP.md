# 정적 사이트 CI/CD 설정 (GitHub → AWS S3 + CloudFront, OIDC)

이 문서대로 하면 `main`에 푸시할 때마다 사이트가 AWS에 자동 배포됩니다.
AWS 키를 GitHub에 저장하지 않는 OIDC 방식입니다.

## 전체 그림

```
GitHub push(main) → GitHub Actions → (OIDC로 IAM Role 맡기) → S3 업로드 → CloudFront 캐시 무효화
```

## 채워야 할 실제 값 (자리표시자 목록)

템플릿의 아래 값들을 본인 팀 환경 값으로 바꿉니다.

| 자리표시자 | 뜻 | 어디서 확인 |
| --- | --- | --- |
| `<ACCOUNT_ID>` | AWS 계정 12자리 번호 | AWS 콘솔 오른쪽 위 계정 메뉴 |
| `<GITHUB_ORG>/<GITHUB_REPO>` | 깃 조직/저장소 | GitHub 저장소 URL |
| `<BUCKET_NAME>` | S3 버킷 이름 | 직접 정함(전역 고유) |
| `<DISTRIBUTION_ID>` | CloudFront 배포 ID | CloudFront 콘솔 |

---

## 1. S3 버킷 만들기 (사이트 파일 저장소)

1. AWS 콘솔 → S3 → Create bucket
2. 버킷 이름 입력(예: `team-project-site-prod`), 리전은 서울(ap-northeast-2)
3. 정적 호스팅을 CloudFront로 할 것이므로, 버킷은 비공개로 두고 CloudFront에서만 접근하게 함(OAC 권장).

## 2. CloudFront 배포 만들기 (CDN/공개 주소)

1. CloudFront → Create distribution
2. Origin: 위 S3 버킷 선택, Origin access는 "Origin access control(OAC)" 사용 권장
3. Default root object: `index.html`
4. 생성 후 Distribution ID(예: `E1ABCDEF2GHIJ`)와 도메인(`dxxxx.cloudfront.net`)을 기록
5. (OAC를 쓰면) 안내되는 버킷 정책을 S3 버킷에 붙여 CloudFront만 읽게 함

## 3. GitHub OIDC 공급자 등록 (AWS, 1회만)

1. IAM → Identity providers → Add provider
2. Provider type: OpenID Connect
3. Provider URL: `https://token.actions.githubusercontent.com`
4. Audience: `sts.amazonaws.com`
5. Add provider

## 4. 배포용 IAM Role 만들기

1. IAM → Roles → Create role → "Web identity"
2. Identity provider: 방금 만든 GitHub OIDC, Audience: `sts.amazonaws.com`
3. 역할 생성 후, 신뢰 정책을 `aws/iam-trust-policy.json` 내용으로 교체
   - `<ACCOUNT_ID>`, `<GITHUB_ORG>/<GITHUB_REPO>`를 실제 값으로
   - 기본은 `main` 브랜치에서만 배포 허용(sub 조건). 다른 브랜치도 허용하려면 조건을 조정
4. 권한 정책으로 `aws/iam-permissions-policy.json` 내용을 인라인 정책으로 추가
   - `<BUCKET_NAME>`, `<ACCOUNT_ID>`, `<DISTRIBUTION_ID>` 채우기
5. 역할 이름 기록(예: `github-actions-deploy`). 역할 ARN도 확인.

## 5. GitHub 저장소에 변수 등록

저장소 → Settings → Secrets and variables → Actions → "Variables" 탭에서 아래를 추가
(이들은 비밀이 아니므로 Secrets가 아니라 Variables로 둬도 됩니다):

| 변수 이름 | 값(예시) |
| --- | --- |
| `AWS_ACCOUNT_ID` | 123456789012 |
| `AWS_DEPLOY_ROLE` | github-actions-deploy |
| `AWS_REGION` | ap-northeast-2 |
| `S3_BUCKET` | team-project-site-prod |
| `CLOUDFRONT_DISTRIBUTION_ID` | E1ABCDEF2GHIJ |

## 6. 워크플로 배치

- `.github/workflows/deploy.yml`을 팀 저장소 루트의 같은 경로에 둡니다.
- 빌드가 필요한 사이트(React/Vite 등)면 워크플로의 Node/빌드 단계 주석을 해제하고,
  `PUBLISH_DIR`을 빌드 산출물 폴더(`dist` 또는 `build`)로 바꿉니다.
- 순수 HTML이면 `PUBLISH_DIR="."` 그대로.

## 7. 배포 확인

1. `main`에 푸시(또는 Actions 탭에서 수동 실행)
2. GitHub 저장소 → Actions 탭에서 워크플로가 초록색으로 성공하는지 확인
3. CloudFront 도메인(`https://dxxxx.cloudfront.net`)에 접속해 사이트가 뜨는지 확인

## 문제 해결

- Actions에서 `Not authorized to perform sts:AssumeRoleWithWebIdentity`
  → 신뢰 정책의 `sub`(저장소/브랜치)나 OIDC 공급자 ARN 확인
- S3 업로드 권한 오류 → 권한 정책의 버킷 이름/ARN 확인
- 사이트는 뜨는데 옛 내용 → CloudFront 무효화 단계 성공 여부 확인
- 404 → CloudFront Default root object가 `index.html`인지 확인

## 보안 메모

- OIDC 방식이라 장기 액세스 키를 GitHub에 저장하지 않습니다.
- IAM Role 권한은 이 사이트 배포에 필요한 최소(S3 1개 버킷 + CloudFront 1개 배포)로 제한했습니다.
- service_role/액세스 키 같은 비밀은 이 저장소나 코드에 넣지 마세요.
