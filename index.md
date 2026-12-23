---
title: taphold 개인정보처리방침
---

# taphold 개인정보처리방침

시행일: 2026년 12월 23일

taphold(탭홀드, 이하 "앱")는 교통카드·학생증 같은 NFC 카드로 휴대폰 앱을 잠그는 안드로이드 앱입니다. 앱은 계정이 없고, 서버가 없으며, 어떤 정보도 개발자나 제3자에게 보내지 않습니다. 모든 정보는 사용자의 휴대폰 안에만 저장됩니다.

## 1. 수집하거나 처리하는 정보

| 정보 | 쓰는 곳 | 저장 위치 |
|---|---|---|
| NFC 카드 식별값 | 잠글 때 댄 카드와 풀 때 댄 카드가 같은지 확인 | 휴대폰 안. 원래 값이 아니라 되돌릴 수 없게 바꾼 해시값과, 어떤 카드인지 알아보기 위한 마지막 4자리만 저장 |
| 잠글 앱 목록, 모드 이름, 예약 시간 | 잠금 기능 | 휴대폰 안 |
| 잠금 기록 (시작·끝 시간, 끝난 방식) | 기록·통계 화면 | 휴대폰 안 |
| 앱 사용 기록 (사용자가 허용한 경우에만) | 하루 평균 사용 시간을 보여 주고 많이 쓰는 앱을 위에 정렬. "접근성 없이 쓰기"를 고른 경우 잠금 중에 지금 열린 앱을 확인 | 휴대폰 안에서 읽기만 하고 따로 저장하거나 보내지 않음 |

- 신용·체크카드의 카드 번호, 이름, 유효기간 같은 결제 정보는 읽지 않습니다.
- 이름, 이메일, 전화번호, 위치, 연락처, 사진은 수집하지 않습니다.
- 광고 ID를 쓰지 않으며, 광고나 분석 도구(SDK)가 들어 있지 않습니다.

## 2. 접근성 서비스(AccessibilityService) 사용

앱은 사용자가 고른 앱이 잠금 중에 열리는 순간을 알아채고 그 위에 잠금 화면을 띄우기 위해 안드로이드 접근성 서비스를 사용합니다.

- 확인하는 것: 지금 앞에 열린 앱의 이름(패키지 이름)뿐입니다.
- 확인하지 않는 것: 화면 내용, 입력한 글자, 메시지, 비밀번호.
- 이 정보는 휴대폰 안에서 잠금 여부를 정하는 데만 쓰이고, 저장하거나 보내지 않습니다.
- 사용자는 설정 > 접근성에서 언제든 이 기능을 끌 수 있습니다. 끄면 앱 잠금이 멈춥니다.

앱은 접근성 기능을 켜기 전에 이 내용을 화면으로 먼저 안내하고 동의를 받습니다.

## 3. 사용 정보 접근(PACKAGE_USAGE_STATS)

사용자가 허용한 경우에만 쓰며, 휴대폰 안에서 읽기만 합니다.

- 사용 시간 요약: 지난 7일간 앱별 사용 시간을 요약해 보여 줍니다.
- 접근성 없이 쓰기: 사용자가 이 방식을 고르면, 잠금 중에만 지금 앞에 열린 앱의 이름을 확인합니다.

접근성 방식을 쓰면 이 권한을 허용하지 않아도 모든 잠금 기능을 쓸 수 있습니다. 설정 > 사용 정보 접근에서 언제든 끌 수 있습니다.

### 접근성 없이 쓰기

접근성 서비스를 켜고 싶지 않은 사용자를 위한 방식입니다. 사용 정보 접근과 함께 아래 권한을 씁니다.

- 다른 앱 위에 표시(SYSTEM_ALERT_WINDOW): 막아 둔 앱 위에 잠금 화면을 띄웁니다. 다른 앱의 화면을 읽지 않습니다.
- 포그라운드 서비스와 알림: 잠금 중에만 동작하고, 언제 풀리는지 알림으로 보여 줍니다. 잠금이 끝나면 함께 꺼집니다.
- 부팅 완료 확인: 휴대폰을 다시 켜도 진행 중이던 잠금이 이어지게 합니다.

## 4. 제3자 제공 및 국외 이전

어떤 정보도 제3자에게 제공하거나 국외로 보내지 않습니다. 앱은 인터넷 권한을 사용하지 않습니다.

## 5. 보관 및 삭제

정보는 앱이 휴대폰에 설치되어 있는 동안 휴대폰 안에만 보관됩니다. 앱을 지우거나 설정 > 애플리케이션 > taphold > 저장공간 > 데이터 삭제를 하면 모든 정보가 즉시 사라집니다. 앱은 백업 기능으로 정보를 다른 곳에 옮기지 않습니다.

## 6. 아동의 개인정보

앱은 만 13세 미만 아동을 대상으로 하지 않으며, 누구의 개인정보도 수집하지 않습니다.

## 7. 문의

개인정보처리방침에 대한 문의는 아래로 연락해 주세요.

- 이메일: eumetra.official@gmail.com

## 8. 변경 사항

이 방침이 바뀌면 이 페이지에 시행일과 함께 알립니다.

---

# taphold Privacy Policy (English summary)

taphold locks apps on your phone with an NFC card you already own. It has no account and no server, does not use the internet, and sends nothing to the developer or anyone else. A one-way hash of the card's ID, your lock settings and your lock history stay on your phone only. The accessibility service reads only the name of the app in front, to show the lock screen; it never reads screen content or what you type. If you choose to use the app without accessibility, it reads the name of the app in front through usage access and draws the lock screen over it, only during a lock. Usage access also shows your own screen time. It is read on the phone and is not stored or sent. Payment card numbers are never read. Contact: eumetra.official@gmail.com
