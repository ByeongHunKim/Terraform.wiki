이 문제는 Terraform 프로바이더가 항상 인터넷에서 설치되는지를 묻고 있음.

**정답: B (False)**

**프로바이더를 설치할 수 있는 다양한 방법들:**

1. **인터넷에서 설치 (기본값):**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}
```

2. **로컬 파일시스템에서 설치:**
```hcl
terraform {
  required_providers {
    mycloud = {
      source  = "example.com/mycompany/mycloud"
      version = "1.0.0"
    }
  }
}
```
CLI 설정:
```hcl
# .terraformrc 파일
provider_installation {
  filesystem_mirror {
    path    = "/usr/share/terraform/providers"
    include = ["example.com/*/*"]
  }
}
```

3. **프라이빗 레지스트리에서 설치:**
```hcl
# Terraform Cloud/Enterprise 프라이빗 레지스트리
terraform {
  required_providers {
    mycloud = {
      source  = "app.terraform.io/company/mycloud"
      version = "1.0.0"
    }
  }
}
```

4. **네트워크 미러 사용:**
```hcl
# .terraformrc
provider_installation {
  network_mirror {
    url     = "https://terraform.example.com/providers/"
    include = ["registry.terraform.io/*/*"]
  }
}
```

5. **개발 오버라이드 (로컬 개발):**
```hcl
# .terraformrc
provider_installation {
  dev_overrides {
    "hashicorp/aws" = "/home/developer/go/bin"
  }
}
```

**에어갭 환경 (인터넷 연결 없음):**
```bash
# 프로바이더를 미리 다운로드
terraform providers mirror /path/to/mirror

# 로컬 미러 사용 설정
provider_installation {
  filesystem_mirror {
    path    = "/path/to/mirror"
    include = ["*/*"]
  }
  direct {
    exclude = ["*/*"]
  }
}
```

**프로바이더 설치 우선순위:**
1. 개발 오버라이드
2. 파일시스템 미러
3. 네트워크 미러
4. 직접 설치 (공식 레지스트리)

**실무 시나리오:**
- 보안이 중요한 환경: 프라이빗 레지스트리 사용
- 에어갭 환경: 파일시스템 미러 필수
- CI/CD: 캐시된 프로바이더 사용으로 속도 향상
- 개발 환경: 로컬 빌드된 프로바이더 테스트

따라서 프로바이더가 "항상" 인터넷에서 설치된다는 것은 틀림. 다양한 소스에서 설치 가능함.