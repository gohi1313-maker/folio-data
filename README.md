# FOLIO 공개 카드 데이터

[도감 열기](https://folio-tcg-84f990.jetdrum6.chatgpt.site/) · [현재 데이터](./folio.v1.json)

이 저장소는 공개 사실 정보만 담습니다. 개인 보유 목록, 수량, 인증번호, 로스터, 메모, 백업, 계정 정보, 비밀키, 앱 소스, 실행 파일, 워크플로를 올리지 마세요. 예시는 소유 여부를 뜻하지 않습니다. 기본 도감 전체는 앱에 내장됩니다.

## 반디 업데이트 절차

1. main의 최신 folio.v1.json을 엽니다. schema는 1로 유지하고 revision 정수를 1 올립니다. 기존 항목은 삭제하지 않습니다.
2. cards에 카드를 추가하거나 공식 그림 링크를 갱신합니다. prices에서 해당 카드와 등급에 맞는 항목을 수정합니다. 가격이 없으면 가격 행을 만들지 않습니다.
3. JSON 문법과 아래 규칙을 확인하고 데이터 파일만 main에 커밋합니다. 거래 출처와 확인 날짜를 커밋 설명에 적습니다.
4. 약 1분 뒤 도감을 새로고침하고 화면 위 GitHub · folio-data의 r번호, 해당 카드 사진과 가격을 확인합니다. GitHub 캐시로 더 걸릴 수 있습니다. 실패하면 마지막 정상 파일이나 내장 자료가 유지됩니다. 오류 수정 시 이전 정상 내용을 복원하고 revision은 다시 올리세요.

## 스키마 1

카드 예시

```json
{"id":"0-217/187-SAR","s":0,"num":"217/187","name":"블래키 ex","v":"SAR","lang":"한국판","game":0,"set":"SV8a","img":""}
```

- 기존 카드의 id, s, game, set, lang, num, v, name은 고정입니다. 기존 번호의 다른 그림과 재록은 별개입니다. 같은 s, num, v 조합을 두 번 쓰지 않습니다. 새 카드는 앱에 없는 변형만 ext- 뒤에 영문·숫자·밑줄·하이픈 3~80자로 고유 ID를 지정합니다. 이미 앱에 있는 카드는 원래 ID를 사용합니다.
- 기존 세트에서 s와 game(포켓몬 0, 원피스 1, 리프트바운드 2), set, lang(한국판 또는 일본판)을 그대로 복사합니다. 새 세트와 새 언어는 앱 변경이 필요합니다. 번호·이름·변형은 160자 이내 평문입니다. HTML은 금지합니다.
- img는 빈 문자열 또는 정확한 판본의 공식 HTTPS 이미지 주소입니다. 허용 경로는 pokemoncard.co.kr/public-assets/, www.pokemon-card.com/assets/images/, cmsassets.rgpub.io/sanity/images/, www.onepiece-cardgame.com/images/ 입니다. 원본 파일을 복제하지 마세요. 사용 허가가 불명확하면 비워 두세요.

가격 예시

```json
{"id":"0-217/187-SAR","g":"KREAM Ungraded A","observed":"2026-12-24","tr":[["2026-12-24",100000],["2026-12-22",129000],["2026-12-22",90000]],"source":"https://kream.co.kr/products/959332","unit":"KRW","kind":"single-completed"}
```

- id와 g 조합별 한 행입니다. g는 KREAM Ungraded A 또는 앱의 정확한 감정 등급(예 PSA 10)입니다. 수량, 호가, 해외 참고, 손상이나 다른 등급의 거래를 혼합하지 않습니다.
- source는 https://kream.co.kr/products/ 뒤에 숫자 상품번호를 붙입니다. 기존 상품번호는 변경하지 않습니다. unit은 KRW, kind는 single-completed 입니다. 작성자가 상품 페이지에서 판본·변형·등급·낱장·체결 여부를 직접 확인해야 합니다. 앱이 거래 진위를 자동 조사하지 않습니다.
- observed는 한국 시간 확인일 YYYY-MM-DD입니다. 기존 게시일보다 새 날짜로 갱신합니다. tr은 최근순으로 [거래일, 원화 정수] 1~3개입니다. 미래 날짜와 중복 행은 거부됩니다. 초판 메타몽 173/SV-P의 같은 날 21만 원 두 건은 서로 다른 체결 시각이 확인되어 예외입니다. 최근 30일 내 단일 출처 체결부터 인정하며 장당 5천 원 초과만 합산합니다. 2~3건은 중앙값입니다.

## 출처와 권리

FOLIO v43 공개 도감의 일부 사실 정보와 공개된 KREAM 상품별 체결 기록을 출발점으로 사용합니다. 각 가격의 원출처는 source에서 확인합니다. 일부 과거 기록은 ReefAPI를 통해 확인된 KREAM 거래입니다. 카드명과 그림의 권리는 각 권리자에게 있습니다. [포켓몬코리아](https://pokemoncard.co.kr/) · [포켓몬 일본](https://www.pokemon-card.com/) · [원피스 카드게임](https://www.onepiece-cardgame.com/) · [Riftbound](https://playriftbound.com/). 이 저장소는 외부 이미지·상표·거래 데이터에 대한 재배포 라이선스를 부여하지 않습니다. 대량 복제 또는 접근 제한 우회 없이 허용된 공개 정보만 사용하세요.
