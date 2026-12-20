# DSDPCM Sound-Device 디지털 재생 경로 비교

**2026년 12월 18일 · 공개 검토용 기술 자료**

## 결과 요약

DSDPCM의 OXP ENGINE과 HQPlayer는 동일한 32비트 기준 WAV를 동일한 Sound-Device ASIO 경로로 재생했을 때 비슷한 결과를 보였다. 두 엔진의 1 kHz THD+N은 각각 **−174.02 dB**였으며, 2-Tone의 3차 IMD 차이는 **0.17 dB**, 32-Multitone의 전체 잔류 성분 차이는 **0.09 dB**였다. 32-Multitone에서는 OXP의 SFDR이 **1.18 dB** 높았고, HQPlayer의 전체 잔류 성분은 **0.09 dB** 낮았다.

Sound-Device에서 **44.1 kHz·16비트 PCM**으로 수신한 단일 톤에서는 OXP 공유 출력의 SNR이 **73.75 dB**, TIDAL이 **48.90 dB**, Spotify가 **42.39 dB**였다. 좌측 채널 기준 OXP의 SNR은 TIDAL보다 **24.85 dB**, Spotify보다 **31.36 dB** 높았다. TIDAL의 기본파는 **−20.01 dBFS**, Spotify의 기본파는 **−13.93 dBFS**로 관측됐다. 스트리밍 비교에는 서비스별 공개 테스트 음원과 각 앱의 실제 재생 경로가 포함된다.

**2026년 11월 4일 별도 실재생 벤치마크**에서 OXP WTA는 동일한 PCM 768 kHz 출력 조건에서 HQPlayer 대비 **평균 프로세스 CPU 사용량이 32.2% 낮았다.** 이 수치는 당시 **192 → 768 kHz** 재생 구성에서 얻었다. 본 문서의 **44.1 → 352.8 kHz** 시험에서는 디지털 출력의 정확도를 측정했다.

## 44.1 kHz·16비트 PCM 수신 결과

1 kHz, 표기 또는 생성 기준 −20 dBFS 피크. 값은 **왼쪽 / 오른쪽** 순서이며 두 채널의 반올림값이 같을 때는 한 번만 표기했다.

| 재생 경로 | 기본파 주파수 (Hz) | 기본파 피크 (dBFS) | SNR (dB) ↑ | THD (dB) ↓ | THD+N (dB) ↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| OXP WTA · WASAPI 공유 | 1000.000 | −20.00 | **73.75 / 73.74** | **−114.37 / −113.65** | **−73.75 / −73.74** |
| HQPlayer · WASAPI 독점 · 디더 끔 | 1000.000 | −20.00 | 78.92 | −88.66 | −78.48 |
| HQPlayer · WASAPI 독점 · TPDF 디더 | 1000.000 | −20.00 | 73.76 / 73.74 | −111.76 / −112.68 | −73.75 / −73.74 |
| TIDAL · WASAPI 공유 | 999.974 | −20.01 | 48.90 | −111.55 / −110.85 | −48.90 |
| Spotify · Windows 공유 | 999.974 | −13.93 | 42.39 | −117.11 / −117.46 | −42.39 |

