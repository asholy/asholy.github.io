---
title: "154M이 8B를 넘었다 — 2026 임베딩 논문과 한국어 모델 지도"
date: 2026-12-17 00:40:00 +0900
categories: [AI, RAG]
tags: [임베딩, RAG, 한국어 검색, KURE, MTEB, 양자화, ColBERT]
image:
  path: /assets/img/posts/embedding-ko-leaderboard.png
  alt: "한국어 검색 임베딩 순위 (ko-embedding-leaderboard, Dense 상위 10개)"
description: "단일 벡터의 한계, 문맥 청크 임베딩, 압축 재검증, 추론형 검색까지 2026년 임베딩 연구 흐름과 한국어 모델·벤치마크를 정리하고, 내 문서로 모델을 비교하는 코드를 붙였다."
---

지난 글에서는 텍스트를 어떤 단위로 자르는지(토크나이저)를 다뤘다. 이번에는 자른 조각을 벡터로 바꾸는 임베딩이다. 2026년 한 해 동안 나온 모델과 논문을 훑어보면 흐름이 꽤 분명하다. 리더보드 1등 모델을 고르는 시대는 지나고 단일 벡터의 한계를 인정한 뒤 다중 벡터·희소 검색·문맥 임베딩으로 보완하는 쪽으로 가고 있다. 한국어 쪽에서는 작은 특화 모델이 큰 다국어 모델을 따라잡는 결과가 연달아 나왔다.

## 1. 2026년 모델 지형

| 시점 | 모델 | 특징 |
|---|---|---|
| 2026-01 | Qwen3-Embedding-8B | MTEB 종합 1위(70.6) |
| 2026-01 | Voyage 4 | MoE 구조를 쓴 첫 상용 임베딩, 네 가지 크기가 같은 벡터 공간 공유 |
| 2026-02 | jina-embeddings-v5-text (small·nano) | 1B 미만, 32k 토큰, 자르기·이진 양자화에 강함 |
| 2026-02 | pplx-embed (Perplexity) | 확산(diffusion) 사전학습 백본, 문맥형 모델 동시 공개 |
| 2026-03 | Gemini Embedding 2 | 텍스트·이미지·영상·음성·PDF를 한 모델로 |
| 2026-07 | Nemotron 3 Embed 8B | RTEB 1위(78.46) |

눈에 띄는 변화는 두 가지다. 하나는 기본값처럼 쓰이던 OpenAI text-embedding-3-large가 2026년 종합 순위에서 15개 중 13위까지 밀렸다는 점이다. 다른 하나는 MTEB 점수만으로 고르기 어려워졌다는 점이다. MTEB는 단일 언어 텍스트 검색 위주라서 Zilliz가 교차 모달·교차 언어·장문·차원 압축을 따로 재 보니 모든 항목을 이기는 모델은 없었다.

## 2. 논문으로 본 다섯 가지 흐름

### ① 단일 벡터에는 수학적 한계가 있다

구글 딥마인드의 LIMIT 논문(ICLR 2026)은 임베딩 차원마다 표현할 수 있는 top-k 조합의 수에 한계가 있고 문서가 그보다 많아지면 어떤 질의로도 꺼낼 수 없는 조합이 생긴다는 것을 보였다. 이 이론을 바탕으로 만든 아주 단순한 데이터셋 LIMIT에서도 최신 모델들이 실패했다.

2026년 3월 후속 연구는 차원만으로는 이 실패를 다 설명할 수 없다고 보았다. 미세조정을 해도 단일 벡터는 다중 벡터보다 확연히 약했고 LIMIT류 데이터로 단일 벡터 모델을 미세조정하면 MSMARCO 성능이 40% 넘게 떨어지는 망각이 생겼다. 다중 벡터 모델은 거의 떨어지지 않았다. ColBERT 같은 late interaction 방식이 다시 주목받는 배경이다.

### ② 청크에 문서 맥락을 넣는다

청크를 따로 임베딩하면 "이 표가 어느 문서의 몇 장인지" 같은 맥락이 사라진다. voyage-context-3와 pplx-embed-context는 문서 전체 맥락을 청크 벡터에 함께 담는다. Perplexity는 문맥 검색 벤치마크 ConTEB에서 pplx-embed-context-4B가 voyage-context-3(79.45%)와 Anthropic의 Contextual Retrieval(72.4%)을 앞선 81.96%를 냈다고 보고했다.

### ③ 압축 기법을 다시 검증한다

