---
title: "한국어 RAG가 엉뚱한 문서를 찾는다면, 임베딩보다 토크나이저부터 의심하라"
date: 2026-12-10 21:30:00 +0900
categories: [AI, RAG]
tags: [RAG, 토크나이저, BM25, Kiwi, Nori, SPLADE, 한국어 검색]
description: "청크 잘림, BM25 매칭 실패, 희소 검색의 어휘표 한계까지. 한국어 RAG에서 토크나이저가 성능을 가르는 지점을 실측 코드와 2026년 연구로 정리했다."
---

사내 문서에 "설비점검 결과는 MES 설비이력 화면에 등록해야 한다"는 문장이 분명히 있다. 그런데 "설비 점검 결과 등록"이라고 물으면 키워드 검색이 이 문서를 못 찾는다. 임베딩 모델을 더 큰 것으로 바꿔 봐도 크게 나아지지 않는다.

원인은 대개 모델보다 한 단계 앞에 있다. 텍스트를 어떤 단위로 자르느냐, 즉 토크나이저다. 이 글에서는 RAG 파이프라인에서 토크나이저가 결과를 바꾸는 지점을 하나씩 살펴보고 직접 돌려 본 코드와 측정값을 함께 싣는다. 코드는 모두 실행해 확인했고 결과도 실제 출력 그대로 옮겼다.

## 1. 토크나이저가 끼어드는 네 군데

| 단계 | 쓰이는 토크나이저 | 잘못 고르면 생기는 일 |
|---|---|---|
| 청킹 | 임베딩 모델의 토크나이저 | 청크 뒷부분이 조용히 잘려 벡터에 반영되지 않음 |
| 키워드 검색(BM25) | 형태소 분석기 또는 공백 | 조사·붙여쓰기 때문에 같은 단어끼리 매칭이 안 됨 |
| 학습형 희소 검색(SPLADE 계열) | 모델의 어휘표 | 어휘표에 없는 한국어 단어가 잘게 쪼개져 신호가 흐려짐 |
| 생성(LLM) | LLM의 토크나이저 | 같은 내용이어도 컨텍스트와 비용이 더 듦 |

세 번째까지가 검색 품질을, 네 번째가 비용을 좌우한다. 아래에서 차례대로 본다.

## 2. 한국어는 토큰을 얼마나 더 쓰나

같은 뜻의 한국어·영어 문장 세 쌍으로 토크나이저별 토큰 수를 재 봤다. 제조 현장 문서에 나올 법한 문장으로 골랐다.

```python
"""같은 뜻의 한국어·영어 문장을 여러 토크나이저로 세어 비교한다."""
from transformers import AutoTokenizer
import tiktoken

PAIRS = [
    ("설비 점검 주기는 생산 계획과 함께 관리해야 합니다.",
     "Equipment inspection cycles should be managed together with the production plan."),
    ("불량률이 3%를 넘으면 해당 로트를 격리하고 원인을 분석한다.",
     "If the defect rate exceeds 3%, isolate the lot and analyze the root cause."),
    ("작업 지시서에는 품번, 수량, 납기일이 반드시 포함되어야 한다.",
     "A work order must include the part number, quantity, and due date."),
]

HF_TOKENIZERS = {
    "bge-m3 (XLM-R)": "BAAI/bge-m3",
    "Qwen3-Embedding": "Qwen/Qwen3-Embedding-0.6B",
    "klue/roberta": "klue/roberta-large",
}


def counters():
    for name, repo in HF_TOKENIZERS.items():
        try:
            tok = AutoTokenizer.from_pretrained(repo)
        except Exception as e:
            print(f"{name}: 건너뜀 ({type(e).__name__})")
            continue
        yield name, lambda s, t=tok: len(t.encode(s, add_special_tokens=False))
    try:
        enc = tiktoken.get_encoding("cl100k_base")  # OpenAI text-embedding-3 계열
        yield "cl100k_base", lambda s: len(enc.encode(s))
    except Exception as e:
        print(f"cl100k_base: 건너뜀 ({type(e).__name__})")


if __name__ == "__main__":
    ko_chars = sum(len(k) for k, _ in PAIRS)
    print(f"{'tokenizer':<18}{'KO tok':>8}{'EN tok':>8}{'KO/EN':>8}{'KO 글자/tok':>12}")
    for name, count in counters():
        ko = sum(count(k) for k, _ in PAIRS)
        en = sum(count(e) for _, e in PAIRS)
        print(f"{name:<18}{ko:>8}{en:>8}{ko / en:>8.2f}{ko_chars / ko:>12.2f}")
```

