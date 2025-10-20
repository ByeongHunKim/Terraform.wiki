이 문제는 Terraform의 dynamic block 사용 시 단점에 대해 묻고 있음.

각 옵션을 분석해보면:

**A. They cannot be used to loop through a list of values**
- 이건 틀림. Dynamic block의 주요 목적이 바로 리스트나 맵을 반복하는 것임
- `for_each`를 사용해서 값들을 순회할 수 있음

**B. Dynamic blocks can construct repeatable nested blocks**
- 이건 장점이지 단점이 아님
- Dynamic block의 핵심 기능이 반복 가능한 중첩 블록을 생성하는 것임

**C. They make configuration harder to read and understand**
- 이게 실제 단점임
- Dynamic block은 코드를 더 추상화하고 복잡하게 만듦
- 정적으로 작성된 블록보다 가독성이 떨어짐

**D. Terraform will run more slowly**
- Dynamic block이 성능에 미치는 영향은 미미함
- 실행 속도 저하는 주요 단점이 아님

**정답: C (They make configuration harder to read and understand)**

Dynamic block의 예시:
```hcl
# 일반적인 정적 블록 (읽기 쉬움)
ingress {
  from_port   = 80
  to_port     = 80
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}

# Dynamic block (더 복잡함)
dynamic "ingress" {
  for_each = var.ingress_rules
  content {
    from_port   = ingress.value.from_port
    to_port     = ingress.value.to_port
    protocol    = ingress.value.protocol
    cidr_blocks = ingress.value.cidr_blocks
  }
}
```

Dynamic block의 트레이드오프:
- 장점: 코드 중복 제거, 유연성 증가
- 단점: 가독성 저하, 디버깅 어려움, 학습 곡선 증가

HashiCorp도 공식 문서에서 꼭 필요한 경우에만 dynamic block을 사용하라고 권장함. 단순히 반복을 피하기 위해서만 사용하면 오히려 코드 이해가 어려워질 수 있음.