# How Context Distillation Works

**프롬프트를 가중치에 굽는다.** 긴 프롬프트 C를 붙인 모델의 다음 토큰 분포 p₀(X | C)를, 프롬프트 없는 같은 모델 p_θ(X)가 내도록 KL로 학습하는 맥락 증류(context distillation)를 Askell et al.(2021)의 정의에서 출발해 Snell et al.(2022), Llama 2(2023)까지 따라가며, 장난감 모델을 브라우저에서 직접 증류해 보는 인터랙티브 교육 자료입니다.

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-context-distillation-works/)**

## 다루는 내용

1. **프롬프트는 공짜가 아니다** · 4,600단어 HHH 프롬프트가 컨텍스트 창과 계산에서 차지하는 몫 계산기
2. **정의** · D_KL(p₀(X|C) ‖ p_θ(X)), 프롬프트로 미세조정하는 것(P(X)를 바꿈)과의 차이
3. **직접 증류해 보기** · 사용자 메시지 20개 × 답 첫머리 8개 장난감 모델. 분포 전체 KL / 상위 k개 + 나머지 / 샘플 N개 / hard label, 증류 데이터에서 위험한 요청을 빼면 생기는 일
4. **무엇을 따라 하게 하나** · 상위 50개 로그 확률 + 나머지 1칸(51칸 KL), 샘플 100개 경험 분포
5. **Askell et al. (2021)의 결과** · 프롬프팅과 거의 같은 성능, 53% 선호, 정렬세
6. **Snell et al. (2022)** · 지시·예시·스크래치패드 증류, 8자리 덧셈 0% → 95%, SPIDER에서 경사 하강법 대비 +9%p
7. **Llama 2** · 안전 맥락 증류와 targeted context distillation(보상 모델로 거르기), Ghost Attention
8. **지식 증류와의 관계, 한계**
9. 정리와 퀴즈 8문항

## 데모에 대해

- 3절 학습기는 특징 7개 → logit 8개 선형 모델이고, 순수 JavaScript(Adam)로 브라우저에서 학습합니다. 수치는 논문의 것이 아닙니다.
- 7절 targeted context distillation 산점도는 논문 그림 16b의 정성적 경향을 따르도록 만든 시뮬레이션입니다.
- 표의 수치는 논문 원문에서 옮겼습니다.

## 참고

- Askell et al. (2021), *A General Language Assistant as a Laboratory for Alignment* — [arXiv:2112.00861](https://arxiv.org/abs/2112.00861)
- Snell, Klein & Zhong (2022), *Learning by Distilling Context* — [arXiv:2209.15189](https://arxiv.org/abs/2209.15189)
- Touvron et al. (2023), *Llama 2: Open Foundation and Fine-Tuned Chat Models* — [arXiv:2307.09288](https://arxiv.org/abs/2307.09288)
- Bai et al. (2022), *Training a Helpful and Harmless Assistant with RLHF* — [arXiv:2204.05862](https://arxiv.org/abs/2204.05862)
- Hinton, Vinyals & Dean (2015), *Distilling the Knowledge in a Neural Network* — [arXiv:1503.02531](https://arxiv.org/abs/1503.02531)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
