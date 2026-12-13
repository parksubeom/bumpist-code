# ADR-008. 패키지 배포

- 상태: 제안
- 날짜: 2026-10-31 (2026-12-13 인증 방식 추가)
- 범위: Bumpist Suite 전체

## 결정

npm 공개 + provenance, Changesets. npm 로그인은 trusted publishing(GitHub Actions OIDC)으로 하고 저장소에 토큰을 두지 않는다. npm에 아직 없는 패키지는 trusted publisher를 등록할 수 없어서, 첫 버전은 메인테이너가 2단계 인증으로 직접 올리거나 2단계 인증을 건너뛰는 1회용 토큰으로 올린다(npm은 2027년 1월에 이 토큰의 바로 배포를 막을 예정). trusted publisher는 그 패키지의 다음 배포 직전에 등록한다(등록 후 2일 안에 배포하지 않으면 만료).

## 이유

누구나 인증 없이 설치. 토큰은 유출되면 배포 권한이 그대로 넘어가고 만료되면 배포가 멈춘다. trusted publishing은 실행마다 짧게 쓰는 신원 증명이라 둘 다 없고, provenance도 자동으로 붙는다.

## 고려한 대안

GitHub Packages: 설치에 인증이 필요. 2단계 인증을 건너뛰는 granular 토큰: 0.1.0까지 썼으나 위의 이유로 첫 배포에만 남김.
