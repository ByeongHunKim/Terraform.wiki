이 문제는 Terraform에서 리소스 간 종속성을 수동으로 지정하는 메타 파라미터에 대해 묻고 있음.

**정답: depends_on**

**depends_on 메타 파라미터 설명:**

Terraform은 대부분의 경우 자동으로 종속성을 파악하지만, 때로는 명시적으로 지정해야 함. 이때 `depends_on`을 사용함.

**사용 예시:**

```hcl
# 예시 1: 단일 종속성
resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  
  depends_on = [
    aws_iam_role_policy.example
  ]
}

# 예시 2: 다중 종속성
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  
  depends_on = [
    aws_security_group.example,
    aws_iam_role.example
  ]
}
```

**depends_on이 필요한 경우:**

1. **암시적 종속성이 없을 때:**
   - 리소스 간 직접적인 참조가 없지만 순서가 중요한 경우

2. **IAM 정책 적용 대기:**
   - IAM 역할/정책이 완전히 적용된 후 EC2 인스턴스 생성

3. **데이터 소스와 리소스 간 종속성:**
   - 특정 리소스 생성 후 데이터 소스 조회가 필요한 경우

**주의사항:**
- `depends_on`은 최후의 수단으로 사용해야 함
- 가능하면 리소스 참조를 통한 암시적 종속성 활용이 좋음
- 과도한 사용은 apply 시간을 늘리고 병렬 처리를 방해함
- Terraform 0.13부터 모듈에서도 `depends_on` 사용 가능함

**다른 메타 파라미터와 구분:**
- `count`: 리소스 개수 지정
- `for_each`: 맵/세트 기반 반복
- `provider`: 특정 프로바이더 지정
- `lifecycle`: 리소스 생명주기 관리
- `depends_on`: 명시적 종속성 지정