# [Question 15](https://secexams.com/exams/HashiCorp/terraform-associate/250254/)

이 문제는 `terraform refresh` 명령어가 어떻게 동작하는지 이해하는지 테스트하는 문제다.

공식 문서를 확인해보니 `terraform refresh` 명령어는 다음과 같이 동작함:

**terraform refresh가 하는 일:**
- State file을 읽어서 현재 인프라의 실제 상태를 조회함
- 실제 인프라 상태와 state file을 동기화함
- Cloud provider API를 호출해서 리소스의 현재 상태를 가져옴

**terraform refresh가 하지 않는 일:**
- Configuration file (.tf 파일)은 읽거나 처리하지 않음
- Credentials는 사용하지만 "처리"하는 건 아님 (이미 설정된 credential을 사용할 뿐)

정답이 **C와 D (Credentials와 Cloud provider)**인 이유:

1. **Credentials (C)**: refresh는 이미 구성된 credential을 사용해서 API 호출을 하는 것이지, credential 자체를 처리하거나 검증하는 명령어가 아님

2. **Cloud provider (D)**: 이건 약간 애매한데, refresh는 cloud provider API를 호출하긴 하지만 provider 설정 자체를 "처리"하지는 않음. provider 블록을 읽거나 초기화하는 작업은 `terraform init`의 역할임

**Most Voted가 B (Configuration file)인 이유:**
실제로 refresh는 .tf 파일을 전혀 읽지 않음. 오직 state file만 읽어서 그 안에 있는 리소스들의 현재 상태를 클라우드에서 조회해옴. 그래서 configuration file이 변경되어도 refresh는 그걸 반영하지 않음.

결론적으로 **정답은 B와 C, D 모두 해당**될 수 있지만, 가장 명확한 답은 **B (Configuration file)**다. refresh는 설정 파일을 전혀 처리하지 않고 순수하게 state와 실제 인프라만 동기화함.