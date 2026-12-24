<img width="100%" alt="네트워크 엔지니어 이민성 | Network & Infrastructure" src="https://capsule-render.vercel.app/api?type=waving&section=header&color=0:102647,100:087E91&height=220&text=%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%20%EC%97%94%EC%A7%80%EB%8B%88%EC%96%B4%20%EC%9D%B4%EB%AF%BC%EC%84%B1&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Network%20%C2%B7%20Infrastructure&descSize=21&descAlignY=57" />

<p align="center">
  <img width="880" src="https://raw.githubusercontent.com/InfraEngineer-KR/InfraEngineer-KR/main/network-intro.svg" alt="네트워크를 중심으로 IT 인프라 전반을 이해합니다." />
</p>

<p align="center">금융 데이터센터의 코어 스위치부터 모바일 앱까지,<br>데이터가 오가는 경로를 직접 설계하고 장애 상황에서 검증했습니다.</p>

# Tech Stack

<h2 align="center">Network &amp; Security</h2>
<p align="center">
<img width="64" height="64" alt="cisco" src="https://cdn.simpleicons.org/cisco/1BA0D7" /> &nbsp; <img width="64" height="64" alt="switch" src="https://img.icons8.com/color/96/switch.png" /> &nbsp; <img width="64" height="64" alt="router" src="https://img.icons8.com/color/96/router.png" /> &nbsp; <img width="64" height="64" alt="firewall" src="https://img.icons8.com/color/96/firewall.png" />
</p>
<p align="center"><b>Cisco Nexus · Catalyst · ASA · IPsec VPN<br>vPC · VRF · VLAN · OSPF · BGP · VRRP</b></p>

<h2 align="center">Virtualization &amp; Cloud</h2>
<p align="center">
<img width="350" alt="Linux, Ubuntu, AWS, Docker, Kubernetes" src="https://skillicons.dev/icons?i=linux,ubuntu,aws,docker,kubernetes" />
</p>
<p align="center"><b>VMware vSphere · ESXi · vCenter · Linux · AWS · Docker · Kubernetes</b></p>

<h2 align="center">Server &amp; Tools</h2>
<p align="center">
<img width="350" alt="Node.js, MongoDB, Android Studio, Raspberry Pi, Git" src="https://skillicons.dev/icons?i=nodejs,mongodb,androidstudio,raspberrypi,git" />
</p>
<p align="center"><b>Node.js · MongoDB · Android Studio · Raspberry Pi · Git</b></p>

# Certifications

<table align="center">
<tr>
<td align="center" width="355">
  <a href="https://www.credly.com/org/cisco/badge/ccna"><img src="https://raw.githubusercontent.com/InfraEngineer-KR/InfraEngineer-KR/main/ccna-display.svg" width="152" alt="Cisco CCNA 공식 배지" /></a>
  <h3>Cisco CCNA</h3>
  <b>200-301</b>
</td>
<td align="center" width="355">
  <a href="https://www.broadcom.com/support/education/vmware/certification/vcp-vvf-administrator"><img src="https://images.credly.com/size/680x680/images/4be8f2a9-5236-4408-a63b-8ad9f1a3c132/blob" width="152" alt="VMware VCP-VVF Administrator 공식 배지" /></a>
  <h3>VMware VCP-VVF</h3>
  <b>Administrator</b>
</td>
</tr>
</table>

<br clear="both">

<table align="center">
<tr>
<td align="center" width="234">
  <img src="https://raw.githubusercontent.com/InfraEngineer-KR/InfraEngineer-KR/main/qualification-book.svg" height="112" alt="정보처리기사 국가기술자격증 표지 일러스트" />
  <h3>정보처리기사</h3>
</td>
<td align="center" width="234">
  <img src="https://img.icons8.com/color/96/linux.png" width="112" height="112" alt="리눅스마스터 1급 아이콘" />
  <h3>리눅스마스터 1급</h3>
</td>
<td align="center" width="234">
  <img src="https://raw.githubusercontent.com/InfraEngineer-KR/InfraEngineer-KR/main/qualification-book.svg" height="112" alt="프로그래밍기능사 국가기술자격증 표지 일러스트" />
  <h3>프로그래밍기능사</h3>
