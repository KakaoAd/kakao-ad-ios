# **KakaoAd SDK**

> 이 [가이드](https://kakaoad.github.io/kakao-ad-ios/documentation/kakaoadsdk/)는 iOS Application 에 이벤트 수집을 위한 가이드를 제공하고 있습니다.

## 이벤트 전송 도메인 변경 — 2026년 12월 31일 기존 도메인 지원 종료
- 이벤트 전송 서버 도메인이 변경되었습니다.
- 기존 도메인은 2026년 12월 31일까지 지원되며, 이후에는 이벤트가 정상적으로 수집되지 않을 수 있습니다.
- 이벤트 유실을 막으려면 기한 전에 **0.9.0 이상 버전으로 반드시 업데이트**해 주세요.

## Xcode 15, First Party API 사용 사유 명시
- AdFit SDK 0.7.6 버전부터 Swift 5.9(xcode 15)를 지원하며, xcode 15를 이용하시길 바랍니다.
- AdFit SDK 0.7.6 버전부터 First Party API 사용 사유가 명시되었습니다. 
    - AdFit SDK 0.7.7 버전에 privacyInfo 항목이 수정되었습니다.
- 자세한 내용은 [애플 공식 문서](https://developer.apple.com/kr/news/?id=z6fu1dcu&mibextid=S66gvF) 를 참고 부탁드립니다.

## 최소 지원 iOS 배포 타깃 상향 안내 (iOS 15.0)
- 애플의 빌드 정책(최신 Xcode의 최소 배포 타깃 요구)으로 인하여, 앞으로 배포되는 SDK 버전부터는 부득이하게 최소 지원 iOS 배포 타깃을 iOS 15.0 으로 상향합니다.
- 이미 배포된 버전의 최소 지원 iOS(11.0)에는 영향이 없습니다.
- 자세한 내용은 애플 공식 [SDK and system requirements](https://developer.apple.com/xcode/system-requirements/) 문서를 참고 부탁드립니다. (Xcode 27 기준 Deployment Targets: iOS 15–27)

## KakaoSDK 0.7.1 버전부터 최소지원 iOS 버전이 11.0으로 상향되었습니다.  

## 소개
 - iOS 어플리케이션에서 다음과 같은 이벤트를 수집하고 전송하고 있습니다. 수집된 데이터를 이용하여 다양한 목적으로 활용할 수 있습니다. 
  - 앱 설치 / 앱 실행 / 회원가입 
  - 장바구니 보기 / 콘텐츠/상품 보기 / 검색 
  - 구매 / 앱 내 구매
  - 잠재고객 / 서비스신청
  - 장바구니 추가 / 관심상품 추가 (0.6.0 버전에서 추가)
  - 목표달성 / 튜토리얼 / 사전준비 / 로그인 (0.7.5 버전에서 추가)
 - 위의 이벤트 중 앱 설치/ 앱 실행/ 앱 내 구매 이벤트는 별 다른 구현 없이 자동으로 수집 됩니다. 


## API Doc

 - [https://kakaoad.github.io/kakao-ad-ios/documentation/kakaoadsdk/](https://kakaoad.github.io/kakao-ad-ios/documentation/kakaoadsdk/)
    위 사이트에서 확인 할 수 있습니다. 

## 지원환경 
* [최신 버전의 Xcode](https://developer.apple.com/xcode/)
* iOS Deployment Target: iOS 15.0 이상
* SPM 지원 (https://github.com/KakaoAd/KakaoAdPackage.git)

## License

Copyright 2026 © Kakao Corp. All Rights Reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

* http://www.apache.org/licenses/LICENSE-2.0
* [라이센스 고지문](https://t1.kakaocdn.net/osa/notice/890/1xTUomD0qb/NOTICE.md)

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
