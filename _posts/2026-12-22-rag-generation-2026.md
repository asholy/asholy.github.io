---
title: "정답이 든 문서를 줘도 RAG는 틀린다"
date: 2026-12-22 18:10:00 +0900
categories: [AI, RAG]
tags: [RAG, 인용, 환각, 거절, 근거 충실성, 구조화 출력, LettuceDetect]
image:
  path: /assets/img/posts/rag-generation-2026.png
  alt: "정답이 든 문서를 넣어 줘도 모델이 원래 모르던 질문의 정답률: 360M 0%, 1.5B 10.0%, 3B 12.8%, 7B 14.6%"
description: "검색이 완벽해도 생성 단계에서 다시 틀린다. 문서 활용, 인용, 거절, 출력 형식, 생성 후 검증에 관한 2025~2026년 연구를 정리했다."
---

전처리편에서 문서를 잘 읽고 잘 자르는 법을 다뤘다. 이번에는 반대쪽 끝, 검색한 문서로 답을 만드는 생성 단계다.

RAG가 틀리면 보통 검색부터 의심한다. 그런데 2025~2026년 연구들은 **검색이 완벽해도 생성 단계에서 다시 틀린다**는 결과를 내놓았다. 모델은 문서를 무시하거나, 근거가 부족해도 답하거나, 그럴듯한 인용을 나중에 갖다 붙인다.

## 1. 정답 문서를 줘도 15% 이하