- **Matryoshka(MRL)**: 2026년 5월 논문은 MRL 없이 학습한 모델의 벡터를 잘라도 MRL 모델과 비슷하거나 더 나은 경우가 많고 MRL이 확실히 효과를 보는 건 크기를 80% 이상 줄일 때라고 정리했다.
- **이진 양자화**: 단독으로 쓰면 모든 과제 범주에서 float32보다 확연히 나빠서 권하지 않는다는 결과가 나왔다. 그래서 이진 코드로 후보를 넓게 뽑고 원래 벡터로 다시 점수를 매기는 2단계 구성이 표준처럼 자리 잡았다. 아래 6장에 코드가 있다.

### ④ 추론이 필요한 검색

의미가 비슷한 문서가 아니라 추론을 거쳐야 연결되는 근거를 찾는 분야다. BRIGHT 벤치마크가 기준이 됐고 ACL 2026에는 서베이까지 나왔다. 성적은 아직 낮다. 임베딩 모델 최고 기록이 ReasonEmbed-Qwen3-8B의 nDCG@10 38.1이고 여러 단계로 구성한 파이프라인 DIVER가 46.8이다.

### ⑤ 백본이 다양해진다

pplx-embed는 확산 방식으로 사전학습한 언어모델을 백본으로 썼다. EmbeddingRWKV는 임베딩과 리랭커를 한 모델의 "상태"로 이어 중복 계산을 줄였고 층의 25%만 써도 성능의 98.62%를 유지했다고 보고했다.

## 3. 한국어: 리더보드

2026년 7월 소개된 ko-embedding-leaderboard는 MTEB를 한국어에 맞게 고쳐 Dense와 Sparse 순위를 따로 매긴다. 데이터셋은 Ko-StrategyQA, AutoRAGRetrieval, PublicHealthQA, LawIRKo, WebFAQRetrieval, SQuADKorV1Retrieval, MIRACLRetrievalHardNegative 7개다.

![한국어 검색 임베딩 순위](/assets/img/posts/embedding-ko-leaderboard.png)
_ko-embedding-leaderboard Dense 상위 10개. 파란색은 한국어로 튜닝한 모델이다. 가로축은 74부터 시작한다._

| 순위 | Dense 모델 | 검색 평균(nDCG) |
|---|---|---|
| 1 | perplexity-ai/pplx-embed-v1-4b | 82.79 |
| 2 | dragonkue/snowflake-arctic-embed-l-v2.0-ko | 82.14 |
| 3 | telepix/PIXIE-Rune-v1.0 | 81.57 |
| 4 | Qwen/Qwen3-Embedding-4B | 81.37 |
| 5 | nlpai-lab/KURE-v1 | 80.76 |
| 6 | jinaai/jina-embeddings-v5-text-small | 80.29 |
| 7 | Snowflake/snowflake-arctic-embed-l-v2.0 | 80.00 |
| 8 | BAAI/bge-m3 | 79.30 |
| 9 | google/embeddinggemma-300m | 78.19 |
| 10 | Qwen/Qwen3-Embedding-0.6B | 75.88 |

Sparse 쪽은 PIXIE-Splade-v1.5(78.19)와 splade-ko-v1(77.00)이 1, 2위다. 지난 글에서 다룬 한국어 어휘표 SPLADE가 계속 좋아지고 있다.

## 4. 한국어: 주목할 모델

- **KURE-v1 (고려대 NLP&AI Lab)**: bge-m3를 한국어 데이터로 미세조정한 모델. 1024차원, 8192 토큰. 한국어 RAG에서 기준선으로 많이 쓴다.
- **KURE-v2 (2026)**: 다중 벡터(ColBERT 계열)로 바꾼 후속 모델이다. 백본은 skt/A.X-Encoder-base, 크기는 154M이다. 모델 카드가 밝힌 MTEB(kor, v2) 검색 9개 과제 평균은 0.8160으로 Qwen3-Embedding-8B(0.7826), KURE-v1(0.7616), bge-m3(0.7509)보다 높다. 제목의 "154M이 8B를 넘었다"는 이 자체 보고 수치를 가리킨다. 같은 표에 사이오닉AI의 comsat-embed-ko-8b-preview(0.7927)도 있다.
- **PIXIE (텔레픽스)**: 한국어·영어 dense 모델(Rune)과 한국어 전용 SPLADE를 함께 낸다.

두 리더보드의 순위가 서로 다르다는 점도 기억해 둘 만하다. 하나에서는 pplx-embed-v1-4b가 1위인데, KURE-v2 모델 카드의 표에서는 KURE-v2가 위에 있다. 데이터셋 구성이 다르면 순위도 바뀐다.

## 5. 한국어: 벤치마크와 논문

