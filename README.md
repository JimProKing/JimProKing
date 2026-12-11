# JimProKing

### 만들어서 팔아 봤고, 뚫려 봤고, 그래서 지키는 쪽으로 온 개발자입니다.

혼자 앱 10여 개를 기획해 App Store와 Google Play에 출시했고, 그 앱이 해킹 피해를 입은 것을 계기로 보안으로 방향을 틀었습니다.
지금은 국가기관 전산 실무를 하면서, 공부한 것을 **취약 랩 · 탐지 도구 · 실습 교재**로 만들어 공개합니다.

| 지금 | 자격 | 집중 분야 |
| --- | --- | --- |
| 국가기관 전산 (요구분석 · 유지보수 · 테스트) | 정보보안기사 · 정보처리기사 | 웹/API 취약점 → 탐지 · 컨테이너 · 인프라 보안 |

**이 프로필에서 확인할 수 있는 것**

- **공격과 방어를 둘 다 만듭니다.** 일부러 취약하게 만든 게시판을 배포해 직접 뚫고, 여러 로그를 엮어 공격 흐름을 재구성하는 탐지 엔진도 만들었습니다.
- **끝까지 만들어 내놓습니다.** 스토어에 출시한 앱 10여 개, 지금 접속할 수 있는 웹 서비스 6개. 아래 표의 Live 링크로 바로 확인할 수 있습니다.
- **이해한 것을 남이 따라 할 수 있게 만듭니다.** 손필기 원본, 단계별 write-up, 그리고 종이와 펜만으로 암호를 계산해 보는 17부작 실습 교재.
- **다른 분야에서 건너왔습니다.** 화학공학 → 공정 엔지니어 → 1인 사업 → 공공 전산. 사용자, 운영자, 개발자의 자리를 모두 거쳤습니다.

---

## 먼저 보여 드리고 싶은 여섯 가지

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/JimProKing/aegis-cortex">aegis-cortex</a></b> · 탐지 엔진<br>
      <sub>인증 · 방화벽 · 프록시 · DNS · EDR 로그를 상관분석해 킬체인을 재구성하고 MITRE ATT&CK에 매핑합니다. IOC 매칭과 분석가용 리포트까지.</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/JimProKing/webhacking-bible-lab">webhacking-bible-lab</a></b> · 취약 랩 · <a href="https://web-production-debfb.up.railway.app/">Live</a><br>
      <sub>《웹 해킹 바이블》 문제 01–20을 실제로 공격해 볼 수 있게 만든 의도적 취약 게시판. SQLi · XSS · IDOR · 파일 업로드 · Command Injection.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="#종이와-펜으로-하는-암호학-17부작">종이와 펜으로 하는 암호학</a></b> · 실습 교재 17부작<br>
      <sub>《리얼월드 암호학》의 해시 · MAC · 블록 암호 · RSA · 서명 · TLS · 영지식 증명을 8비트로 줄여 손으로 계산합니다. 모듈마다 설명서, 자동 채점 실습지, 검산 노트북.</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/JimProKing/optical-qr-transfer">optical-qr-transfer</a></b> · 망분리 실험<br>
      <sub>네트워크 없이 화면의 QR과 카메라만으로 파일을 보냅니다. 에어갭 환경에서 데이터가 어떻게 빠져나갈 수 있는지를 직접 만들어 확인한 도구.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/JimProKing/subtitle-voice">subtitle-voice</a></b> · 접근성 웹앱<br>
      <sub>극장의 한글 자막을 카메라로 읽어 음성으로 들려줍니다. 영상은 기기 밖으로 나가지 않도록 설계했습니다.</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/JimProKing/AI-Study">AI-Study</a></b> · 딥러닝 완독 기록<br>
      <sub>《케라스 창시자에게 배우는 딥러닝》 전 20장. 205쪽 완독 가이드, 그림 공책, 직접 다시 돌린 예제 코드.</sub>
    </td>
  </tr>
</table>

---

## 손으로 쓰고, 직접 뚫어 보고, 도구로 남깁니다

저장소는 세 층으로 쌓입니다.

