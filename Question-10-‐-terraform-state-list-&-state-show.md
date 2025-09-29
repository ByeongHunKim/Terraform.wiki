# [Question 10](https://secexams.com/exams/HashiCorp/terraform-associate/260055/)

이 문제는 이미 배포된 리소스의 정보를 **outputs 없이** 빠르게 확인하는 방법에 관한 것

## 정답: C - terraform state list와 terraform state show 사용

**왜 C가 정답인가?**

배포 후 output을 만들지 않았다면, Terraform state를 직접 조회하는 것이 가장 빠르고 효과적인 방법

```bash
# 1단계: 배포된 리소스 목록 확인
terraform state list

# 출력 예시:
# aws_instance.web
# aws_security_group.web_sg

# 2단계: 특정 리소스의 모든 속성 확인
terraform state show aws_instance.web

# 출력에서 public_ip_address 등의 값을 확인 가능
```

`terraform state show` 명령어는 해당 리소스의 모든 속성(attributes)을 보여주므로 public IP를 바로 찾을 수 있음

---

## 다른 선택지들이 틀린 이유

**A: terraform output ip_address**
- output 블록을 미리 정의하지 않았으므로 작동하지 않음
- output이 없으면 "The output variable requested could not be found" 에러가 발생

**B: terraform_remote_state 데이터 소스 사용**
- 새 폴더를 만들고 별도 구성을 작성해야 하므로 "빠른" 방법이 아님
- 과도하게 복잡한 접근법
- remote state를 설정하고 읽는 추가 코드가 필요함

**D: terraform destroy 후 terraform apply**
- 리소스를 파괴했다가 다시 생성하면 IP 주소가 변경됨
- 단순히 정보를 확인하기 위해 리소스를 재생성하는 것은 비효율적이고 위험
- 프로덕션 환경에서는 절대 사용하면 안 되는 방법

---

## 실무 팁

**State 관련 유용한 명령어들:**

```bash
# 특정 리소스만 grep으로 필터링
terraform state show aws_instance.web | grep public_ip

# JSON 형식으로 전체 state 보기
terraform show -json

# 특정 속성만 추출 (jq 사용)
terraform show -json | jq '.values.root_module.resources[] | select(.address=="aws_instance.web") | .values.public_ip'
```

**베스트 프랙티스:**
- 중요한 값들은 항상 output으로 정의해두는 것이 좋음
- state 파일을 직접 수정하지 말 것 (읽기만 권장)
- `terraform state` 명령어들은 state 파일에 직접 접근하므로 주의해서 사용

---

**참고 문서:**
- [[Terraform State Command](https://www.terraform.io/docs/cli/commands/state/index.html)](https://www.terraform.io/docs/cli/commands/state/index.html)
- [[terraform state show](https://www.terraform.io/docs/cli/commands/state/show.html)](https://www.terraform.io/docs/cli/commands/state/show.html)