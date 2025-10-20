<html><head></head><body><p>이 문제는 동일한 Terraform 구성을 개발/운영 환경에서 각각 다른 state 파일로 재사용하는 방법을 묻고 있음.</p>
<p><strong>정답: B (terraform workspace)</strong></p>
<p><strong>각 옵션 분석:</strong></p>
<p><strong>A. terraform import</strong></p>
<ul>
<li>기존 인프라를 Terraform state로 가져오는 명령</li>
<li>환경 분리와는 관련 없음</li>
</ul>
<p><strong>B. terraform workspace</strong> ✓</p>
<ul>
<li>동일한 구성으로 여러 환경 관리</li>
<li>각 workspace별로 독립적인 state 파일 유지</li>
<li>개발/운영 환경 분리에 적합</li>
</ul>
<p><strong>C. terraform state</strong></p>
<ul>
<li>State 파일을 조작하는 명령</li>
<li>환경 분리 기능은 없음</li>
</ul>
<p><strong>D. terraform init</strong></p>
<ul>
<li>작업 디렉토리 초기화</li>
<li>Backend 설정은 하지만 환경 분리 기능은 없음</li>
</ul>
<p><strong>Workspace 사용 예시:</strong></p>
<pre><code class="language-bash"># 개발 환경 workspace 생성 및 전환
terraform workspace new development
terraform apply  # development.tfstate 생성

# 운영 환경 workspace 생성 및 전환
terraform workspace new production
terraform apply  # production.tfstate 생성

# Workspace 목록 확인
terraform workspace list
# default
# * development
#   production

# Workspace 전환
terraform workspace select production
</code></pre>
<p><strong>구성 파일에서 workspace 활용:</strong></p>
<pre><code class="language-hcl"># 현재 workspace에 따라 다른 값 사용
locals {
  environment = terraform.workspace
  
  instance_type = {
    development = "t3.micro"
    production  = "t3.large"
  }
}

resource "aws_instance" "example" {
  instance_type = local.instance_type[terraform.workspace]
  
  tags = {
    Environment = terraform.workspace
  }
}
</code></pre>
<p><strong>State 파일 구조:</strong></p>
<pre><code>.
├── terraform.tfstate         # default workspace
├── terraform.tfstate.d/
│   ├── development/
│   │   └── terraform.tfstate  # development state
│   └── production/
│       └── terraform.tfstate  # production state
</code></pre>
<p><strong>Workspace vs 다른 방법들 비교:</strong></p>

방법 | 장점 | 단점
-- | -- | --
Workspace | 간단, 동일 코드 재사용 | 모든 환경이 같은 backend 사용
별도 디렉토리 | 완전 격리, 환경별 커스터마이징 | 코드 중복
Backend 설정 | 환경별 다른 backend 가능 | 설정 복잡


<p>따라서 같은 구성을 다른 state 파일로 재사용하려면 workspace가 가장 적합함.</p></body></html>