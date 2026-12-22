---
title: "파서만 바꿨는데 RAG 정확도가 70.6%에서 41.7%로"
date: 2026-12-22 18:00:00 +0900
categories: [AI, RAG]
tags: [RAG, 문서 파싱, 청킹, OCR, HWP, HWPX, PaddleOCR-VL, Docling]
image:
  path: /assets/img/posts/rag-preprocessing-2026.png
  alt: "문서 파서 10종의 RAG 답변 정확도: PaddleOCR-VL 70.6%, Gemini-2.5 Pro 68.6%, Qwen3-VL-235B 67.2%, HunyuanOCR 64.1%, MinerU2.5 62.8%, MinerU2 55.5%, DeepSeek-OCR 53.4%, PP-StructureV3 52.0%, Doc2x 51.9%, GPT-4o 41.7%"
description: "같은 문서와 같은 질문에서 파서만 바꿔도 RAG 정확도가 29%p 벌어졌다. 2025~2026년 문서 파싱·청킹 연구와 HWP 처리, 실무 기본값을 정리했다."
---

RAG 시리즈에서 토크나이저부터 보안까지 다뤘다. 이번에는 파이프라인의 맨 앞, 문서를 읽고 자르는 전처리다. 검색 모델과 리랭커를 아무리 다듬어도 앞에서 문서가 깨져 들어오면 소용이 없다.

2025~2026년 연구를 모아 보면 결론은 이렇다. **RAG 정확도는 검색 전에 상당 부분 정해진다.** 파싱 오류는 뒤 단계에서 복구되지 않고 청킹은 문서 구조를 따를 때 가장 좋았다.

## 1. 파서만 바꿨는데 29%p