2026년 [소형 모델 문서 활용도 연구](https://arxiv.org/pdf/2603.11513v1)는 검색 단계를 빼고 정답이 든 문서를 직접 넣어 줬다. 모델이 원래 모르던 질문 756개에서 정답률은 이랬다.

| 모델 크기 | 정답률 |
|---|---|
| 360M | 0% |
| 1.5B | 10.0% |
| 3B | 12.8% |
| 7B | 14.6% |

틀린 답의 61~100%는 문서와 무관한 내용이었다. 문서를 넣었더니 오히려 나빠진 경우도 있다. 모델이 원래 알던 질문에서 문서를 넣자 정답 유지율이 43~58%로 떨어졌다. 저자들은 7B 이하에서는 병목이 검색이 아니라 **문맥 활용**이라고 결론 냈다.

큰 모델이라고 문제가 없는 것은 아니다. 문서 내용이 모델이 학습한 지식과 다르면 모델은 둘 중 하나를 고르거나 섞는다. 2024년 [연구](https://arxiv.org/html/2404.10198v1)는 문서 값이 모델의 사전 지식에서 멀어질수록 문서를 덜 따른다고 보고했다. 사내 규정처럼 일반 상식과 다른 내용일수록 모델이 자기 지식으로 답할 위험이 커진다.

## 2. 인용이 붙었다고 믿으면 안 된다

인용을 붙이는 방식은 크게 두 가지다. 답을 쓰면서 [1]을 함께 생성하는 방식과, 답을 먼저 쓰고 문장마다 근거를 찾아 붙이는 사후 방식이다.

[생성 중 vs 사후 인용 비교](https://arxiv.org/pdf/2509.21557)(2025)에서는 사후 인용이 더 넓고 덜 틀렸다.

| | 생성 중 인용 | 사후 인용 |
|---|---|---|
| 인용 범위(ALCE) | 37% | 75% |
| 인용 정확도(ALCE) | 21% | 42% |
| 답 정확도(사람 평가) | 69% | 78% |
| 인용 환각(사람 평가) | 41% | 37% |

ALCE 수치는 각 방식의 고급 설정 기준이고 사람 평가는 데이터셋 평균이다. 두 방식 모두 인용 품질을 가장 크게 좌우한 것은 검색 품질이었다.

여러 문서를 거치는 답에서는 인용이 빠진다. TU Darmstadt의 [인용 실패 연구](https://arxiv.org/pdf/2510.20303v2)(2026)에서 단일 문서 질문은 3B 이상 모델의 인용 재현율이 95를 넘었지만 여러 문서를 거치는 MuSiQue에서는 GPT-5.2도 약 87이었다. 정답이 든 문서만 인용하고 중간 단계 문서는 빠뜨리는 경향이었다.

더 근본적인 문제도 있다. [Correctness is not Faithfulness](https://arxiv.org/pdf/2412.18004)(2024)는 모델이 답을 먼저 정하고 그럴듯한 문서를 나중에 갖다 붙이는 '사후 합리화'를 확인했다. 인용된 문서가 문장을 뒷받침하더라도 모델이 실제로 그 문서에 기대 답했다는 보장은 없다.

모델 내장 인용 기능도 쓸 만하다. [Claude Citations](https://platform.claude.com/docs/en/build-with-claude/citations)는 API가 인용 위치를 파싱하므로 항상 실제 문서 위치를 가리키고 인용문은 출력 토큰에 세지 않는다. 다만 JSON 구조화 출력과 함께 쓸 수 없고 스캔 PDF는 인용하지 못한다.

## 3. "모르겠다"를 못 한다

근거가 부족할 때 거절하는 능력은 최신 모델에서도 약하다.

- Google의 [Sufficient Context](https://arxiv.org/abs/2411.06037v3)(ICLR 2025)에서 Gemini·GPT·Claude는 문맥이 충분하면 잘 답했지만 부족할 때는 거절하지 않고 틀린 답을 내는 경우가 많았다.
- [RefusalBench](https://arxiv.org/html/2510.10390v1)(2025)에서 거절 정확도는 단일 문서 최고가 Claude-4-Sonnet 73.0%였고 다중 문서에서는 최고가 DeepSeek-R1 47.4%로 떨어졌다. GPT-4o는 놓친 거절이 4.3%로 적었지만 답할 수 있는 질문의 60% 이상을 거절했다.
- 추론 토큰을 늘려도 소용이 없었다. Claude-4-Sonnet에 생각 토큰 4,096개를 줘도 거절 정확도는 1%p 미만 올랐다.
- [GRAB-RAG](https://aclanthology.org/2026.aacl-long.153.pdf)(AACL 2026)는 "문서에 없으면 모른다고 하라"는 지시가 근거가 없는 경우는 잡지만 근거가 틀린 경우는 잡지 못한다고 보고했다.

## 4. JSON으로 받으면 정확도가 떨어질 수 있다

구조화 출력은 설계를 잘못하면 정확도를 깎는다.

- [Capacity, Not Format](https://arxiv.org/pdf/2606.09410)(2026)에서 GPT-4o-mini의 MATH-Hard 정확도는 자유 형식 60%, API JSON 모드 51%, 긴 스키마를 지시문으로 준 JSON 34%, 강제 함수 호출 10%였다.
- [Structure Tax](https://aclanthology.org/2026.aacl-long.209.pdf)(AACL 2026)는 문제가 구조 자체보다 필드 순서에 있다고 봤다. 근거·추론 필드를 먼저 두면 자유 형식과 같거나 나았고 답 필드를 먼저 두면 크게 떨어졌다.

JSON이 필요하면 `근거 → 답 → 인용` 순서로 필드를 둔다.

## 5. 생성 후 한 번 더 거른다

| 층 | 방법 | 비용 |
|---|---|---|
| 규칙 검사 | 인용 번호가 실제 청크인지, 답의 숫자·날짜가 인용 청크에 있는지 코드로 확인 | 거의 없음 |
| 전용 탐지 모델 | 근거 없는 구간을 표시하는 작은 모델 | 낮음 |
| LLM 검증 | 답을 주장 단위로 쪼개 문서와 대조 | 높음 |

[LettuceDetect](https://arxiv.org/html/2502.17125v1)(2025)는 0.4B 규모 모델로 RAGTruth에서 F1 79.2%를 기록해 GPT-4 프롬프트 방식(63.4%)을 앞섰다. 다만 영어로 학습돼 한국어는 직접 검증이 필요하다. Bosch와 Lund 대학의 2026년 [비교 연구](https://lup.lub.lu.se/student-papers/record/9240231/file/9240233.pdf)는 여러 탐지기를 엮은 파이프라인이 단일 방법보다 낫다고 보고했다.

## 6. 실무 기본값

| 항목 | 기본값 |
|---|---|
| 문맥 형식 | 청크마다 번호·제목·날짜 태그 |
| 인용 | 번호 인용 + 코드로 번호 검증, 다중 문서 질문은 사후 인용 추가 |
| 거절 | 고정 문구, 평가 세트에 답 없는 질문 10~20% |
| 문서 충돌 | "문서와 일반 상식이 다르면 문서를 따르고 다르다는 점을 밝혀라" |
| 출력 | 자유 형식 우선, JSON이면 근거 → 답 → 인용 |
| 검증 | 규칙 검사 + 전용 탐지 모델, 중요한 답만 LLM 검증 |
| 작은 모델 | 7B 이하라면 같은 문서로 큰 모델과 먼저 비교 |

## 마치며

검색은 후보를 고르고 리랭커는 순서를 정한다. 그리고 마지막에 모델이 그 문서를 제대로 쓰는지는 따로 확인해야 한다. 답이 없는 질문과 일반 상식과 다른 사내 규정 질문을 평가 세트에 넣어 두면 생성 단계의 문제를 가장 빨리 찾을 수 있다.

## 참고 자료

- [Can Small Language Models Use What They Retrieve?](https://arxiv.org/pdf/2603.11513v1), 2026
- [How faithful are RAG models?](https://arxiv.org/html/2404.10198v1), 2024
- [Generation-Time vs. Post-hoc Citation](https://arxiv.org/pdf/2509.21557), 2025
- [Citation failure / CITENTION](https://arxiv.org/pdf/2510.20303v2), 2026
- [Correctness is not Faithfulness in RAG Attributions](https://arxiv.org/pdf/2412.18004), 2024
- Anthropic, [Citations](https://platform.claude.com/docs/en/build-with-claude/citations)
- [Sufficient Context](https://arxiv.org/abs/2411.06037v3), ICLR 2025
- [RefusalBench](https://arxiv.org/html/2510.10390v1), 2025
- [GRAB-RAG](https://aclanthology.org/2026.aacl-long.153.pdf), AACL 2026
- [Capacity, Not Format](https://arxiv.org/pdf/2606.09410), 2026
- [Structure Tax](https://aclanthology.org/2026.aacl-long.209.pdf), AACL 2026
- [LettuceDetect](https://arxiv.org/html/2502.17125v1), 2025