실행 결과(오프라인 환경이라 로컬에 받아 둔 토크나이저만 측정됐다):

```text
tokenizer           KO tok  EN tok   KO/EN   KO 글자/tok
bge-m3 (XLM-R)          56      51    1.10        1.75
cl100k_base             94      44    2.14        1.04
```

다국어 말뭉치로 학습한 bge-m3(XLM-R 토크나이저)는 한국어와 영어의 토큰 수가 거의 같다. 반면 OpenAI 임베딩이 쓰는 `cl100k_base`는 한국어에 두 배 넘는 토큰을 쓰고 한글 한 글자가 거의 한 토큰이 된다. 문장 세 쌍이라 표본은 작지만 경향은 더 큰 실험과 맞는다. 2026년 10월 AI스크롤이 최신 모델 8종에 FLORES-200 문장 200개를 넣어 본 실험에서도 한국어 입력 토큰이 영어보다 평균 61% 많았다.

실무에서 바로 걸리는 부분은 글자 수 기준 청킹이다. 위 비율로 보면 500자 청크가 bge-m3에서는 약 286토큰이지만 `cl100k_base`에서는 약 480토큰이 된다. 같은 "500자"가 모델에 따라 거의 두 배 차이 난다.

## 3. 조용한 잘림: 임베딩 토크나이저로 세는 청커

임베딩 API나 래퍼는 한도를 넘는 입력을 에러 없이 잘라 버리는 경우가 많다. 그러면 벡터 DB에는 청크 전체가 저장되지만 벡터는 앞부분만 반영한다. 검색이 엉뚱하게 나오는데 원인을 찾기 어려운 대표적인 경우다. 그래서 길이는 답변용 LLM이 아니라 **임베딩 모델의 토크나이저**로 재고 한도를 넘는 청크는 색인 전에 막아야 한다.

아래는 문단 → 줄 → 문장 → 어절 → 토큰 순서로 경계를 찾는 재귀 청커다. 길이는 전부 임베딩 토크나이저로 잰다.

```python
"""임베딩 모델의 토크나이저로 길이를 재는 재귀 청커 + 잘림 검사."""
from __future__ import annotations

from dataclasses import dataclass

from transformers import AutoTokenizer

SEPARATORS = ["\n\n", "\n", ". ", " ", ""]  # 문단 → 줄 → 문장 → 어절 → 토큰 순서로 시도


@dataclass
class Chunk:
    text: str
    n_tokens: int


class TokenChunker:
    def __init__(self, model: str, max_tokens: int = 512, overlap: int = 64):
        self.tok = AutoTokenizer.from_pretrained(model)
        # 모델이 받는 최대 길이에서 특수 토큰([CLS], [SEP] 등) 자리를 뺀다
        special = self.tok.num_special_tokens_to_add(pair=False)
        self.limit = min(max_tokens, self.tok.model_max_length - special)
        self.overlap = overlap

    def n(self, text: str) -> int:
        return len(self.tok.encode(text, add_special_tokens=False))

    def _split(self, text: str, seps: list[str]) -> list[str]:
        if self.n(text) <= self.limit:
            return [text]
        sep, rest = seps[0], seps[1:]
        if sep == "":  # 더 나눌 경계가 없으면 토큰 단위로 자른다
            ids = self.tok.encode(text, add_special_tokens=False)
            return [self.tok.decode(ids[i:i + self.limit]) for i in range(0, len(ids), self.limit)]
        parts = [p + sep for p in text.split(sep)]
        parts[-1] = parts[-1][: len(parts[-1]) - len(sep)]
        out: list[str] = []
        for p in parts:
            out.extend(self._split(p, rest) if self.n(p) > self.limit else [p])
        return out

    def chunk(self, text: str) -> list[Chunk]:
        pieces = self._split(text, SEPARATORS)
        chunks, buf = [], ""
        for p in pieces:
            if buf and self.n(buf + p) > self.limit:
                chunks.append(buf)
                buf = self._tail(buf) + p  # 앞 청크의 끝부분을 겹쳐 붙인다
                if self.n(buf) > self.limit:  # 겹침 때문에 넘치면 겹침을 버린다
                    buf = p
            else:
                buf += p
        if buf.strip():
            chunks.append(buf)
        result = [Chunk(c.strip(), self.n(c.strip())) for c in chunks if c.strip()]
        too_long = [c for c in result if c.n_tokens > self.limit]
        assert not too_long, f"한도를 넘는 청크 {len(too_long)}개"  # 색인 전에 반드시 막는다
        return result

    def _tail(self, text: str) -> str:
        if self.overlap <= 0:
            return ""
        ids = self.tok.encode(text, add_special_tokens=False)
        return self.tok.decode(ids[-self.overlap:])


if __name__ == "__main__":
    doc = ("설비 예방보전 기준\n\n"
           + "프레스 3호기는 매주 월요일 오전에 유압 라인 누유 여부를 점검한다. " * 40
           + "\n\n불량 처리 기준\n\n"
           + "불량률이 3%를 넘으면 해당 로트를 격리하고 원인을 분석한다. " * 40)
    for model in ["BAAI/bge-m3"]:
        ch = TokenChunker(model, max_tokens=256, overlap=32)
        cs = ch.chunk(doc)
        print(f"{model}: 원문 {len(doc)}자 → 청크 {len(cs)}개, 토큰 {[c.n_tokens for c in cs]} (한도 {ch.limit})")
```

