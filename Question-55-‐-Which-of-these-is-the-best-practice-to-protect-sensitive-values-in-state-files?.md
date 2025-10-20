이 문제는 state 파일의 민감한 값들을 보호하는 최선의 방법을 묻고 있음.

**정답: C (Enhanced remote backends)**

**각 옵션 분석:**

**A. Blockchain**
- Terraform과 직접적인 관련이 없음
- 실용적이지 않고 과도한 방법임
- Terraform이 지원하지 않는 방식임

**B. Secure Sockets Layer (SSL)**
- SSL/TLS는 전송 중 암호화를 제공함
- state 파일 저장 자체를 보호하지는 않음
- 네트워크 보안 계층일 뿐임

**C. Enhanced remote backends** ✓
- S3, Azure Storage, Terraform Cloud 등이 해당됨
- 저장 시 암호화 (encryption at rest) 제공
- 접근 제어 및 권한 관리 가능
- 버전 관리 및 state locking 지원

**D. Signed Terraform providers**
- 프로바이더 무결성 검증용임
- state 파일 보호와 직접 관련 없음
- 공급망 보안을 위한 기능임

**Enhanced Remote Backends의 보안 기능들:**

**1. S3 Backend:**
```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-west-2"
    encrypt        = true  # 서버 측 암호화
    dynamodb_table = "terraform-locks"  # State locking
    kms_key_id     = "arn:aws:kms:..."  # KMS 암호화
  }
}
```

**2. Azure Storage Backend:**
```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "tfstate"
    container_name       = "state"
    key                  = "prod.tfstate"
    # Azure는 기본적으로 암호화됨
  }
}
```

**3. Terraform Cloud:**
- 자동 암호화
- RBAC (Role-Based Access Control)
- 감사 로그
- Sentinel 정책 적용 가능

**추가 보안 모범 사례:**
```hcl
# sensitive 변수 선언
variable "db_password" {
  type      = string
  sensitive = true  # 출력에서 마스킹
}

# sensitive 출력
output "private_key" {
  value     = tls_private_key.example.private_key_pem
  sensitive = true
}
```

**State 파일 보안 체크리스트:**
- ✓ Remote backend 사용 (로컬 저장 피하기)
- ✓ 암호화 활성화 (at rest & in transit)
- ✓ 접근 권한 최소화 (IAM/RBAC)
- ✓ State locking 활성화
- ✓ 버전 관리 및 백업
- ✓ 감사 로깅
- ✓ Sensitive 플래그 사용

Enhanced remote backends가 이 모든 기능을 제공하므로 가장 좋은 방법임.