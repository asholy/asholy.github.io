---
title: "AI가 정말 암호를 깼을까? 2026년 12월 첫째 주 P-256 사태 팩트체크"
date: 2026-12-06 21:00:00 +0900
categories: [AI, 보안]
tags: [암호, P-256, 양자내성암호, PQC, NSA, Chrome, 비트코인, 팩트체크]
---

"AI가 암호를 깼다"는 이야기가 12월 첫째 주 내내 돌았습니다. 공식 발표와 확인된 보도만 놓고 다시 정리했습니다. (2026년 12월 6일 한국 시간 기준)

> **세 줄 요약**
> - AI 기업들이 "일부" 암호에 영향을 주는 수학적 발견을 미국 정부와 공유한 것은 사실입니다. 하지만 정부는 **즉각적이고 광범위한 위협은 아니다**라고 평가했습니다.
> - 어떤 암호인지는 아무도 공식적으로 밝히지 않았습니다. 다만 NSA·크롬·파이어폭스의 행동은 모두 **256비트 타원곡선(P-256 등)**을 가리키고 있습니다.
> - 일반 사용자는 브라우저와 OS 업데이트면 충분합니다. 서비스를 운영한다면 **인증서 체인과 암호 인벤토리 점검**을 지금 시작할 때입니다.
{: .prompt-info }

## 1. 타임라인

| 날짜 (현지) | 무슨 일이 있었나 |
|---|---|
| 11/30 | 앤트로픽이 격자(lattice) 암호에 관한 수학 결과 논문 4편을 공개. 현재로서는 실제 공격에 쓸 수 없는 이론적 결과 |
| 12/2 | 미국 국가사이버국장실(ONCD)·NSA·CISA 공동성명: AI 기업이 공유한 발견이 현재 쓰이는 일부 암호의 보안에 영향을 주지만, 즉각적·광범위한 위협은 아니라고 평가 |
| 12/2 | NSA가 국가안보시스템 운영자에게 양자내성암호(PQC) 전환을 "즉시 가속"하라는 권고문 발표 (PP-26-4956) |
| 12/2 밤 | 아마존·앤트로픽·애플·클라우드플레어·구글·마이크로소프트·OpenAI·오라클 8개사가 정부 권고를 지지하는 공동성명 |
| 12/3 | 구글 크롬, 2027년 3월 15일부터 ECDSA P-256 키를 쓰는 인증기관(CA)을 신뢰하지 않겠다고 발표 |
| 12/3 | 모질라 파이어폭스, 하이브리드 PQ 키 교환을 우선하고, 불가능하면 X25519·P-256보다 P-384를 먼저 쓰기로 변경 |
| 12/3 | 비트코인 개발자 9명이 양자내성 서명을 최우선 과제로 정한 공동성명 발표. 바이낸스는 "암호가 깨졌다는 공개 증거는 없다"는 입장 발표 |
| 12/4 | "OpenAI가 P=BQP를 증명했다"는 소문이 퍼졌다가 OpenAI 쪽 인사들이 부인 |
| 12/4 | FT 보도: OpenAI와 앤트로픽이 발견 내용을 미국 당국과 비공개로 공유했으며, RSA-2048은 깨지지 않았다고 |
| 12/10 (한국 12/11) | 미 하원 국토안보위원회 사이버보안·인프라보호 소위원회 청문회 예정 |

## 2. 확인된 것과 확인되지 않은 것

**확인된 것**
- AI 기업의 발견이 존재하고, 미국 정부가 이를 근거로 PQC 전환 가속을 권고했습니다.
- 정부 공동성명은 "일부 암호에 영향"이라고 했고, 동시에 즉각적·광범위한 위협은 아니라고 했습니다.
- 공동성명은 특정 곡선이나 공격 방법을 지목하지 않았습니다.

