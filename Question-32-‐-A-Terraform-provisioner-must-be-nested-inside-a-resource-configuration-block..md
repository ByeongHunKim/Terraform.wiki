이 문제는 Terraform provisioner의 위치에 대한 문제다.

**문제:** "Terraform provisioner는 반드시 resource 구성 블록 내부에 중첩되어야 한다."

**정답: A (True)**

Terraform 공식 문서에 따르면, provisioner는 항상 특정 리소스와 연결되어야 하며, 반드시 resource 블록 내부에 정의되어야 한다.

예시 코드로 보면 이렇게 작성됨:

```hcl
resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  
  # provisioner는 resource 블록 내부에 위치함
  provisioner "local-exec" {
    command = "echo 'Instance created!'"
  }
  
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx"
    ]
  }
}
```

provisioner는 독립적으로 존재할 수 없고, 항상 resource 블록 안에서만 정의될 수 있다. 이는 provisioner가 해당 리소스의 생성, 수정, 삭제 시점에 실행되기 때문이다.

또한 provisioner는 다음과 같은 특징을 가짐:
- resource 생성 시 기본적으로 실행됨 (creation-time provisioner)
- `when = destroy`를 사용하면 리소스 삭제 시 실행 가능
- 여러 개의 provisioner를 한 resource에 정의할 수 있음
- 정의된 순서대로 실행됨