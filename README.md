# AI 업무 재설계 · 노하우 축적 시뮬레이터

**「지능은 빌리고, 노하우는 쌓는다 — AI 시대, 기업과 개인은 어떻게 대응해야 하는가?」** (KAIST AIC 50기 · IBE 2반 1팀) 발표자료의 핵심 프레임워크를 바탕으로, 기업의 **AI 업무 재설계 성과(위층)**와 **고유 노하우 축적 루프(아래층)**를 정량 측정하고 36개월 추이를 예측하는 정적 웹 시뮬레이터입니다.

- **라이브 서비스 (Vercel)**: https://ai-knowhow-simulator.vercel.app
- **GitHub 웹 에디터로 바로 수정**: https://github.dev/hyunsoofen/ai-knowhow-simulator

## 주요 기능
1. **통합 시뮬레이션 · 36개월 성과 예측**: 7종 벤치마크 프리셋(매일유업×Lumen, 매일유업×NotCo, 한일시멘트×DeepMind, LG전자×Amazon, Stripe/Morgan Stanley, 단순 AI 도입 함정), 가치 누출(고객 가격인하·AI 벤더) 분해, 테슬라 4단계 데이터 엔진 병목 탐지 및 +20%p 민감도 예측
2. **무엇을 쌓을까 (값 × 비공개 2×2 매트릭스)**: 8대 산업 대표 업무 및 사내 업무 직접 추가 진단, 3단계 필터 퍼널 시각화
3. **개인 SkillHub · 보상 시뮬레이터**: LG전자 SkillHub 모델 기반 3년 누적 절감 시간, 인력 교체 시 노하우 보존율, 보상 계약 구조별 공존 지수, 실전 `SKILL.md` 블루프린트
4. **시나리오 비교 · 병목 처방 리포트**: 스냅샷 저장 비교 표, 맞춤형 우선순위 실행 로드맵 및 핵심 점검 질문 자동 생성

## GitHub에서 직접 수정 및 자동 배포
- `main` 브랜치에 커밋하면 Vercel이 약 2~3초 내로 https://ai-knowhow-simulator.vercel.app 에 자동 반영합니다.
- 안전하게 미리보기를 확인하려면 새 브랜치/PR로 커밋하여 Vercel Preview URL을 확인한 뒤 Merge하세요.