1. **손필기** — 강의 · 책 · 랩을 먼저 종이에 정리합니다. 원본 사진을 그대로 올립니다.
2. **실습 랩 · write-up** — 필기한 내용을 Burp, Docker, 파이썬으로 직접 재현하고 기록합니다.
3. **도구** — 반복하게 되는 일은 웹앱이나 스크립트로 만들어 배포합니다.

모든 저장소 README는 같은 형식입니다. 맨 위 표에서 **분류 · 상태 · 스택 · 바로 보기**를 확인할 수 있고, 맨 아래에 관련 저장소가 이어집니다.

---

## 모든 공부는 종이에서 시작합니다

아래는 각 저장소에 원본 그대로 올린 필기입니다. 사진을 누르면 해당 저장소로 이동합니다.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/docker-notes"><img src="https://raw.githubusercontent.com/JimProKing/docker-notes/main/notes/01-docker.jpg" alt="도커 기본기 손필기" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/docker-notes">docker-notes</a></b><br>
      <sub>namespace · cgroup · 이미지 레이어 · compose. 필기 4장 + 파이썬 예제</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/info-sec-memo"><img src="https://raw.githubusercontent.com/JimProKing/info-sec-memo/main/pages/page_001.webp" alt="정보보안기사 손글씨 요약" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/info-sec-memo">info-sec-memo</a></b><br>
      <sub>정보보안기사 기출을 손글씨로 압축한 82쪽. 웹에서 넘기며 암기</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/blockchain-security-notes"><img src="https://raw.githubusercontent.com/JimProKing/blockchain-security-notes/main/assets/handwritten-blockchain.jpg" alt="블록체인 보안 손필기" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/blockchain-security-notes">blockchain-security-notes</a></b><br>
      <sub>트랜잭션 · 컨트랙트 호출 · 재진입. 드림핵 워게임 #1335–#1341</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/File-Path-Traversal-simple"><img src="https://raw.githubusercontent.com/JimProKing/File-Path-Traversal-simple/main/notes/images/file-path-traversal.jpg" alt="Path Traversal 풀이 메모" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/File-Path-Traversal-simple">File-Path-Traversal-simple</a></b><br>
      <sub>PortSwigger 랩. Burp 화면 위에 손글씨로 흐름을 적은 풀이</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/Unprotected-Admin-Functionality-simple"><img src="https://raw.githubusercontent.com/JimProKing/Unprotected-Admin-Functionality-simple/main/images/unprotected-admin-8.png" alt="접근 통제 랩 풀이 메모" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/Unprotected-Admin-Functionality-simple">Unprotected-Admin-Functionality-simple</a></b><br>
      <sub>접근 통제 랩 5개. 수직·수평 권한 상승을 화면마다 주석</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/info-sec-memo"><img src="https://raw.githubusercontent.com/JimProKing/info-sec-memo/main/pages/page_004.webp" alt="정보보안기사 손글씨 요약 4쪽" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/info-sec-memo">info-sec-memo</a></b><br>
      <sub>시스템 · 네트워크 · 웹 · 법규를 과목별로 묶은 암기장</sub>
    </td>
  </tr>
</table>

---

## 길 잃지 않게 그린 프로젝트 지도

### 지키는 쪽 · 탐지 · 방어 · 인프라

