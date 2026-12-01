# Kubernetes와 Kafka 기반의 대규모 이벤트 전송 인프라

대규모 엔드포인트의 보안 이벤트를 안정적으로 전달하기 위한 전송 인프라 PoC

## 배경

EDR은 단말의 프로세스 실행, 네트워크 연결, 파일 및 레지스트리 접근 등의 보안 이벤트를 수집해 중앙에서 분석한다. 보안 데이터는 수집, 전송, 분석 단계를 거치며 이 프로젝트에서는 전송 단계를 다룬다.

단말이 수십만 대로 늘어나면 전송 단계에서 다음과 같은 문제가 발생한다.

- **양:** 이벤트가 지속적으로 발생해 전송 부하가 커진다. 부하를 줄이기 위해 전송을 업무 시간 이후로 미루면 탐지와 대응이 늦어진다.
- **유실:** 접속 실패나 전송 중 유실이 발생하면 해당 구간의 공격 여부를 확인하기 어렵다. 이벤트를 잃지 않거나 최소한 유실 여부를 파악할 수 있어야 한다.
- **장애:** 중계 서버나 저장소에 장애가 발생해도 이벤트를 잃지 않거나 유실 여부를 파악할 수 있어야 한다.
- **사양 산정:** 서버 사양을 잘못 정하면 운영 중에 바로잡기 어렵다. 실제 부하 시험으로 처리 한계를 측정하고 데이터 발생량을 기준으로 필요한 사양을 계산할 수 있어야 한다.

## 소개

단말 30만\~40만 대를 목표로 Kubernetes와 Kafka 기반의 이벤트 전송 인프라를 설계하고 구현했다. 소규모 환경에서 장애 및 부하 시험을 진행하고, 측정값을 바탕으로 목표 규모에 필요한 서버 사양을 산정했다.

## 구조

<p align="center">
  <img src="images/architecture.svg" alt="전체 구성도" width="900">
</p>

Generator(시험용 이벤트 생성) → Relay 2대(HTTP 수신, Kafka 저장 확인 후 응답) → Kafka(단말 기준 파티션 3개) → Master(단말별 순번 기반 중복 제거)

## 결과

서버 4대, Kafka 브로커 1대, Master 1개, 복제 1인 환경에서 측정했다. 기록 없는 유실은 이벤트가 도착하지 않고 실패 기록에도 남지 않은 경우를 뜻한다.

- **장애:** Relay 중단 및 강제 종료, Kafka 브로커 재시작 등 5가지 장애 유형을 총 7회 시험해 기록 없는 유실 0건을 확인했다.
- **부하:** 초당 약 5천\~4.2만 건의 부하에서 기록 없는 유실 0건을 확인했다. 시험 범위에서 Relay와 Kafka는 처리 한계에 도달하지 않았다.
- **Master 처리 한계:** 단말 3,000대 기준 초당 약 4.3만 건을 처리했다. 단말 40만 대 부하에서는 초당 약 3만 건을 처리했다.
- **사양 산정:** 단말 30만\~40만 대(단말당 초당 1건, 10초 주기 가정) 운영 기준으로 Master 9\~12개, Relay 6\~8대, Kafka 브로커 11\~15대를 산정했다. 복제 3을 적용하면 Kafka 브로커는 33\~44대가 필요하다.

## 기술 스택

![Go](https://img.shields.io/badge/Go_1.27-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka_4.3-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Strimzi](https://img.shields.io/badge/Strimzi_1.2-1E3A5F?style=for-the-badge)
![k3s](https://img.shields.io/badge/k3s_1.36-FFC61C?style=for-the-badge&logo=k3s&logoColor=black)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![franz-go](https://img.shields.io/badge/franz--go-555555?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 저장소

- [poc](https://github.com/edr-pipeline/poc): Master, Relay, Generator 소스 코드, Kubernetes 배포 파일, 시험 도구 및 기술 문서