**확인되지 않았거나 부인된 것**
- **"P=BQP 증명"**: 공개된 논문이나 공식 발표가 없고, OpenAI 쪽 인사들이 부인했습니다. P=BQP가 사실이라면 양자컴퓨터가 할 수 있는 일을 일반 컴퓨터도 효율적으로 할 수 있다는 뜻이라, 증명이 나왔다면 공개 검증이 가능한 형태로 나왔어야 합니다.
- **"AI가 RSA를 깼다"**: FT는 관계자를 인용해 RSA-2048은 깨지지 않았다고 보도했습니다. NSA의 점검 목록에도 RSA는 들어 있지 않습니다.

## 3. 다들 왜 P-256을 가리키나

NSA 권고문은 점검 단계에서 다음 항목을 찾아내라고 합니다.

- P-384, P-521 **이외의** 타원곡선 (ECDH, ECDSA)
- EdDSA
- 페어링 기반 암호
- DSA, 구식 Diffie-Hellman 그룹

RSA는 목록에 없습니다. Go 언어 암호 라이브러리 관리자인 필리포 발소르다(Filippo Valsorda)는 이 목록을 "P-384와 P-521만 남기고 나머지 곡선을 모두 뺀 것"으로 읽었습니다. 그래서 P-256과 X25519/Ed25519 같은 256비트 곡선이 깨졌거나 생각보다 약할 가능성이 높다고 해석했습니다.

물론 다른 해석도 있습니다. 이 목록은 원래 CNSA 2.0/1.0에서 승인되지 않은 알고리즘 목록일 뿐이고, 권고문 어디에도 "깨졌다"는 표현은 없습니다.

그런데 업계의 **행동**은 첫 번째 해석 쪽으로 움직이고 있습니다.

- 크롬은 P-256 CA 키만 콕 집어 신뢰를 끊기로 했습니다.
- 파이어폭스는 P-384를 X25519·P-256보다 먼저 쓰도록 바꿨습니다.

> **헷갈리기 쉬운 뉴스 하나:** 같은 시기에 "Claude가 NIST 곡선의 시드(seed) 출처를 30분 만에 밝혀냈다"는 소식도 있었습니다. 이것은 P-256이 만들어진 경로를 재현한 연구입니다. 앤트로픽 스스로 "암호 해독이나 새로운 공격이 아니다"라고 밝혔고, 오히려 백도어 가능성을 낮추는 결과입니다. 이번 사태의 "약점"과는 별개입니다.
{: .prompt-warning }

## 4. 크롬 변경, 나에게 영향이 있나

**무엇이 대상인가**
- 대상은 웹사이트의 인증서 자체(리프 인증서)가 아니라, **인증서 체인에 들어 있는 CA의 키**입니다.
- 그래서 사이트 인증서가 RSA여도, 그것을 서명한 중간 CA가 P-256이면 경고 대상입니다.
- 2027년 3월 15일 이후 해당 사이트에 접속하면 크롬이 전체 화면 경고를 띄웁니다.

**규모**
- 크롬 루트 프로그램 추정(12월 2일 기준): P-256 키를 쓰는 하위 CA 인증서 약 330개, 루트 인증서 3개, 운영 기관 8곳
- 인증서 검색 서비스 ctlogs.dev 집계: 11월에 새로 발급된 TLS 인증서의 최소 27.5%가 P-256 키를 쓰는 CA에서 발급

**누가 무엇을 하면 되나**
- **일반 사용자:** 할 일이 거의 없습니다. 크롬과 OS를 최신 상태로 유지하면 됩니다.
- **사이트 운영자:** 체인에 P-256 CA 키가 있는지 확인하고, 있다면 CA나 호스팅 업체를 통해 2027년 3월 15일 전에 인증서를 교체해야 합니다. 구글은 서버 키도 P-256에서 옮기고, 하이브리드 키 교환(X25519MLKEM768)을 켜라고 권고했습니다.