| 저장소 | 한 줄 | 종류 | 바로 보기 |
| --- | --- | --- | --- |
| [aegis-cortex](https://github.com/JimProKing/aegis-cortex) | 인증·방화벽·프록시·DNS·EDR 로그를 상관분석해 킬체인을 재구성하고 ATT&CK로 매핑 | 도구 | — |
| [docker-notes](https://github.com/JimProKing/docker-notes) | 컨테이너 격리(namespace·cgroup)와 명령어를 손필기 + 파이썬 예제로 | 손필기 · 노트 | — |
| [optical-qr-transfer](https://github.com/JimProKing/optical-qr-transfer) | 네트워크 없이 화면 QR과 카메라만으로 파일 전송. 에어갭·망분리 실험 | 도구 | [시연 GIF](https://github.com/JimProKing/optical-qr-transfer#시연) |

### 뚫어 보는 쪽 · 웹 · API 보안 실습

| 저장소 | 한 줄 | 종류 | 바로 보기 |
| --- | --- | --- | --- |
| [webhacking-bible-lab](https://github.com/JimProKing/webhacking-bible-lab) | 《웹 해킹 바이블》 문제 01–20을 푸는 의도적 취약 게시판 | 실습 랩 | [Live](https://web-production-debfb.up.railway.app/) |
| [VulnBoard](https://github.com/JimProKing/VulnBoard) | 위 랩의 첫 버전. SQLi · Stored XSS · IDOR · 파일 업로드 · Command Injection | 실습 랩 | — |
| [sql-injection-lab](https://github.com/JimProKing/sql-injection-lab) | Flask/JSP로 취약 코드와 PreparedStatement 방어를 나란히 비교 | 실습 랩 | — |
| [api-hacking-notes](https://github.com/JimProKing/api-hacking-notes) | 《API 해킹의 모든 것》 기반. REST/GraphQL · BOLA · JWT · 퀴즈 | 학습 웹 | [Live](https://api-hacking-notes-production.up.railway.app/) |
| [Unprotected-Admin-Functionality-simple](https://github.com/JimProKing/Unprotected-Admin-Functionality-simple) | PortSwigger 접근 통제 랩 5개 풀이 + 점검 스크립트 | write-up · 손글씨 주석 | — |
| [File-Path-Traversal-simple](https://github.com/JimProKing/File-Path-Traversal-simple) | PortSwigger Path Traversal 풀이 + Burp 없이 재현하는 스크립트 | write-up · 손글씨 주석 | — |
| [dreamhack](https://github.com/JimProKing/dreamhack) | Dreamhack Path와 워게임. 관찰 → 가설 → 검증 순서로 기록 | 학습 기록 | — |
| [blockchain-security-notes](https://github.com/JimProKing/blockchain-security-notes) | 스마트 컨트랙트 · DeFi 보안. 손필기 + 워게임 풀이 | 손필기 · 학습 기록 | — |
| [google-hacking-notes](https://github.com/JimProKing/google-hacking-notes) | Google dork · GHDB 연산자와 내 서비스 노출 점검 패턴 | 노트 | — |

### 종이와 펜으로 하는 암호학 (17부작)

《리얼월드 암호학》의 개념을 컴퓨터 없이 손으로 계산하며 익히는 실습 교재입니다. 진짜 알고리즘과 구조는 같고 크기만 8비트 · 두 자리 수로 줄였습니다.
모듈마다 **설명서 · 브라우저에서 자동 채점되는 실습지 · 검산용 주피터 노트북**이 한 세트이고, 공격자 역할로 직접 깨 보는 공정이 들어 있습니다(길이 확장 공격, CBC 비트 뒤집기, 난수 재사용으로 개인 키 복구 등).

[01 해시](https://github.com/JimProKing/hashing_basics_study) · [02 MAC · HMAC](https://github.com/JimProKing/hmac_and_mac_study) · [03 대칭 암호화](https://github.com/JimProKing/symmetric_encryption_study) · [04 DH · RSA](https://github.com/JimProKing/asymmetric_encryption_study) · [05 비밀번호 해시](https://github.com/JimProKing/password_hashing_study) · [06 AEAD](https://github.com/JimProKing/authenticated_encryption_study) · [07 하이브리드 암호화](https://github.com/JimProKing/hybrid_encryption_study) · [08 디지털 서명](https://github.com/JimProKing/digital_signatures_study) · [09 영지식 증명 · 슈노어](https://github.com/JimProKing/schnorr_zkp_study) · [10 난수 · 키 파생](https://github.com/JimProKing/randomness_and_kdf_study) · [11 비밀 분산](https://github.com/JimProKing/secret_sharing_study) · [12 TLS · 래칫](https://github.com/JimProKing/tls_and_ratchet_study) · [13 OTP](https://github.com/JimProKing/otp_and_auth_study) · [14 머클 트리 · 작업 증명](https://github.com/JimProKing/merkle_and_pow_study) · [15 사이드채널](https://github.com/JimProKing/side_channel_study) · [16 해시 기반 서명](https://github.com/JimProKing/hash_based_signature_study) · [17 동형 암호](https://github.com/JimProKing/homomorphic_study)

### 지금 배우는 중 · AI · 컨테이너

| 저장소 | 한 줄 | 종류 |
| --- | --- | --- |
| [AI-Study](https://github.com/JimProKing/AI-Study) | 《케라스 창시자에게 배우는 딥러닝》 전 20장 완독 가이드와 그림 공책 | 학습 기록 |
| [ai-basics-notes](https://github.com/JimProKing/ai-basics-notes) · [mnist-keras-notes](https://github.com/JimProKing/mnist-keras-notes) | 책의 숫자를 내 PC에서 다시 재고, 필기와 코드를 한 줄씩 맞춘 기록 | 손필기 · 노트 |
| [whisper-local-notes](https://github.com/JimProKing/whisper-local-notes) | 로컬 Whisper tiny/base 비교와 한국어 회의 전사 | 실험 노트 |
| [k8s-notes](https://github.com/JimProKing/k8s-notes) | 도커 · 쿠버네티스 책 세 권의 그림 노트와 손필기 | 손필기 · 노트 |
| [seh-overflow-lab](https://github.com/JimProKing/seh-overflow-lab) | SEH 기반 버퍼 오버플로를 x32dbg로 따라가는 실습 | 실습 랩 |

### 공부한 것을 남도 쓸 수 있게 · 자격 · 교육 도구

| 저장소 | 한 줄 | 종류 | 바로 보기 |
| --- | --- | --- | --- |
| [info-sec-memo](https://github.com/JimProKing/info-sec-memo) | 정보보안기사 손글씨 요약 82쪽을 웹에서 넘기며 암기 | 손필기 · 웹 | [Live](https://web-production-b5e1a.up.railway.app/) |
| [security-exam-study](https://github.com/JimProKing/security-exam-study) | 정보보안기사 실기 단답·서술·실무형을 숨김/펼침으로 연습 | 웹 | — |
| [aegis-protocol](https://github.com/JimProKing/aegis-protocol) | CIA부터 탐지·대응까지 10개 작전으로 판단력을 훈련하는 브라우저 게임 | 교육 게임 | — |

### 누군가 실제로 쓰는 것 · 제품 · 접근성

| 저장소 | 한 줄 | 종류 | 바로 보기 |
| --- | --- | --- | --- |
| [subtitle-voice](https://github.com/JimProKing/subtitle-voice) | 극장 한글 자막을 카메라로 읽어 기기 TTS로 들려주는 접근성 웹앱. 영상은 기기를 떠나지 않음 | 웹앱 | — |
| [spatial-perception-training](https://github.com/JimProKing/spatial-perception-training) | 정육면체 전개도 · 쌓기나무 3D 연습 게임. Windows 설치파일 배포 | 데스크톱 앱 | — |
| [cube-net-lab](https://github.com/JimProKing/cube-net-lab) | 정육면체를 접고 펼치며 전개도 11종을 확인하는 웹앱 | 웹앱 | — |
| [brush-zombie-fps](https://github.com/JimProKing/brush-zombie-fps) | 붓을 던지는 1인칭 미니 게임 (Three.js + Electron) | 게임 | — |
| [portfolio-youngchan](https://github.com/JimProKing/portfolio-youngchan) | 개인 소개 웹사이트 | 웹 | [Live](https://web-production-d48cbf.up.railway.app/) |

### 숫자를 읽는 도구 · 데이터 · 핀테크

| 저장소 | 한 줄 | 종류 | 바로 보기 |
| --- | --- | --- | --- |
| [xrp-dashboard](https://github.com/JimProKing/xrp-dashboard) | XRPL 온체인 · 거래소 거래량 · 김치 프리미엄 · 실시간 차트 | 대시보드 | [Live](https://web-production-7a41a.up.railway.app/) |
| [elliott-wave-scanner](https://github.com/JimProKing/elliott-wave-scanner) | 바이낸스 상위 종목 엘리어트 파동 스캐너. GitHub Actions로 4시간마다 갱신 | 도구 | — |
| [longshort-han-nune](https://github.com/JimProKing/longshort-han-nune) | BTC·ETH·XRP 롱/숏 비율 · 지지선 · 진입/손절 시나리오 | 웹앱 | [Live](https://web-production-e7d0f.up.railway.app/) |
| [xrpl_examples](https://github.com/JimProKing/xrpl_examples) | XRPL 기능별 파이썬 예제 12개 (지갑 · 송금 · DEX · NFT · 에스크로) | 예제 | — |
| [elliott-wave-stock-recommender](https://github.com/JimProKing/elliott-wave-stock-recommender) | KOSPI·KOSDAQ 거래대금 상위 종목 파동 점수화 | 도구 | — |

### 혼자 만들어 스토어에 올린 앱 · Flutter (짐앱)

교육 · 자격 대비 앱 10여 개를 기획부터 App Store / Google Play 출시·판매까지 혼자 운영했습니다.  
소스 일부: [MiracleMorning](https://github.com/JimProKing/MiracleMorning) · [Legend_Of_Eng_Basic](https://github.com/JimProKing/Legend_Of_Eng_Basic) · [LOC_ProcessControll](https://github.com/JimProKing/LOC_ProcessControll)

<p align="center">
  <img src="assets/app-store.jpg" alt="App Store Connect 앱 목록" width="48%">
  <img src="assets/play-store.jpg" alt="Google Play Console 앱 목록" width="48%">
</p>

<details>
<summary><b>기초 · 연습 저장소</b> (파이썬 · 백엔드 · 자료구조, 펼쳐 보기)</summary>

| 저장소 | 한 줄 |
| --- | --- |
| [python-data-structures](https://github.com/JimProKing/python-data-structures) | 학부 교과서 방식의 자료구조 구현 + 복잡도 + 테스트 |
| [data_structure](https://github.com/JimProKing/data_structure) | 자료구조 · 알고리즘 챕터별 구현 |
| [Cording_Test](https://github.com/JimProKing/Cording_Test) | 코딩테스트 유형별 풀이 (그리디 · 탐색 · 정수론) |
| [Event_Planner_with_fastapi](https://github.com/JimProKing/Event_Planner_with_fastapi) | FastAPI + SQLModel 이벤트 플래너 |
| [FastAPI_PY_PRA](https://github.com/JimProKing/FastAPI_PY_PRA) | 《파이썬 FastAPI 개발 입문》 실습 + Docker 이미지 |
| [FastAPI_Real](https://github.com/JimProKing/FastAPI_Real) | FastAPI 단계별 학습 계획 (LV1–LV5) |
| [Simple_Sleep_tracking](https://github.com/JimProKing/Simple_Sleep_tracking) | FastAPI + Supabase 수면 기록 앱 |
| [Django_first](https://github.com/JimProKing/Django_first) | Django 튜토리얼(polls)과 크롤링 모듈 |
| [Web_Crawling](https://github.com/JimProKing/Web_Crawling) | Playwright로 쇼핑 트렌드 수집 → 워드 리포트 자동 생성 |
| [market_capitalization_analysis](https://github.com/JimProKing/market_capitalization_analysis) | 네이버 증권 시가총액 수집 · 분석 |
| [Naver_Shopping_Related_Keyword](https://github.com/JimProKing/Naver_Shopping_Related_Keyword) | 네이버 쇼핑 검색 API로 연관 키워드 수집 |
| [OCR_Pra](https://github.com/JimProKing/OCR_Pra) | EasyOCR 문자 인식 + Streamlit 번역 웹앱 |
| [QR_Python](https://github.com/JimProKing/QR_Python) | vCard 명함 QR에 사진 넣기 |
| [image_collage_py](https://github.com/JimProKing/image_collage_py) | 사진 40장 콜라주 + 한글 워터마크 |
| [Card_Log_Practice](https://github.com/JimProKing/Card_Log_Practice) | 카드 명세서 통합 · 월별 지출 시각화 |
| [Example_of_Visualizing_Data](https://github.com/JimProKing/Example_of_Visualizing_Data) | 폴더 크기 데이터 막대그래프 시각화 |
| [Measuring-folder-size-Program_Python](https://github.com/JimProKing/Measuring-folder-size-Program_Python) | pathlib 재귀 디렉터리 용량 분석기 |
| [XRP-Pra](https://github.com/JimProKing/XRP-Pra) · [XRPL_Basic_Web](https://github.com/JimProKing/XRPL_Basic_Web) | XRPL 첫 실습 노트북과 지갑 조회 웹 (보관) |
| [three-dimensional_figure](https://github.com/JimProKing/three-dimensional_figure) | Plotly 입체도형 시각화 |
| [pinkmiya](https://github.com/JimProKing/pinkmiya) | 바이브 코딩 시연용 Flask 쇼핑몰 데모 |
| [Legend_Of_Eng_Basic](https://github.com/JimProKing/Legend_Of_Eng_Basic) · [LOC_ProcessControll](https://github.com/JimProKing/LOC_ProcessControll) · [MiracleMorning](https://github.com/JimProKing/MiracleMorning) | 출시 앱 Flutter 소스 |
| [PersonalInfo](https://github.com/JimProKing/PersonalInfo) | 출시 앱 개인정보처리방침 페이지 |
| [Python_AllInOne](https://github.com/JimProKing/Python_AllInOne) · [React_With_TS](https://github.com/JimProKing/React_With_TS) · [streamlit_Pra](https://github.com/JimProKing/streamlit_Pra) | 연습용 빈 저장소 (예정) |

</details>

---

## 화학공장에서 보안까지, 걸어온 길

| 단계 | 무엇을 했고 무엇을 얻었나 |
| --- | --- |
| 화학공학 전공 → 공정 엔지니어 | 현장의 반복 작업을 줄이려고 자동화 프로그램을 만들다가 개발이 적성임을 알게 됨 |
| 1인 사업자 (짐앱) | Flutter 교육 앱 10여 개를 기획 · 개발 · 출시 · 판매까지 혼자 운영. 제품을 끝까지 책임지는 경험 |
| 전환점 | 출시한 앱이 해킹 피해를 입음. 만드는 것만으로는 부족하다는 것을 겪고 보안 공부를 시작 |
| 국가기관 전산직 | 업무 시스템의 요구분석 · 유지보수 · 테스트. 정보보안기사 취득 |
| 지금 | 실무와 병행해 웹 · API 보안 실습, 탐지 도구, 학습 교재를 만들어 공개 |

## 지금 손에 익은 기술

| 영역 | |
| --- | --- |
| 보안 | 웹/API 취약점(SQLi · XSS · IDOR · 접근 통제 · Path Traversal · SSRF), Burp Suite, 취약 랩 설계, 로그 상관분석 · IOC · ATT&CK, 암호 프리미티브의 동작 원리와 오용 사례 |
| 인프라 | Docker · Docker Compose, Linux, GitHub Actions, Railway 배포 |
| 언어 | Python, Java, JavaScript, Dart, SQL |
| 업무 스택 | Java · Spring · JSP · WebSquare · DB2 · XML 전문 · 형상관리 · 테스트 |
| 백엔드 | FastAPI, Flask, Django, Express, SQLite |
| 제품 | 기획 → 개발 → 스토어 출시 → 운영을 혼자 해 본 경험, Flutter 앱 10여 개 |

## 함께 일할 이야기는 여기로

- Email: caramel2516@naver.com
- KakaoTalk: caramel112
- Blog (취약점분석): https://jimmy1592.tistory.com/m/category/%EC%A0%95%EB%B3%B4%EB%B3%B4%EC%95%88/%EC%B7%A8%EC%95%BD%EC%A0%90%EB%B6%84%EC%84%9D

<sub>제 담당 업무 시스템과 미공개 취약점 내용은 공유하지 않습니다.</sub>

---

<details>
<summary><b>English</b></summary>

**JimProKing** — I built and sold products, got one of them hacked, and moved to the defending side.

Chemical engineering → plant process engineer → indie developer (10+ Flutter apps shipped to the App Store and Google Play) → IT engineer at a national institution. I hold the Korean *Information Security Engineer* certification, and I publish what I study as vulnerable labs, detection tooling and hands-on course material.

- **Defensive tooling:** aegis-cortex (multi-source log correlation, IOC matching, ATT&CK mapping), optical-qr-transfer (air-gapped file transfer experiment)
- **Labs:** webhacking-bible-lab (live), VulnBoard, sql-injection-lab, api-hacking-notes, dreamhack, seh-overflow-lab
- **Course material:** a 17-part pen-and-paper cryptography series (hashing, MAC, block ciphers, RSA, signatures, TLS, zero-knowledge proofs), each with a guide, an auto-graded worksheet and a notebook
- **Handwritten notes:** docker-notes, k8s-notes, info-sec-memo (82 pages), PortSwigger write-ups with annotated screenshots
- **Shipping:** 10+ mobile apps, several live web apps on Railway, GitHub Actions pipelines

Contact: caramel2516@naver.com

</details>
