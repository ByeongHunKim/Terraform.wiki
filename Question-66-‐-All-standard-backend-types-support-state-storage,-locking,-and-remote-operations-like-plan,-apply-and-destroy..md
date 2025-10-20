<html><head></head><body><p>이 문제는 모든 표준 백엔드 타입이 state 저장, locking, 원격 작업을 지원하는지 묻고 있음.</p>
<p><strong>정답: B (False)</strong></p>
<p><strong>백엔드별 기능 지원 현황:</strong></p>

Backend | State Storage | State Locking | Remote Operations
-- | -- | -- | --
local | ✅ | ❌ | ❌
s3 | ✅ | ✅ (DynamoDB 필요) | ❌
azurerm | ✅ | ✅ | ❌
gcs | ✅ | ❌ | ❌
consul | ✅ | ✅ | ❌
etcd | ✅ | ✅ | ❌
http | ✅ | ✅ (선택적) | ❌
remote (Terraform Cloud) | ✅ | ✅ | ✅


<p><strong>각 기능 설명:</strong></p>
<p><strong>1. State Storage (모든 백엔드 지원):</strong></p>
<ul>
<li>모든 백엔드의 기본 기능</li>
<li>State 파일을 저장하고 관리</li>
</ul>
<p><strong>2. State Locking (일부만 지원):</strong></p>
<pre><code class="language-hcl"># S3 - DynamoDB 테이블 필요
terraform {
  backend "s3" {
    bucket         = "mybucket"
    key            = "path/to/my/key"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"  # Locking 활성화
  }
}

# GCS - Locking 미지원
terraform {
  backend "gcs" {
    bucket = "tf-state-prod"
    prefix = "terraform/state"
    # Locking 옵션 없음
  }
}
</code></pre>
<p><strong>3. Remote Operations (극소수만 지원):</strong></p>
<ul>
<li>Terraform Cloud/Enterprise만 지원</li>
<li>plan, apply가 원격 서버에서 실행됨</li>
</ul>
<pre><code class="language-hcl"># Remote operations 지원
terraform {
  backend "remote" {
    organization = "my-org"
    workspaces {
      name = "my-workspace"
    }
  }
}
</code></pre>
<p><strong>Standard vs Enhanced Backends:</strong></p>
<p><strong>Standard Backends:</strong></p>
<ul>
<li>State 저장만 지원</li>
<li>대부분 locking 미지원 또는 부분 지원</li>
<li>Remote operations 미지원</li>
<li>예: local, s3, azurerm, gcs</li>
</ul>
<p><strong>Enhanced Backends:</strong></p>
<ul>
<li>모든 기능 지원</li>
<li>Remote operations 가능</li>
<li>예: remote (Terraform Cloud)</li>
</ul>
<p><strong>실무 예시:</strong></p>
<pre><code class="language-bash"># Local backend - locking 없음
terraform apply
# 다른 사용자가 동시에 apply 가능 (위험!)

# S3 with DynamoDB - locking 있음
terraform apply
# Lock acquired
# 다른 사용자는 대기해야 함

# Terraform Cloud - remote operations
terraform apply
# 실행이 클라우드에서 진행됨
</code></pre>
<p>따라서 모든 표준 백엔드가 세 가지 기능을 모두 지원한다는 설명은 틀림.</p></body></html>