| 이름 | 내용 |
|---|---|
| KoVRE (2026-08) | 텍스트 질의로 한국어 문서 이미지를 바로 찾는 2B 단일 벡터 검색기. 한국어·영어 질의-페이지 쌍 708,729개로 학습해 8B 단일 벡터 모델과 다중 벡터 기준 모델을 앞섰다고 보고 |
| SDS KoPub VDR (삼성SDS) | 한국 공공문서 시각 검색 벤치마크. 실제 문서 361건, 40,781페이지 |
| KorFinMTEB | 한국 금융 도메인 임베딩 벤치마크. 7개 과제, 26개 데이터셋 |
| NMIXX | 한국어·영어 금융 임베딩. 토크나이저의 한국어 커버리지가 좋은 모델일수록 도메인 적응이 잘 된다고 보고 |

표·도표가 많은 한국어 문서라면 OCR 뒤 텍스트로 찾는 방식과 문서 이미지를 바로 찾는 방식(KoVRE, SDS KoPub VDR 계열)을 함께 비교해 볼 때가 됐다.

## 6. 코드 ① 내 문서로 모델 비교하기

리더보드끼리도 순위가 다르니 결국 자기 문서로 재야 한다. 질의 30~50개와 정답 문서만 있으면 된다. 아래 하네스는 인코더 함수만 바꿔 끼우면 어떤 모델이든 nDCG@10과 Recall@10을 낸다. 차원을 잘랐을 때 성능이 얼마나 떨어지는지도 같은 방식으로 잰다.

```python
"""내 문서로 임베딩 모델을 비교하는 최소 평가 하네스 (nDCG@10, Recall@10)."""
from __future__ import annotations

import math
from typing import Callable

import numpy as np

Encoder = Callable[[list[str]], np.ndarray]  # 문장 목록 → (n, d) 배열


def ndcg_at_k(ranked: list[int], relevant: set[int], k: int = 10) -> float:
    dcg = sum(1 / math.log2(i + 2) for i, d in enumerate(ranked[:k]) if d in relevant)
    ideal = sum(1 / math.log2(i + 2) for i in range(min(len(relevant), k)))
    return dcg / ideal if ideal else 0.0


def evaluate(encode_query: Encoder, encode_doc: Encoder, docs: list[str],
             queries: list[str], qrels: list[set[int]], k: int = 10) -> dict:
    D = encode_doc(docs)
    Q = encode_query(queries)
    D = D / np.linalg.norm(D, axis=1, keepdims=True)  # 코사인 유사도로 맞춘다
    Q = Q / np.linalg.norm(Q, axis=1, keepdims=True)
    scores = Q @ D.T
    ndcg, recall = [], []
    for s, rel in zip(scores, qrels):
        ranked = np.argsort(-s).tolist()
        ndcg.append(ndcg_at_k(ranked, rel, k))
        recall.append(len(set(ranked[:k]) & rel) / len(rel))
    return {"nDCG@10": round(float(np.mean(ndcg)), 4), "Recall@10": round(float(np.mean(recall)), 4)}


def truncate(encoder: Encoder, dim: int) -> Encoder:
    """앞쪽 dim개 차원만 쓴다(Matryoshka식 자르기 실험용)."""
    return lambda texts: encoder(texts)[:, :dim]
```

모델을 끼워 넣는 방법(sentence-transformers):

```python
from sentence_transformers import SentenceTransformer

for name in ["BAAI/bge-m3", "nlpai-lab/KURE-v1", "Qwen/Qwen3-Embedding-0.6B"]:
    m = SentenceTransformer(name)
    enc = lambda t, m=m: m.encode(t, normalize_embeddings=True)
    print(name, evaluate(enc, enc, docs, queries, qrels))
    for dim in (512, 256):  # 차원을 줄였을 때의 손실
        print("  ", dim, evaluate(truncate(enc, dim), truncate(enc, dim), docs, queries, qrels))
```

모델마다 질의와 문서에 붙이는 접두어(예: Qwen3-Embedding의 instruction, E5의 `query: `/`passage: `)가 다르다. 모델 카드대로 `encode_query`와 `encode_doc`를 따로 만들어야 공정하게 비교할 수 있다. KURE-v2 같은 다중 벡터 모델은 PyLate로 따로 평가한다.

## 7. 코드 ② 이진 양자화 + 재점수

부호만 남기는 이진 양자화는 저장 공간을 32분의 1로 줄이지만 단독으로 쓰면 검색 품질이 떨어진다. 후보를 넓게 뽑은 뒤 원래 벡터로 다시 점수를 매기면 대부분 회복된다.