```text
BAAI/bge-m3: 원문 2984자 → 청크 8개, 토큰 [246, 247, 247, 247, 247, 252, 252, 252] (한도 256)
```

모든 청크가 한도 안에 들어왔다. 핵심은 마지막 `assert` 한 줄이다. 색인 단계에서 한도를 넘는 청크를 발견하면 조용히 넘어가지 말고 멈추거나 기록해야 한다.

청크 크기는 아직 정답이 없다. 2026년 3월에 나온 대규모 비교 연구(6개 도메인, 임베딩 모델 5종, 전략 36가지)는 문서 구조를 따르는 청킹이 고정 길이 분할보다 낫다고 봤다. 반면 FloTorch의 2026년 벤치마크에서는 단순한 재귀 분할이 답변 정확도 69%로 가장 높았다. 시맨틱 청킹은 조각이 평균 43토큰으로 너무 작아져 54%에 그쳤다. 토큰 기준 재귀 분할을 기본으로 두고 자기 문서와 질의로 비교해 보는 방식을 권한다.

## 4. BM25: 공백, 서브워드, 형태소

키워드 검색에서는 토크나이저 선택이 거의 전부다. 한국어는 조사와 어미가 붙고 띄어쓰기도 들쭉날쭉해서 공백으로 나누면 같은 단어가 서로 다른 토큰이 된다. 세 가지 방식을 같은 BM25로 비교해 봤다. BM25는 외부 패키지 없이 Lucene과 같은 IDF 식으로 직접 구현했다.

