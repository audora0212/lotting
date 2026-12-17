# Lotting · 관리 화면

민간임대주택 담당자가 회원별로 입금 내역을 등록하고 차수별 납입액과 미납액을 확인하는 웹 서비스입니다.

[Spring Boot 백엔드](https://github.com/audora0212/lotting-be) · [입금 배분 예시](https://github.com/audora0212/lotting-be/blob/test/readme.md#한-번에-두-차수의-납부금을-보내면)

## 입금 등록

[회원 검색](src/app/inputmoney/page.js)에서 이름이나 관리번호로 회원을 찾습니다. [입금 화면](src/app/inputmoney/deposit/%5Bid%5D/page.js)에서는 기존 입금 내역과 차수별 잔액을 함께 보고, 대출·자납 건은 입금액을 배분할 차수를 지정합니다.

## 정산과 내역 관리

| 화면 | 할 수 있는 일 |
| --- | --- |
| [대시보드](src/components/Dashboard/InstallmentAmounts.js) | 차수별 납입액·미납액과 전체 합계 확인 |
| [입금 내역](src/app/deposit/page.js) · [연체 목록](src/app/latefees/page.js) | 화면에서 정렬한 순서대로 엑셀 파일 내려받기 |
| [파일 관리](src/app/filecontrol/page.js) | 회원·입금·환불 파일을 일괄 등록하고 진행률 확인 |

## 개발 환경

Next.js · React · Recoil · Sass

[개발 서버](package.json)를 실행하려면 의존성을 설치한 뒤 아래 명령을 사용합니다. 회원 조회와 입금 등록에는 백엔드 API 연결이 필요합니다.

```sh
npm install
npm run dev
```

함께 개발한 사람 &nbsp; 최영찬 · 이승준
