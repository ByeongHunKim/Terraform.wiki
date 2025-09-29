# [Question 14](https://secexams.com/exams/HashiCorp/terraform-associate/250253/)

이 문제는 Terraform state와 실제 인프라 간의 동기화에 관한 중요한 개념을 다루고 있음.

공식 문서를 확인해보니 답은 **A (Run terraform refresh)** 가 맞음.

## 왜 terraform refresh가 정답인가

수동으로 인프라를 삭제했을 때, Terraform의 state 파일은 여전히 그 리소스가 존재한다고 기록하고 있음. 이 불일치를 해결하려면:

**terraform refresh** 명령어를 실행하면:
- 실제 인프라의 현재 상태를 조회함
- state 파일을 실제 상태와 동기화시킴
- 수동으로 삭제된 리소스가 state에서 제거됨

## 다른 선택지가 틀린 이유

**B (It will happen automatically)**: 틀림. 명시적으로 `terraform plan` 또는 `terraform apply`를 실행하기 전까지는 자동으로 동기화되지 않음

**C (Manually update the state file)**: 절대 하면 안 됨. state 파일을 직접 수정하는 건 위험하고 권장되지 않는 방법임. state를 직접 편집하면 corruption 위험이 있음

**D (Run terraform import)**: 틀림. import는 기존 인프라를 Terraform 관리 하에 **추가**할 때 사용하는 명령어임. 삭제된 리소스를 반영하는 게 아님

## 실무 팁

Terraform 1.5.0 이후부터는 `terraform plan`과 `terraform apply` 실행 시 자동으로 refresh가 수행됨. 하지만 명시적으로 state를 갱신하고 싶다면 `terraform refresh` 또는 `terraform apply -refresh-only` 사용하면 됨