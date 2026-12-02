# week13

13주차 Argo CD 기반 GitOps 자동 배포 및 리소스 모니터링 실습 기록.

## Argo CD 설치 및 Application 연동
클러스터에 Argo CD를 설치하고 저장소의 경로를 default 네임스페이스와 연결함. 자동 동기화 옵션을 활성화하여 Synced 및 Healthy 상태를 확인함.

## GitOps 자동 배포 확인
deployment.yaml의 이미지 태그를 GitHub Actions가 푸시한 7자리 커밋 해시로 변경하고 PR 머지함. 로컬에서 kubectl apply를 실행하지 않았는데도 Argo CD가 변경 사항을 감지해 클러스터에 자동 반영함.


## Self-Heal 자가 복구 확인
kubectl scale deployment guestbook --replicas=5로 수동 변경하자 Argo CD가 차이를 감지하고 즉시 파드 개수를 2개로 되돌림.


## 4. 리소스 모니터링 확인
Minikube의 metrics-server 애드온을 활성화하고 kubectl top nodes, kubectl top pods로 각 파드의 CPU 및 메모리 사용량을 확인함.


