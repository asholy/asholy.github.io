---
title: "RAG 성능을 획기적으로 높이는 방법 — NVIDIA Nemotron 3.5 Embed·Rerank·Parse 해부"
date: 2026-12-09 18:00:00 +0900
categories: [AI, RAG]
tags: [RAG, 임베딩, 리랭커, 문서파싱, NVIDIA, Nemotron, 오픈모델, 에이전트]
---

RAG를 만들어 본 사람이라면 다들 비슷한 벽을 만납니다. **PDF에서 표가 깨지고, 검색이 엉뚱한 페이지를 가져오고, 그 결과를 받은 LLM이 토큰만 잔뜩 쓰는 것**입니다.

NVIDIA가 10월 20일 공개한 Nemotron 3.5 Retriever 모델 5종은 이 세 단계를 각각 겨냥합니다. 문서를 **읽고(Parse)**, **찾고(Embed)**, **고르는(Rerank)** 단계입니다. 공식 모델 카드와 발표 자료를 기준으로 정리했습니다. (2026년 12월 9일 기준)

> **세 줄 요약**
> - 오픈 웨이트, 상업적 이용 가능(OpenMDW 1.1 라이선스)한 모델 5종입니다. Embed 3종, Rerank 1종, Parse 1종으로 구성됩니다.
> - Embed 8B는 **텍스트·이미지·페이지 스크린샷을 한 벡터 공간**에 넣고, **한국어를 공식 지원**합니다.
> - NVIDIA 측정으로는 Rerank를 넣으면 **에이전트 질의당 토큰 비용이 약 13~14% 줄면서 정확도는 오릅니다**.
{: .prompt-info }

## 1. 한눈에 보기

| 모델 | 크기 | 역할 |
|---|---|---|
| Nemotron 3.5 Embed 8B BF16 | 8B | 품질 우선 멀티모달 검색 |
| Nemotron 3.5 Embed 1B BF16 | 1B | 8B를 증류한 소형 버전 |
| Nemotron 3.5 Embed 1B NVFP4 | 1B (4비트) | 대량 색인용 양자화 버전 |
| Nemotron 3.5 Rerank 8B BF16 | 8.38B | 후보 문서 순위 재정렬 |
| Nemotron 3.5 Parse | 631M | 문서 이미지 → 구조화 텍스트 |

- 공개일: 2026년 10월 20일 (Hugging Face, build.nvidia.com)
- 라이선스: OpenMDW License 1.1. 상업적·비상업적 이용 모두 가능하다고 명시되어 있습니다.

## 2. Embed: 텍스트와 페이지 이미지를 같은 공간에

**무엇이 달라졌나**
- 텍스트, 이미지, 페이지 스크린샷을 모두 **4096차원의 같은 벡터 공간**에 넣습니다. 그래서 "질문(텍스트) → 차트가 있는 페이지(이미지)" 검색이 바로 됩니다.
- 최대 입력 길이는 **32,768 토큰**입니다.
- **마트료시카(Matryoshka) 차원 축소**를 지원해서, 벡터 앞쪽 1024차원이나 512차원만 잘라 써도 됩니다(자른 뒤 L2 정규화 필요). 벡터 DB 저장 비용을 줄이기 좋습니다.
- 평가 언어에 **한국어가 포함**되어 있습니다. 텍스트 34개 언어, 이미지 18개 언어입니다.
- 언어 모델 부분은 기존 Nemotron 3 Embed 8B에서 가져와 **고정(freeze)**한 채 이미지 능력만 더했습니다. 그래서 텍스트 검색 성능을 잃지 않으면서 멀티모달이 된 구조입니다.

**성능 (NVIDIA 모델 카드, NDCG@10)**