```python
"""이진 양자화로 후보를 넓게 뽑고, 원래 float 벡터로 다시 점수를 매기는 2단계 검색."""
import numpy as np


def to_binary(x: np.ndarray) -> np.ndarray:
    """부호만 남겨 비트로 묶는다: 1024차원 float32(4KB) → 128바이트."""
    return np.packbits(x > 0, axis=1)


def hamming_topk(qb: np.ndarray, db: np.ndarray, k: int) -> np.ndarray:
    dist = np.unpackbits(qb[:, None, :] ^ db[None, :, :], axis=2).sum(axis=2)
    return np.argsort(dist, axis=1)[:, :k]


def search(q: np.ndarray, d_float: np.ndarray, d_bin: np.ndarray, k: int = 10, oversample: int = 4):
    cand = hamming_topk(to_binary(q), d_bin, k * oversample)  # 1단계: 이진 코드로 후보 k×4개
    out = []
    for i, c in enumerate(cand):
        s = d_float[c] @ q[i]                                   # 2단계: float로 재점수
        out.append(c[np.argsort(-s)[:k]])
    return np.array(out)
```

비슷한 문서 50개씩 100묶음(문서 5,000개)을 만든 합성 데이터로 돌려 봤다. 실제 임베딩이 아니라 경향을 보는 실험이다.

```text
저장 크기: float32 20.5MB → binary 0.64MB
정답 문서 top-10 포함률  float: 1.000 | binary만: 0.700 | binary+재점수: 0.990
```

이진 코드만 쓰면 비슷한 문서끼리 구분이 흐려져 정답을 30% 놓쳤고 후보 40개를 float로 다시 매기자 99%까지 돌아왔다. 저장은 이진 코드로, 최종 순위는 float로 정하는 구성이다. 실제 서비스에서는 float 벡터를 디스크에 두고 후보만 읽어 오는 식으로 메모리를 아낀다.

## 체크리스트

1. 리더보드는 후보를 좁히는 데만 쓰고 최종 선택은 **내 문서로 만든 질의 30~50개**로 한다.
2. 한국어라면 KURE·PIXIE 같은 **한국어 특화 모델**을 다국어 대형 모델과 같은 조건으로 비교한다.
3. "A와 B를 모두 만족하는 문서"처럼 조건을 조합하는 질의가 많다면 단일 벡터만 믿지 말고 **다중 벡터(KURE-v2)나 한국어 SPLADE**를 섞는다.
4. 청크가 문서 맥락에 기대는 경우(표, 장·절 구조)는 **문맥형 청크 임베딩**을 검토한다.
5. 차원 축소는 80% 미만이면 일반 모델을 잘라도 충분할 수 있다. **이진 양자화는 재점수와 함께** 쓴다.
6. 표·도표가 많은 문서는 **시각 문서 검색**도 함께 재 본다.

평가 하네스와 이진 양자화 코드는 Python 3과 numpy로 실행해 확인했다(하네스는 가짜 인코더로 동작만 확인). sentence-transformers로 실제 모델을 끼우는 예시는 모델 다운로드가 필요해 이번에는 실행하지 않았다.

## 참고 자료

- [On the Theoretical Limitations of Embedding-Based Retrieval (LIMIT) — ICLR 2026](https://arxiv.org/abs/2508.21038)
- [On Strengths and Limitations of Single-Vector Embeddings — arXiv 2603.29519](https://arxiv.org/abs/2603.29519)
- [To MRL or not to MRL — arXiv 2605.16608](https://arxiv.org/abs/2605.16608)
- [Balancing hierarchical representation and quantization — arXiv 2611.06859](https://arxiv.org/abs/2611.06859)
- [jina-embeddings-v5-text — arXiv 2602.15547](https://arxiv.org/abs/2602.15547)
- [Diffusion-Pretrained Dense and Contextual Embeddings (pplx-embed) — arXiv 2602.11151](https://arxiv.org/abs/2602.11151)
- [Llama-Embed-Nemotron-8B — arXiv 2511.07025](https://arxiv.org/abs/2511.07025)
- [ReasonEmbed — ACL 2026](https://aclanthology.org/2026.acl-long.54/)
- [DIVER — arXiv 2508.07995](https://arxiv.org/abs/2508.07995)
- [EmbeddingRWKV — arXiv 2601.07861](https://arxiv.org/abs/2601.07861)
- [How to Choose the Best Embedding Model for RAG in 2026 — Zilliz](https://zilliz.com/blog/choose-embedding-model-rag-2026)
- [ko-embedding-leaderboard 소개 — 파이토치 한국 사용자 모임](https://discuss.pytorch.kr/t/ko-embedding-leaderboard/11416)
- [KURE-v1](https://huggingface.co/nlpai-lab/KURE-v1) · [KURE-v2](https://huggingface.co/nlpai-lab/KURE-v2)
- [KoVRE — arXiv 2608.01389](https://arxiv.org/abs/2608.01389)
- [SDS KoPub VDR — arXiv 2511.04910](https://arxiv.org/abs/2511.04910)
- [KorFinMTEB (TWICE) — arXiv 2502.07131](https://arxiv.org/abs/2502.07131)
- [NMIXX — arXiv 2507.09601](https://arxiv.org/abs/2507.09601)