```python
"""BM25 토큰화 방식 비교: 공백 vs LLM 서브워드(bge-m3) vs Kiwi 형태소."""
import math
from collections import Counter

DOCS = [
    "프레스 3호기는 매주 월요일에 유압라인 누유를 점검한다.",
    "설비점검 결과는 MES 설비이력 화면에 등록해야 한다.",
    "불량률이 3%를 넘으면 해당 로트를 격리하고 원인을 분석한다.",
    "작업지시서에는 품번, 수량, 납기일이 반드시 포함된다.",
    "금형 교체 후 첫 생산품은 초품검사를 받아야 출하할 수 있다.",
    "자재 입고 시 바코드를 스캔하면 재고가 자동으로 반영된다.",
]
QUERIES = [  # (질의, 정답 문서 번호)
    ("설비 점검 결과 등록", 1),      # 문서는 '설비점검' 붙여쓰기
    ("유압 라인 누유 점검 요일", 0),  # 문서는 '유압라인', '누유를'
    ("로트 격리 기준", 2),           # 문서는 '로트를' (조사)
    ("초품 검사", 4),                # 문서는 '초품검사를'
]


class BM25:
    def __init__(self, corpus: list[list[str]], k1: float = 1.2, b: float = 0.75):
        self.k1, self.b = k1, b
        self.tf = [Counter(d) for d in corpus]
        self.len = [len(d) for d in corpus]
        self.avg = sum(self.len) / len(corpus)
        df = Counter(t for d in corpus for t in set(d))
        n = len(corpus)
        self.idf = {t: math.log(1 + (n - f + 0.5) / (f + 0.5)) for t, f in df.items()}

    def scores(self, query: list[str]) -> list[float]:
        out = []
        for tf, dl in zip(self.tf, self.len):
            s = 0.0
            for t in query:
                if t in tf:
                    f = tf[t]
                    s += self.idf[t] * f * (self.k1 + 1) / (f + self.k1 * (1 - self.b + self.b * dl / self.avg))
            out.append(s)
        return out


def whitespace(text: str) -> list[str]:
    return text.split()


def make_kiwi():
    try:
        from kiwipiepy import Kiwi
    except ImportError:
        return None
    kiwi = Kiwi()
    keep = ("NNG", "NNP", "NR", "XR", "SL", "SN", "VV", "VA")  # 명사·어간·어근·외국어·숫자만
    return lambda s: [t.form for t in kiwi.tokenize(s) if t.tag.startswith(keep)]


def make_subword(model: str = "BAAI/bge-m3"):
    try:
        from transformers import AutoTokenizer
        tok = AutoTokenizer.from_pretrained(model)
    except Exception:
        return None
    return tok.tokenize


def evaluate(name, fn):
    bm25 = BM25([fn(d) for d in DOCS])
    print(f"\n[{name}] 문서2 토큰: {fn(DOCS[1])}")
    for q, gold in QUERIES:
        sc = bm25.scores(fn(q))
        if sc[gold] <= 0:
            print(f"  {q:<16} → 겹치는 토큰 없음")
            continue
        rank = sorted(range(len(DOCS)), key=lambda i: -sc[i]).index(gold) + 1
        print(f"  {q:<16} → 정답 {rank}위 (점수 {sc[gold]:.2f})")


if __name__ == "__main__":
    evaluate("공백", whitespace)
    for name, fn in [("bge-m3 서브워드", make_subword()), ("Kiwi 형태소", make_kiwi())]:
        if fn:
            evaluate(name, fn)
        else:
            print(f"\n[{name}] 건너뜀 (패키지 또는 모델 없음)")
```

결과(서브워드는 Windows, Kiwi는 Linux에서 실행한 출력을 합쳤다. 공백 결과는 두 환경이 같았다):

```text
[공백] 문서2 토큰: ['설비점검', '결과는', 'MES', '설비이력', '화면에', '등록해야', '한다.']
  설비 점검 결과 등록      → 겹치는 토큰 없음
  유압 라인 누유 점검 요일   → 겹치는 토큰 없음
  로트 격리 기준         → 겹치는 토큰 없음
  초품 검사            → 겹치는 토큰 없음

[bge-m3 서브워드] 문서2 토큰: ['▁설', '비', '점검', '▁결과', '는', '▁MES', '▁설', '비', '이', '력', '▁화면', '에', '▁등록', '해야', '▁한다', '.']
  설비 점검 결과 등록      → 정답 1위 (점수 8.85)
  유압 라인 누유 점검 요일   → 정답 1위 (점수 10.46)
  로트 격리 기준         → 정답 1위 (점수 5.22)
  초품 검사            → 정답 1위 (점수 2.91)

[Kiwi 형태소] 문서2 토큰: ['설비', '점검', '결과', 'MES', '설비', '이력', '화면', '등록']
  설비 점검 결과 등록      → 정답 1위 (점수 6.08)
  유압 라인 누유 점검 요일   → 정답 1위 (점수 2.80)
  로트 격리 기준         → 정답 1위 (점수 3.00)
  초품 검사            → 정답 1위 (점수 2.85)
```

