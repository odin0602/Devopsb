# 쿠버네티스 설정과 상태 점검


## ConfigMap, Secret 제작
- 따옴표 빼면 주석이 되거나 숫자로 읽힘

## 자원 제한
- requests: 컨테이너가 필요하다고 요청하는 자원량
- 메모리 limits 초과 시 Out-Of-Memory kill
- CPU limits 초과 시 죽지는 않고 느려짐

## restart가 필요한 이유
- 환경 변수는 프로세스가 시작할 때 정해짐 -> 새로 시작해야 적용됨

## 트러블슈팅 3단 루틴
- 1. $ kubectl get pods: 상태 확인 
- 2. $ kubectl describe pod <pod이름>: 맨 아래 Events 확인 (대부분 정답이 이 곳에)
- 3. $ kubectl logs <pod이름>: 앱 자체의 에러 메시지
     $ kubectl logs <pod이름> --previous: 재시작 전 로그 (CrashLoop일 때 사용)


## 트러블슈팅
- describe, logs를 AI에 주고 원인을 묻는 경우가 흔함 -> AI에게 던져도 됨(?)
- 단 답이 맞는지는 확인할 것. get pods 등으로 다시 확인 필요
- AI에게 던지기 전 Secret 값, 토큰, 비밀번호 지우기. printenv 결과를 그대로 통째로 복붙하지 않기
