# [Question 13](https://secexams.com/exams/HashiCorp/terraform-associate/250252/)

이 문제는 Terraform의 리소스 명명 규칙을 이해하고 있는지 테스트하는 문제다.

Terraform 리소스 블록의 기본 구조를 보면:

```hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  # configuration
}
```

여기서:
- `RESOURCE_TYPE`: provider명_리소스타입 형태 (예: aws_vpc, google_compute_instance)
- `LOCAL_NAME`: 테라폼 코드 내에서 이 리소스를 참조할 때 사용하는 로컬 이름

문제의 코드를 분석하면:

```hcl
resource "aws_vpc" "main" {
  name = "test"
}
```

- `aws_vpc`가 리소스 타입임
- 리소스 타입의 첫 번째 부분(언더스코어 앞)이 provider명이 됨
- 따라서 `aws`가 provider다

**정답: C (aws)**

추가 설명:
- A (vpc): 이건 AWS 리소스 타입의 일부일 뿐이고 provider가 아님
- B (main): 이건 로컬 리소스 이름(local name)이지 provider가 아님
- D (test): 이건 단순히 name 속성의 값일 뿐임

Terraform Associate 003 시험에서는 이런 기본적인 리소스 구문 해석 문제가 자주 나오니까 `resource "provider_type" "name"` 패턴을 확실히 기억해두는 게 좋음