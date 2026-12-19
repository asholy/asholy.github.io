---
title: "RAG \"LLM 채점기\"도 검증해야 합니다"
date: 2026-12-20 00:30:00 +0900
categories: [AI, RAG]
tags: [RAG, RAG 평가, LLM-as-a-Judge, Ragas, TREC RAG, 환각 탐지, 인용 평가]
image:
  path: /assets/img/posts/rag-evaluation-2026.png
  alt: "RAG 평가 도구 5종이 정답 문맥을 1위로 고른 비율: W&B Weave 94.5%, TruLens 91.2%, Ragas 88.8%, UpTrain 83.8%, DeepEval 78.1%. 같은 GPT-4o로 채점해도 도구마다 점수가 다르다"
description: "RAG 평가는 LLM에게 점수를 매기게 하는 데서 답을 사실 단위로 쪼개 검증하고 채점하는 LLM 자체도 검증하는 쪽으로 옮겨 갔다. 2025~2026년 논문과 TREC RAG 트랙, 실무 도구를 정리했다."
---

토크나이저, 임베딩, 검색, 리랭커, 문맥 구성에 이어 이번에는 평가다. 앞의 글들은 매번 점수를 재며 무엇이 나아졌는지 판단했다. 그런데 그 점수를 매기는 쪽은 얼마나 믿을 수 있을까.

요즘 RAG 평가는 대부분 LLM이 채점한다. Ragas, DeepEval, TruLens 같은 도구가 GPT나 Claude에게 "이 답이 문맥에 근거하는가"를 묻고 점수를 받는다. 편리하지만 2025~2026년 연구들이 공통으로 말하는 점이 있다. LLM 채점기는 측정 도구이므로 쓰기 전에 검증해야 한다.

## 1. 무엇이 바뀌었나

| 흐름 | 예전 | 지금 | 대표 사례 |
|---|---|---|---|
| 관련성 판정 | 사람이 문서마다 판정 | LLM이 판정하고 사람은 일부만 검수 | UMBRELA (TREC 2024·2025 RAG) |
| 답 품질 | 답 전체에 1~5점 | 핵심 사실(너겟)·주장 단위로 쪼개 맞힘/누락/오류를 집계한다 | AutoNuggetizer, RAGChecker |
| 근거 | 답이 문맥과 맞는지 | 문장마다 붙은 인용이 실제로 그 문장을 뒷받침하는지 | TREC 2025 RAG, RAGTIME |
| 채점기 신뢰성 | 사람과 일치율(%)만 보고 | 우연 일치를 뺀 카파, 반복 일관성, 위치 편향까지 잰다 | 2026년 LLM-as-a-Judge 감사 연구들 |
| 통계 | 평균 점수 하나 | 사람 라벨 수백 개로 LLM 점수를 보정하고 신뢰구간을 붙인다 | ARES, PPI 기반 평가 |

## 2. 무엇을 재나

RAG 평가는 검색, 생성, 종단(사용자가 받는 최종 답) 세 층으로 나눠 재야 어디서 틀렸는지 보인다.

| 층 | 묻는 것 | 대표 지표 | 정답 데이터 필요 |
|---|---|---|---|
| 검색 | 정답 근거가 후보에 들어왔나 | Recall@k, Hit Rate, Context Recall | 정답 문서·정답 답변 |
| 검색 | 상위에 쓸모 있는 것만 올라왔나 | nDCG@k, MRR, Context Precision | 관련성 판정 |
| 생성 | 답이 문맥에 근거하나 | Faithfulness, Groundedness | 없음(문맥만) |
| 생성 | 질문에 맞는 답인가 | Answer Relevance | 없음 |
| 종단 | 답이 맞고 빠짐없나 | 주장 단위 Precision·Recall·F1, 너겟 커버리지 | 정답 답변 또는 너겟 |
| 종단 | 인용이 문장을 뒷받침하나 | Citation Support, Citation Precision | 없음(인용 문서만) |
| 종단 | 답할 수 없을 때 삼가나 | 거절 정확도, 오답률 | 답 없는 질문 |

