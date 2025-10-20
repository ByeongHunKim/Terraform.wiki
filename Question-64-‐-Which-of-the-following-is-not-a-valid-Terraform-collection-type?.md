이 문제는 Terraform의 유효한 컬렉션 타입이 아닌 것을 찾는 문제임.

**정답: C (tree)**

**Terraform의 컬렉션 타입들:**

**A. list** ✓ - 유효한 타입
```hcl
variable "availability_zones" {
  type = list(string)
  default = ["us-west-2a", "us-west-2b", "us-west-2c"]
}

# 인덱스로 접근
output "first_zone" {
  value = var.availability_zones[0]
}
```

**B. map** ✓ - 유효한 타입
```hcl
variable "instance_types" {
  type = map(string)
  default = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}

# 키로 접근
output "prod_instance" {
  value = var.instance_types["prod"]
}
```

**C. tree** ✗ - 존재하지 않는 타입
- Terraform에는 tree라는 컬렉션 타입이 없음
- 중첩된 구조는 map이나 object로 표현함

**D. set** ✓ - 유효한 타입
```hcl
variable "security_groups" {
  type = set(string)
  default = ["sg-123", "sg-456", "sg-789"]
}

# for 표현식으로 순회
output "all_groups" {
  value = [for sg in var.security_groups : sg]
}
```

**Terraform의 모든 타입 체계:**

1. **Primitive Types:**
   - string
   - number
   - bool

2. **Collection Types:**
   - list(type)
   - map(type)
   - set(type)

3. **Structural Types:**
   - object({...})
   - tuple([...])

**컬렉션 타입 비교:**
```hcl
# List - 순서 있음, 중복 허용
variable "list_example" {
  type    = list(string)
  default = ["a", "b", "b", "c"]
}

# Set - 순서 없음, 중복 제거
variable "set_example" {
  type    = set(string)
  default = ["a", "b", "b", "c"]  # 실제로는 ["a", "b", "c"]
}

# Map - 키-값 쌍
variable "map_example" {
  type = map(number)
  default = {
    small  = 1
    medium = 2
    large  = 3
  }
}
```

**복잡한 중첩 구조 (tree 대신 사용):**
```hcl
variable "complex_structure" {
  type = map(object({
    name     = string
    children = list(string)
  }))
  default = {
    parent1 = {
      name     = "root"
      children = ["child1", "child2"]
    }
  }
}
```

따라서 tree는 Terraform의 유효한 컬렉션 타입이 아님.