공백 토큰화는 네 질의 모두 정답 문서와 겹치는 토큰이 하나도 없었다. "로트"와 "로트를"을 다른 단어로 보기 때문이다.

서브워드와 형태소는 이 작은 예제에서 둘 다 정답을 찾았다. 하지만 토큰을 보면 차이가 있다. bge-m3 토크나이저는 "설비"를 `▁설`과 `비`로, "이력"을 `이`와 `력`으로 쪼갠다. 이런 한 글자 조각은 다른 문서에도 흔해서 문서가 수만 건으로 늘면 잡음이 된다. Kiwi는 `설비`, `이력`처럼 사람이 검색에 쓰는 단위를 그대로 남긴다.

큰 벤치마크에서도 결과는 같은 방향이다.

- BGE-M3 논문의 부록 실험에서는 Lucene 언어 분석기(토큰화, 어간 추출, 불용어 제거)를 쓴 BM25가 XLM-RoBERTa 토크나이저를 그대로 쓴 BM25보다 성능이 높았다.
- 2022년 "Better Than Whitespace" 연구는 전용 분석기가 없는 언어라면 WordPiece 서브워드가 공백보다 낫고 전용 분석기와 함께 쓰면 더 좋아지는 경우가 많다고 보고했다.
- 2026년 3월 ICLR 워크숍 논문은 BM25는 그대로 두고 OCR과 언어별 전처리만 바꿔 봤다. 다국어 평균이 73.88%에서 82.78%로 올라 멀티모달 검색기 ColQwen2(84.36%)와의 차이가 1.6점까지 줄었다. 일본어는 단어 분절 단계 하나를 끄자 85.47%에서 39.82%로 떨어졌다.

정리하면 한국어 BM25에는 형태소 분석기가 기본이다. 파이썬 단계에서는 Kiwi가 설치와 속도 면에서 무난하고 검색 엔진을 쓴다면 Nori를 쓰면 된다.

## 5. 운영 환경: Elasticsearch·OpenSearch의 Nori 설정

검색 엔진에서는 Nori 분석기로 같은 일을 한다. 도메인 용어는 사용자 사전으로 잡아 주는 것이 효과가 크다. 아래는 설정 예시다(analysis-nori 플러그인 필요, Elasticsearch 8.x·OpenSearch 2.x 문법).

```json
PUT rag_ko
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "ko_tok": {
          "type": "nori_tokenizer",
          "decompound_mode": "mixed",
          "discard_punctuation": true,
          "user_dictionary_rules": [
            "초품검사 초품 검사",
            "유압라인 유압 라인",
            "MES"
          ]
        }
      },
      "filter": {
        "ko_pos": {
          "type": "nori_part_of_speech",
          "stoptags": ["E", "IC", "J", "MAG", "MAJ", "MM", "SP", "SSC", "SSO",
                       "SC", "SE", "XPN", "XSA", "XSN", "XSV", "UNA", "NA", "VSV"]
        }
      },
      "analyzer": {
        "ko": {
          "type": "custom",
          "tokenizer": "ko_tok",
          "filter": ["ko_pos", "nori_readingform", "lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": { "type": "text", "analyzer": "ko" }
    }
  }
}
```

- `decompound_mode: mixed`는 복합어 원형과 분해된 형태를 함께 색인한다. "초품검사"로도, "초품"이나 "검사"로도 찾을 수 있다.
- `user_dictionary_rules`의 `"초품검사 초품 검사"`는 "초품검사를 한 단어로 보되 이렇게 나눠라"라는 뜻이다. 사내 약어와 품목명은 여기에 모아 두면 된다.
- `nori_part_of_speech`로 조사(J)와 어미(E)를 빼야 "로트를"과 "로트"가 같은 토큰이 된다.

적용 후에는 `GET rag_ko/_analyze` 에 `{"analyzer": "ko", "text": "설비점검 결과는 ..."}`를 보내 실제 토큰을 꼭 확인하자.

## 6. 학습형 희소 검색: 어휘표가 병목이다

