이 문제는 Terraform 0.13 이상에서 프로바이더를 참조하는 방식에 대해 묻고 있음.

**정답: B (False)**

**이유를 자세히 설명하면:**

**Terraform 0.13 이상에서의 프로바이더 참조:**

1. **required_providers 블록 내부:**
   - 로컬 이름으로 참조함
   ```hcl
   terraform {
     required_providers {
       aws = {  # "aws"는 로컬 이름
         source  = "hashicorp/aws"
         version = "~> 4.0"
       }
     }
   }
   ```

2. **required_providers 블록 외부:**
   - 전체 소스 주소로 참조해야 하는 경우가 있음
   - 특히 서로 다른 네임스페이스의 동일한 이름 프로바이더를 구분할 때

**예시로 설명:**

```hcl
# required_providers 블록
terraform {
  required_providers {
    # 로컬 이름 지정
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
    # 커스텀 프로바이더도 로컬 이름 사용
    mycloud = {
      source  = "mycorp/mycloud"
      version = "~> 1.0"
    }
  }
}

# provider 설정에서는 로컬 이름 사용
provider "aws" {
  region = "us-west-2"
}

provider "mycloud" {
  api_key = var.api_key
}

# resource에서도 로컬 이름 사용
resource "aws_instance" "example" {
  # ...
}
```

**핵심 포인트:**
- required_providers 블록 **내부**에서만 source 지정
- required_providers 블록 **외부**에서는 로컬 이름 사용
- 프로바이더 alias 사용 시에도 로컬 이름 기반

```hcl
# alias 사용 예시
provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_instance" "example" {
  provider = aws.west  # 로컬 이름.alias
  # ...
}
```

**버전별 차이:**
- Terraform 0.12 이하: 암시적 프로바이더 이름
- Terraform 0.13 이상: 명시적 소스 주소 필요, 하지만 사용 시에는 로컬 이름

따라서 "always refer to providers by their local names"라는 설명은 부정확함. required_providers 블록 외부에서는 대부분 로컬 이름을 사용하지만, "always"는 틀림.