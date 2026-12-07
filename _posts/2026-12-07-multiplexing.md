---
title: "Multiplexing, 우리는 무엇을 다중화하고 있는가?"
description: 운영체제와 네트워크의 다중화 사례를 통해 Multiplexing의 의미 이해하기
author: kancho
date: 2026-12-07 00:00:00 +0900
categories: [Systems, Computer Science]
tags: ["Multiplexing","OS","Network","CPU","I/O","Redis","TCP","HTTP/2"]
pin: false
---

여러 기술을 학습하면서 <b>`Multiplexing` </b>이라는 용어를 자주 접했다. <br/>
다양한 분야에서 사용되는 개념인 만큼, 한 번쯤 정리할 필요성을 느꼈다.

이번 글에서는 서로 다른 분야에서 활용되는 Multiplexing을 살펴보고, 각 기술의 공통점을 찾아보고자 한다.

## Multiplexing이란?

Multiplexing의 개념을 이해하기 위해 먼저 용어의 의미부터 살펴보자.

`Multiplex` 는 라틴어에서 유래한 단어로, <i>‘여러 겹의’, ‘여러 부분으로 이루어진’ </i>이라는 의미를 갖는다.

- <i>multi-</i> : many (여러 개의)
- <i>plicāre</i> : to fold (접다, 겹치다)

우리말로 번역된 <i>다중화(多重化)</i> 에서는 이러한 의미에 더해, 특정한 상태로 변화시킨다는 의미도 살펴볼 수 있다.

- <i>多 </i>(다) : 많다
- <i>重 </i>(중) : 겹치다
- <i>化</i> (화) : 어떤 상태로 변화시키다

이를 종합하면 <b>여러 대상을 겹친 상태로 변화시키는 것</b>으로 해석할 수 있다.


### 기술적 의미의 Multiplexing이란?

영영 사전을 살펴보면, 통신 분야에서의 Multiplex를 다음과 같이 정의한다.

