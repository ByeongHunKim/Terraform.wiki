## [Question5](https://secexams.com/exams/HashiCorp/terraform-associate/260050/)


## 답변: False가 맞는 이유

**Provider configuration block은 모든 Terraform configuration에서 필수가 아닙니다.**

### 핵심 개념

Terraform은 명시적으로 구성되지 않은 provider에 대해 자동으로 빈 기본 구성을 가정합니다. 즉, provider block을 생략할 수 있습니다.

### 언제 Provider Block이 필요한가?

Provider에 필수 인자가 있는 경우, Terraform은 해당 provider를 필수 값 없이 생성할 수 없기 때문에 오류를 발생시킵니다.

### 실제 시나리오

**Provider block이 필요 없는 경우:**
```hcl
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

resource "random_id" "example" {
  byte_length = 8
}
```
Random provider는 인증이나 설정이 필요 없으므로 provider block 없이 작동합니다.

**Provider block이 필요한 경우:**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# AWS는 region 등 필수 설정이 있어서 provider block 필요
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}
```

### 결론

Provider block의 내용이 비어있을 경우 생략할 수 있습니다. 따라서 "모든 Terraform configuration에 provider block이 필수"라는 진술은 **False**입니다.

Terraform Associate 003 시험에서는 이러한 세부 사항을 정확히 이해하는 것이 중요합니다. Provider block은 해당 provider가 특정 설정을 요구할 때만 필수입니다.