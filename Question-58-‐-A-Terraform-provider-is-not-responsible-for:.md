이 문제는 Terraform 프로바이더가 책임지지 **않는** 것을 묻고 있음.

**정답: B (Provisioning infrastructure in multiple clouds)**

**각 옵션 분석:**

**A. Understanding API interactions with some service**
- 프로바이더의 핵심 책임임
- AWS, Azure, GCP 등의 API와 통신하는 방법을 구현함
- API 엔드포인트, 인증, 요청/응답 처리를 담당함

**B. Provisioning infrastructure in multiple clouds** ✓
- 단일 프로바이더는 하나의 서비스만 담당함
- AWS 프로바이더는 AWS만, Azure 프로바이더는 Azure만 관리함
- 멀티클라우드는 여러 프로바이더를 조합해서 구현함

**C. Exposing resources and data sources based on an API**
- 프로바이더의 주요 기능임
- Resource와 Data Source를 정의하고 노출함
- API를 Terraform 리소스로 추상화함

**D. Managing actions to take based on resource differences**
- 프로바이더가 CRUD 작업을 담당함
- Create, Read, Update, Delete 로직 구현
- 상태 차이를 감지하고 적절한 API 호출 수행

**프로바이더의 실제 책임:**

```hcl
# AWS 프로바이더 - AWS만 담당
provider "aws" {
  region = "us-west-2"
}

# Azure 프로바이더 - Azure만 담당
provider "azurerm" {
  features {}
}

# 멀티클라우드는 Terraform 구성 레벨에서 처리
resource "aws_instance" "example" {
  # AWS 리소스
}

resource "azurerm_virtual_machine" "example" {
  # Azure 리소스
}
```

**프로바이더 아키텍처:**
```
Terraform Core
    ↓
Provider Plugin (단일 서비스)
    ↓
Service API (AWS/Azure/GCP 등)
```

**멀티클라우드 구현 방식:**
1. 각 클라우드별 프로바이더 설정
2. Terraform이 여러 프로바이더 조정
3. 단일 구성 파일에서 여러 프로바이더 사용

```hcl
# 멀티클라우드 예시
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
    google = {
      source  = "hashicorp/google"
      version = "~> 4.0"
    }
  }
}
```

**핵심 포인트:**
- 각 프로바이더는 **단일 서비스/플랫폼**에 특화됨
- 멀티클라우드는 **Terraform 코어**가 여러 프로바이더를 조율해서 실현
- 프로바이더 자체는 다른 클라우드를 알지 못함