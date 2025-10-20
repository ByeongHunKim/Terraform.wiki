이 문제는 Terraform이 state를 저장하는 기본 파일 이름을 묻는 주관식 문제임.

**정답: terraform.tfstate**

**State 파일 관련 세부사항:**

**기본 state 파일:**
- 파일명: `terraform.tfstate`
- 위치: 현재 작업 디렉토리 (프로젝트 루트)
- 백업 파일: `terraform.tfstate.backup`

**Workspace별 state 파일:**
```bash
# default workspace
terraform.tfstate

# 다른 workspace 사용 시
terraform.tfstate.d/
├── development/
│   └── terraform.tfstate
├── staging/
│   └── terraform.tfstate
└── production/
    └── terraform.tfstate
```

**State 파일 구조 예시:**
```json
{
  "version": 4,
  "terraform_version": "1.5.0",
  "serial": 1,
  "lineage": "abc123...",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "aws_instance",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": []
    }
  ]
}
```

**Remote Backend 사용 시:**
```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"  # S3에서도 같은 이름 사용
    region = "us-west-2"
  }
}
```

**주의사항:**
- `.gitignore`에 추가 필수: `*.tfstate`, `*.tfstate.*`
- 민감한 정보 포함 가능
- 수동 편집 금지
- 팀 작업 시 remote backend 사용 권장

문제에서 대소문자 구분하지 않는다고 했으므로, 다음 변형도 정답:
- terraform.tfstate
- TERRAFORM.TFSTATE
- Terraform.tfstate

하지만 실제 파일명은 소문자로 `terraform.tfstate`임.