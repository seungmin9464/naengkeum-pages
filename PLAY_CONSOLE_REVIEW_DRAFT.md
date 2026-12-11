# Google Play 출시 설문 작성안 (검토 중)
 
## 로그인 세부정보
- 제한된 기능 있음: 예.
- 전용 일반 회원 이메일/비밀번호 계정 사용. 이메일 인증을 완료해야 AI 기능 이용 가능.
- 계정 생성은 심사자가 아닌 운영자가 먼저 수행.
- 영문 안내: Sign in using the provided dedicated reviewer email and password. The email is already verified. The app is in Korean. Use the bottom navigation to access Home, My Fridge, Recipes and My Page. Add ingredients to My Fridge and request recipe recommendations. Do not use a personal Google account.
- 위 안내는 실제 검증된 계정에만 적용. 계정 ID와 비밀번호는 저장소에 기록하지 않음.

## 타겟층
- 사용자 승인: 18세 이상만.
- Google Gemini API 2026-03-23 약관상 미성년자가 이용할 가능성이 있는 클라이언트에 서비스 사용 금지. 앱 자체의 연령 확인 구현 여부는 추가 검토 필요. 콘텐츠 등급과 대상 연령은 별개.
- Play Console 타겟층 설문은 로그인 세부정보 완료 이후 진행.

## 데이터 보안
| 항목 | 잠정 응답 | 목적/유의사항 |
|---|---|---|
| 필수 데이터 수집 | 예 | Firebase/AI 서버 전송 |
| 전송 중 암호화 | 예 (HTTPS 통신 확인, 실제 릴리스 네트워크 검증 필요) | 통신 보호 |
| 가입 방식 | 이메일/비밀번호, OAuth | Firebase Authentication |
| 개인 정보: 이메일·UID·별명 | 수집 | 회원 및 앱 기능 |
| 건강 정보: 알레르기·식사 기록 | 수집 | 맞춤 추천, 사용자 선택/실제 저장 범위 검증 |
| 사진 | 수집(선택 기능) | 사용자가 요청한 경우 AI 전송, 임시 처리 여부는 제공자 조건 확인 |
| 기타 사용자 생성 콘텐츠 | 수집 | 냉장고, 레시피, 기피 재료, 기록 |
| 앱 활동 및 기기 식별자 | 확인 필요 | 이용량/앱 무결성 SDK 실제 처리 범위 점검 |
| 위치·연락처·결제정보 | 구현 확인되지 않음 | 실제 릴리스 SDK/권한 검증 후 최종 답변 |
| 공유 여부 | 보류 | Firebase 및 Gemini 제공자 계약/실제 API 등급 확인 |
| 데이터 삭제 | 앱 내 기능 구현, 외부 이메일 요청 승인 | 정책 페이지 공개 URL 및 본인 확인 테스트 필요 |

실제 API 호출이 무료 서비스라면 개인정보/민감정보 전송을 허용하지 않는 Gemini 약관과 충돌할 수 있음. Firebase Blaze는 확인되었으나 Gemini API 키 소속 프로젝트 및 실제 과금/데이터 처리 조건은 별도 검증 필요. 데이터 수집 고지·동의 및 보관기간과 함께 확인한 후 제출.