인증서 체인의 곡선은 아래처럼 확인할 수 있습니다. 출력에서 **CA 인증서**(첫 번째 이후 항목)의 곡선이 `prime256v1`(= P-256)인지 보면 됩니다.

```bash
echo | openssl s_client -connect example.com:443 -showcerts 2>/dev/null \
  | openssl crl2pkcs7 -nocrl -certfile /dev/stdin \
  | openssl pkcs7 -print_certs -text -noout \
  | grep -E "Subject:|ASN1 OID|NIST CURVE"
```

## 5. '깨졌다'면 얼마나 깨진 걸까

이 부분은 모두 **추정**입니다. 실제로 해독한 결과가 아닙니다.

- 워털루대학교 명예교수 알프레드 메네제스(Alfred Menezes)는 NSA 권고가 "AI가 타원곡선 이산로그를 푸는 n^(1/3) 수준의 알고리즘을 찾았다"는 가설과 들어맞는다고 추측했습니다.
  - 그 가설대로라면 P-256 키 하나를 푸는 데 약 **2⁸⁵**번, P-384는 약 **2¹²⁸**번의 연산이 필요합니다.
  - 그는 P-256을 "가능하지만 간신히 가능한 수준"으로, P-384는 실행하기 어려운 수준으로 평가했습니다.
- 기존에 P-256을 푸는 데 필요하다고 보던 연산은 약 2¹²⁸번입니다. 2¹²⁸에서 2⁸⁵로 줄면 2⁴³배, 약 **8.8조 배** 쉬워지는 셈입니다.
- 캐슬아일랜드벤처스의 닉 카터(Nic Carter)는 최신 GPU로 채운 **100MW급 시설로도 약 9,000년**이 걸린다고 거칠게 추산했습니다.

즉 "당장 누구나 깰 수 있다"는 이야기는 아닙니다. 다만 계산법은 더 좋아질 수 있으니, 공격이 실용화되기 전에 미리 옮기자는 것이 이번 권고의 핵심입니다.

## 6. 비트코인은 괜찮나

- 비트코인 서명은 P-256이 아니라 **secp256k1**이라는 다른 곡선을 씁니다. 이번 가설을 비트코인 개인키 해독으로 연결할 공개 근거는 없습니다.
- 그래도 준비는 시작됐습니다. 피터 뷔유(Pieter Wuille), 맷 코랄로(Matt Corallo) 등 개발자 9명이 양자내성 서명을 최우선 과제로 정했습니다. 2027년 1월 말까지 서명 방식, 비트코인 스크립트 통합, 새 출력 유형을 담은 초안을 내기로 했습니다. 이것은 초안 마감일이지 전환 날짜가 아닙니다.
- 바이낸스는 고객에게 당장 할 일은 없다고 밝혔습니다. 또 "양자 안전 지갑"으로 자산을 옮기라거나 시드 문구·API 키를 달라고 절대 요구하지 않는다고 경고했습니다.

> 지금 가장 현실적인 위험은 암호 해독이 아니라 **"양자 업그레이드"를 핑계로 한 사기**입니다. 시드 문구를 요구하는 링크는 무조건 무시하세요.
{: .prompt-danger }

## 7. 시스템을 만드는 입장에서 지금 할 일

아키텍처를 설계하는 입장에서 보면, 이번 일의 교훈은 특정 곡선 하나보다 **암호를 갈아 끼울 수 있는 구조(crypto-agility)**에 있습니다.

