# 쿠버네티스 배포와 서비스



## `kubectl scale deployment guestbook --replicas=5` 실행 -> 파드 5개로 늘어남


## 서비스 로드밸런싱 확인: 한 pod만 응답하는 게 아니라 여러 pod로 알아서 분산됨

## kubectl delete pod 실행 시 스스로 원래대로 돌아옴

## 막혔던 점: unauthenticated: User cannot be authenticated with the token provided 에러 -> gh auth login -s write:packages로 다시 로그인