SPLADE 같은 학습형 희소 검색은 단어별 가중치를 모델이 학습하기 때문에 BM25보다 똑똑하고 어떤 단어가 매칭됐는지 볼 수 있어 dense보다 설명하기 쉽다. 대신 표현 공간이 백본 모델의 어휘표에 묶여 있다. 영어 중심 어휘표라면 한국어 단어가 잘게 쪼개져 신호가 흐려진다. 2026년 WSDM Cup에 참가한 네이버랩스 유럽 팀도 이 계열이 다국어에서 고전한 원인으로 고정 어휘표 의존을 꼽았다.

2026년에 나온 해법은 크게 세 갈래다.

| 접근 | 방식 | 출처 |
|---|---|---|
| MILCO | 여러 언어의 질의·문서를 공유된 영어 어휘 공간으로 옮긴다. 560M 모델로 39개 언어에서 BGE-M3·Qwen3-Embed보다 좋은 성능을 보고 | ICLR 2026 |
| SPLARE | 어휘표 대신 희소 오토인코더(SAE)의 잠재 특징을 쓴다. 다국어·도메인 밖 환경에서 어휘 기반 방식보다 꾸준히 우세 | 네이버랩스 유럽, 2026 |
| SemBridge | 다국어 dense 임베딩을 다리 삼아 원래 언어와 대상 언어의 어휘표를 정렬해 언어를 옮긴다 | EMNLP 2026 |

한국어에서는 어휘표를 아예 한국어로 만든 모델을 쓰는 방법도 있다. 2026년 4월 AWS 기술 블로그는 `klue/roberta-large` 백본에 한국어 전용 토크나이저(어휘 32,000개)를 쓴 SPLADE 모델을 OpenSearch에 올려 MIRACL-ko(질의 213개, 문서 1만 건)로 비교했다.

| 방식 | R@10 | nDCG@10 |
|---|---|---|
| BM25 (Nori) | 90.60% | 0.6211 |
| Titan v2 (dense) | 92.50% | 0.6962 |
| 한국어 SPLADE (klue-large) | 94.80% | 0.7090 |
| BM25 + 한국어 SPLADE | 95.30% | 0.7530 |
| BM25 + Titan + 한국어 SPLADE | 96.20% | 0.7609 |

단일 모델 중에서는 한국어 어휘표를 쓴 희소 모델이 dense보다 높았고 세 방식을 합친 하이브리드가 가장 좋았다.

## 7. 합치기: RRF로 순위 융합

방식마다 점수 척도가 달라서 점수를 그대로 더하기는 어렵다. 순위만 쓰는 RRF(Reciprocal Rank Fusion)가 가장 간단하고 튼튼하다.

```python
"""여러 검색기의 순위를 RRF(Reciprocal Rank Fusion)로 합친다."""
from collections import defaultdict


def rrf(rankings: dict[str, list[str]], k: int = 60, weights: dict[str, float] | None = None, top_n: int = 5):
    """rankings: {검색기 이름: [문서 id, ...] (1위부터)}"""
    weights = weights or {}
    score: dict[str, float] = defaultdict(float)
    for name, ids in rankings.items():
        w = weights.get(name, 1.0)
        for rank, doc_id in enumerate(ids, start=1):
            score[doc_id] += w / (k + rank)
    return sorted(score.items(), key=lambda x: -x[1])[:top_n]


if __name__ == "__main__":
    result = rrf({
        "bm25_kiwi": ["d2", "d7", "d1", "d9"],   # 키워드가 정확히 맞는 문서
        "dense":     ["d7", "d3", "d2", "d5"],   # 의미가 비슷한 문서
        "splade_ko": ["d7", "d2", "d4", "d1"],
    }, weights={"bm25_kiwi": 1.0, "dense": 1.0, "splade_ko": 1.0})
    for doc_id, s in result:
        print(f"{doc_id}: {s:.4f}")
```

```text
d7: 0.0489
d2: 0.0484
d1: 0.0315
d3: 0.0161
d4: 0.0159
```

세 검색기 모두 상위에 올린 `d7`과 `d2`가 위로 올라오고 한 검색기에서만 높았던 문서는 뒤로 밀린다. 품번이나 오류 코드처럼 정확히 맞아야 하는 질의가 많다면 `bm25_kiwi` 가중치를 조금 올리면 된다.

## 8. 앞으로: 토크나이저 없는 모델

