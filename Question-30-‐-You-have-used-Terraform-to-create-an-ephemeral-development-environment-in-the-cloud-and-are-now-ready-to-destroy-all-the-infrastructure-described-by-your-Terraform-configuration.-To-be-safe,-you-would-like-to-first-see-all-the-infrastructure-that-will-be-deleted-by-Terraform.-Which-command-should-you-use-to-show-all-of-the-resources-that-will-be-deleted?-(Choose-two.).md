이 문제는 Terraform으로 생성한 인프라를 삭제하기 전에 어떤 리소스들이 삭제될지 미리 확인하는 방법을 묻고 있다. (2개 선택)

**정답은 A와 D** 다.

## 각 선택지 분석

### A. `terraform plan -destroy` ✓
**올바른 답변**
- 실제로 삭제하지 않고 삭제 계획만 보여줌
- 어떤 리소스가 삭제될지 미리 확인 가능
- 안전하게 검토할 수 있는 방법

```bash
$ terraform plan -destroy
# 출력 예시:
# - aws_instance.web will be destroyed
# - aws_security_group.web will be destroyed
# Plan: 0 to add, 0 to change, 2 to destroy
```

### B. 불가능하다는 주장
**틀림**
- Terraform은 삭제될 리소스를 미리 보여줄 수 있음

### C. `terraform state rm *`
**틀림**
- 이 명령은 state 파일에서 리소스를 제거함
- 실제 인프라는 삭제되지 않고 Terraform 관리에서만 제외됨
- 삭제 예정 리소스를 보여주는 명령이 아님

### D. `terraform destroy` (승인 전 출력) ✓
**올바른 답변**
- destroy 명령 실행 시 승인 전에 삭제될 리소스 목록을 보여줌
- 사용자가 'yes'를 입력하기 전까지 실제 삭제는 진행되지 않음

```bash
$ terraform destroy
# 삭제될 리소스 목록 표시
# ...
# Do you really want to destroy all resources?
# Enter a value: [여기서 취소 가능]
```

## 두 방법의 차이점

### `terraform plan -destroy`
- **읽기 전용** 작업
- 실수로 승인할 위험이 없음
- 계획만 확인하고 싶을 때 적합

### `terraform destroy`
- **실행 가능한** 작업
- 승인 프롬프트가 있지만 실수 위험 존재
- 확인 후 바로 삭제 진행하려면 편리

## 추가 팁

더 안전한 확인 방법:
```bash
# 삭제 계획을 파일로 저장
$ terraform plan -destroy -out=destroy-plan

# 저장된 계획 확인
$ terraform show destroy-plan

# 확실하다면 계획 실행
$ terraform apply destroy-plan
```

이렇게 하면 계획을 저장하고 팀원과 공유한 후 신중하게 실행할 수 있음.