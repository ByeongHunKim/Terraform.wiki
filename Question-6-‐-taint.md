# [Question 6](https://secexams.com/exams/HashiCorp/terraform-associate/260051/)

## 문제 상황

```
You run a local-exec provisioner in a null resource called null_resource.run_script 
and realize that you need to rerun the script.
Which of the following commands would you use first?
```

**한글 해석:**
- `null_resource.run_script`라는 이름의 null resource에서 local-exec provisioner를 실행했습니다
- 그런데 스크립트를 **다시 실행**해야 한다는 것을 깨달았습니다
- 어떤 명령어를 **먼저** 사용해야 할까요?

## 문제 코드 (추정)

```hcl
resource "null_resource" "run_script" {
  provisioner "local-exec" {
    command = "some-script.sh"  # 어떤 스크립트
  }
}
```

## 이미 일어난 일

```bash
# 1단계: 이미 실행함
terraform init
terraform apply

# 결과:
# ✅ null_resource.run_script 생성됨
# ✅ local-exec provisioner 실행됨 (some-script.sh 실행됨)
# ✅ State 파일에 기록됨
```

## 현재 상황

- 스크립트가 이미 한 번 실행되었음
- 하지만 다시 실행해야 하는 상황 발생 (이유는 다양할 수 있음)
  - 스크립트가 중간에 실패했거나
  - 외부 환경이 바뀌었거나
  - 결과물이 삭제되었거나

## 문제: 그냥 apply 하면?

```bash
terraform apply

# Terraform 판단:
# - null_resource.run_script는 State에 존재함 ✅
# - 코드 변경 없음 ✅
# - 결론: 변경할 것 없음
# 
# 결과: No changes. Your infrastructure matches the configuration.
# ❌ provisioner가 다시 실행되지 않음!
```

## 해결 방법

### 선택지 A: `terraform taint null_resource.run_script` ✅

```bash
# 1단계: taint로 표시 (먼저!)
terraform taint null_resource.run_script
# 출력: Resource instance null_resource.run_script has been marked as tainted.

# 2단계: apply
terraform apply
# Terraform 판단:
# - null_resource.run_script가 tainted 상태임
# - 삭제하고 재생성해야 함
# 
# 실행:
# - null_resource.run_script: Destroying...
# - null_resource.run_script: Creating...
# - ✅ provisioner "local-exec" 다시 실행됨!
```

### 선택지 B: `terraform apply -target=null_resource.run_script` ❌

```bash
terraform apply -target=null_resource.run_script

# Terraform 판단:
# - null_resource.run_script만 체크
# - 이미 존재하고 변경사항 없음
# 
# 결과: No changes.
# ❌ provisioner가 실행되지 않음!
```

### 선택지 C: `terraform validate null_resource.run_script` ❌

```bash
terraform validate null_resource.run_script

# 기능: 구문 검사만 수행
# 결과: Success! The configuration is valid.
# ❌ 아무것도 실행되지 않음
```

### 선택지 D: `terraform plan -target=null_resource.run_script` ❌

```bash
terraform plan -target=null_resource.run_script

# 기능: 계획만 보여줌, 실행은 안 함
# 결과: No changes. Your infrastructure matches the configuration.
# ❌ provisioner가 실행되지 않음!
```

## 왜 "먼저"라는 단어가 중요한가?

문제에서 **"which command would you use first?"**라고 물었습니다.

정답 A의 프로세스:
```mermaid
graph LR
    A[1. terraform taint<br/>먼저 실행] --> B[2. terraform apply<br/>그 다음 실행]
    B --> C[provisioner 재실행 성공]
```

**핵심:**
- `taint`는 "표시"만 하는 명령어
- 실제 재생성은 `apply`가 수행
- 그래서 `taint`를 **먼저** 해야 함

## 정리

**문제가 묻는 것:**
"이미 실행된 provisioner를 다시 실행하려면 먼저 무엇을 해야 하나?"

**정답:**
**A. `terraform taint null_resource.run_script`**

**이유:**
1. Provisioner는 리소스 생성 시에만 실행됨
2. 이미 생성된 리소스는 그냥 apply 해도 재실행 안 됨
3. **먼저 taint로 "재생성 필요"라고 표시**해야 함
4. 그 다음 apply 하면 재생성되면서 provisioner도 다시 실행됨