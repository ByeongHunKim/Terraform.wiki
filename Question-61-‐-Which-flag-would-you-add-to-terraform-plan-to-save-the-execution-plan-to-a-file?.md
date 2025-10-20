이 문제는 terraform plan의 실행 계획을 파일로 저장하는 플래그를 묻는 주관식 문제임.

**정답: -out**

**사용 방법:**
```bash
# 실행 계획을 파일로 저장
terraform plan -out=planfile

# 또는 (= 없이도 가능)
terraform plan -out planfile

# 저장된 plan 파일 적용
terraform apply planfile
```

**-out 플래그의 특징:**

1. **바이너리 형식으로 저장:**
   - 사람이 읽을 수 없는 형식
   - `terraform show planfile`로 내용 확인 가능

2. **plan 파일 활용 예시:**
```bash
# 1. Plan 생성 및 저장
terraform plan -out=production.tfplan

# 2. Plan 내용 확인
terraform show production.tfplan

# 3. JSON 형식으로 출력
terraform show -json production.tfplan > plan.json

# 4. Plan 적용
terraform apply production.tfplan
```

3. **CI/CD 파이프라인에서 활용:**
```yaml
# GitLab CI 예시
plan:
  script:
    - terraform plan -out=plan.tfplan
  artifacts:
    paths:
      - plan.tfplan

apply:
  script:
    - terraform apply plan.tfplan
```

**관련 플래그들:**
- `-out=path`: Plan을 파일로 저장
- `-input=false`: 대화형 입력 비활성화
- `-var-file=path`: 변수 파일 지정
- `-target=resource`: 특정 리소스만 계획
- `-destroy`: 삭제 계획 생성

**주의사항:**
- Plan 파일에는 민감한 정보가 포함될 수 있음
- 시간이 지나면 실제 인프라와 달라질 수 있음
- 버전 관리 시스템에 커밋하지 말 것

문제에서 대소문자 구분 안 한다고 했으므로:
- -out
- -OUT
- -Out

모두 정답이지만, 실제 사용 시에는 소문자 `-out`을 사용함.