> the use of <b>a common communications channel</b> for sending two or <b>more messages or signals</b> <br/>
> 두 개 이상의 메시지나 신호를 전송하기 위해 공통의 통신 채널을 사용하는 것.
>
> \[출처\] [Collins English Dictionary — Multiplex](https://www.collinsdictionary.com/dictionary/english/multiplex)

위 사전적 정의는 통신 분야를 중심으로 Multiplexing을 설명하고 있다. 하지만 개발 관련 기술을 학습하다 보면 통신 분야 외에서도 Multiplexing이라는 용어가 사용되는 것을 종종 확인할 수 있다.

운영체제와 네트워크의 사례를 통해, 각 기술이 무엇을 함께 처리하고 어떤 자원을 공유하는지 살펴보자.

<br/>

## ⚙️ 운영체제

운영체제의 주요 역할 중 하나는 <b>한정된 시스템 자원을 효율적으로 관리하고 할당하는 것</b>이다. 이러한 역할을 수행하는 과정에서 Multiplexing이라는 개념이 등장한다.

CPU와 I/O 처리 과정에서 Multiplexing이 어떻게 활용되는지 살펴보자.

### 1️⃣ CPU Multiplexing

실행해야 할 스레드 수가 CPU 코어의 수보다 많다면, <b>한정된 CPU 자원을 어떻게 효율적으로 활용</b>할 수 있을까?

> All these processes can potentially execute concurrently—by <b>multiplexing</b> <b>on a single CPU core</b>—or in parallel across multiple CPU cores.
>
> \[출처\] Operating System Concepts, 10th Edition, §1.5.1 Process Management

운영체제는 <b>CPU의 실행 시간을 나누어 여러 스레드에 할당한다.</b> 이를 <b>Time Sharing(시분할)</b>이라 한다. 이처럼 CPU의 실행 시간을 나누어 여러 스레드가 하나의 CPU 코어를 공유하도록 하는 것도 Multiplexing의 한 형태다.

<img src="/assets/img/posts/multiplexing-cpu-multiplexing.svg" alt="하나의 CPU 코어를 여러 스레드가 시간에 따라 번갈아 사용" width="400">
_하나의 CPU 코어를 여러 스레드가 시간에 따라 번갈아 사용_

한 번에 실행되는 스레드는 하나지만, 실행 대상을 번갈아 바꾸면서 여러 스레드의 작업을 진행시킨다.

CPU 실행 시간을 나누어 사용하려면 다음에 실행할 스레드를 선택하고, 실행 대상을 전환해야 한다. 운영체제는 CPU Scheduling을 통해 다음 실행 대상을 결정하고, Context Switching을 통해 기존 스레드의 실행 상태를 저장하고 다음 스레드의 실행 상태를 복원한다.

### 2️⃣ I/O Multiplexing

하나의 스레드에서 여러 소켓으로부터 데이터를 읽어온다고 하자. 특정 소켓에 대해 읽기 연산을 수행했는데, 해당 소켓에 읽을 수 있는 데이터가 없다면 어떻게 될까?

Blocking I/O 방식에서는 데이터를 읽을 수 있을 때까지 호출한 스레드가 대기하게 된다. 이때 다른 소켓에 읽을 수 있는 데이터가 존재하더라도 해당 스레드는 이를 처리할 수 없다.

그렇다면 읽기 연산을 수행하기 전에 <b>어떤 소켓에서 대기 없이 읽기 연산을 수행할 수 있는지 확인</b>할 수는 없을까?

<img src="/assets/img/posts/multiplexing-io-multiplexing-comparison.svg" alt="하나의 스레드에서 여러 소켓의 I/O를 처리하는 방식 비교" width="700" height="330">
_하나의 스레드에서 여러 소켓의 I/O를 처리하는 방식 비교_

스레드는 특정 소켓에 대해 곧바로 읽기 연산을 수행하는 대신, 운영체제에 <u>여러 소켓의 I/O 준비 상태(Readiness)</u>를 확인하도록 요청한다.

운영체제는 스레드가 지정한 I/O 대상의 준비 상태를 감시하고, 어떤 대상이 준비되었는지 알려준다. 스레드는 이를 바탕으로 준비된 대상에 대해 I/O 연산을 수행한다.

이처럼 <b>여러 I/O 대상의 준비 상태를 함께 감시</b>할 수 있도록 하는 기술을 <b>I/O Multiplexing</b>이라 한다.

> <b>I/O 대상의 식별</b>
>
> Linux, macOS와 같은 Unix 계열 운영체제에서는 File Descriptor(FD)를 통해 각 I/O 대상을 구분한다.
{: .prompt-info }

I/O Multiplexing은 일반적으로 Non-blocking I/O와 함께 사용한다. 준비 상태를 확인한 뒤 실제 I/O 연산을 수행할 때도, 스레드가 데이터 도착을 기다리며 멈추는 상황을 피하기 위해서다.

운영체제마다 이를 지원하는 인터페이스에 차이가 있으며, 대표적으로 `select`, `poll`, Linux의 `epoll`, BSD 계열의 `kqueue` 등이 있다.

> 각 인터페이스의 동작 원리와 차이점은 추후 별도의 글에서 다루고자 한다.

<br/>

#### <b>Redis에서의 I/O Multiplexing</b>

I/O Multiplexing을 활용하는 대표적인 사례로 Redis가 있다.

Redis는 여러 클라이언트와 연결을 맺고 데이터를 주고받는다. 초기 Redis는 하나의 메인 스레드에서 이러한 작업을 수행했는데, 어떻게 여러 클라이언트의 I/O를 효율적으로 처리할 수 있었을까?

Redis 공식 문서에서 클라이언트 연결 처리 방식을 살펴보면 다음과 같은 설명이 나온다.

> The client socket is put in the non-blocking state since Redis uses <b>multiplexing</b> and <b>non-blocking I/O</b>.<br />Redis는 <b>Multiplexing</b>과 <b>Non-blocking I/O</b>를 사용하므로 클라이언트 소켓을 Non-blocking 모드로 설정한다.<br />\[출처\] [Redis client handling](https://redis.io/docs/latest/develop/reference/clients/)

초기 Redis의 [Event Library](https://redis.io/docs/latest/operate/oss_and_stack/reference/internals/internals-rediseventlib/) 문서에서도 Blocking I/O의 문제를 언급하고 있다. 특정 소켓의 I/O 연산에서 서버가 블로킹된다면, 다른 클라이언트의 연결 요청을 수락할 수 없다는 것이다.

이를 해결하기 위해 Redis는 운영체제가 제공하는 I/O Multiplexing 기능을 활용하여 자체 이벤트 라이브러리인 `ae`를 구현했다. 이를 통해 하나의 스레드에서 여러 소켓의 I/O 준비 상태를 감시하고, 준비된 소켓에 대해 Non-blocking I/O 방식으로 데이터를 읽고 쓴다.

초기에는 `select`를 기반으로 구현했으며, 2009년 11월에는 다수의 클라이언트 연결에 대한 확장성을 높이기 위해 [epoll 지원](https://groups.google.com/g/redis-db/c/tSgU6e8VuNA)을 추가했다.

> <b>Redis의 스레드 구조 변화</b>
>
> 초기 Redis는 클라이언트의 연결 수락, 데이터 송수신, 명령 실행을 하나의 메인 스레드에서 수행했다.
>
> Redis 6.0부터는 메인 스레드가 담당하던 데이터 송수신 작업을 별도의 I/O 스레드가 분담할 수 있도록 하였다. 이후 Redis 8.0에서는 I/O 준비 상태를 감시하는 역할까지 분리하여, 각 I/O 스레드가 자신에게 할당된 소켓들을 직접 감시하도록 구조를 개선했다.
>
> 이처럼 스레드 구조는 변화했지만, 하나의 스레드에서 여러 소켓의 I/O를 효율적으로 처리해야 한다는 요구사항은 달라지지 않았다. 따라서 Redis는 멀티스레드 구조에서도 I/O Multiplexing과 Non-blocking I/O를 활용한다.
>
> \[출처\] [Redis 8.0-M03 is out. Even more performance & new features.](https://redis.io/blog/redis-8-0-m03-is-out-even-more-performance-new-features/)
{: .prompt-info }

<br/>

## 🌐 네트워크

앞에서는 운영체제에서 CPU와 I/O 자원을 효율적으로 활용하기 위한 Multiplexing을 살펴봤다.

네트워크에서는 어떤 문제를 해결하기 위해 Multiplexing을 활용하고 있을까?

### 1️⃣ Transport Layer에서의 Multiplexing & Demultiplexing

네트워크 통신에서 IP 주소를 통해 어느 호스트와 통신할 것인지 식별할 수 있다. 그렇다면 하나의 호스트에서 <b>여러 애플리케이션이 동시에 네트워크 통신을 수행</b>할 때, 어떻게 각각의 통신을 구분할 수 있을까?

<img src="/assets/img/posts/multiplexing-transport-mux-demux-original.svg" alt="전송 계층의 Multiplexing(N:1)과 Demultiplexing(1:N) — 소켓과 네트워크 계층 사이의 데이터 흐름" width="450" height="265">
_전송 계층의 Multiplexing(N:1)과 Demultiplexing(1:N) — 소켓과 네트워크 계층 사이의 데이터 흐름_

#### <b>TCP에서의 Multiplexing</b>

TCP의 초기 표준 문서인 [RFC 793 — Multiplexing](https://datatracker.ietf.org/doc/html/rfc793#section-1.5)에서는 다음과 같이 설명한다.

> To allow for many processes within a single Host to use TCP communication facilities simultaneously, the TCP provides a set of addresses or <b>ports</b> within each host.

하나의 호스트 내에서 여러 프로세스가 TCP 통신 기능을 동시에 이용할 수 있도록 <b>Port</b>라는 식별자를 제공한다는 것이다.

<b>송신 측</b>의 전송 계층(Transport Layer)에서는 여러 소켓으로부터 데이터를 전달받아, 각 통신 흐름을 식별할 수 있도록 헤더를 붙인 뒤 공통의 네트워크 계층(Network Layer)으로 전달한다. 이러한 과정을 <b>Multiplexing(다중화)</b>이라 한다.

#### <b>TCP에서의 Demultiplexing</b>

반대로 <b>수신 측</b>의 전송 계층에서는 네트워크 계층으로부터 데이터를 전달받아, IP 주소와 Port 등의 식별 정보를 바탕으로 해당 소켓에 전달한다. 이러한 과정을 <b>Demultiplexing(역다중화)</b>이라 한다.

<b>TCP에서 하나의 연결</b>은 통신하는 <b>출발지와 목적지의 IP 주소와 Port 번호의 조합</b>으로 식별된다. 이러한 네 가지 정보의 조합을 <b>`4-tuple`</b>이라 한다.

하나의 호스트에서 Redis 서버와 웹 서버가 각각 Port 6379와 Port 8080을 사용한다고 가정하자.

여러 클라이언트가 각 서버에 연결하면, 각각의 TCP 연결에 대응하는 소켓이 생성된다. 목적지 IP가 동일하더라도 목적지 Port가 다를 수 있으며, 동일한 Port를 사용하는 서버에 연결하더라도 출발지 IP 또는 Port가 다를 수 있다.

| Source IP | Source Port | Destination IP | Destination Port | 애플리케이션 |
| --- | --- | --- | --- | --- |
| 10.0.0.1 | 51000 | 10.0.0.3 | 6379 | Redis |
| 10.0.0.1 | 51001 | 10.0.0.3 | 6379 | Redis |
| 10.0.0.2 | 51000 | 10.0.0.3 | 6379 | Redis |
| 10.0.0.1 | 51000 | 10.0.0.3 | 8080 | 웹 서버 |

수신 측의 TCP는 이러한 네 가지 정보의 조합을 바탕으로 수신한 데이터가 어느 연결에 속하는지 판단하고, 해당 연결에 대응하는 소켓으로 데이터를 전달한다.

### 2️⃣ Application Layer에서의 Multiplexing - HTTP/2

지금까지 전송 계층에서 여러 소켓의 데이터를 다중화하고, 수신한 데이터를 각 소켓으로 역다중화하는 과정을 살펴봤다. 그렇다면 응용 계층(Application Layer)에서는 어떻게 <b>하나의 TCP 연결을 통해 여러 HTTP 요청/응답을 구분</b>하며 주고받을 수 있을까?

#### <b>HTTP/1.1: 연결은 재사용하지만 응답 순서는 지켜야 한다</b>

<img src="/assets/img/posts/multiplexing-http11-pipelining-hol.svg" alt="HTTP/1.1의 Non-Pipelining과 Pipelining에서 발생하는 요청 및 응답 대기 비교" width="550" height="507">
_HTTP/1.1의 Non-Pipelining과 Pipelining에서 발생하는 요청 및 응답 대기 비교_

HTTP/1.1에서는 지속 연결(Persistent Connection)을 기본으로 지원하여, 한 번 맺은 TCP 연결을 재사용할 수 있게 되었다. 하지만 <u>Non-Pipelining 방식</u>에서는 이전 요청에 대한 응답을 받아야 다음 요청을 전송할 수 있었다.

HTTP/1.1에서는 이전 응답을 기다리지 않고 여러 요청을 전송할 수 있는 <u>Pipelining 방식</u>도 지원했다. 하지만 HTTP/1.1에서는 응답을 요청 순서와 무관하게 받았을 때 어느 요청에 대한 응답인지 식별할 수 없다. 따라서 서버는 요청을 받은 순서대로 응답을 전송해야 했다. 이로 인해 앞선 응답의 지연이 이후 응답의 전송까지 지연시키는 <b>HOL(Head-of-Line) Blocking</b> 문제가 발생했다.

#### <b>HTTP/2: 메시지를 쪼개고 식별자를 붙여 교차 전송하자</b>

그렇다면 하나의 TCP 연결을 통해 여러 HTTP 요청/응답을 보다 효율적으로 주고받을 수는 없을까?

HTTP/2에서는 이를 위해 <b>요청의 다중화(Multiplexing of Requests)</b>를 지원한다.

<img src="/assets/img/posts/multiplexing-http2-multiplexing-demultiplexing.svg" alt="HTTP/2의 Multiplexing과 Demultiplexing" width="650" height="335">
_HTTP/2의 Multiplexing과 Demultiplexing_

<b>Stream: 요청과 응답을 독립적인 흐름으로 나누자</b>

HTTP/2의 공식 문서를 살펴보면, 요청의 다중화를 다음과 같이 설명한다.

> Multiplexing of requests is achieved by having <b>each HTTP request/response exchange</b> associated with <b>its own stream</b>. Streams are largely independent of each other, so a blocked or stalled request or response does not prevent progress on other streams.
>
> \[출처\] [RFC 9113 §2. HTTP/2 Protocol Overview](https://www.rfc-editor.org/rfc/rfc9113.html#section-2)

`Stream` 은 하나의 HTTP/2 연결 내에서 Frame을 주고받기 위한 독립적인 양방향 흐름이다.

각각의 HTTP 요청/응답 교환을 고유한 Stream에 대응시킴으로써 요청의 다중화를 구현한다. 각 Stream은 독립적으로 요청과 응답을 주고받으므로, 특정 요청의 처리가 늦어지더라도 다른 Stream의 응답까지 기다릴 필요는 없다.

<b>Frame: 메시지를 작은 단위로 전송하자</b>

각각의 요청/응답을 구분할 수 있더라도, 하나의 메시지를 모두 전송할 때까지 다른 메시지를 전송할 수 없다면 여전히 지연이 발생할 수 있다. 따라서 HTTP/2에서는 HTTP 메시지를 `Frame` 이라는 단위로 나누어 전송할 수 있도록 했다.

<b>Stream Identifier: 각 Frame이 속한 Stream을 구분하자</b>

서로 다른 Stream의 Frame을 교차 전송하려면 수신 측에서 각 Frame이 어느 Stream에 속하는지 구분할 수 있어야 한다. 이를 위해 Frame의 헤더에 `Stream Identifier` 라는 식별자를 포함한다.

수신 측에서는 Stream에 속하는 Frame의 Stream Identifier를 확인하여 해당 Stream으로 전달한다. 이러한 과정을 <b>Demultiplexing(역다중화)</b>이라 한다.

이처럼 <b>서로 다른 Stream의 Frame을 하나의 TCP 연결을 통해 교차 전송</b>함으로써 여러 HTTP 요청/응답 교환을 다중화할 수 있게 되었다.

> <b>HTTP/2에서 HOL Blocking은 완전히 해결되었을까?</b>
>
> HTTP/2는 Multiplexing을 통해 HTTP 계층에서 응답 전송 순서에 의해 발생하던 HOL Blocking 문제를 해결했다. 하지만 TCP는 데이터의 순차 전달을 보장하므로, 패킷 손실에 의해 발생하는 TCP 계층의 HOL Blocking 문제는 여전히 존재한다.
{: .prompt-info }

<br/>

## ✅ 정리

지금까지 운영체제와 네트워크에서 활용되는 네 가지 Multiplexing 유형을 살펴보았다. <br/> 각 유형의 다중화 대상과 공유 자원, 동작 방식을 정리하면 다음과 같다.

| 유형 | 다중화 대상(N) | 공유 자원(1) | 동작 방식 |
| --- | --- | --- | --- |
| CPU | 여러 스레드 | 하나의 CPU 코어 | CPU 실행 시간을 나누어 할당 |
| I/O | 여러 I/O 대상 | 하나의 스레드 | 여러 I/O 대상 감시 및 준비된 대상 식별 |
| Transport Layer | 여러 애플리케이션의 통신 | 네트워크 계층 | Port로 데이터 구분 및 전달 |
| HTTP/2 | 여러 HTTP 요청/응답 | 하나의 TCP 연결 | Stream ID 포함한 Frame 교차 전송 |

위 네 가지 Multiplexing 유형에서 다음과 같은 공통점을 발견할 수 있다.

- 여러 대상이 <b><span style="color:#20bf6b">하나의 자원을 공유</span></b>한다.
- 자원을 공유하면서도 <b><span style="color:#20bf6b">각 대상의 구분을 유지</span></b>한다.

분야마다 다중화 방식은 다르지만, 이를 통해 한정된 자원을 보다 효율적으로 활용할 수 있다.

이러한 공통점을 바탕으로 Multiplexing은 <b>여러 대상이 각자의 구분을 유지하면서 하나의 자원을 함께 사용하는 방식</b>으로 정리할 수 있다.

## 참고

- [Online Etymology Dictionary — Multiplex](https://www.etymonline.com/word/multiplex)
- [Linux manual page — select(2)](https://man7.org/linux/man-pages/man2/select.2.html)
- [Redis 8.0.0 — src/iothread.c](https://github.com/redis/redis/blob/8.0.0/src/iothread.c)
- James F. Kurose, Keith W. Ross, <i>Computer Networking: A Top-Down Approach</i>, 9th Edition, §3.2 Multiplexing and Demultiplexing — [저자 공개 강의 자료](https://gaia.cs.umass.edu/kurose_ross/videos/3/)
- [RFC 9293 — Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 6335 — Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335.html#section-3), §3
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html), §9.3, §9.3.2