토크나이저 자체를 없애려는 흐름도 있다. 메타의 Byte Latent Transformer(BLT)는 고정 어휘표 없이 바이트를 엔트로피 기준으로 묶어 처리하며 8B 규모까지 토큰 기반 모델과 대등한 성능을 보였다. 2026년 3월에는 Llama 3.1 8B·70B를 바이트 수준 구조(HAT)로 바꾼 모델도 공개됐다. 한국어처럼 토큰 효율이 나쁜 언어에는 반가운 방향이지만 임베딩·검색 모델로 실무에 쓸 단계는 아직 아니다.

## 체크리스트

1. 청크 길이는 **임베딩 모델의 토크나이저**로 잰다. 글자 수 기준이라면 모델별 한국어 글자/토큰 비율을 먼저 잰다.
2. 한도를 넘는 청크는 색인 전에 **막거나 기록한다**. API가 조용히 자르는 경우가 많다.
3. 한국어 BM25에는 **형태소 분석기**(Kiwi, Nori, Mecab)를 쓰고 조사·어미를 뺀다. LLM 서브워드 토크나이저를 그대로 쓰지 않는다.
4. 도메인 용어는 **사용자 사전**에 넣는다.
5. 여유가 있으면 **한국어 어휘표 SPLADE를 더한 하이브리드**를 검토하고 합칠 때는 RRF를 쓴다.
6. PDF·스캔 문서는 검색기를 바꾸기 전에 **OCR과 정규화 품질**부터 본다.

예제 코드는 Python 3.13에서 실행했다. 필요한 패키지는 `transformers`, `tiktoken`, `kiwipiepy`이며 BM25와 RRF는 표준 라이브러리만 쓴다.

## 참고 자료

- [토큰 많이 먹는 한글, AI시대에 경쟁력이 있을까 — 디지털데일리 (2026-10)](https://www.ddaily.co.kr/page/view/2026100909090199289)
- [How to Catch Embedding Truncation with Token Checks During RAG Ingestion — OneUptime (2026-11)](https://oneuptime.com/blog/post/2026-11-16-how-to-catch-embedding-input-truncation-with-token-length-checks-during-rag-ingestion/view)
- [A Systematic Investigation of Document Chunking Strategies and Embedding Sensitivity — arXiv 2603.06976 (2026-03)](https://arxiv.org/abs/2603.06976)
- [10 Chunking Strategies That Make or Break Your RAG Pipeline — FloTorch 2026 벤치마크 인용](https://dev.to/klement_gunndu/10-chunking-strategies-that-make-or-break-your-rag-pipeline-4cng)
- [M3-Embedding (BGE-M3) — arXiv 2402.03216](https://arxiv.org/abs/2402.03216)
- [Better Than Whitespace: Information Retrieval for Languages without Custom Tokenizers — arXiv 2210.05481](https://arxiv.org/abs/2210.05481)
- [Retrieval or Representation? Reassessing Benchmark Gaps in Multilingual and Visually Rich RAG — arXiv 2603.04238 (2026-03)](https://arxiv.org/abs/2603.04238)
- [MILCO: Learned Sparse Retrieval Across Languages via a Multilingual Connector — ICLR 2026](https://arxiv.org/abs/2510.00671)
- [Naver Labs Europe @ WSDM Cup 2026 — arXiv 2602.20986](https://arxiv.org/abs/2602.20986)
- [SPLARE — arXiv 2603.13277 (2026-03)](https://arxiv.org/abs/2603.13277)
- [SemBridge — EMNLP 2026](https://aclanthology.org/2026.emnlp-main.622.pdf)
- [한국어 SPLADE Neural Sparse 모델과 OpenSearch 하이브리드 검색 — AWS 기술 블로그 (2026-04)](https://aws.amazon.com/ko/blogs/tech/ko-splade-neural-sparse-opensearch-hybrid/)
- [Byte Latent Transformer: Patches Scale Better Than Tokens — arXiv 2412.09871](https://arxiv.org/abs/2412.09871)
- [A Family of LLMs Liberated from Static Vocabularies — arXiv 2603.15953 (2026-03)](https://arxiv.org/abs/2603.15953)
