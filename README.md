<details name="profile-language">
<summary><kbd>&nbsp; 한국어 &nbsp;</kbd></summary>

미니 PC 6대로 쿠버네티스 클러스터를 꾸려 직접 만든 웹 서비스를 운영합니다. 기획부터 개발, 배포, 장애 대응까지 맡고 있습니다.

## Keep Coding

**요즘 Mac에서 코딩할 때 디스크 공간이 부족하다는 경고가 자주 뜨나요?**

저는 디스크가 왜 꽉 찼는지 살펴보다가 메모리 문제를 발견했습니다. Claude Code와 Codex에서 새 세션을 열 때마다 같은 로컬 MCP 서버가 따로 실행되고 있었습니다.

이렇게 실행된 서버들이 메모리를 채우자 macOS는 디스크 일부를 스왑 공간으로 쓰기 시작했습니다. 남은 디스크 공간까지 바닥나자 앱들이 하나둘 ‘응답 없음’ 상태가 됐습니다. 코딩을 계속하려면 결국 Mac을 재부팅해야 했습니다.

그래서 **Keep Coding**을 만들고 있습니다. 공유 가능한 MCP 서버는 한 번만 실행하고, 여러 세션이 함께 쓰도록 합니다.

## 운영 중인 서비스

| 서비스 | 하는 일 |
| --- | --- |
| [Corpbreak](https://corpbreak.com) | 환율 계산, 연봉 실수령액 계산, 임대주택 찾기 등 생활 도구 모음 |
| [나일담](https://naildam.com) | 매일 뽑는 타로 한 장, 사주와 꿈 해몽 |
| [유벤트](https://yuvent.co.kr) | 여러 유튜브 채널의 구독자 이벤트와 경품 모음 |
| [videojob](https://videojob.co.kr) | 유튜브 크리에이터와 편집자, 제작진을 연결하는 구인구직 서비스 |

## 클러스터 운영

실제 사용량에 맞춰 클러스터의 CPU 요청량을 약 20% 줄였습니다. 장애를 복구한 뒤에는 원인과 복구 절차, 다음에 가장 먼저 확인할 항목을 기록합니다.

</details>

<details name="profile-language" open>
<summary><kbd>&nbsp; English &nbsp;</kbd></summary>

I run my web apps on a Kubernetes cluster I built with six mini PCs. I design, build, and deploy the apps, and I get them back online when they break.

## Keep Coding

**Has your Mac been running low on disk space lately, even when you’re just writing code?**

I looked into what was filling up my disk and found a memory problem. Every time I opened a new Claude Code or Codex session, it started its own copy of the same local MCP servers.

As those copies filled up RAM, macOS needed more disk space for swap. When that space ran out too, my apps started showing “Not Responding” one by one. To keep coding, I had to restart my Mac.

That’s why I’m building **Keep Coding**. It lets multiple sessions share a single copy of each compatible MCP server.

## Projects I run

| Project | What it does |
| --- | --- |
| [Corpbreak](https://corpbreak.com) | Tools for checking exchange rates, take-home pay and housing options in Korea |
| [Naildam](https://naildam.com) | Daily tarot, Korean fortune telling and dream interpretation |
| [Yuvent](https://yuvent.co.kr) | YouTube giveaways from multiple channels in one place |
| [videojob](https://videojob.co.kr) | A job board for YouTube creators, editors and production crews |

## Running the cluster

Matching CPU requests to actual usage brought the total down by about 20%. After an outage, I document the cause, the recovery steps and what to check first next time.

</details>

## 🛠 Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
