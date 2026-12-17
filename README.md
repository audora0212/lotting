# Lotting

민간임대주택 회원의 입금과 환불 내역을 관리하는 웹 화면입니다. 최영찬과 이승준이 함께 개발했습니다.

## 입금을 등록하려면

[회원 검색](src/app/inputmoney/page.js)에서 이름이나 관리번호로 회원을 찾으면 [입금 화면](src/app/inputmoney/deposit/%5Bid%5D/page.js)에서 이전에 낸 금액과 차수별 잔액을 함께 볼 수 있습니다.

일반 입금은 미납액이 남은 앞 차수부터 채웁니다. 대출금이나 자납금은 담당자가 화면에서 차수를 직접 선택합니다. 한 번에 여러 차수의 납부금이 들어온 경우는 [백엔드의 배분 예시](https://github.com/audora0212/lotting-be/blob/test/readme.md#한-번에-두-차수의-납부금을-보내면)에 정리했습니다.

## 정산할 때 쓰는 화면

- [대시보드](src/components/Dashboard/InstallmentAmounts.js)에서 차수별 납입액과 미납액, 전체 합계를 확인합니다.
- [입금 내역](src/app/deposit/page.js)과 [연체 목록](src/app/latefees/page.js)은 화면에 정렬한 순서 그대로 엑셀로 내려받을 수 있습니다.
- [파일 관리](src/app/filecontrol/page.js)에서 회원, 입금, 환불 자료를 여러 건씩 올리고 진행률을 확인할 수 있습니다.

## 로컬 실행

Next.js, React, Recoil, Sass를 사용합니다. 회원을 조회하거나 입금을 등록하려면 [Spring Boot API](https://github.com/audora0212/lotting-be)에 연결해야 합니다.

```sh
npm install
npm run dev
```

[실행 스크립트와 의존성](package.json)
