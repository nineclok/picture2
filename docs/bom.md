# Charge Picker 주문 목록 (BOM)

작성일: 2026-12-26 · 본문: [technical-review.md](technical-review.md)

**가격은 전부 검색 결과 요약 기준이다.** 쇼핑몰 페이지를 직접 열지 못했으므로 장바구니에 담을 때 실제 가격·재고·구성품을 확인해야 한다. 표기는 본문과 같다: [S] 검색 요약, [E] 추정. 국내 가격은 VAT 포함으로 맞췄다.

## 1차 주문: 국내, 지금 바로 (Phase 0~2)

### 가치창조기술 (vctec) — 배송비 3,500원, 10만원 이상 무료[S]

| 품목 | 수량 | 단가 | 소계 | 링크 | 비고 |
|---|---|---|---|---|---|
| ESP32-S3 N16R8 + OV2640 카메라 보드 (후보 B) | 1 | 20,680 | 20,680 | https://vctec.co.kr/product/detail.html?product_no=25796 | 보드 설계·핀맵 미확인. 수령 후 실크와 예제 코드 대조 |

소계 약 24,180원(배송비 포함).

### 에듀이노 — 배송비 3,000원, 5만원 이상 무료[S]

| 품목 | 수량 | 단가 | 소계 | 링크 | 비고 |
|---|---|---|---|---|---|
| 2WD 자동차 플라스틱 바디 키트 (후보 A) | 1 | 9,500 | 9,500 | https://eduino.kr/product/detail.html?product_no=499 | 자사몰 요약에는 19,000원. 모터·바퀴·캐스터·엔코더 디스크 포함 여부 확인 |
| VL53L0X ToF 센서 | 3 | 5,500 | 16,500 | https://eduino.kr/product/detail.html?product_no=1117 | 다른 요약에는 22,000원. 전방 1 + 낙하 2 |
| TCRT5000 적외선 센서 | 2 | 1,100 | 2,200 | https://eduino.kr/product/detail.html?product_no=100 | 낙하 감지 보조. 모듈형인지 확인 |
| 마이크로 리미트 스위치 | 2 | 550 | 1,100 | https://eduino.kr/product/detail.html?product_no=230 | 범퍼 |
| MPU-6050 | 1 | 3,500 | 3,500 | https://eduino.kr/product/detail.html?product_no=54 | 자이로로 회전 보정 |
| 18650 3.7V 2000mAh 보호회로 KC | 2 | 4,500 | 9,000 | https://eduino.kr/category/배터리전원/79/ | 보호회로 셀은 길어서 홀더 규격 확인 |
| 18650 2구 충전기 | 1 | 15,100 | 15,100 | https://eduino.kr/category/배터리전원/79/ | KC 여부 확인 |

소계 약 56,900원(무료 배송).

### 디바이스마트 — 배송비 2,700원, 66,000원 이상 무료[S]

| 품목 | 수량 | 단가 | 소계 | 링크 | 비고 |
|---|---|---|---|---|---|
| DRV8833 모터 드라이버 (후보 C) | 2 | 1,870 | 3,740 | https://www.devicemart.co.kr/goods/view?no=15960239 | 상품명·가격 미확인(제시가 사용). 1개는 예비 |
| 적외선 속도 측정 센서 C형 (슬롯 엔코더) | 2 | 3,630 | 7,260 | https://www.devicemart.co.kr/goods/view?no=15755798 | 키트에 엔코더 디스크가 없으면 빼고 N20을 기다림 |
| MP1584EN 스텝다운 모듈 | 1 | 2,200 | 2,200 | https://www.devicemart.co.kr/goods/view?no=1321132 | 7.4V → 5V |
| 18650 2구 홀더 (직렬) | 1 | 1,089 | 1,089 | https://www.devicemart.co.kr/goods/view?no=1278962 | |
| WS2812 8구 스틱 | 1 | 3,080 | 3,080 | https://www.devicemart.co.kr/goods/view?no=1327764 | |
| 수동 부저 모듈 | 1 | 990 | 990 | https://www.devicemart.co.kr/goods/view?no=1326922 | |
| 전해 커패시터 1000µF 16V, 세라믹 0.1µF, 점퍼선, 미니 브레드보드 | 일습 | — | 약 3,000[E] | 사이트 내 검색 | 개별 링크 미확인 |

소계 약 24,000원(배송비 포함).

### 1차 합계

| 구성 | 금액 |
|---|---|
| **권장** (위 전부) | **약 105,000원** |
| 최소 (배터리·충전기 제외하고 보유한 USB 보조배터리 사용, ToF 2개, LED·부저 제외) | 약 68,000원 |

## 2차 주문: 알리익스프레스, 1차와 동시에 (배송 1~3주)

알리 개별 상품 링크는 자주 바뀌고 페이지를 확인하지 못했다. 조사에서 실제로 나온 링크만 적었고, 나머지는 검색어를 적었다.

