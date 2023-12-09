1. EC2에 AWS Cli 설치
https://sonit.tistory.com/6

AWS ECR pull image
2. IAM에서 역할을 생성한다.
* AmazonEC2ContainerRegistryFullAccess

3. EC2 머신에서 아래 명령어로 aws 로그인
```
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin {계정ID}.dkr.ecr.ap-northeast-2.amazonaws.com
```

3-1. 계정ID를 알아내는 법
```
aws sts get-caller-identity --query Account --output text
```

4. 리포지토리를 조회해본다
```
aws ecr describe-repositories
```

5. docker pull
```
docker pull {계정ID}.dkr.ecr.ap-northeast-2.amazonaws.com/tiggle-core:latest
```
