# [Question 11](https://secexams.com/exams/HashiCorp/terraform-associate/250250/)

이 문제의 답은 **B. Golden images**다.

Infrastructure as Code(IaC)의 핵심 원칙들을 하나씩 살펴보면:

**A. Versioned infrastructure (버전 관리된 인프라)**
- IaC의 핵심 원칙임
- 인프라 코드를 Git 같은 VCS로 관리해서 변경 이력 추적, 롤백, 협업이 가능하게 함

**C. Idempotence (멱등성)**
- IaC의 핵심 원칙임
- 같은 코드를 여러 번 실행해도 결과가 동일하게 나옴
- Terraform이 declarative 방식으로 동작하는 이유이기도 함

**D. Self-describing infrastructure (자체 설명 인프라)**
- IaC의 핵심 원칙임
- 코드 자체가 인프라의 상태와 구성을 명확하게 설명함
- 별도 문서 없이도 코드만 보면 인프라 구조를 이해할 수 있음

**B. Golden images (골든 이미지)**
- 이건 IaC 원칙이 **아님**
- 골든 이미지는 사전에 구성된 완성형 이미지를 만들어서 재사용하는 전통적인 인프라 관리 방식임
- AMI, VM 템플릿 같은 것들이 골든 이미지 방식인데, 이건 이미지 생성 과정이 불투명하고 재현성이 떨어짐
- IaC는 오히려 이런 방식 대신 코드로 모든 걸 정의하고 매번 새로 프로비저닝하는 걸 지향함

골든 이미지를 Packer 같은 도구로 코드화할 수는 있지만, 골든 이미지 자체가 IaC의 원칙은 아니다.