1. **암호 인벤토리 만들기:** TLS, SSH, VPN(IPsec), 내부 PKI, 코드 서명, DB 연결, 펌웨어 검증에 어떤 알고리즘이 쓰이는지 목록부터 만듭니다. NSA 권고문의 첫 번째 우선순위도 이것입니다.
2. **인증서 체인 점검:** 위의 명령으로 운영 중인 도메인의 체인을 확인합니다. 로그인 페이지, 서브도메인, CDN이 따로 관리하는 도메인까지 포함합니다.
3. **SSH 키 점검:** Ed25519도 이번에 의심받는 256비트 곡선에 포함됩니다. 하이브리드 PQ 키 교환을 지원하는 버전으로 OpenSSH를 올리고, 관리자·배스천 키부터 교체를 검토합니다.
4. **DB·내부 통신 점검:** 일부 DB 서버는 키 교환 그룹이 P-256으로 고정되어 있다는 보고가 있습니다. 관리형 DB는 설정이 노출되지 않을 수 있으니 공급사 공지를 확인합니다.
5. **알고리즘을 설정으로 빼기:** 코드에 곡선 이름이 박혀 있다면, 설정이나 정책 계층으로 분리해 다음 교체를 쉽게 만듭니다.

## 8. 다음 체크포인트

- **12/10 (한국 12/11):** 미 하원 청문회. 어떤 암호가 얼마나 약해졌는지 구체적으로 나오는지 지켜볼 일입니다.
- **2027년 1월 말:** 비트코인 양자내성 서명 초안
- **2027년 3월 15일:** 크롬의 P-256 CA 신뢰 중단

## 출처

- NSA 권고 관련: [Encryption Consulting — NSA's PQC Advisory](https://www.encryptionconsulting.com/nsa-pqc-advisory-cnsa-2-0-2027-deadline/), [CSO Online](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html), [Gizmodo](https://gizmodo.com/nsa-urges-immediate-encryption-upgrades-following-discoveries-by-ai-companies-2000848325), [Schneier on Security](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html), [SecureWorld](https://www.secureworld.io/industry-news/post-quantum-cryptography-nsa-ai-warning)
- 8개사 공동성명: [OpenAI — Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- 크롬: [Google — Keeping HTTPS connections safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/), [BleepingComputer](https://bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings), [SQ Magazine](https://sqmagazine.co.uk/chrome-distrust-p-256-ca-keys-march-2027/), [XenoSpectrum](https://xenospectrum.com/en/chrome-firefox-p256-https/)
- P=BQP 소문: [TechFlow](https://www.techflowpost.com/en-US/newsletter/148378/openai-scientist-denies-p-bqp-result), [OfficeChai](https://officechai.com/ai/martin-shkreli-claims-openai-has-disclosed-a-pbqp-result-to-us-intelligence-says-p-256-curve-has-a-practical-break/)
- FT 보도 요약: [Newsquawk](https://www.newsquawk.com/headlines/disclosures-from-openai-and-anthropic-ant-prompted-a-us-encryption-warning-ft-reports)
- 앤트로픽 격자 논문: [AP 보도(WCAX)](https://www.wcax.com/2026/12/01/anthropic-says-it-found-theoretical-way-crack-encryption-that-protects-internet/?outputType=amp)
- 2⁸⁵·9,000년 추정: [토큰포스트](https://www.tokenpost.kr/news/blockchain/449457), [BlockTempo](https://www.blocktempo.com/?p=568746)
- NIST 곡선 시드 연구: [CoinEdition](https://coinedition.com/anthropics-claude-solves-the-nsa-elliptic-curve-mystery-in-30-minutes/)
- 비트코인 개발자 성명: [Bankless](https://www.bankless.com/read/news/nine-bitcoin-developers-make-post-quantum-signatures-their-top-priority), [Forklog](https://forklog.com/en/?p=107854)
- 바이낸스 성명: [crypto.news](https://crypto.news/binance-bitcoin-post-quantum-security/)
- 하원 청문회: [Legis1](https://legis1.com/news/anthropic-encryption-research-house-panel-will)
- SSH·DB 점검 관련: [Konfirmity](https://www.konfirmity.com/advisories/december-2026-post-quantum-cryptography-advisory)

---

*이 글은 X에 올린 카드뉴스 스레드를 출처와 함께 다시 정리한 원본입니다. 쉽게 풀어 쓴 버전은 [AI Field Notes](https://ai-field-notes.blogspot.com)에 있습니다.*
