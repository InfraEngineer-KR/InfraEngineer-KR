<img width="100%" alt="네트워크 엔지니어 이민성 | Network & Infrastructure" src="https://capsule-render.vercel.app/api?type=waving&section=header&color=0:102647,100:087E91&height=220&text=%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%20%EC%97%94%EC%A7%80%EB%8B%88%EC%96%B4%20%EC%9D%B4%EB%AF%BC%EC%84%B1&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Network%20%C2%B7%20Infrastructure&descSize=21&descAlignY=57" />

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=transparent&height=78&text=%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%EB%A5%BC%20%EC%A4%91%EC%8B%AC%EC%9C%BC%EB%A1%9C%20IT%20%EC%9D%B8%ED%94%84%EB%9D%BC%20%EC%A0%84%EB%B0%98%EC%9D%84%20%EC%9D%B4%ED%95%B4%ED%95%A9%EB%8B%88%EB%8B%A4.&fontSize=32&fontColor=189DA5&fontAlignY=55&animation=fadeIn" alt="네트워크를 중심으로 IT 인프라 전반을 이해합니다." />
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
  <img src="https://cdn.simpleicons.org/cisco/1BA0D7" width="68" height="68" alt="Cisco CCNA 아이콘" />
  <h3>Cisco CCNA</h3>
  <b>200-301</b>
</td>
<td align="center" width="355">
  <img src="https://img.icons8.com/color/96/vmware.png" width="68" height="68" alt="VMware VCP-VVF 아이콘" />
  <h3>VMware VCP-VVF</h3>
  <b>Administrator</b>
</td>
</tr>
</table>

<br clear="both">

<table align="center">
<tr>
<td align="center" width="234">
  <img src="https://img.icons8.com/color/96/diploma.png" width="68" height="68" alt="정보처리기사 아이콘" />
  <h3>정보처리기사</h3>
</td>
<td align="center" width="234">
  <img src="https://img.icons8.com/color/96/linux.png" width="68" height="68" alt="리눅스마스터 1급 아이콘" />
  <h3>리눅스마스터 1급</h3>
</td>
<td align="center" width="234">
  <img src="https://img.icons8.com/color/96/source-code.png" width="68" height="68" alt="프로그래밍기능사 아이콘" />
  <h3>프로그래밍기능사</h3>
</td>
</tr>
</table>

<br clear="both">

# Projects

## 🏦 [핀코어뱅크](https://github.com/InfraEngineer-KR/bank-network-virtualization) · 금융 데이터센터 네트워크 이중화

**RAPA 최종 프로젝트** · 서울 주센터 및 대전 DR센터 설계 · 5인 팀

주센터 코어를 맡아 가상화 팀과 서버별 트래픽과 IP 대역을 정하고, Cisco Nexus 두 대를 vPC로 구성했습니다.

| 검증 항목 | 구성과 결과 |
| :--- | :--- |
| **링크 장애** | LACP Fast 적용 후 단일 회선을 끊었을 때 남은 경로로 통신이 복구되기까지 **약 3초**가 걸렸습니다. |
| **Keepalive 단절** | Peer-Link가 정상인 상태에서 Keepalive만 끊고 기존 통신이 유지되는 것을 확인했습니다. |
| **업무망 분리** | 계정계·정보계·관리망을 VRF로 나누고 각 라우팅 테이블에서 경로를 확인했습니다. |

`Cisco Nexus` `NX-OS` `vPC` `LACP` `VRF` · [네트워크 구성도 보기 ↗](https://github.com/InfraEngineer-KR/bank-network-virtualization#readme)

## 👶 [첫걸음](https://github.com/InfraEngineer-KR/BabyCare) · AIoT 신생아 케어 시스템

**성결대학교 졸업작품** · 센서 데이터와 실시간 영상을 보호자의 스마트폰에 전달하는 서비스

- **서버와 앱** · Node.js 서버와 Android 앱을 개발하고 Flask 분석 서버를 연동했습니다.
- **실시간 전송** · 온습도와 체온 변화는 Socket.IO로 앱에 전달하고, 카메라 영상은 HLS로 재생하도록 구성했습니다.
- **배포** · 서버를 Docker 이미지로 만들고 Kubernetes에 배포했습니다.

`Node.js` `Android` `MongoDB` `Docker` `Kubernetes` · [소스 코드 보기 ↗](https://github.com/InfraEngineer-KR/BabyCare)

# About

| 구분 | 내용 |
| :--- | :--- |
| 전공 | 성결대학교 정보통신공학과 |
| 교육 | 한국전파진흥협회(RAPA) 클라우드 보안 전문가 양성과정 · 1,000시간 |
| 수상 | 2025 성결대학교 졸업작품 기획 경진대회 최우수상 |
