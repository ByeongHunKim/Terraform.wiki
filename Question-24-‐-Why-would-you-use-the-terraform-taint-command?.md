이 문제는 `terraform taint` 명령을 사용하는 이유를 묻고 있다.

**정답은 B** - "다음 apply 시 리소스를 삭제하고 재생성하도록 강제하고 싶을 때"다.

## terraform taint 명령의 동작

`terraform taint`는 특정 리소스를 "tainted(오염된)" 상태로 표시함. 이렇게 표시된 리소스는 다음 `terraform apply` 시:
1. **먼저 삭제됨 (destroy)**
2. **그 다음 재생성됨 (recreate)**

## 각 선택지 분석

**A. 리소스를 삭제만 하려고 할 때**
- 틀림. taint는 삭제 후 재생성함
- 삭제만 원하면 `terraform destroy -target` 사용

**B. 리소스를 삭제하고 재생성하려고 할 때** ✓
- 정답. 이것이 taint의 정확한 동작임

**C. 리소스를 무시하려고 할 때**
- 틀림. 무시가 아니라 재생성함
- 무시하려면 lifecycle의 ignore_changes 사용

**D. 모든 인프라를 삭제하려고 할 때**
- 틀림. taint는 특정 리소스에만 적용
- 전체 삭제는 `terraform destroy` 사용

## 사용 예시

```bash
# EC2 인스턴스를 taint로 표시
$ terraform taint aws_instance.web

# 다음 apply 시 해당 인스턴스가 재생성됨
$ terraform apply
# 결과: aws_instance.web will be destroyed
#       aws_instance.web will be created
```

## 언제 사용하나?

1. **리소스가 수동으로 변경되었을 때**
2. **리소스가 정상 작동하지 않을 때**
3. **프로비저너를 다시 실행해야 할 때**
4. **리소스를 깨끗한 상태로 재시작하고 싶을 때**

참고로 Terraform 0.15.2부터는 `terraform apply -replace` 옵션이 추가되어 taint/untaint 대신 사용 가능함:
```bash
terraform apply -replace="aws_instance.web"
```