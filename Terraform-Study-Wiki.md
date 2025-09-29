# References

## [Terraform 프로젝트 구조화하기: 모듈, 워크스페이스 & 모범 사례](https://www.cloudbro.ai/t/terraform/1959?u=jerry)

## [Terraform ignore](https://heumsi.github.io/hands-on-terraform-with-gcp/03-operation/01-git-based/01-add-gitignore/)

## Goals
 
- terraform 으로 vpn 구축해보기
   - aws vpn service를 구축해서 priv sbn에 있는 인스턴스에 접근하기
- terraform cloud 구성
   - aws credential 사용 없이 OIDC 구성하여 state 관리할 수 있는 방안 도출하기
   - terraform state 관리 best practice
      - terraform cloud || s3 backend + dynamodb 
- ecs 환경 구성
   - ci/cd pipeline 에서 장기자격증명(accesskey) 사용을 하지 않고 ecr, ecs task update 등 role 수행하도록 구성
   - sts 기반 trust relationship 구성 여부

---

## Terraform Associate 003
