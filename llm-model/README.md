# LLM fine-tuning과 추론 용어 계층도(Python ver.) 초안

자습하면서 천천히 채우는 초안. 아직 HTML 계층도는 없음.

- 시작: 2026-12-11 (Windows)
- 이어서 할 곳: Mac(MacBook Air M2 16GB)의 local LLM 실습과 함께
- 짝 계층도: [LLM app 용어 계층도](../llm-app.html). 앱 계층도가 모델을 불러 쓰는 쪽이고, 이 계층도는 모델을 재고, 줄이고, 고치고, 돌리는 쪽

## 근거로 삼는 자료

강의가 없는 자습이라, writing-rules.md 2장의 「강의 자료 먼저」 대신 아래 순서로 용어와 정의를 고름.

1. 직접 해 본 실습 기록 (Mac의 01단계부터)
2. 공식 문서: Hugging Face(Transformers, PEFT, TRL), llama.cpp, mlx-lm, Unsloth, 모델 카드
3. 원 논문: LoRA, QLoRA, MoE, DPO 등
4. 맥북 세션 점검 보고 (2026-12-11)

glossary.csv에는 「강의 표기」 칸 대신 출처 칸에 위 자료를 적음.

## 구획 (6개 확정)

| 구획 | 대표 용어 후보 |
|---|---|
| 1 LLM 기본 | token, prompt, context window, 다음 token 예측, temperature. LLM app 계층도의 같은 구획을 복사해서 시작 |
| 2 모델 구조 | parameter, weight, layer, attention, MLP, MoE, expert, Gated DeltaNet |
| 3 추론과 serving | sampling, top-p, top-k, chat template, thinking mode, runtime, KV cache, OpenAI 호환 API |
| 4 양자화와 파일 형식 | quantization, BF16, Q4_K_M, Q8_0, GGUF, safetensors, MLX 형식, 병합 |
| 5 fine-tuning | PEFT, LoRA, QLoRA, rank, alpha, target module, adapter, SFT, DPO, GRPO |
| 6 평가 | benchmark, 개발 세트, 봉인 세트, 대조군, seed, 신뢰 구간, bootstrap, 회귀 |

전체 100개 안팎을 목표로 함.

## 표기에서 정할 것

- fine-tuning: Hugging Face 한국어 문서는 음차 「파인튜닝」이라 원어만 씀 (T3)
- inference(추론), quantization(양자화): TTA 표제어를 확인한 뒤 확정
- token: web API backend 계층도의 인증 token과 이름만 같음. 정의에 ※ 문장으로 구별

## 진행 순서

1. Mac 실습 01단계(기준 한자 혼입률 측정)를 하면서 실제로 쓴 용어를 아래 「모은 용어」에 적음
2. 용어마다 정의 한 줄과 출처를 적음
3. 70개쯤 모이면 llm-app.html을 복사해 데이터만 바꾸는 방식으로 HTML을 만듦
4. 계층도 목록(index.html), README, writing-rules.md의 「만든 계층도」에 더함

## 모은 용어

| 용어 | 구획 | 정의 한 줄 | 출처 | 확인 |
|---|---|---|---|---|
| | | | | |