</td>
</tr>
</table>

<br clear="both">

# Projects

## 01　핀코어뱅크  ·  금융 데이터센터 네트워크

**RAPA 최종 프로젝트**　 /　5인 팀　 /　주센터 코어 설계·구축 및 장애 검증

### 회선 하나가 끊겼을 때, 통신은 약 3초 만에 복구됐습니다.

서울 주센터와 대전 재해복구센터를 연결하는 금융 인프라를 설계했습니다. 저는 가상화 팀과 서버별 통신 경로와 IP 대역을 정하고, 주센터의 Cisco Nexus 두 대를 vPC로 묶어 평상시에도 양쪽 회선을 사용할 수 있게 구성했습니다.

[![핀코어뱅크 네트워크 구성도](https://github.com/InfraEngineer-KR/bank-network-virtualization/raw/main/images/network-architecture.png)](https://github.com/InfraEngineer-KR/bank-network-virtualization/raw/main/images/network-architecture.png)

### 장애 조건별 테스트

| 테스트 | 확인 방법 | 실습 결과 |
| :--- | :--- | :--- |
| **회선 단절** | LACP Fast 적용 후 멤버 링크 하나를 끊고 통신 재개 시점 측정 | **약 3초 후 복구** |
| **Keepalive 단절** | Peer-Link가 정상인 상태로 Keepalive 경로만 차단 | **기존 통신 유지** |
| **라우팅 분리** | 계정계·정보계·관리망의 VRF별 라우팅 테이블 대조 | **업무망별 경로 분리 확인** |

<p align="center"><b><a href="https://github.com/InfraEngineer-KR/bank-network-virtualization">프로젝트 보기 ↗</a>　 ·　 <a href="https://github.com/InfraEngineer-KR/bank-network-virtualization/raw/main/images/network-architecture.png">네트워크 구성도 확대 ↗</a>　 ·　 <a href="https://github.com/InfraEngineer-KR/bank-network-virtualization/raw/main/images/virtualization-architecture.png">가상화 구성도 ↗</a></b></p>

<br>

## 02　첫걸음  ·  AIoT 신생아 케어 시스템

**성결대학교 졸업작품**　 /　Node.js 서버 · Android 앱 개발 및 Kubernetes 배포

### 센서 수치와 실시간 영상을 한 화면에서 확인하도록 만들었습니다.

보호자가 아기 주변의 온습도와 체온 변화를 보면서 카메라 영상도 확인할 수 있도록 서버와 앱을 연결했습니다. 데이터의 종류에 따라 전송 방식을 나누고, Flask 분석 결과를 Node.js 서버를 통해 앱에 전달했습니다.

[![첫걸음 시스템 구성도](https://github.com/InfraEngineer-KR/BabyCare/raw/main/assets/system_architecture.png)](https://github.com/InfraEngineer-KR/BabyCare/raw/main/assets/system_architecture.png)

### 데이터별 처리 방식

| 데이터 | 구현 방식 |
| :--- | :--- |
| **온습도·체온** | 센서 값이 바뀌면 Socket.IO로 Android 앱에 전달해 화면을 갱신했습니다. |
| **카메라 영상** | HLS로 영상을 전송하고 앱에서 스트림을 재생하도록 구현했습니다. |
| **분석 결과** | Node.js와 Flask를 연동해 앱에서 분석 결과를 확인할 수 있게 했습니다. |

서버를 Docker 이미지로 만들고 Kubernetes에 배포했습니다.

<p align="center"><b><a href="https://github.com/InfraEngineer-KR/BabyCare">프로젝트 보기 ↗</a>　 ·　 <a href="https://github.com/InfraEngineer-KR/BabyCare/tree/main/nodeserver">서버 코드 ↗</a>　 ·　 <a href="https://github.com/InfraEngineer-KR/BabyCare/tree/main/Android">Android 코드 ↗</a></b></p>

<br>

# About

| 구분 | 내용 |
| :--- | :--- |
| 전공 | 성결대학교 정보통신공학과 |
| 교육 | 한국전파진흥협회(RAPA) 클라우드 보안 전문가 양성과정 · 1,000시간 |
| 수상 | 2025 성결대학교 졸업작품 기획 경진대회 최우수상 |
