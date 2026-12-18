### JimProKing

현재 국가기관 전산직으로 업무 시스템의 요구분석 · 유지보수 · 테스트를 맡고 있다. 실무와 병행해 **취약점 분석**(리눅스 백도어 · 메모리 취약점 · 웹 파서 경계 · CVE)을 파고들며, 분석한 것을 **재현 랩 · 블로그 분석 글 · 영상 강의** 세 갈래로 공개하고 있다. 정보보안기사 · 정보처리기사를 보유하고 있으며, Anthropic Claude Cyber Verification Program(CVP) 승인을 받았다.

화학공학을 전공하고 공정 엔지니어로 일하다 현장 반복 작업을 줄이는 자동화 프로그램을 만들며 개발을 시작했다. 이후 1인 사업자(짐앱)로 교육 · 자격 대비 앱 10여 개를 기획부터 App Store / Google Play 출시 · 판매까지 혼자 운영했고, 출시한 앱이 해킹 피해를 입은 것을 계기로 보안으로 방향을 틀었다. 모든 공부는 종이에 먼저 손으로 정리하고, 원본 필기를 그대로 저장소에 올린다. 최근에는 같은 방식으로 **딥러닝**을 공부해, 책 한 권을 코드에서 바로 찾아 쓰는 사전으로 다시 엮었다.

