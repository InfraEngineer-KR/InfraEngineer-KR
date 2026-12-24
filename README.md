<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=165&section=header&text=InfraEngineer-KR&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Network%20and%20Infrastructure%20Engineer%20%C2%B7%20Lee%20Minsung&descAlignY=62&descSize=16" width="100%" alt="InfraEngineer-KR · Network & Infrastructure Engineer | Lee Minsung"/>
</div>

### 안녕하세요, 네트워크 엔지니어 이민성입니다.

네트워크를 중심으로 **서버·가상화·보안·애플리케이션이 어떻게 연결되는지** 이해하고 있습니다.  
금융 데이터센터 프로젝트에서는 코어 이중화를 검증했고, 졸업작품에서는 센서 데이터가 서버를 거쳐 모바일 앱에 도달하는 과정까지 직접 구현했습니다.

### Certifications

<p align="left">
  <img alt="Cisco-CCNA (200-301)" src="https://img.shields.io/badge/Cisco--CCNA%20(200--301)-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white"/>
  <img alt="VMware-VCP-VVF Administrator" src="https://img.shields.io/badge/VMware--VCP--VVF%20Administrator-607078?style=for-the-badge&logo=vmware&logoColor=white"/>
  <img alt="정보처리기사" src="https://img.shields.io/badge/%EC%A0%95%EB%B3%B4%EC%B2%98%EB%A6%AC%EA%B8%B0%EC%82%AC-0052CC?style=for-the-badge"/>
  <img alt="리눅스마스터 1급" src="https://img.shields.io/badge/%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%201%EA%B8%89-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
  <img alt="프로그래밍기능사" src="https://img.shields.io/badge/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D%EA%B8%B0%EB%8A%A5%EC%82%AC-4B5563?style=for-the-badge"/>
</p>

## Projects

### 🏦 [핀코어뱅크](https://github.com/InfraEngineer-KR/bank-network-virtualization) · 금융 데이터센터 네트워크 이중화

**RAPA 최종 프로젝트** · 서울 주센터 및 대전 DR센터 설계 · 5인 팀

주센터 코어를 맡아 가상화 팀과 서버별 트래픽과 IP 대역을 정하고, Cisco Nexus 두 대를 vPC로 구성했습니다.

| 검증 항목 | 구성과 결과 |
| :--- | :--- |
| **링크 장애** | LACP Fast 적용 후 단일 회선을 끊었을 때 남은 경로로 통신이 복구되기까지 **약 3초**가 걸렸습니다. |
| **Keepalive 단절** | Peer-Link가 정상인 상태에서 Keepalive만 끊고 기존 통신이 유지되는 것을 확인했습니다. |
| **업무망 분리** | 계정계·정보계·관리망을 VRF로 나누고 각 라우팅 테이블에서 경로를 확인했습니다. |

`Cisco Nexus` `NX-OS` `vPC` `LACP` `VRF` · [네트워크 구성도 보기 ↗](https://github.com/InfraEngineer-KR/bank-network-virtualization#readme)

### 👶 [첫걸음](https://github.com/InfraEngineer-KR/BabyCare) · AIoT 신생아 케어 시스템

**성결대학교 졸업작품** · 센서 데이터와 실시간 영상을 보호자의 스마트폰에 전달하는 서비스

- **서버와 앱** · Node.js 서버와 Android 앱을 개발하고 Flask 분석 서버를 연동했습니다.
- **실시간 전송** · 온습도와 체온 변화는 Socket.IO로 앱에 전달하고, 카메라 영상은 HLS로 재생하도록 구성했습니다.
- **배포** · 서버를 Docker 이미지로 만들고 Kubernetes에 배포했습니다.

`Node.js` `Android` `MongoDB` `Docker` `Kubernetes` · [소스 코드 보기 ↗](https://github.com/InfraEngineer-KR/BabyCare)

## Tech Stack

**Networking & Security**

<p align="left">
  <img alt="Cisco IOS / FTD / ASA" src="https://img.shields.io/badge/Cisco%20IOS%20%2F%20FTD%20%2F%20ASA-1BA0D7?style=flat-square&logo=cisco&logoColor=white"/>
  <img alt="OSPF | BGP | EIGRP" src="https://img.shields.io/badge/OSPF%20%7C%20BGP%20%7C%20EIGRP-0A66C2?style=flat-square"/>
  <img alt="VRF | VLAN | HSRP/VRRP" src="https://img.shields.io/badge/VRF%20%7C%20VLAN%20%7C%20HSRP%2FVRRP-1E3A8A?style=flat-square"/>
  <img alt="IPSec VPN | DMVPN" src="https://img.shields.io/badge/IPSec%20VPN%20%7C%20DMVPN-0F766E?style=flat-square"/>
  <img alt="PNETLab | EVE-NG" src="https://img.shields.io/badge/PNETLab%20%7C%20EVE--NG-374151?style=flat-square"/>
</p>

**Virtualization, OS & Cloud**

<p align="left">
  <img alt="VMware vSphere / ESXi" src="https://img.shields.io/badge/VMware%20vSphere%20%2F%20ESXi-607078?style=flat-square&logo=vmware&logoColor=white"/>
  <img alt="vSAN | iSCSI" src="https://img.shields.io/badge/vSAN%20%7C%20iSCSI-475569?style=flat-square"/>
  <img alt="Rocky Linux" src="https://img.shields.io/badge/Rocky%20Linux-10B981?style=flat-square&logo=rockylinux&logoColor=white"/>
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white"/>
  <img alt="Windows Server" src="https://img.shields.io/badge/Windows%20Server-0078D6?style=flat-square&logo=windows&logoColor=white"/>
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
</p>

## About

| 구분 | 내용 |
| :--- | :--- |
| 전공 | 성결대학교 정보통신공학과 |
| 교육 | 한국전파진흥협회(RAPA) 클라우드 보안 전문가 양성과정 · 1,000시간 |
| 수상 | 2025 성결대학교 졸업작품 기획 경진대회 최우수상 |

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" width="100%" alt=""/>
</div>
