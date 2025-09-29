# [Question 7](https://secexams.com/exams/HashiCorp/terraform-associate/260052/)

## 정답: **A. remote-exec**

## 설명

질문은 "**Terraform이 생성한 리소스에서(on the resource)** 프로세스를 실행하는 provisioner"를 묻고 있음

remote-exec provisioner는 리소스가 생성된 후 원격 리소스에서 스크립트를 실행합니다. 즉, Terraform이 만든 실제 리소스(예: EC2 인스턴스) **위에서** 명령어나 스크립트를 실행하는 것

### 각 선택지 설명:

**A. remote-exec** ✅ 
- 원격 리소스가 생성된 후 그 리소스에서 스크립트를 실행
- SSH나 WinRM 연결이 필요
- 예: 생성된 서버에 소프트웨어 설치, 설정 적용 등

**B. null-exec** ❌
- 존재하지 않는 provisioner입니다
- `null_resource`와 혼동하기 쉬운 오답

**C. local-exec** ❌
- Terraform을 실행하는 로컬 머신에서 실행
- 리소스 **위에서**가 아니라 **Terraform을 실행하는 컴퓨터**에서 실행

**D. file** ❌
- 로컬 머신에서 새로 생성된 리소스로 파일이나 디렉토리를 복사
- 프로세스 실행이 아닌 파일 전송용

### 핵심 포인트

문제의 핵심은 "**on the resource created by Terraform**"입니다. 이는 생성된 원격 리소스 자체에서 실행되는 것을 의미하므로 **remote-exec**이 정답

## remote-exec로 할 수 있는 작업들

remote-exec provisioner는 생성된 원격 리소스에서 단일 명령어나 여러 명령어를 실행할 수 있습니다.

### 1. 웹 서버 설치 (Nginx 예시)

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  key_name      = "my-key"

  # SSH 연결 설정
  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("~/.ssh/my-key.pem")
    host        = self.public_ip
  }

  # 웹 서버 설치 및 시작
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
      "sudo systemctl start nginx",
      "sudo systemctl enable nginx"
    ]
  }
}
```

**실행 결과**: EC2 인스턴스가 생성되고, 그 안에 Nginx가 자동으로 설치되어 실행됩니다.

### 2. 시스템 정보 수집

```hcl
resource "aws_instance" "monitor" {
  ami           = "ami-1234567890"
  instance_type = "t2.micro"

  connection {
    type        = "ssh"
    user        = "ec2-user"
    private_key = file("./private-key.pem")
    host        = self.public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "ifconfig > /tmp/network-info.txt",
      "df -h > /tmp/disk-info.txt",
      "echo 'System initialized' > /tmp/status.txt"
    ]
  }
}
```

**실행 결과**: 서버 내부에서 네트워크와 디스크 정보를 파일로 저장합니다.

### 3. 외부 스크립트 실행

```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-abc123"
  instance_type = "t2.micro"

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("./key.pem")
    host        = self.public_ip
  }

  # 로컬에 있는 setup.sh 스크립트를 서버에 업로드하고 실행
  provisioner "remote-exec" {
    script = "./setup.sh"
  }
}
```

**setup.sh 예시**:
```bash
#!/bin/bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl start docker
sudo docker pull nginx
```

**실행 결과**: 로컬의 setup.sh가 서버로 전송되고, 서버에서 Docker가 설치됩니다.

### 4. 실제 활용 시나리오

configuration management 도구 실행이나 클러스터 부트스트랩 등에 사용됩니다.

```hcl
resource "aws_instance" "k8s_node" {
  ami           = "ami-ubuntu"
  instance_type = "t3.medium"

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("./k8s-key.pem")
    host        = self.public_ip
  }

  # Kubernetes 노드 초기화
  provisioner "remote-exec" {
    inline = [
      "curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -",
      "sudo apt-get update",
      "sudo apt-get install -y kubelet kubeadm kubectl",
      "sudo kubeadm join ${var.master_ip}:6443 --token ${var.join_token}"
    ]
  }
}
```

## 핵심 포인트

remote-exec의 주요 사용 사례:
- **소프트웨어 설치**: 패키지 매니저로 앱 설치
- **서비스 시작**: systemctl, service 명령으로 서비스 실행
- **설정 파일 수정**: sed, echo로 설정 변경
- **클러스터 조인**: 새 노드를 기존 클러스터에 추가
- **초기화 스크립트 실행**: 사용자 정의 설정 스크립트

**중요**: HashiCorp는 provisioner를 "last resort(최후의 수단)"로 사용하라고 권장합니다. 가능하면 cloud-init이나 user_data를 사용하는 것이 더 좋습니다.