| 품목 | 수량 | 단가 | 소계 | 링크 또는 검색어 | 용도 |
|---|---|---|---|---|---|
| ESP32-S3 N16R8 CAM 범용 보드 (OV2640 포함) | 2 | $4.1~5.5[S] | 약 15,000원 | https://www.aliexpress.com/item/1005006996117599.html | 예비, 벤치용 |
| OV2640 160° 광각, 긴 리본(75mm급) | 2 | $3~5[E] | 약 11,000원 | 검색어: `OV2640 160 degree 75mm ESP32` | 낮은 시점 화각 확보 |
| OV2640 야간용 (IR 필터 없음, 850nm) | 1 | $3~5[E] | 약 6,000원 | 검색어: `OV2640 night vision 850nm ESP32` | 야간 사람 검출 |
| N20 6V 홀 엔코더 기어모터, 100~150RPM | 4 | $3~5[E] | 약 22,000원 | https://www.aliexpress.us/item/3256807284283899.html?gatewayAdapt=deu2usa4itemAdapt | v1 구동. 2개는 예비 |
| N20용 바퀴 60~65mm (3mm D축) + 브래킷 | 4 | $0.5~1[E] | 약 5,000원 | 검색어: `N20 wheel 65mm D shaft bracket` | |
| **2D LiDAR LD14P** | 1 | 약 $35[S] | 약 49,000원 | https://www.aliexpress.com/item/1005007810389916.html | 지도·기준값. kaia.ai 드라이버 지원[P] |
| 15W Qi 송신 모듈 + 코일 | 1 | 약 $4.7[S] | 약 7,000원 | https://www.aliexpress.us/item/3256812162117250.html?gatewayAdapt=ita2usa4itemAdapt | 발열 사전 시험 |
| PCF8574 또는 MCP23017 I2C 확장 모듈 | 2 | $1 내외[E] | 약 3,000원 | 검색어: `PCF8574 module` | GPIO 부족 해소 |
| INA219 전류·전압 센서 | 2 | $1 내외[E] | 약 3,000원 | 검색어: `INA219 module` | 배터리, Qi 입력 측정 |

**2차 합계 약 110,000~130,000원**[S/E].

LiDAR를 더 싸게 사려면 Camsense X1(약 $19)이나 Xiaomi LDS02RR(중고 약 $16, 교체품 https://aliexpress.com/item/1005004412807187.html )이 있다[S]. 둘 다 kaia.ai 드라이버가 지원하지만[P] 중고·잉여품이라 편차가 있고, LDS02RR은 회전 모터를 직접 구동해야 한다[E].

## 3차 주문: 필요 시점에

| 품목 | 수량 | 가격 | 링크 | 시점 |
|---|---|---|---|---|
| Qorvo DWM3001CDK (UWB) | 1 | 41,111~46,940원[S] | https://www.digikey.kr/ko/products/detail/qorvo/DWM3001CDK/24367348 | Phase 3. 제조사 리드타임 37주 표기가 있어 재고 확인 |
| 21700 셀 2개 + 1S 보호회로 | 1조 | — | 국내 KC 셀 | Phase 4 |
| 1S 3A 충전 보드 (IP2312급) | 2 | $0.8~1.5[E] | https://www.aliexpress.com/item/1005004964312210.html | Phase 4 |
| 5V 부스트, 3.3V 벅부스트 모듈 | 각 2 | $1~2[E] | 검색어: `TPS63020 module` | Phase 4 |
| 마그네틱 포고핀 또는 스프링 접점 (2~3A) | 2쌍 | $1~6[S] | https://www.digikey.com/en/products/detail/attend-technology/303D-D080M02/21650138 | Phase 5 |
| ESP32-P4 + 카메라 키트 | 1 | $29.99[S] | https://www.waveshare.com/product/esp32-related/boards-kits/esp32-p4.htm | S3 영상 지연이 기준 미달일 때만 |
| nRF54L15-DK (BLE Channel Sounding) | — | $39[S] | https://nordicsemi.com/Products/Development-hardware/nRF54L15-DK | 2027년 이후 재검토 |

## 사지 않는 것

| 품목 | 이유 |
|---|---|
| 후보 D (ESP32 AI 2휠 RC카 키트, 49,500원) | ESP32-CAM + L298N 구성[S]. 목표 플랫폼(ESP32-S3)이 아니고 A+B+C보다 비쌈 |
| Seeed XIAO ESP32S3 Sense | GPIO가 11개뿐이라 구동 보드로 부적합[S] |
| Makerfabs ESP32 UWB DW3000 (국내 89,100원) | 기성 라이브러리로는 스마트폰과 레인징 불가[S] |
| 국내 2D LiDAR (10만원 이상) | 알리 대비 2~3배[S] |
| DFRobot FIT0450 TT 엔코더 모터 | 엔코더 전원이 4.5~7.5V라 레벨 변환 필요[S]. N20으로 대체 |
| IP5568 계열 통합 파워뱅크 보드 | 15W 무선 송신 중 다른 출력이 꺼지는 구조로 보고됨[S]. 기능별 분리 설계 |

## 주문 전에 직접 확인할 것

1. **후보 A**: 자사몰 현재 가격(9,500원인지 19,000원인지), 모터 2개·바퀴·캐스터·배터리 홀더·엔코더 디스크 포함 여부.
2. **후보 B**: 상세 페이지의 핀맵 그림. 카메라 핀이 XCLK 15, SIOD 4, SIOC 5, PCLK 13이면 Freenove 호환이다. 네이티브 USB 포트가 따로 있는지도 본다.
3. **후보 C**: 실제 상품명과 가격, nSLEEP 핀 처리 방식.
4. **가격이 엇갈린 항목**: 에듀이노 VL53L0X(5,500 / 22,000), 슬롯 엔코더, DigiKey UWB 키트.
5. **18650**: 보호회로 셀 길이와 홀더 호환, 충전기 KC 여부.
6. **광각 카메라**: 24핀 커넥터 핀 배열과 리본 길이가 보드와 맞는지.
7. **LD14P**: 통신 속도와 전원 사양(매뉴얼).
