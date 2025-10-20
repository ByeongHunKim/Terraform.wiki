이 문제는 CI/CD 파이프라인에서 민감한 변수를 안전하게 주입하는 방법을 묻고 있음.

**정답: A (Pass variables to Terraform with a -var flag)**

하지만 실제로는 환경 변수를 사용하는 것이 더 안전함. 문제의 선택지를 보면:

**각 옵션 분석:**

**A. Pass variables to Terraform with a -var flag**
- CI/CD에서 사용 가능한 방법임
- 하지만 명령줄 히스토리에 노출될 위험 있음
- 선택지 중에서는 가장 실용적임

**B. Copy the sensitive variables into your Terraform code**
- 절대 하면 안 되는 방법
- 코드 저장소에 비밀 정보 노출

**C. Store the sensitive variables in a secure_vars.tf file**
- 파일 이름과 상관없이 여전히 위험함
- Git에 커밋될 위험 있음

**D. Store the sensitive variables as plain text in a source code repository**
- 최악의 방법
- 보안 위반임

**실제 CI/CD에서 안전한 방법들:**

**1. 환경 변수 사용 (가장 권장):**
```bash
# CI/CD 파이프라인
export TF_VAR_db_password="${SECRET_DB_PASSWORD}"
export TF_VAR_api_key="${SECRET_API_KEY}"
terraform apply
```

**2. CI/CD 시크릿 관리:**
```yaml
# GitHub Actions
steps:
  - name: Terraform Apply
    env:
      TF_VAR_db_password: ${{ secrets.DB_PASSWORD }}
    run: terraform apply -auto-approve

# GitLab CI
variables:
  TF_VAR_db_password: ${CI_DB_PASSWORD}
```

**3. 시크릿 관리 도구 통합:**
```hcl
# HashiCorp Vault
data "vault_generic_secret" "db" {
  path = "secret/database"
}

resource "aws_db_instance" "example" {
  password = data.vault_generic_secret.db.data["password"]
}
```

**4. Cloud Provider 시크릿 서비스:**
```hcl
# AWS Secrets Manager
data "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/db/password"
}

locals {
  db_creds = jsondecode(data.aws_secretsmanager_secret_version.db.secret_string)
}
```

**CI/CD 파이프라인 예시:**
```bash
# Jenkins Pipeline
pipeline {
  environment {
    TF_VAR_db_password = credentials('db-password')
  }
  stages {
    stage('Apply') {
      steps {
        sh 'terraform apply -auto-approve'
      }
    }
  }
}
```

**보안 체크리스트:**
- ✓ 환경 변수 사용 (TF_VAR_ 접두사)
- ✓ CI/CD 플랫폼의 시크릿 관리 기능 활용
- ✓ 로그에서 민감한 정보 마스킹
- ✓ sensitive = true 플래그 사용
- ✗ 하드코딩 절대 금지
- ✗ 평문 저장 금지

선택지 중에서는 A가 정답이지만, 실무에서는 환경 변수가 더 안전함.