| 모델 | ViDoRe V3 이미지 | ViDoRe V3 텍스트 | ViDoRe V3 이미지+텍스트 | MIRACL-VISION |
|---|---|---|---|---|
| Qwen3-VL-Embedding-8B | 58.29 | 53.69 | 57.03 | 65.87 |
| **Nemotron 3.5 Embed 8B** | **60.39** | **60.65** | **61.47** | **70.15** |
| Qwen3-VL-Embedding-2B | 52.89 | 48.31 | 51.97 | 56.19 |
| **Nemotron 3.5 Embed 1B** | **58.02** | **57.80** | **58.82** | **66.56** |

- 1B 모델이 Qwen3-VL-Embedding **8B**와 비슷하거나 더 높은 점수를 냅니다(이미지 항목만 0.27점 낮음). 작은 모델로도 충분한 경우가 많을 수 있다는 뜻입니다.
- ViDoRe v3.1에서는 61.17점으로, 10월 20일 기준 밀집(dense) 검색 모델 1위라고 NVIDIA는 밝혔습니다. 이전 세대(52.23)보다 8.94점 높습니다.

**1B NVFP4를 쓸 때 주의할 점**
1B BF16과 1B NVFP4는 같은 임베딩 공간을 공유해서 서로 바꿔 쓸 수 있다고 되어 있습니다. 다만 NVIDIA도 교체 전에 대표 샘플로 검색 품질을 확인하라고 권고합니다.

## 3. Rerank: 토큰 비용을 줄이는 "고르는" 단계

- Ministral-3-8B를 바탕으로 만든 **크로스 인코더(cross-encoder)** 리랭커입니다. 질문과 문서를 함께 읽고 관련도 점수를 냅니다.
- 문서 쪽에는 텍스트, 페이지 이미지, 또는 둘 다 넣을 수 있습니다. 차트·표·인포그래픽도 포함됩니다.
- NVIDIA가 ViDoRe v3, BRIGHT, BrowseComp-Plus로 **에이전트 동작**까지 측정했습니다.
  - Rerank를 추가하면 질의당 에이전트 토큰 비용이 **Embed 8B와 쓸 때 약 14%, Embed 1B와 쓸 때 약 13% 감소**했습니다.
  - 두 경우 모두 검색 정확도도 함께 올랐습니다.
  - 비슷한 토큰 비용에서 Qwen3-VL-Reranker-8B보다 nDCG@10이 약 0.9점 높았다고 합니다.

> **왜 토큰이 줄어드나:** 관련 없는 문서가 컨텍스트에 덜 들어가면, 에이전트가 "다시 찾아보기"를 덜 하고 더 빨리 답에 도달합니다. 리랭커는 정확도뿐 아니라 **LLM 비용을 줄이는 장치**이기도 합니다.
{: .prompt-tip }

## 4. Parse: 631M 크기로 표·차트·읽는 순서까지

- 문서 이미지를 받아 **텍스트 + 의미 분류(제목, 표, 캡션 등) + 위치(bounding box) + 읽는 순서**를 한 번에 돌려줍니다.
- 표와 차트는 LaTeX, HTML, Markdown, JSON, CSV로 바꿀 수 있습니다.
- 파라미터는 약 6.3억 개로 작습니다. 직접 실행해 본 후기에서는 VRAM을 약 1.6GB만 썼다고 합니다.

**ParseBench (NVIDIA 모델 카드)**

| 모델 | 평균 | 표 | 차트 | 내용 정확도 | 의미 서식 | 위치 정확도 | 페이지/초 |
|---|---|---|---|---|---|---|---|
| PaddleOCR-VL 1.6 | 67.43 | 67.77 | **54.24** | 82.71 | 54.64 | **77.80** | 3.09 |
| Nemotron Parse 2.0 | 64.46 | 70.41 | 31.59 | 84.72 | 65.36 | 70.23 | 3.97 |
| **Nemotron 3.5 Parse** | **69.05** | **72.60** | 49.89 | **86.83** | **65.56** | 70.26 | **14.21** |

