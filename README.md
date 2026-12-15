<details name="profile-language">
<summary><kbd>&nbsp; 한국어 &nbsp;</kbd></summary>

미니 PC 6대로 쿠버네티스 클러스터를 꾸려 직접 만든 웹 서비스를 운영합니다. 기획부터 개발, 배포, 장애 대응까지 맡고 있습니다.

## Keep Coding

**요즘 Mac에서 코딩할 때 디스크 공간이 부족하다는 경고가 자주 뜨나요?**

저는 디스크가 왜 꽉 찼는지 살펴보다가 메모리 문제를 발견했습니다. Claude Code와 Codex에서 새 세션을 열 때마다 같은 로컬 MCP 서버가 따로 실행되고 있었습니다.

이렇게 실행된 서버들이 메모리를 채우자 macOS는 디스크 일부를 스왑 공간으로 쓰기 시작했습니다. 남은 디스크 공간까지 바닥나자 앱들이 하나둘 ‘응답 없음’ 상태가 됐습니다. 코딩을 계속하려면 결국 Mac을 재부팅해야 했습니다.

그래서 **Keep Coding**을 만들고 있습니다. 공유 가능한 MCP 서버는 한 번만 실행하고, 여러 세션이 함께 쓰도록 합니다.

## 클러스터 운영

실제 사용량에 맞춰 클러스터의 CPU 요청량을 약 20% 줄였습니다. 장애를 복구한 뒤에는 원인과 복구 절차, 다음에 가장 먼저 확인할 항목을 기록합니다.

```mermaid
flowchart TB
  accTitle: 쿠버네티스 클러스터 (미니 PC 6대)
  accDescr: 사용자 요청은 웹 게이트웨이를 거쳐 서비스로 전달됩니다. GitHub의 코드는 CI/CD를 통해 배포됩니다. 서비스는 MySQL, Redis, Kafka를 사용하며 지표와 로그를 보냅니다.
  users(["사용자"]) --> web["웹 게이트웨이"]
  source(["GitHub"]) --> delivery["CI/CD"]

  subgraph cluster["쿠버네티스 클러스터 (미니 PC 6대)"]
    apps["Spring Boot / Next.js"]
    apps --> db[(MySQL)]
    apps --> cache[(Redis)]
    apps --> events[[Kafka]]
    apps -.-> metrics["모니터링"]
  end

  web --> apps
  delivery --> apps
  classDef app fill:#1d4ed8,stroke:#1e40af,color:#fff
  classDef data fill:#ecfdf5,stroke:#139477,color:#065f46
  classDef monitor fill:#f5f3ff,stroke:#9271d8,color:#5b21b6
  class apps app
  class db,cache,events data
  class metrics monitor
```

</details>

<details name="profile-language" open>
<summary><kbd>&nbsp; English &nbsp;</kbd></summary>

I run my web apps on a Kubernetes cluster I built with six mini PCs. I design, build, and deploy the apps, and I get them back online when they break.

## Keep Coding

**Has your Mac been running low on disk space lately, even when you’re just writing code?**

I looked into what was filling up my disk and found a memory problem. Every time I opened a new Claude Code or Codex session, it started its own copy of the same local MCP servers.

As those copies filled up RAM, macOS needed more disk space for swap. When that space ran out too, my apps started showing “Not Responding” one by one. To keep coding, I had to restart my Mac.

That’s why I’m building **Keep Coding**. It lets multiple sessions share a single copy of each compatible MCP server.

## Running the cluster

Matching CPU requests to actual usage brought the total down by about 20%. After an outage, I document the cause, the recovery steps and what to check first next time.

```mermaid
flowchart TB
  accTitle: Kubernetes cluster (6 mini PCs)
  accDescr: Requests reach the apps through a web gateway. CI/CD deploys code from GitHub. The apps use MySQL, Redis and Kafka and send metrics and logs for monitoring.
  users(["Users"]) --> web["Web gateway"]
  source(["GitHub"]) --> delivery["CI/CD"]

  subgraph cluster["Kubernetes cluster (6 mini PCs)"]
    apps["Spring Boot / Next.js"]
    apps --> db[(MySQL)]
    apps --> cache[(Redis)]
    apps --> events[[Kafka]]
    apps -.-> metrics["Monitoring"]
  end

  web --> apps
  delivery --> apps
  classDef app fill:#1d4ed8,stroke:#1e40af,color:#fff
  classDef data fill:#ecfdf5,stroke:#139477,color:#065f46
  classDef monitor fill:#f5f3ff,stroke:#9271d8,color:#5b21b6
  class apps app
  class db,cache,events data
  class metrics monitor
```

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