정답 데이터가 필요 없는 지표(Faithfulness 등)는 운영 중 감시에 쓰고 정답이 필요한 지표는 고정 평가셋으로 배포 전에 잰다. 근거성 점수가 높아도 색인 자체가 오래됐으면 답은 틀린다. 문서 최신성은 위 지표가 잡지 못하는 사각지대다.

## 3. 검색 평가: LLM이 관련성을 판정한다

[UMBRELA](https://arxiv.org/pdf/2406.06519)는 Bing의 LLM 관련성 판정기를 오픈소스로 재현한 도구다. TREC 2024 RAG 트랙에서 사람 판정과 비교한 [대규모 연구](https://arxiv.org/html/2411.08275v1)는 UMBRELA 판정이 실행(run) 단위 성능을 정확히 잡아 수작업을 대체할 수 있다고 결론 내렸다. 사람 판정자가 UMBRELA보다 더 엄격했다.

[TREC 2025 RAG 트랙](https://arxiv.org/html/2603.09891v1)은 GPT-4.1, Gemini 2.5 Pro, Qwen3, GPT-OSS를 묶은 LLM 앙상블로 0~4점 판정을 만들었다. 실행 단위 순위는 사람 판정과 잘 맞았지만 질문 단위로 내려가면 일치도가 떨어졌다. 사람·LLM 판정의 상관은 nDCG@30보다 nDCG@100에서 높았다.

문제는 순환(circularity)이다. 같은 LLM을 리랭커와 평가자로 함께 쓰면 점수가 부풀려진다. TREC 2024 데이터로 [UMBRELA로 재정렬한 시스템을 UMBRELA로 채점](https://arxiv.org/pdf/2412.17156)하자 점수가 크게 올랐지만 사람 판정으로는 nDCG 0.68~0.72에 머물렀다. Google DeepMind의 [SIGIR 2025 연구](https://arxiv.org/html/2503.19092v2)도 LLM 판정기가 LLM 기반 랭커에 유리하게 치우친다는 첫 실증 결과를 냈다. LLM 판정기는 사람보다 관대했고 미세한 성능 차이를 잘 가리지 못했다.

정리하면 관련성 라벨은 LLM으로 만들되, 평가용 LLM은 리랭커와 다른 모델로 쓰고 일부는 사람이 판정해 일치도를 먼저 잰다. 관련성과 충분성도 구분한다. 지난 글의 '팀장급'과 '관리감독자' 사례처럼 관련 있는 문서가 들어와도 답하기에 충분하지 않을 수 있다.

## 4. 생성 평가: 답을 사실 단위로 쪼갠다

**너겟 평가.** 좋은 답에 들어가야 할 핵심 사실을 '너겟'으로 뽑고 답이 몇 개를 담았는지 확인한다. 2003년 TREC QA에서 쓰던 방식을 LLM으로 자동화한 것이 [AutoNuggetizer](https://arxiv.org/html/2504.15068v1)다. TREC 2025 RAG 트랙에서 같은 상위 시스템이 사람이 너겟을 배정하면 0.39, LLM이 배정하면 0.50을 받았다. 자동 배정이 후하다는 뜻이라 절대값보다 시스템 간 비교에 쓰는 것이 안전하다.

**주장 단위 검증.** [RAGChecker](https://arxiv.org/html/2408.08067v2)(NeurIPS 2024)는 답과 정답을 주장으로 쪼개 함의 여부를 확인한다. 정밀도·재현율과 함께 검색기·생성기 진단 지표를 따로 내고 기존 지표보다 사람 판정과 상관이 높았다.

**환각 탐지 모델.** 매번 큰 LLM을 부르는 대신 작은 전용 모델로 근거 없는 문장을 잡는 흐름이 굳었다.

| 도구 | 방식 | 특징 |
|---|---|---|
| [LettuceDetect](https://arxiv.org/abs/2502.17125v1) (2025) | ModernBERT 토큰 분류, 8k 토큰 | RAGTruth 예시 단위 F1 79.22%, 최고 모델보다 약 30배 작음 |
| [HHEM-2.1-open](https://arxiv.org/html/2505.04847v2) (Vectara) | 110M 분류 모델 | 다국어 지원, Vectara 환각 리더보드에 사용 |
| [FaithJudge](https://arxiv.org/html/2505.04847v2) (Vectara, 2025) | LLM 판정기 + 사람이 표시한 환각 예시 | 예시를 함께 주어 자동 판정 정확도를 높임 |

**인용 평가.** 문장마다 붙은 인용이 실제로 그 문장을 뒷받침하는지 본다. TREC 2025는 문장마다 완전 지지 1.0, 부분 지지 0.5, 지지 없음 0으로 매겨 가중 정밀도·재현율을 냈다. [CiteEval](https://arxiv.org/html/2506.01829v1)(ACL 2025)은 이진 함의 판정만으로는 부족하다며 검색 문맥 전체와 질문까지 보고 인용을 평가하자고 제안했다. 2026년 [딥리서치 에이전트 인용 연구](https://arxiv.org/html/2605.06635)는 상용 모델의 인용 환각률이 11~57%로 보고됐다고 정리했다.

**점수 맞추기 주의.** 자동 평가 방식을 알고 시스템을 맞추면 점수만 오를 수 있다. [Insider Knowledge](https://arxiv.org/pdf/2601.13227)(2026)는 TREC RAGTIME에서 인용 필터링으로 자동 인용 지지 점수를 0.83에서 0.99로 올렸지만 평가기와 같은 판정을 쓴 탓에 순환이 생긴다고 지적했다.

## 5. 채점기도 검증한다

이 글의 제목이 나온 대목이다. 사람과 일치율이 높아 보여도 우연 일치를 빼면 크게 낮아지고 기준을 어떻게 주느냐에 따라 점수가 달라진다.

| 연구 | 대상 | 핵심 결과 |
|---|---|---|
| [Reliability without Validity](https://arxiv.org/abs/2606.19544) (2026.6) | 21개 판정 모델, 약 54만 건 판정 | 단순 일치율을 카파로 바꾸면 33~41%p 떨어짐. 벤치마크마다 판정 모델 순위가 최대 14계단 바뀜. 반복 일관성 0.95 이상인데도 위치 편향이 0.10을 넘는 모델이 있음 |
| [Do LLM Judges Measure What We Mean?](https://neurips.cc/virtual/2026/178300) (NeurIPS 2026) | 폴란드 공공 RAG 답 386개, 판정 모델 6개 | 범용 기준 대신 사람의 라벨링 지침을 주자 가중 카파가 0.17 안팎 올랐다. 판정 모델끼리 일치도가 0.618인 프롬프트가 전문가와는 0.101에 그쳤고 85%에 만점을 줬다 |
| [Rankers, Judges, and Assistants](https://arxiv.org/html/2503.19092v2) (SIGIR 2025) | LLM 랭커와 LLM 판정기 | 판정기가 LLM 랭커에 유리하게 치우침, 사람보다 관대함 |

판정 모델끼리 서로 잘 맞는다고 해서 맞게 채점한 것은 아니었다. 두 번째 연구의 0.618과 0.101이 그 차이를 보여 준다.

**도구마다 점수가 다르다.** AIMultiple이 질문 1,010개로 [다섯 도구의 문맥 관련성 채점을 비교](https://aimultiple.com/es/rag-evaluation-tools)했다. 모두 GPT-4o와 기본 프롬프트를 썼는데도 정답 문맥을 1위로 고른 비율이 W&B Weave 94.5%에서 DeepEval 78.1%까지 벌어졌다. DeepEval은 정답 문맥에 평균 0.46을 주었고 다른 도구는 0.82~0.91이었다. 문장 중 관련 있는 비율로 재는 방식이라 답이 있어도 군더더기가 많으면 점수가 낮아진다. 다섯 도구 모두 정답과 한 사실만 바꾼 하드 네거티브에 부분 정답보다 높은 점수를 줬다. 단일 실행 결과라 참고용이지만 같은 이름의 지표라도 도구를 바꾸면 이전 점수와 비교할 수 없다는 점은 분명하다.

**통계로 보정하기.** 사람 라벨 수백 개와 LLM 판정 수천 개를 합쳐 편향을 바로잡고 신뢰구간을 구하는 예측 기반 추론(PPI)이 평가에 들어왔다. [ARES](https://arxiv.org/html/2311.09476v2)(NAACL 2024)가 RAG 평가에 처음 적용했고 사람 라벨 수백 개만으로 8개 과제를 정확히 평가했다. Amazon의 [PRECISE](https://arxiv.org/html/2606.05308)(2026)는 이를 순위 지표로 넓혔다. 사람 라벨 100개와 전문가 작업 2시간으로 세 후보 중 최선을 골랐고 A/B 테스트가 그 순위를 확인했다.

채점기 검증 절차를 여러 연구의 권고로 묶으면 이렇다.

1. 사람이 쓸 라벨링 지침을 먼저 쓰고 같은 지침을 판정 프롬프트에 넣는다.
2. 사람 라벨 50~200건과 비교해 단순 일치율이 아닌 카파(순서형이면 가중 카파)를 잰다.
3. 같은 입력을 여러 번 돌려 일관성을 보고 비교 평가면 순서를 바꿔 위치 편향을 확인한다.
4. 만점 비율이 지나치게 높으면 판정기가 가리지 못하는 것이다.
5. 시스템에 쓰는 모델과 다른 모델로 채점하고 보고할 때는 신뢰구간을 붙인다.

## 6. 평가셋은 어떻게 만드나

| 벤치마크 | 연도 | 무엇을 재나 |
|---|---|---|
| [EnterpriseRAG-Bench](https://arxiv.org/html/2605.05253) | 2026.5 | 사내 지식: Slack·Gmail·Jira·Confluence 등 9개 원천 약 50만 문서(합성), 질문 500개 |
| [LIT-RAGBench](https://arxiv.org/html/2603.06198) | 2026.3 (LREC 2026) | 검색과 떼어 생성기만: 통합, 추론, 논리, 표, 거절 |
| [RefusalBench](https://arxiv.org/html/2510.10390v1) | 2025.10 | 답할 수 있는 질문을 176가지 변형으로 답할 수 없게 바꿔 선택적 거절을 잰다 |
| [DRAGOn](https://arxiv.org/html/2507.05713v3) | 2025 | 주기적으로 갱신되는 코퍼스로 질문을 자동 생성하는 동적 벤치마크 |

합성 질문은 어디까지 믿을 수 있을까. [Can we Evaluate RAGs with Synthetic Data?](https://arxiv.org/html/2508.11758)(ECML-PKDD 2025 워크숍)는 합성 벤치마크가 검색 설정이 다른 RAG의 순위는 사람 평가셋과 같게 매겼지만 생성 모델을 비교할 때는 순위가 일관되지 않았다고 보고했다. 2026년 [합성 질문과 실제 질문의 분포 비교 연구](https://arxiv.org/pdf/2609.14579)는 두 질문이 서로 다른 능력을 잰다고 본다. 합성 질문은 코퍼스 전체를 고루 검색하는지 보고 실제 질문은 짧고 모호한 요청에 거절·되묻기·사람 연결을 제대로 하는지 본다. 배포 전 실제 사용자 질문 50~100개를 모으라고 권한다.

사내 RAG라면 이렇게 시작해 볼 만하다. 비중은 연구에서 나온 수치가 아니라 위 연구들의 권고를 바탕으로 잡은 출발점이다.

| 유형 | 비중 | 만드는 법 |
|---|---|---|
| 실제 사용자 질문 | 30~40% | 로그·문의 메일·현업 담당자 인터뷰 |
| 합성 질문 | 30~40% | 문서에서 LLM으로 생성 후 사람이 검수 |
| 답 없는 질문 | 10~20% | 비슷한 문서는 있지만 답은 없는 질문 |
| 어려운 질문 | 10~20% | 다단계, 표, 용어가 다른 질문 |

## 7. 에이전트형 RAG는 궤적을 본다

검색을 여러 번 반복하는 에이전트형 RAG는 최종 답만 보면 왜 틀렸는지 알 수 없다. [TRACE](https://arxiv.org/html/2602.21230)(WWW 2026)는 최종 답만 보고 생기는 '고득점 착시'를 막으려고 계획·근거 연결·효율까지 점수화한다. [DeepHalluBench](https://arxiv.org/pdf/2601.22984)(2026)는 질의 계획→검색→요약→보고서 각 단계에서 어느 환각이 최종 실패를 만들었는지 추적한다. AWS의 [DREAM](https://www.arxiv.org/pdf/2602.18940)(2026)은 평가자도 검색·검증 도구를 쓰게 해 평가 대상과 능력을 맞춘다.

TREC 2025 RAG 트랙에서 NCSU는 에이전트형 RAG가 너겟 커버리지·근거성·인용 정확도는 올렸지만 검색 관련성과 사실 일관성은 내주었다고 보고했다. 점수 하나로는 이런 맞교환이 보이지 않는다.

## 8. 한국어에서는

| 자원 | 내용 |
|---|---|
| [Ko-LongRAG](https://aclanthology.org/2025.findings-emnlp.938/) (EMNLP 2025 Findings) | 최초의 한국어 긴 문맥 RAG 벤치마크, 답 없는 문항 포함 |
| [K-FinHallu](https://arxiv.org/abs/2605.29523) (2026.5) | 한국어 금융 다중 턴 RAG 환각 탐지. 모든 모델에서 '정당한 거절'이 가장 약했다 |
| [KUDGE](https://www.arxiv.org/abs/2409.11239v1) | 한국어 사람 판정 5,012개로 만든 판정기 메타 평가 데이터 |

한국어 채점기는 영어보다 흔들린다. KUDGE 연구는 한국어 채점 능력이 한국어 실력보다 영어 채점 능력에 더 크게 좌우된다고 보고했다. 2026년 [한국어 상담 대화 채점 연구](https://arxiv.org/pdf/2611.04091)에서는 같은 규칙을 한국어로 쓰면 판정 모델 간 카파가 0.745(영어)에서 0.687로 낮아졌다. 부정·조건·예외 문장에서 불일치가 긍정문보다 5.6배 잦았고 뜻이 같은 항목에서도 한 모델이 11~15% 판정을 바꿨다.

그래서 한국어 채점 기준은 긍정문으로 짧게 쓰고 "~하지 않으면 감점" 같은 부정·예외 규칙을 줄이는 편이 낫다. 키워드 채점도 조심해야 한다. 한국어는 어미·조사 변형이 많아 맞는 답을 놓친다. 지난 문맥 구성 실험에서도 "삭제를 할 수 없습니다"가 키워드 목록에 없어 틀림으로 잡혔다.

## 9. 실무 체크리스트

1. 평가셋에 실제 사용자 질문, 합성 질문, 답 없는 질문, 어려운 질문을 섞는다.
2. 검색과 생성을 따로 재고 종단 점수는 그 위에 둔다.
3. 인용이 있는 답이면 문장별 인용 지지율을 잰다.
4. 답 없는 질문의 거절 정확도와 지어낸 답의 비율을 따로 보고한다.
5. LLM 채점기는 사람 라벨 50~200건으로 먼저 검증한다. 일치율이 아니라 카파로 본다.
6. 채점용 LLM은 검색·리랭커·생성에 쓰는 모델과 다른 것을 쓴다.
7. 결과에는 질문 수와 신뢰구간을 함께 적는다. 질문 18개면 한 문제가 5.6%p다.
8. 틀린 답은 사람이 읽고 채점 오류인지 시스템 오류인지 나눈다.
9. 운영 중에는 충실성 탐지를 샘플링해 돌리고 낮은 점수와 불만 사례를 다음 평가셋에 넣는다.

## 정리

RAG의 각 단계를 고칠 때마다 우리는 점수를 보고 판단한다. 그 점수를 LLM이 매긴다면 채점기도 시스템의 일부다. 답은 사실 단위로 쪼개서 보고 채점기는 사람 라벨 일부로 먼저 검증하고 결과에는 질문 수와 신뢰구간을 붙인다. 평가가 흔들리면 앞의 모든 개선이 함께 흔들린다.

## 참고 자료

**논문**

- [Retrieval Augmented Generation Evaluation in the Era of LLMs: A Comprehensive Survey](https://arxiv.org/abs/2504.14891) (2025)
- [UMBRELA](https://arxiv.org/pdf/2406.06519) (2024)
- [A Large-Scale Study of Relevance Assessments with LLMs Using UMBRELA](https://arxiv.org/html/2411.08275v1) (2025)
- [LLM-based relevance assessment still can't replace human relevance assessment](https://arxiv.org/pdf/2412.17156) (2024)
- [Rankers, Judges, and Assistants](https://arxiv.org/html/2503.19092v2) (SIGIR 2025)
- [Overview of the TREC 2025 RAG Track](https://arxiv.org/html/2603.09891v1) (2026)
- [The Great Nugget Recall (AutoNuggetizer)](https://arxiv.org/html/2504.15068v1) (2025)
- [RAGChecker](https://arxiv.org/html/2408.08067v2) (NeurIPS 2024)
- [LettuceDetect](https://arxiv.org/abs/2502.17125v1) (2025)
- [Benchmarking LLM Faithfulness in RAG with Evolving Leaderboards](https://arxiv.org/html/2505.04847v2) (2025)
- [CiteEval](https://arxiv.org/html/2506.01829v1) (ACL 2025)
- [Cited but Not Verified](https://arxiv.org/html/2605.06635) (2026)
- [Insider Knowledge](https://arxiv.org/pdf/2601.13227) (2026)
- [Reliability without Validity](https://arxiv.org/abs/2606.19544) (2026)
- [Do LLM Judges Measure What We Mean?](https://neurips.cc/virtual/2026/178300) (NeurIPS 2026)
- [ARES](https://arxiv.org/html/2311.09476v2) (NAACL 2024)
- [PRECISE](https://arxiv.org/html/2606.05308) (2026)
- [EnterpriseRAG-Bench](https://arxiv.org/html/2605.05253) (2026)
- [LIT-RAGBench](https://arxiv.org/html/2603.06198) (LREC 2026)
- [RefusalBench](https://arxiv.org/html/2510.10390v1) (2025)
- [DRAGOn](https://arxiv.org/html/2507.05713v3) (2025)
- [Can we Evaluate RAGs with Synthetic Data?](https://arxiv.org/html/2508.11758) (2025)
- [Beyond Benchmark Scores: Synthetic and Authentic Query Distributions](https://arxiv.org/pdf/2609.14579) (2026)
- [TRACE](https://arxiv.org/html/2602.21230) (WWW 2026)
- [DeepHalluBench](https://arxiv.org/pdf/2601.22984) (2026)
- [DREAM](https://www.arxiv.org/pdf/2602.18940) (2026)
- [Ko-LongRAG](https://aclanthology.org/2025.findings-emnlp.938/) (EMNLP 2025 Findings)
- [K-FinHallu](https://arxiv.org/abs/2605.29523) (2026)
- [LLM-as-a-Judge & Reward Model: What They Can and Cannot Do (KUDGE)](https://www.arxiv.org/abs/2409.11239v1) (2024)
- [Same Rule, Different Verdicts](https://arxiv.org/pdf/2611.04091) (2026)

**도구·자료**

- [Ragas](https://github.com/vibrantlabsai/ragas)
- [AIMultiple: RAG Evaluation Tools 비교](https://aimultiple.com/es/rag-evaluation-tools) (2026)

**이전 글**

- [VDS 기술 블로그: 적게 넣으면 놓치고, 많이 넣으면 헷갈린다](/posts/rag-context-2026/)