[![Deep Learning Badge](https://img.shields.io/badge/NEW-딥러닝_객체_사전-7C3AED?style=flat-square&logo=keras&logoColor=white)](https://jimproking.github.io/deep-learning-object-dictionary/)
[![Blog Badge](https://img.shields.io/badge/Blog-디지털서당_취약점분석-black?style=flat-square&logo=tistory&logoColor=white)](https://jimmy1592.tistory.com/m/category/%EC%A0%95%EB%B3%B4%EB%B3%B4%EC%95%88/%EC%B7%A8%EC%95%BD%EC%A0%90%EB%B6%84%EC%84%9D)
[![YouTube Badge](https://img.shields.io/badge/YouTube-디지털서당-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@%EB%94%94%EC%A7%80%ED%84%B8%EC%84%9C%EB%8B%B9-666)
[![Email Badge](https://img.shields.io/badge/Email-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:caramel2516@naver.com)
[![KakaoTalk Badge](https://img.shields.io/badge/KakaoTalk-caramel112-FFCD00?style=flat-square&logo=kakaotalk&logoColor=black)](#연락처)

### 딥러닝 객체 사전 · 최신작

> 딥러닝 책 한 권을 장(章) 순서가 아니라 **코드에서 만나는 이름 그대로**, **객체 40개 · 모듈 320개**로 다시 엮었다.

<a href="https://jimproking.github.io/deep-learning-object-dictionary/"><img src="https://raw.githubusercontent.com/JimProKing/deep-learning-object-dictionary/main/docs/img/hero.png" alt="딥러닝 객체 사전" width="100%"></a>

<p align="center">
  <b><a href="https://jimproking.github.io/deep-learning-object-dictionary/">바로 보기</a></b> ·
  <a href="https://github.com/JimProKing/deep-learning-object-dictionary">GitHub</a> ·
  <a href="https://jimmy1592.tistory.com/101">소개 글</a>
</p>

- **모듈 하나 = 개념 하나 = 화면 한 장.** 제목이 곧 결론이고, 모든 모듈이 `제목(결론) → 핵심 한 줄 → 암산되는 숫자 예시 → 코드 줄별 해설 → 착각 주의` 순서로 같다
- **설명 대신 숫자.** 브로드캐스팅은 두 줄, 합성곱은 4×4 격자, 어텐션은 `점곱 → softmax → 가중합` 숫자 세 줄로 따라간다
- **노트 · 마인드맵 · 실습설명서.** 손필기 61장에서 개념으로, 개념에서 코드로 넘어가고, 객체마다 먼저 알아야 할 것과 다음에 열리는 것을 선으로 잇는다
- **범위.** 텐서의 대괄호 세는 법부터 CNN · RNN · 트랜스포머 · LoRA/RAG · VAE · 디퓨전까지. 순수 HTML · CSS · JS로 만들어 설치나 로그인 없이 열린다

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="https://raw.githubusercontent.com/JimProKing/deep-learning-object-dictionary/main/docs/img/f4.png" alt="shape (256, 256, 3)" width="100%">
      <br><sub><b>shape</b> · 256×256 숫자판 3장</sub>
    </td>
    <td width="33%" valign="top">
      <img src="https://raw.githubusercontent.com/JimProKing/deep-learning-object-dictionary/main/docs/img/f2.png" alt="합성곱" width="100%">
      <br><sub><b>합성곱</b> · 창을 밀며 곱해서 더하기</sub>
    </td>
    <td width="33%" valign="top">
      <img src="https://raw.githubusercontent.com/JimProKing/deep-learning-object-dictionary/main/docs/img/f3.png" alt="어텐션" width="100%">
      <br><sub><b>어텐션</b> · 수식 없이 숫자 세 줄</sub>
    </td>
  </tr>
</table>

### 취약점 분석 대표작

> 분석 하나를 **블로그 글(원리) → GitHub 랩(재현) → 유튜브(시연)** 세 가지로 남긴다.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=zB_IhpnO8E4"><img src="https://img.youtube.com/vi/zB_IhpnO8E4/hqdefault.jpg" alt="BPFDoor 탐지 실습 영상" width="100%"></a>
      <br><b>bpfdoor-lab 🔒 · 포트를 열지 않는 리눅스 백도어</b>
      <br><sub>2025 SKT 침해에 쓰인 BPFDoor를 무해한 시뮬레이터로 재현하고, 소켓 · 바이너리 · 프로세스 점검 스크립트로 탐지 (Docker)</sub>
      <br><sub>※ 레포는 private이며, 간단한 시연과 설명만 블로그 · 유튜브에 공개</sub>
      <br><sub><a href="https://jimmy1592.tistory.com/97">블로그 분석</a> · <a href="https://www.youtube.com/watch?v=zB_IhpnO8E4">영상</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=ILNBQrYn424"><img src="https://img.youtube.com/vi/ILNBQrYn424/hqdefault.jpg" alt="SEH 오버플로 실습 영상" width="100%"></a>
      <br><b><a href="https://github.com/JimProKing/seh-overflow-lab">seh-overflow-lab</a> · 예외 처리기를 가로채 계산기 띄우기</b>
      <br><sub>SEH 레코드 덮어쓰기 → POP POP RET → 셸코드 실행을 x32dbg로 한 단계씩 확인, GS · SafeSEH · SEHOP · DEP · ASLR을 하나씩 켜며 무엇이 어디를 막는지 검증</sub>
      <br><sub><a href="https://jimproking.github.io/seh-overflow-lab/">인터랙티브 설명서</a> · <a href="https://jimmy1592.tistory.com/78">블로그 일지</a> · <a href="https://www.youtube.com/watch?v=ILNBQrYn424">영상</a></sub>
    </td>
  </tr>
</table>

- 2026.12 : [type-confusion-lab](https://github.com/JimProKing/type-confusion-lab) : 오버플로 없이 종류 검사 한 줄이 빠져 EIP가 넘어가는 과정, 정보 누출로 ASLR 우회까지 ([설명서](https://jimproking.github.io/type-confusion-lab/) · [블로그](https://jimmy1592.tistory.com/95) · [영상](https://www.youtube.com/watch?v=AUedIVZ2S4U))
- 2026.12 : [sqli-xss-parser-boundary-lab](https://github.com/JimProKing/sqli-xss-parser-boundary-lab) : SQLite 바이트코드 · HTML 토크나이저 · 유니코드 정규화로 데이터가 명령어가 되는 순간을 관찰하고 AST로 교정 검증 ([블로그](https://jimmy1592.tistory.com/98) · [영상](https://www.youtube.com/watch?v=SVAWtHO4-Lw))
- 2026.12 : [CVE-2026-47499](https://jimmy1592.tistory.com/93) : 게스트 VM이 호스트 GPU 드라이버의 "선 밖"을 읽는 NVIDIA vGPU 취약점 분석 (블로그)
- 2026.12 : [CVE-2025-29867](https://jimmy1592.tistory.com/83) : 한컴오피스 한워드 .doc 파서 Type Confusion 분석 (블로그)

<sub>전체 분석 글: <a href="https://jimmy1592.tistory.com/m/category/%EC%A0%95%EB%B3%B4%EB%B3%B4%EC%95%88/%EC%B7%A8%EC%95%BD%EC%A0%90%EB%B6%84%EC%84%9D">디지털서당 · 취약점분석</a> · 영상: <a href="https://www.youtube.com/@%EB%94%94%EC%A7%80%ED%84%B8%EC%84%9C%EB%8B%B9-666">YouTube 디지털서당</a></sub>

### 경력

- 현    재 : 국가기관 전산직 (요구분석 · 유지보수 · 테스트, Java · Spring · JSP · WebSquare · DB2)
- 이    전 : 짐앱 1인 사업자 (Flutter 교육 앱 10여 개 기획 · 개발 · 출시 · 판매)
- 이    전 : 화학 공정 엔지니어 (현장 반복 작업 자동화 프로그램 개발)

### 자격

- 정보보안기사
- 정보처리기사
- Anthropic Claude Cyber Verification Program(CVP) 승인
- 사무자동화산업기사
- 컴퓨터활용능력 1급
- 한국사능력검정시험 2급
- TOEIC 850
- OPIc IH

### 보안 도구

- 2026.08 : [optical-qr-transfer](https://github.com/JimProKing/optical-qr-transfer) : 네트워크 없이 화면 QR과 카메라만으로 파일 전송, 에어갭 · 망분리 실험 ([시연 GIF](https://github.com/JimProKing/optical-qr-transfer#시연))
- 2026.07 : [aegis-cortex](https://github.com/JimProKing/aegis-cortex) : 인증 · 방화벽 · 프록시 · DNS · EDR 로그 상관분석으로 킬체인 재구성, MITRE ATT&CK 매핑, IOC 매칭, 분석가용 리포트

### 웹 해킹 랩 · Write-up

- 2026.08 : [File-Path-Traversal-simple](https://github.com/JimProKing/File-Path-Traversal-simple) : PortSwigger Path Traversal 풀이 + Burp 없이 재현하는 스크립트 (손글씨 주석)
- 2026.08 : [Unprotected-Admin-Functionality-simple](https://github.com/JimProKing/Unprotected-Admin-Functionality-simple) : PortSwigger 접근 통제 랩 5개 풀이 + 점검 스크립트 (손글씨 주석)
- 2026.08 : [dreamhack](https://github.com/JimProKing/dreamhack) : Dreamhack Path와 워게임, 관찰 → 가설 → 검증 순서로 기록
- 2026.08 : [blockchain-security-notes](https://github.com/JimProKing/blockchain-security-notes) : 스마트 컨트랙트 · DeFi 보안 손필기 + 드림핵 워게임 #1335–#1341 풀이
- 2026.08 : [google-hacking-notes](https://github.com/JimProKing/google-hacking-notes) : Google dork · GHDB 연산자와 내 서비스 노출 점검 패턴
- 2026.07 : [api-hacking-notes](https://github.com/JimProKing/api-hacking-notes) : 《API 해킹의 모든 것》 기반 REST/GraphQL · BOLA · JWT · 퀴즈 ([Live](https://api-hacking-notes-production.up.railway.app/))
- 2026.06 : [webhacking-bible-lab](https://github.com/JimProKing/webhacking-bible-lab) : 《웹 해킹 바이블》 문제 01–20을 실제로 공격해 보는 의도적 취약 게시판 ([Live](https://web-production-debfb.up.railway.app/))
- 2026.06 : [VulnBoard](https://github.com/JimProKing/VulnBoard) : 위 랩의 첫 버전, SQLi · Stored XSS · IDOR · 파일 업로드 · Command Injection
- 2026.06 : [sql-injection-lab](https://github.com/JimProKing/sql-injection-lab) : Flask/JSP로 취약 코드와 PreparedStatement 방어를 나란히 비교

### 종이와 펜으로 하는 암호학 (17부작)

《리얼월드 암호학》의 개념을 8비트 · 두 자리 수로 줄여 컴퓨터 없이 손으로 계산하는 실습 교재. 모듈마다 설명서 · 자동 채점 실습지 · 검산용 주피터 노트북이 한 세트이며, 길이 확장 공격 · CBC 비트 뒤집기 · 난수 재사용 개인 키 복구 등 공격자 역할 공정이 들어 있다. (2026.12)

- [01 해시](https://github.com/JimProKing/hashing_basics_study) · [02 MAC · HMAC](https://github.com/JimProKing/hmac_and_mac_study) · [03 대칭 암호화](https://github.com/JimProKing/symmetric_encryption_study) · [04 DH · RSA](https://github.com/JimProKing/asymmetric_encryption_study) · [05 비밀번호 해시](https://github.com/JimProKing/password_hashing_study) · [06 AEAD](https://github.com/JimProKing/authenticated_encryption_study)
- [07 하이브리드 암호화](https://github.com/JimProKing/hybrid_encryption_study) · [08 디지털 서명](https://github.com/JimProKing/digital_signatures_study) · [09 영지식 증명 · 슈노어](https://github.com/JimProKing/schnorr_zkp_study) · [10 난수 · 키 파생](https://github.com/JimProKing/randomness_and_kdf_study) · [11 비밀 분산](https://github.com/JimProKing/secret_sharing_study) · [12 TLS · 래칫](https://github.com/JimProKing/tls_and_ratchet_study)
- [13 OTP](https://github.com/JimProKing/otp_and_auth_study) · [14 머클 트리 · 작업 증명](https://github.com/JimProKing/merkle_and_pow_study) · [15 사이드채널](https://github.com/JimProKing/side_channel_study) · [16 해시 기반 서명](https://github.com/JimProKing/hash_based_signature_study) · [17 동형 암호](https://github.com/JimProKing/homomorphic_study)
- 번외 : [sha256](https://github.com/JimProKing/sha256) : `"CAT"`의 패딩 → 메시지 스케줄 → 64라운드 → 최종 해시까지 모든 중간값을 손계산하고, 아무 문자열이나 넣어 단계별로 다시 돌려 보는 페이지 ([직접 넣어 보기](https://jimproking.github.io/sha256/blog.html))

### 학습 기록 · 손필기

- 2026.12 : [deep-learning-object-dictionary](https://github.com/JimProKing/deep-learning-object-dictionary) : 아래 AI-Study 필기를 객체 40개 · 모듈 320개로 재구성한 사전 ([바로 보기](https://jimproking.github.io/deep-learning-object-dictionary/) · [소개 글](https://jimmy1592.tistory.com/101))
- 2026.12 : [prompt-vocab-study](https://github.com/JimProKing/prompt-vocab-study) : 《AI 프롬프트 어휘 사전》의 어휘 100개를 여섯 칸 작업 명세서로 정리하고, 효과가 정말 있는지 실험 100건으로 확인
- 2026.11 : [AI-Study](https://github.com/JimProKing/AI-Study) : 《케라스 창시자에게 배우는 딥러닝》 전 20장, 205쪽 완독 가이드 · 그림 공책 · 예제 코드
- 2026.11 : [ai-basics-notes](https://github.com/JimProKing/ai-basics-notes) · [mnist-keras-notes](https://github.com/JimProKing/mnist-keras-notes) : 책의 숫자를 내 PC에서 다시 재고, 필기와 코드를 한 줄씩 맞춘 기록
- 2026.11 : [whisper-local-notes](https://github.com/JimProKing/whisper-local-notes) : 로컬 Whisper tiny/base 비교와 한국어 회의 전사
- 2026.11 : [k8s-notes](https://github.com/JimProKing/k8s-notes) : 도커 · 쿠버네티스 책 세 권의 그림 노트와 손필기
- 2026.09 : [docker-notes](https://github.com/JimProKing/docker-notes) : namespace · cgroup · 이미지 레이어 · compose, 손필기 4장 + 파이썬 예제
- 2026.07 : [info-sec-memo](https://github.com/JimProKing/info-sec-memo) : 정보보안기사 기출 손글씨 요약 82쪽을 웹에서 넘기며 암기 ([Live](https://web-production-b5e1a.up.railway.app/))
- 2026.07 : [security-exam-study](https://github.com/JimProKing/security-exam-study) : 정보보안기사 실기 단답 · 서술 · 실무형 숨김/펼침 연습
- 2026.07 : [aegis-protocol](https://github.com/JimProKing/aegis-protocol) : CIA부터 탐지 · 대응까지 10개 작전으로 판단력을 훈련하는 브라우저 게임

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/docker-notes"><img src="https://raw.githubusercontent.com/JimProKing/docker-notes/main/notes/01-docker.jpg" alt="도커 기본기 손필기" width="100%"></a>
      <br><sub><a href="https://github.com/JimProKing/docker-notes">docker-notes</a> · 도커 기본기</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/info-sec-memo"><img src="https://raw.githubusercontent.com/JimProKing/info-sec-memo/main/pages/page_001.webp" alt="정보보안기사 손글씨 요약" width="100%"></a>
      <br><sub><a href="https://github.com/JimProKing/info-sec-memo">info-sec-memo</a> · 정보보안기사 요약</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/blockchain-security-notes"><img src="https://raw.githubusercontent.com/JimProKing/blockchain-security-notes/main/assets/handwritten-blockchain.jpg" alt="블록체인 보안 손필기" width="100%"></a>
      <br><sub><a href="https://github.com/JimProKing/blockchain-security-notes">blockchain-security-notes</a> · 블록체인 보안</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/File-Path-Traversal-simple"><img src="https://raw.githubusercontent.com/JimProKing/File-Path-Traversal-simple/main/notes/images/file-path-traversal.jpg" alt="Path Traversal 풀이 메모" width="100%"></a>
      <br><sub><a href="https://github.com/JimProKing/File-Path-Traversal-simple">File-Path-Traversal-simple</a> · Burp 화면 손글씨 풀이</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/Unprotected-Admin-Functionality-simple"><img src="https://raw.githubusercontent.com/JimProKing/Unprotected-Admin-Functionality-simple/main/images/unprotected-admin-8.png" alt="접근 통제 랩 풀이 메모" width="100%"></a>
      <br><sub><a href="https://github.com/JimProKing/Unprotected-Admin-Functionality-simple">Unprotected-Admin-Functionality-simple</a> · 권한 상승 주석</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JimProKing/info-sec-memo"><img src="https://raw.githubusercontent.com/JimProKing/info-sec-memo/main/pages/page_004.webp" alt="정보보안기사 손글씨 요약 4쪽" width="100%"></a>
      <br><sub><a href="https://github.com/JimProKing/info-sec-memo">info-sec-memo</a> · 과목별 암기장</sub>
    </td>
  </tr>
</table>

### 서비스 · 앱

- 2026.09 : [subtitle-voice](https://github.com/JimProKing/subtitle-voice) : 극장 한글 자막을 카메라로 읽어 기기 TTS로 들려주는 접근성 웹앱, 영상은 기기 밖으로 나가지 않음
- 2026.08 : [spatial-perception-training](https://github.com/JimProKing/spatial-perception-training) : 정육면체 전개도 · 쌓기나무 3D 연습 게임, Windows 설치파일 배포
- 2026.08 : [cube-net-lab](https://github.com/JimProKing/cube-net-lab) : 정육면체를 접고 펼치며 전개도 11종을 확인하는 웹앱
- 2026.08 : [portfolio-youngchan](https://github.com/JimProKing/portfolio-youngchan) : 개인 소개 웹사이트 ([Live](https://web-production-d48cbf.up.railway.app/))
- 2026.07 : [brush-zombie-fps](https://github.com/JimProKing/brush-zombie-fps) : 붓을 던지는 1인칭 미니 게임 (Three.js + Electron)

### 데이터 · 핀테크

- 2026.07 : [xrp-dashboard](https://github.com/JimProKing/xrp-dashboard) : XRPL 온체인 · 거래소 거래량 · 김치 프리미엄 · 실시간 차트 ([Live](https://web-production-7a41a.up.railway.app/))
- 2026.07 : [longshort-han-nune](https://github.com/JimProKing/longshort-han-nune) : BTC · ETH · XRP 롱/숏 비율 · 지지선 · 진입/손절 시나리오 ([Live](https://web-production-e7d0f.up.railway.app/))
- 2026.06 : [elliott-wave-scanner](https://github.com/JimProKing/elliott-wave-scanner) : 바이낸스 상위 종목 엘리어트 파동 스캐너, GitHub Actions로 4시간마다 갱신
- 2026.06 : [elliott-wave-stock-recommender](https://github.com/JimProKing/elliott-wave-stock-recommender) : KOSPI · KOSDAQ 거래대금 상위 종목 파동 점수화
- 2026.06 : [xrpl_examples](https://github.com/JimProKing/xrpl_examples) : XRPL 기능별 파이썬 예제 12개 (지갑 · 송금 · DEX · NFT · 에스크로)

### 출시 앱 (짐앱)

- 1인 운영 : 교육 · 자격 대비 Flutter 앱 10여 개 App Store / Google Play 출시 · 판매
- 소스 일부 : [MiracleMorning](https://github.com/JimProKing/MiracleMorning) · [Legend_Of_Eng_Basic](https://github.com/JimProKing/Legend_Of_Eng_Basic) · [LOC_ProcessControll](https://github.com/JimProKing/LOC_ProcessControll) · [PersonalInfo](https://github.com/JimProKing/PersonalInfo) (개인정보처리방침)

<p align="center">
  <img src="assets/app-store.jpg" alt="App Store Connect 앱 목록" width="48%">
  <img src="assets/play-store.jpg" alt="Google Play Console 앱 목록" width="48%">
</p>

### 기술

- 보안 : 메모리 취약점(SEH 오버플로 · Type Confusion, x32dbg), 리눅스 백도어 탐지(BPFDoor), CVE 분석, 웹/API 취약점(SQLi · XSS · IDOR · 접근 통제 · Path Traversal · SSRF), Burp Suite, 취약 랩 설계, 로그 상관분석 · IOC · ATT&CK, 암호 프리미티브의 동작 원리와 오용 사례
- AI 학습 : Keras 기반 딥러닝(CNN · RNN · 트랜스포머 · VAE · 디퓨전), 로컬 Whisper 전사, 프롬프트 설계 실험
- 인프라 : Docker · Docker Compose, Linux, GitHub Actions, Railway 배포
- 언어 : Python, Java, JavaScript, Dart, SQL
- 업무 : Java · Spring · JSP · WebSquare · DB2 · XML 전문 · 형상관리 · 테스트
- 백엔드 : FastAPI, Flask, Django, Express, SQLite

### 기초 · 연습

<details>
<summary>파이썬 · 백엔드 · 자료구조 (펼쳐 보기)</summary>

- 2026.06 : [python-data-structures](https://github.com/JimProKing/python-data-structures) : 학부 교과서 방식의 자료구조 구현 + 복잡도 + 테스트
- 2026.06 : [pinkmiya](https://github.com/JimProKing/pinkmiya) : 바이브 코딩 시연용 Flask 쇼핑몰 데모
- 2026.05 : [data_structure](https://github.com/JimProKing/data_structure) : 자료구조 · 알고리즘 챕터별 구현
- 2026.02 : [Cording_Test](https://github.com/JimProKing/Cording_Test) : 코딩테스트 유형별 풀이 (그리디 · 탐색 · 정수론)
- 2026.02 : [three-dimensional_figure](https://github.com/JimProKing/three-dimensional_figure) : Plotly 입체도형 시각화
- 2026.01 : [Event_Planner_with_fastapi](https://github.com/JimProKing/Event_Planner_with_fastapi) : FastAPI + SQLModel 이벤트 플래너
- 2026.01 : [Simple_Sleep_tracking](https://github.com/JimProKing/Simple_Sleep_tracking) : FastAPI + Supabase 수면 기록 앱
- 2025.12 : [FastAPI_PY_PRA](https://github.com/JimProKing/FastAPI_PY_PRA) : 《파이썬 FastAPI 개발 입문》 실습 + Docker 이미지
- 2025.12 : [FastAPI_Real](https://github.com/JimProKing/FastAPI_Real) : FastAPI 단계별 학습 계획 (LV1–LV5)
- 2025.12 : [Web_Crawling](https://github.com/JimProKing/Web_Crawling) : Playwright로 쇼핑 트렌드 수집 → 워드 리포트 자동 생성
- 2025.12 : [market_capitalization_analysis](https://github.com/JimProKing/market_capitalization_analysis) : 네이버 증권 시가총액 수집 · 분석
- 2025.12 : [Naver_Shopping_Related_Keyword](https://github.com/JimProKing/Naver_Shopping_Related_Keyword) : 네이버 쇼핑 검색 API로 연관 키워드 수집
- 2025.12 : [OCR_Pra](https://github.com/JimProKing/OCR_Pra) : EasyOCR 문자 인식 + Streamlit 번역 웹앱
- 2025.12 : [QR_Python](https://github.com/JimProKing/QR_Python) : vCard 명함 QR에 사진 넣기
- 2025.12 : [image_collage_py](https://github.com/JimProKing/image_collage_py) : 사진 40장 콜라주 + 한글 워터마크
- 2025.12 : [Card_Log_Practice](https://github.com/JimProKing/Card_Log_Practice) : 카드 명세서 통합 · 월별 지출 시각화
- 2025.12 : [XRPL_Basic_Web](https://github.com/JimProKing/XRPL_Basic_Web) : XRPL 지갑 조회 웹 (보관)
- 2025.11 : [Example_of_Visualizing_Data](https://github.com/JimProKing/Example_of_Visualizing_Data) : 폴더 크기 데이터 막대그래프 시각화
- 2025.11 : [Measuring-folder-size-Program_Python](https://github.com/JimProKing/Measuring-folder-size-Program_Python) : pathlib 재귀 디렉터리 용량 분석기
- 2025.10 : [XRP-Pra](https://github.com/JimProKing/XRP-Pra) : XRPL 첫 실습 노트북 (보관)
- 2023.03 : [Django_first](https://github.com/JimProKing/Django_first) : Django 튜토리얼(polls)과 크롤링 모듈
- 예    정 : [Python_AllInOne](https://github.com/JimProKing/Python_AllInOne) · [React_With_TS](https://github.com/JimProKing/React_With_TS) · [streamlit_Pra](https://github.com/JimProKing/streamlit_Pra) : 연습용 빈 저장소

</details>

### 연락처

- Email : caramel2516@naver.com
- KakaoTalk : caramel112
- YouTube : [디지털서당](https://www.youtube.com/@%EB%94%94%EC%A7%80%ED%84%B8%EC%84%9C%EB%8B%B9-666)
- Blog : [디지털서당](https://jimmy1592.tistory.com) · [취약점분석](https://jimmy1592.tistory.com/m/category/%EC%A0%95%EB%B3%B4%EB%B3%B4%EC%95%88/%EC%B7%A8%EC%95%BD%EC%A0%90%EB%B6%84%EC%84%9D)

<sub>담당 업무 시스템과 미공개 취약점 내용은 공유하지 않습니다.</sub>

<details>
<summary>English</summary>

**JimProKing** — I built and sold products, got one of them hacked, and moved to the defending side.

Chemical engineering → plant process engineer → indie developer (10+ Flutter apps shipped to the App Store and Google Play) → IT engineer at a national institution. I hold the Korean *Information Security Engineer* certification, am approved under Anthropic's Claude Cyber Verification Program (CVP), and I publish what I study as vulnerable labs, detection tooling and hands-on course material.

- **Deep Learning Object Dictionary (new):** a deep learning textbook rebuilt as 40 objects and 320 one-screen modules, named after what you meet in code (`Conv2D`, `MultiHeadAttention`), each with a hand-checkable numeric example and line-by-line code notes ([live](https://jimproking.github.io/deep-learning-object-dictionary/))
- **Vulnerability analysis (featured):** bpfdoor-lab (BPF-based Linux backdoor, simulator + detection scripts; private repo, with a short demo and write-up on my blog and YouTube), seh-overflow-lab (SEH overwrite step by step in x32dbg), type-confusion-lab, sqli-xss-parser-boundary-lab, plus CVE write-ups on my blog, each paired with a YouTube walkthrough
- **Defensive tooling:** aegis-cortex (multi-source log correlation, IOC matching, ATT&CK mapping), optical-qr-transfer (air-gapped file transfer experiment)
- **Labs:** webhacking-bible-lab (live), VulnBoard, sql-injection-lab, api-hacking-notes, dreamhack
- **Course material:** a 17-part pen-and-paper cryptography series (hashing, MAC, block ciphers, RSA, signatures, TLS, zero-knowledge proofs), each with a guide, an auto-graded worksheet and a notebook, plus an interactive SHA-256 tracer
- **Handwritten notes:** docker-notes, k8s-notes, info-sec-memo (82 pages), PortSwigger write-ups with annotated screenshots
- **Shipping:** 10+ mobile apps, several live web apps on Railway, GitHub Actions pipelines

Contact: caramel2516@naver.com

</details>
