# 아자!! Android 앱 프로젝트

체중·마운자로 투여 기록, 체중/BMI 통계, 반감기 기반 약물 잔존율 추정 앱.

GitHub Actions가 main 브랜치 push 시 debug APK를 자동 빌드하고 `azaja-debug-apk` artifact로 올립니다. Android 앱 실행 파일은 Actions 실행 결과에서 다운로드할 수 있습니다.

약물 잔존율은 반감기 약 5일을 적용한 단순 수학적 추정치이며 실제 혈중 농도 측정값이나 개인별 약효 예측이 아닙니다.