# Example – Next.js Frontend

이 디렉토리는 `k8s-helm-cicd-templates`를 사용하는 **Next.js 프론트엔드 서비스 레포 예시 구조**입니다.

실제 프로젝트에서 쓰려면 이 폴더 내용을 새 레포에 복사한 뒤:

- Next.js 코드를 서비스에 맞게 수정하고
- `values*.yaml` 값을 조정하고
- `.github/workflows/ci-cd-example.yml`을 실제 레포의 `.github/workflows/ci-cd.yml`로 복사
- `your-org/k8s-helm-cicd-templates` 부분을 본인의 GitHub 경로나 태그로 변경

하면 됩니다.