이 문제는 Terraform workspace를 표시하는 명령어에 대해 묻고 있음.

**정답: C (terraform workspace list)**

**각 옵션 분석:**

**A. terraform workspace**
- 서브커맨드 없이 단독으로 사용하면 도움말이 표시됨
- workspace 관련 서브커맨드 목록을 보여줌

**B. terraform workspace show**
- 현재 선택된 workspace만 표시함
- 모든 workspace 목록을 보여주지 않음

**C. terraform workspace list** ✓
- 모든 workspace 목록을 표시함
- 현재 선택된 workspace는 * 표시로 구분됨

**D. terraform show workspace**
- 유효한 명령어가 아님
- `terraform show`는 state나 plan 파일을 보는 명령어임

**실제 사용 예시:**

```bash
# workspace 목록 보기
$ terraform workspace list
  default
* development
  staging
  production

# 현재 workspace만 보기
$ terraform workspace show
development

# 새 workspace 생성
$ terraform workspace new staging

# workspace 전환
$ terraform workspace select production
```

**workspace 관련 주요 명령어:**
- `terraform workspace list` - 모든 workspace 표시
- `terraform workspace show` - 현재 workspace 표시
- `terraform workspace new <name>` - 새 workspace 생성
- `terraform workspace select <name>` - workspace 전환
- `terraform workspace delete <name>` - workspace 삭제

**중요 포인트:**
- workspace는 같은 구성으로 여러 환경을 관리할 때 유용함
- 각 workspace는 별도의 state 파일을 가짐
- default workspace는 삭제할 수 없음