ACL 2026 산업 트랙에 실린 [When Good OCR Is Not Enough](https://arxiv.org/html/2605.00911)는 문서 파서 10종을 산업 문서 벤치마크(InduOCRBench)로 비교했다. 같은 문서, 같은 질문, 같은 RAG 구성에서 파서만 바꿨다.

| 파서 | RAG 답변 정확도 |
|---|---|
| PaddleOCR-VL | 70.6% |
| Gemini-2.5 Pro | 68.6% |
| Qwen3-VL-235B | 67.2% |
| HunyuanOCR | 64.1% |
| MinerU2.5 | 62.8% |
| MinerU2 | 55.5% |
| DeepSeek-OCR | 53.4% |
| PP-StructureV3 | 52.0% |
| Doc2x | 51.9% |
| GPT-4o | 41.7% |

1등과 꼴찌가 29%p 차이 난다. 1B도 안 되는 문서 전용 모델(PaddleOCR-VL)이 범용 대형 모델들을 앞섰다는 점도 눈에 띈다.

더 중요한 발견은 **글자를 잘 읽어도 답은 틀린다**는 것이다.

- **취소선:** 취소선 같은 시각 서식 카테고리는 OCR 정확도가 약 82.9%였는데 RAG 정확도는 약 52.8%였다. 계약서에서 삭제된 조항이 OCR을 거치며 일반 텍스트가 되자, LLM은 서식이 빠진 줄 모르고 "작성 오류"라고 해석했다.
- **표:** 일반 텍스트는 잘 읽어도 표는 무너진다. HunyuanOCR은 OmniDocBench에서 91.8%였지만 이 연구의 표 인식에서는 52.5%였고 여러 쪽에 걸친 표가 특히 약했다.

## 2. 파서 점수로는 RAG 결과를 알 수 없다

다른 연구들도 같은 방향을 가리킨다.

| 연구 | 결과 |
|---|---|
| [OHRBench](https://arxiv.org/html/2412.02592v3) (2025) | 가장 좋은 OCR도 정답 텍스트를 넣었을 때보다 RAG 성능이 최소 14% 낮았다 |
| [StruNRAG](https://aclanthology.org/2026.findings-acl.955.pdf) (ACL 2026 Findings) | 표·단락 구조가 깨지면 의미가 조각나 검색이 엇나가고, 사실 오류나 답변 거부로 이어졌다 |
| [Oracle 통합 평가](https://arxiv.org/html/2604.26382) (2026) | 기업 문서 1,169건에서 파싱 점수와 검색 점수의 상관이 r=0.14에 그쳤다 |

LlamaIndex의 ParseBench 기준으로도 최고 수준 파서의 기업 문서 내용 충실도가 약 90%라서, 열 쪽에 한 쪽꼴로 누락이나 구조 오류가 생긴다는 [지적](https://www.abbyy.com/blog/how-to-evaluate-document-parser-for-production/)이 있다.

결론은 하나다. 파서는 공개 리더보드 점수가 아니라 **내 문서로 RAG 질문까지 돌려 본 결과**로 고른다.

## 3. 2026년 파서 지형

| 방식 | 구조 | 대표 도구 | 특징 |
|---|---|---|---|
| 파이프라인 | 레이아웃 검출 + 글자·표·수식 인식기 | Docling, MinerU(pipeline), Marker | CPU로도 돈다. 복잡한 레이아웃·스캔에 약하다 |
| 2단계 VLM | 레이아웃 검출 후 영역별로 작은 VLM이 인식 | PaddleOCR-VL, MinerU2.5, GLM-OCR | 정확도가 높으면서 빠르다. 2026년 오픈소스의 주력 |
| 종단형 VLM | 페이지 이미지를 VLM 하나가 통째로 변환 | olmOCR, DeepSeek-OCR, Qwen3-VL, Gemini | 읽기 순서에 강하다. 무겁고 환각 위험이 있다 |

58개 모델을 원본·열화·재촬영 이미지로 시험한 [PureDocBench](https://arxiv.org/html/2605.07492)(2026.5)에서는 재촬영 이미지에서 평균 11.6점이 떨어졌고 75점을 넘은 모델은 7개뿐이었다. 1.2B인 MinerU2.5-Pro가 약 1T 파라미터의 Kimi K2.6과 비슷한 점수를 냈다. 버전 교체도 빠르다. PaddleOCR-VL은 2025년 10월에 처음 공개된 뒤 2026년 12월 [1.8](https://arxiv.org/pdf/2612.04209)까지 나왔다.

고르는 기준은 이렇게 잡으면 된다.

- 텍스트 레이어가 있는 디지털 PDF → Docling이나 MinerU 파이프라인
- 스캔·사진·복잡한 표 → PaddleOCR-VL, MinerU2.5 같은 2단계 VLM(GPU 하나면 된다)
- 양은 적지만 어려운 문서 → 범용 VLM에 페이지 이미지를 넣되, 비용과 환각을 확인한다

## 4. 한국어 문서: HWP라는 관문

2026년 5월 18일부터 온나라 시스템에서 HWP 첨부가 제한되고 HWPX가 의무화됐지만([한컴](https://blog.hancom.com/en/?p=1546)), 쌓여 있는 HWP 문서는 그대로다.

[한컴의 정리](https://blog.hancom.com/en/?p=1184)에 따르면 HWP는 본문이 zlib으로 압축된 레코드로 저장된 바이너리 형식이라, 레코드 하나만 잘못 읽어도 뒤가 모두 깨진다. HWPX는 XML이라 읽기는 쉽지만 다단, 병합 셀, 문단 계층은 따로 해석해야 한다. 가장 큰 문제는 표다. 텍스트만 뽑으면 "3억 원"이 어느 사업, 어느 연도의 예산인지 잃어버린다.

| 도구 | 언어 | 특징 |
|---|---|---|
| pyhwp | Python | 마지막 PyPI 배포가 2020년 5월로 정체 |
| hwplib / hwpxlib | Java | 텍스트·표 읽기와 쓰기. 표 구조 복원은 별도 작업 |
| [kordoc](https://github.com/chrisryugj/kordoc) | TypeScript | HWP 3.x/5.x, HWPX, PDF 등을 마크다운으로. MCP 서버 지원 |
| [korag](https://pypi.org/project/korag) | Python | 2026년 12월 공개. 깨진 페이지만 다른 엔진으로 다시 읽고 제N조 단위로 청킹 |
| 한컴 데이터 로더 | 상용 | PDF 변환 없이 HWP·HWPX 원본을 직접 파싱 |

스캔 문서는 한국어 OCR 성능을 따로 확인해야 한다. LlamaIndex가 2026년 12월 공개한 CPU용 OCRia-nano-1.5는 한글 음절을 1,135자만 지원해, 집합 밖 글자가 모두 다른 글자로 바뀌고 띄어쓰기가 사라졌다는 [시험 결과](https://discuss.pytorch.kr/t/ocria-nano-1-5-llamaindex-cpu-26-32m-ocr-1-135/12890)가 있다.

실무에서는 HWP를 HWPX로 바꾼 뒤 XML을 파싱하고 표는 마크다운이나 HTML 표로 유지하는 순서가 안정적이다.

## 5. 청킹: 똑똑하게보다 구조대로

2026년 3월 [36종 청킹 비교 연구](https://arxiv.org/html/2603.06976)는 6개 분야 × 5개 임베딩 모델, 1,080개 조합을 시험했다.

- 문단 묶음 청킹이 1위였다(nDCG@5 약 0.459, Precision@1 약 24%).
- 글자 수로 자르는 고정 청킹은 최하위권이었다(nDCG@5 약 0.244, Precision@1 2~3%).
- 좋은 임베딩 모델로 나쁜 청킹을 메울 수 없었다. 임베딩을 바꿔도 전략 간 순위는 거의 그대로였다.

의미 기반 청킹은 기대만 못했다. Vectara의 [NAACL 2025 Findings 연구](https://arxiv.org/html/2410.13070v1)는 계산 비용만큼 일관된 이득이 없다고 결론 냈고 2026년 Vecta/FloTorch 비교에서도 512토큰 재귀 분할(69%)이 의미 기반 청킹(54%)을 앞섰다는 [정리](https://dev.to/horatius/rag-chunking-strategy-that-beats-smarter-alternatives-2ab9)가 있다.

청크 크기는 질문 유형을 따른다. NVIDIA 연구는 사실 확인형 질문에 256~512토큰, 분석형 질문에 1,024토큰이나 페이지 단위가 맞는다고 보고했다([Splunk 정리](https://www.splunk.com/en_us/blog/artificial-intelligence/chunking-techniques.html)). 청크에 문서 맥락을 덧붙이는 기법도 효과가 있다. [Anthropic의 contextual retrieval](https://anthropic.com/research/contextual-retrieval)은 상위 20개 검색 실패율을 5.7%에서 2.9%로 49% 줄였다.

## 6. 표는 따로, 제목 경로는 앞에

- **표는 본문 청킹 전에 떼어 낸다.** 작은 표는 통째로 두고 요약으로 검색하고 큰 표는 행마다 열 이름을 붙여 한 청크로 만든다("설비: A-3, 불량률: 2.1%"). LLM에 넘길 때는 마크다운이나 HTML 표가 일반 텍스트보다 낫다.
- **이미지·도면은 문서 종류에 따라 다르다.** [ViDoRe V3](https://arxiv.org/html/2601.08620v1)(ACL 2026)에서는 페이지 이미지를 바로 검색하는 시각 검색이 텍스트 검색을 앞섰지만 생의학 논문 실험에서는 [텍스트 변환이 더 나았다](https://arxiv.org/html/2512.16802v1). 글 위주 문서는 텍스트 변환으로 충분하고 슬라이드·도면이 많으면 시각 검색을 비교해 볼 만하다.
- **청크 앞에 제목 경로를 붙인다.** "문서명 > 장 > 절"만 앞에 붙여도 비슷한 문서끼리 헷갈리는 일이 줄어든다. 연도별 보고서처럼 문장이 비슷한 문서가 많을수록 효과가 크다([Virginia Tech 연구](https://arxiv.org/html/2601.11863v1)).

## 7. 실무 기본값

| 항목 | 기본값 |
|---|---|
| 파서 | 디지털 PDF는 Docling·MinerU, 스캔은 PaddleOCR-VL·MinerU2.5 |
| HWP | HWPX로 변환 후 XML 파싱, 표는 마크다운·HTML로 유지 |
| 청킹 | 제목·조항 구조 기반, 없으면 재귀 분할 400~512토큰, 겹침 10~20% |
| 표 | 본문과 분리. 작은 표는 통째로+요약, 큰 표는 행 단위 |
| 메타데이터 | 제목 경로는 청크 앞에, 날짜·종류·권한은 필터 필드로 |
| 검증 | 파서 후보 2~3개를 내 문서 20~50건, 질문 30개 이상으로 비교 |

## 마치며

RAG가 틀린 답을 내면 보통 검색 모델이나 프롬프트부터 의심한다. 하지만 이번 연구들을 보면 문서를 읽는 단계에서 이미 30%p 가까이 갈릴 수 있다. 파서와 청킹을 바꿀 때마다 평가 세트를 다시 돌리는 습관이 가장 싼 성능 개선이다.

## 참고 자료

- [When Good OCR Is Not Enough](https://arxiv.org/html/2605.00911), ACL 2026 Industry
- [OHRBench: OCR Hinders RAG](https://arxiv.org/html/2412.02592v3), 2025
- [StruNRAG](https://aclanthology.org/2026.findings-acl.955.pdf), ACL 2026 Findings
- [Benchmarking Complex Multimodal Document Processing Pipelines](https://arxiv.org/html/2604.26382), 2026
- [PureDocBench](https://arxiv.org/html/2605.07492), 2026
- [PaddleOCR-VL-1.8](https://arxiv.org/pdf/2612.04209), 2026
- 한컴, [HWP·HWPX 전처리가 어려운 이유](https://blog.hancom.com/en/?p=1184), 2026
- [A Systematic Investigation of Document Chunking Strategies](https://arxiv.org/html/2603.06976), 2026
- [Is Semantic Chunking Worth the Computational Cost?](https://arxiv.org/html/2410.13070v1), NAACL 2025 Findings
- Anthropic, [Contextual Retrieval](https://anthropic.com/research/contextual-retrieval)
- [ViDoRe V3](https://arxiv.org/html/2601.08620v1), ACL 2026
- [Metadata-aware retrieval](https://arxiv.org/html/2601.11863v1), 2026
