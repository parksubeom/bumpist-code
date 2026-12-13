# ADR-008. 패키지 배포

- 상태: 제안
- 날짜: 2026-10-31 (2026-12-13 인증 방식 추가)
- 범위: Bumpist Suite 전체

## 결정

npm 공개 + provenance, Changesets. npm 로그인은 trusted publishing(GitHub Actions OIDC)으로 하고 저장소에 토큰을 두지 않는다. npm에 아직 없는 패키지의 첫 배포만 2단계 인증을 건너뛰는 1회용 토큰을 쓰고, 배포 뒤 trusted publisher를 등록하고 토큰을 지운다.

## 이유

누구나 인증 없이 설치. 토큰은 유출되면 배포 권한이 그대로 넘어가고 만료되면 배포가 멈춘다. trusted publishing은 실행마다 짧게 쓰는 신원 증명이라 둘 다 없고, provenance도 자동으로 붙는다.

## 고려한 대안

GitHub Packages: 설치에 인증이 필요. 2단계 인증을 건너뛰는 granular 토큰: 0.1.0까지 썼으나 위의 이유로 첫 배포에만 남김.