- 평균 점수와 표 인식이 가장 좋고, 처리 속도는 PaddleOCR-VL 1.6의 약 **4.6배**입니다.
- 반면 **차트와 위치 정확도는 PaddleOCR-VL이 더 높습니다.** 차트가 많은 문서라면 직접 비교해 볼 필요가 있습니다.
- 다국어 OCR 벤치마크(MOSCAR)의 문자 오류율이 4.25에서 1.46으로 크게 줄었습니다. 이 벤치마크에는 한글도 포함되어 있습니다. 다만 모델 카드에 한국어가 공식 지원 언어로 명시되어 있지는 않습니다.
- 이후 NVIDIA는 Parse용 합성 데이터셋 3종, 파인튜닝 레시피, DFlash2 추측 디코딩 모듈도 공개했습니다. H200 한 장, 동시 요청 512 기준으로 초당 13.48페이지에서 20.44페이지까지 빨라졌다고 합니다.

## 5. 실무 관점에서 보면

**좋은 점**
1. **파이프라인 전체가 한 회사 제품군으로 맞춰짐:** 파싱 → 임베딩 → 리랭킹을 같은 계열로 구성할 수 있어 조합 테스트 부담이 줄어듭니다.
2. **"페이지 이미지째로 검색"이 현실적인 선택지가 됨:** 표·도면·차트가 많은 제조·금융 문서는 텍스트 추출 단계에서 정보가 많이 깨집니다. 페이지 이미지를 바로 임베딩하면 이 손실을 줄일 수 있습니다.
3. **작은 모델로 시작할 수 있음:** Embed 1B와 Parse 631M은 큰 GPU 없이도 실험해 볼 만한 크기입니다.

**주의할 점**
1. **벤치마크는 모두 NVIDIA 측정값**입니다. 토큰 절감 수치도 NVIDIA가 정한 평가 환경의 결과입니다.
2. **한국어 문서는 직접 검증이 필요**합니다. Embed는 한국어를 공식 지원하지만, Parse는 공식 언어 목록에 한국어가 없습니다.
3. **라이선스는 Apache가 아니라 OpenMDW 1.1**입니다. 상업적 이용은 가능하지만, 사내 도입 전에 조항을 한 번 확인하는 것이 좋습니다.
4. **차트 위주 문서**는 PaddleOCR-VL 같은 대안과 비교해 보고 고르는 것이 좋습니다.

**도입 순서 제안**
1. 대표 문서 50~100페이지와 실제 질문 30~50개로 작은 평가 세트를 만듭니다.
2. 기존 파서와 Parse 결과를 나란히 놓고 표·읽는 순서가 맞는지 봅니다.
3. Embed 1B로 먼저 붙이고, 부족하면 8B로 올립니다.
4. 마지막에 Rerank를 넣고 **정확도와 LLM 토큰 사용량을 함께** 비교합니다.

## 출처

- NVIDIA 모델 카드: [Nemotron 3.5 Embed 8B](https://build.nvidia.com/nvidia/nemotron-3_5-embed-8b/modelcard), [Nemotron 3.5 Embed 1B](https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3_5-embed-1b), [Nemotron 3.5 Rerank 8B](https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3_5-rerank-8b), [Nemotron 3.5 Parse](https://build.nvidia.com/nvidia/nemotron-3.5-parse/modelcard)
- 발표 정리: [Unite.AI](https://unite.ai/nvidia-debuts-open-nemotron-3-5-models-for-embedding-reranking-parsing), [Let's Data Science](https://letsdatascience.com/news/nvidia-expands-open-nemotron-35-models-for-enterprise-retrie-f464c19f)
- Parse 후속 공개(데이터셋·DFlash2): [HyperAI](https://hyper.ai/en/stories/1fcdbabd38e1fabd3196d3fd61244f2d)
- Parse 실사용 후기: [MindStudio](https://www.mindstudio.ai/blog/nvidia-nemotron-3-5-parse-local-test/)
