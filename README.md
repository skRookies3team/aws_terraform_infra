# aws_terraform_infra

Terraform을 사용해 AWS EKS 기반 Kubernetes 인프라를 관리하는 Repository입니다.

EKS 클러스터 운영에 필요한 네트워크, 보안, IAM,  
노드 그룹 구성을 Terraform으로 정의합니다.


## Repository 역할

- AWS EKS 클러스터 및 Node Group 구성
- VPC, Public / Private Subnet, NAT Gateway 구성
- EKS 운영을 위한 IAM Role 및 Security Group 설정
- RDS 연동을 고려한 네트워크 및 보안 구성


## 주요 구성 리소스

- VPC (Public / Private Subnet 분리)
- Internet Gateway / NAT Gateway
- EKS Cluster
- Managed Node Group (Private Subnet)
- IAM Role / Policy
- Security Group
- S3 VPC Endpoint

---

## Terraform 파일 구성

- `main.tf` : 인프라 리소스 정의
- `variables.tf` : 입력 변수 정의
- `outputs.tf` : 출력 값 정의