- **OXP**와 **HQPlayer**는 동일한 44.1 kHz·24비트 WAV를 재생했다. OXP는 WTA로 352.8 kHz PCM을 생성하고 Windows 공유 경로를 거쳐 Sound-Device에서 44.1 kHz·16비트로 수신했다. HQPlayer는 PCM 44.1 kHz·16비트로 독점 출력했고 재생 게인은 0 dB로 설정했다.
- **TIDAL·Spotify**는 각 서비스에 공개된 Sheffield Lab의 *1 Khz Sinewave At -20 dBFS*를 사용했다. TIDAL은 앱 내 Sound-Device 출력에서 독점 모드를 껐고, Spotify는 Windows 볼륨 믹서의 앱별 출력을 Sound-Device로 지정했다. 서비스별 마스터의 동일성, 정규화·코덱의 개별 영향은 이번 측정에서 확인하지 않았다. [TIDAL 트랙](https://tidal.com/browse/track/11648134) · [Spotify 트랙](https://open.spotify.com/track/0hKw1lVTYb3Iq2Tugo9SY9)
- Spotify는 표기보다 약 **6.07 dB** 높은 기본파 레벨이 나왔다. 별도 캡처에서 확인 가능한 안정된 16초 구간에서도 **−13.93 dBFS**가 관측됐다.
- TIDAL·Spotify에서 고조파를 제외한 잔류 에너지의 약 **99.0%·99.96%**가 기본파 ±500 Hz에 분포했다. Spotify의 THD는 OXP보다 낮았으며, THD+N은 OXP보다 높았다. THD는 고조파 성분을, THD+N은 고조파와 나머지 잔류 성분을 함께 집계한다.

### HQPlayer에서 디더만 변경한 결과

같은 기준 WAV, 장치, 게인, 샘플레이트, 비트 깊이에서 **TPDF 디더**를 켰다. 아래 변화량은 표에 표시하기 전의 원래 측정값으로 계산했다.

| 지표 | 디더 끔 (L / R) | TPDF 켬 (L / R) | 변화 (L / R) |
| --- | ---: | ---: | ---: |
| THD (dB) | −88.66 / −88.66 | −111.76 / −112.68 | **23.10 / 24.03 dB 감소** |
| THD+N (dB) | −78.48 / −78.48 | −73.75 / −73.74 | **4.73 / 4.74 dB 증가** |
| Noise RMS (dBFS) | −101.93 / −101.93 | −96.77 / −96.76 | 5.16 / 5.17 dB 증가 |
| 13차 고조파 (dBc) | −95.75 / −95.75 | −128.39 / −125.93 | 32.64 / 30.18 dB 감소 |

24비트 입력을 직접 16비트로 반올림한 대조 파형의 THD는 **−88.40 dB**였으며, 디더를 끈 HQPlayer 캡처와 위상 정렬 후 **99.55%**의 샘플이 일치했다. 최대 차이는 **1 LSB**였다. TPDF를 켠 HQPlayer와 OXP 공유 출력의 THD+N은 좌우 모두 **0.01 dB 이내**였다. 이 유사성만으로 OXP 공유 경로에서 사용된 디더나 변환 방식을 특정할 수는 없다.

## 동일 32비트 입력과 ASIO 출력에서 OXP와 HQPlayer 비교

같은 44.1 kHz·32비트 정수 PCM 기준 WAV를 두 엔진에서 각각 처리했다. Sound-Device의 실제 수신 형식은 모두 **352.8 kHz·32비트 정수 PCM, 스테레오**였다. 각 시험의 왼쪽과 오른쪽 채널 값이 같았다.

| 시험 | 지표 | OXP ENGINE v0.4.5.2 · WTA | HQPlayer 6 Desktop · poly-sinc-gauss-xl |
| --- | --- | ---: | ---: |
| 1 kHz | 기본파 피크 (dBFS) | −20.00 | −20.00 |
| 1 kHz | SNR (dB) ↑ | 174.51 | 174.58 |
| 1 kHz | THD (dB) ↓ | −183.81 | −183.15 |
| 1 kHz | THD+N (dB) ↓ | **−174.02** | **−174.02** |
| 19+20 kHz CCIF | IMD2, 1 kHz (dBc) ↓ | −207.49 | −209.27 |
| 19+20 kHz CCIF | IMD3, 18 kHz (dBc) ↓ | −190.53 | −190.68 |
| 19+20 kHz CCIF | IMD3, 21 kHz (dBc) ↓ | −206.86 | −208.44 |
| 19+20 kHz CCIF | IMD3, 18·21 kHz 전력 합 (dBc) ↓ | −190.43 | −190.61 |
| 32-Multitone | SFDR (dB) ↑ | **176.61** | 175.43 |
| 32-Multitone | Residual (dBc) ↓ | −167.46 | **−167.54** |
| 32-Multitone | 가장 큰 스퍼의 주파수 (Hz) | 11,080 | 7,530 |

- **입력 기준파**의 1 kHz THD+N은 **−174.49 dB**, CCIF의 3차 IMD 합은 **−190.28 dBc**, 멀티톤 SFDR과 Residual은 각각 **176.56 dB**, **−168.03 dBc**였다. 두 엔진 모두 세 시험에서 기준파의 잔류 수준에 가까웠다. 매우 낮은 개별 IMD 성분은 이 기준파와 분석 조건에서 얻은 관측값이다.
- **멀티톤 반복 검증**에서 HQPlayer를 닫고 OXP만 실행해 다시 캡처했다. 위상을 맞추자 첫 캡처와 재측정의 분석 구간 30초가 양쪽 채널 모두 샘플 단위로 일치했다. 표에는 OXP 단독 재측정값을 사용했다.
- **출력 형식 대조**에서 OXP의 352.8 kHz·16비트 WASAPI 독점 캡처는 352.8 kHz·32비트 ASIO 캡처를 16비트로 반올림하고 위상을 맞춘 결과와 좌우 30초 전체가 일치했다. 이 독점 캡처의 SNR은 **88.20 dB**, THD+N은 **−87.68 dB**였다.

## 2026년 11월 4일 실재생 CPU 효율 비교

당시 동일한 음원과 최종 출력 포맷으로 재생하면서 **프로그램 전체의 평균 CPU 사용량**을 비교했다. CPU 시간 ÷ 관측 경과 시간으로 산출한 코어 환산값이다. **1.00코어**는 측정 구간 전체에서 논리 CPU 하나를 계속 사용한 것과 같은 CPU 시간이다.

| 입력 → 최종 출력 | OXP 구성 | HQPlayer 구성 | OXP 평균 CPU (코어 환산) | HQPlayer 평균 CPU (코어 환산) | OXP CPU 절감률 |
| --- | --- | --- | ---: | ---: | ---: |
| PCM 192 → 768 kHz | WTA 4,194,305탭, FP64 | poly-sinc-gauss-xl | **0.59952** | 0.88418 | **32.2%** |
| PCM 192 kHz → DSD512/48 | FIR 319 dB 품질 설정 + 5차 SDM B, FP64 | DSD5v2 / 256+fs | **1.07574** | 1.30272 | **17.42%** |
| PCM 192 kHz → DSD512/48 | WTA 약 419만 탭 + 5차 PreCorr, FP64 | DSD5v2 / 256+fs | **1.2614** | 1.30272 | **약 3.17%** |

| PCM 768 kHz 시험 조건 | 기록 |
| --- | --- |
| 하드웨어 | Intel Core i9-10900K, 10코어·20논리 CPU |
| 입력 음원 | Rod Stewart의 *Have I Told You Lately*, PCM 192 kHz·24비트 스테레오 FLAC |
| 반복 측정 | 프로그램별 10초씩 5회. 5회 모두 OXP의 코어 환산 CPU 값이 낮았음 |
| OXP | foobar2000 + PCM/DSD ENGINE, WTA 4,194,305탭, 통과대역 설정 99.7%, 위상 47%, FP64, 엔진 워커 1개 |
| HQPlayer | poly-sinc-gauss-xl, Multicore DSP OFF, CUDA OFF |
| 절감률 산식 | 100 × (1 − 0.59952 ÷ 0.88418) = 32.19%, 표에서 32.2%로 반올림 |

PCM 시험의 시스템 전체 CPU 환산 평균은 OXP **3.00%**, HQPlayer **4.42%**였다. DSD 비교에는 같은 192 kHz·24비트 음원을 사용했다. FIR+SDM과 HQPlayer DSD5v2의 회차별 수치가 보존돼 있으며, WTA+PreCorr는 기록된 평균값으로 절감률을 계산했다. 당시 CPU 기록은 회차별 수치가 담긴 복원 자료를 기준으로 하며, 원시 프로세스 로그와 정확한 실행 버전은 미확보다. [2026년 11월 4일 CPU 벤치마크 원문과 회차별 수치](https://github.com/jjh212/PCM_DSD_ENGINE/blob/codex/measurement-v12-architecture-v0408/docs/MEASUREMENT_V12_HQPLAYER_CPU_BASELINE_20261104_KO.md)

**2026년 12월 18일 정확도 시험**은 44.1 kHz·32비트 기준 WAV를 352.8 kHz·32비트 ASIO로 수신한 별도 시험이다. 이 시험에서는 SNR·THD·THD+N·IMD·SFDR·Residual을 측정했으며, CPU 사용량은 수집하지 않았다. **32.2%는 11월 4일의 PCM 768 kHz 구성에 적용되는 프로세스 CPU 절감률**이다.

## 측정 방법과 해석 범위

| 항목 | 조건 |
| --- | --- |
| 환경 | Windows 데스크톱, DSDPCM Sound-Device 소프트웨어 디지털 수신 지점 |
| OXP WTA 설정 | 내부 90.3168 MHz 설정, 16,777,217 프로토타입 탭, 통과대역 목표 99.7%, Kaiser, 위상 47%, FP64, 실행 Auto, PCM 출력 |
| HQPlayer 설정 | PCM, poly-sinc-gauss-xl, 재생 게인 0 dB. 디더는 기본 비교에서 끄고 TPDF 대조 시험에서만 켬 |
| 캡처 검증 | 수신 프레임 순서와 누락 여부를 검사했다. 표에 채택한 캡처 구간은 모두 무누락이며, 시작 과도 구간 이후 연속 30초를 분석했다 |
| 단일 톤 분석 | 실측 주파수의 정현파와 DC를 적합한 뒤 잔차에 periodic Hann FFT를 적용했다. 20 Hz~20 kHz 무가중, 기본파 대비 2~20차 고조파 전력으로 THD를 산출했다. SNR은 고조파를 제외한 잔류, THD+N은 고조파를 포함한 전체 잔류를 사용했다. 고레이트 캡처는 가청 대역을 보존하는 대역 제한 후 동일 분석 기준을 적용했다 |
| 2-Tone 분석 | 19 kHz와 20 kHz, 각 −20 dBFS 피크. 두 기본파 진폭의 RMS를 dBc 기준으로 사용했다. 2차 차 성분은 1 kHz, 3차 성분은 18 kHz와 21 kHz에서 각각 측정했다. 21 kHz는 단일 톤·멀티톤의 20 kHz 분석 상한과 별개로 CCIF 항목에 포함했다 |
| 32-Multitone 분석 | 80 Hz~18 kHz의 로그 간격 기반 32개 톤을 10 Hz 격자에 맞췄다. 톤당 피크 진폭 0.008, 위상은 `−π·j·(j−1)/32`였다. 20 Hz~20 kHz의 정합 FFT에서 SFDR은 가장 큰 의도된 톤 대비 가장 큰 스퍼, Residual은 32개 톤의 총 전력 대비 그 톤들을 제외한 대역 내 전력으로 계산했다 |

같은 기준파와 ASIO 출력으로 비교한 OXP·HQPlayer 결과는 **이번 PCM 디지털 경로**에 적용된다. 통과대역 응답, 저지대역 감쇠, 과도응답, DSD 변조 및 DAC 아날로그 출력은 각각 별도의 측정이 필요하다. 스트리밍 결과는 한 Windows 환경과 지정 트랙에 대한 관측값이며, 서비스의 다른 음원·정규화 설정·출력 방식까지 일반화할 수 없다. [HQPlayer Desktop 제품 문서](https://signalyst.com/hqplayer-desktop/) · [Signalyst의 WASAPI 출력 설명](https://community.roonlabs.com/t/possible-to-disable-exclusive-mode-over-wasapi/247914)

### 자체 기준 WAV 식별값

모두 44.1 kHz 스테레오, 60초. SHA-256은 생성된 WAV 전체를 기준으로 한다.

| 기준 WAV | SHA-256 |
| --- | --- |
| 24비트 1 kHz, −20 dBFS | `1e50ca973fdd85228958831eb33dd7549eb0d08fcf40866903c698090ebc5945` |
| 32비트 1 kHz, −20 dBFS | `18368ee601b576689ed3e14de0f84c21fe09e0bf87d5004ba3c19a096182df03` |
| 32비트 CCIF 19+20 kHz, 톤당 −20 dBFS | `3c78de708bcfad9e4f5df0e5e18e871765e4c7830ca61eff5648070fea75a99b` |
| 32비트 32-Multitone, 80 Hz~18 kHz | `a8e19f64c98b79996311f4475548967fd9b34d7126823b6ab18138e213105f04` |

