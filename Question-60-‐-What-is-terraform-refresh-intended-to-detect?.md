이 문제는 `terraform refresh` 명령어가 무엇을 감지하기 위한 것인지 묻고 있음.

**정답: C (State file drift)**

**terraform refresh의 목적:**

`terraform refresh`는 실제 인프라와 state 파일 간의 차이(drift)를 감지하고 state를 업데이트함.

**각 옵션 분석:**

**A. Terraform configuration code changes**
- 코드 변경은 `terraform plan`이 감지함
- refresh는 코드가 아닌 실제 인프라를 확인함

**B. Empty state files**
- 빈 state 파일 감지가 목적이 아님
- refresh는 기존 state가 있을 때 의미가 있음

**C. State file drift** ✓
- 실제 인프라와 state 간의 불일치를 감지함
- 외부에서 변경된 리소스를 발견함
- State를 현재 인프라 상태로 업데이트함

**D. Corrupt state files**
- 손상된 state는 다른 방법으로 처리함
- refresh는 정상 state를 전제로 작동함

**terraform refresh 동작 방식:**

```bash
# State drift 예시
# 1. Terraform으로 EC2 생성
terraform apply

# 2. AWS 콘솔에서 직접 태그 추가 (drift 발생)

# 3. Drift 감지 및 state 업데이트
terraform refresh
# State가 실제 인프라와 동기화됨
```

**State Drift가 발생하는 경우들:**
- 콘솔/CLI에서 직접 리소스 수정
- 다른 자동화 도구의 변경
- 수동 구성 변경
- 클라우드 제공자의 자동 변경

**Terraform 0.15.4+ 변경사항:**
```bash
# 새로운 방식 (권장)
terraform plan -refresh-only
terraform apply -refresh-only

# 기존 방식 (deprecated 예정)
terraform refresh
```

**refresh vs plan 비교:**
```bash
# refresh: state만 업데이트
terraform refresh

# plan: refresh + 변경사항 표시
terraform plan  # 기본적으로 refresh 포함

# plan without refresh
terraform plan -refresh=false
```

**주의사항:**
- refresh는 state를 직접 수정하므로 주의 필요
- 대규모 인프라에서는 시간이 오래 걸림
- `-target` 옵션으로 특정 리소스만 refresh 가능

따라서 terraform refresh의 주요 목적은 state file drift를 감지하고 수정하는 것임.