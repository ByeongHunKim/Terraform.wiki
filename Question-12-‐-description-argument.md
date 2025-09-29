# [Question 12](https://secexams.com/exams/HashiCorp/terraform-associate/250251/)

이 문제의 답은 **B (False)**가 맞다.

공식 문서를 확인해보니 variables와 outputs의 `description` 인자는 state file에 저장되지 않음.

## 핵심 내용

**Variables의 description:**
- 코드 문서화 용도로만 사용됨
- `terraform plan`이나 `apply` 실행 시 프롬프트에 표시되어 사용자가 이해하기 쉽게 도와줌
- state file에는 저장되지 않고, 실제 변수 값만 저장됨

**Outputs의 description:**
- 마찬가지로 문서화 목적
- CLI에서 output 값을 볼 때 설명을 제공하는 역할
- state file에는 output의 실제 값만 저장되고 description은 저장 안 됨

## 실제 동작 방식

```hcl
variable "instance_count" {
  description = "Number of instances to create"  # state에 저장 안됨
  type        = number
  default     = 2
}

output "instance_ip" {
  description = "The public IP of the instance"  # state에 저장 안됨
  value       = aws_instance.example.public_ip
}
```

State file을 열어보면 variables의 경우 값만, outputs의 경우도 실제 결과값만 저장되어 있고 description 필드는 어디에도 없음. Description은 순수하게 코드 가독성과 사용자 경험을 위한 메타데이터일 뿐이다.