이 문제는 Terraform provisioner를 모든 리소스 블록에 추가할 수 있는지 묻고 있음.

**정답: A (True)**

**Provisioner의 특성:**

Provisioner는 거의 모든 리소스 블록에 추가 가능함. 리소스 생성/삭제 시 추가 작업을 수행하는 데 사용됨.

**다양한 리소스에 Provisioner 추가 예시:**

```hcl
# EC2 인스턴스에 provisioner
resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx"
    ]
  }
}

# S3 버킷에도 provisioner 가능
resource "aws_s3_bucket" "example" {
  bucket = "my-bucket"
  
  provisioner "local-exec" {
    command = "echo Bucket ${self.id} created"
  }
}

# RDS 인스턴스에 provisioner
resource "aws_db_instance" "example" {
  allocated_storage = 20
  engine           = "mysql"
  
  provisioner "local-exec" {
    command = "echo DB endpoint: ${self.endpoint}"
  }
}

# null_resource로 독립적인 provisioner
resource "null_resource" "example" {
  provisioner "local-exec" {
    command = "echo 'Running standalone provisioner'"
  }
}
```

**Provisioner 타입들:**
- `local-exec`: 로컬 머신에서 명령 실행
- `remote-exec`: 원격 리소스에서 명령 실행
- `file`: 파일 복사

**Provisioner 실행 시점:**
```hcl
resource "aws_instance" "example" {
  # 생성 시 실행 (기본값)
  provisioner "local-exec" {
    command = "echo 'Creating instance'"
  }
  
  # 삭제 시 실행
  provisioner "local-exec" {
    when    = destroy
    command = "echo 'Destroying instance'"
  }
}
```

**주의사항:**
- HashiCorp는 provisioner 사용을 권장하지 않음 (last resort)
- 대안: user_data, cloud-init, Packer, Ansible 등
- Provisioner 실패 시 리소스가 tainted 상태가 됨

**Provisioner를 사용할 수 없는 경우:**
- Data source 블록 (읽기 전용이므로)
- Provider 블록
- Variable, Output 블록

하지만 **리소스 블록**이라면 타입에 관계없이 provisioner 추가 가능함. 심지어 실제 인프라를 생성하지 않는 `null_resource`에도 사용 가능함.