# Parking Lot — 이번 범위에서 의도적으로 제외한 작업

이 항목들은 누락이 아니라 PRD(`specs/product_specs.md` §5 Open Questions)와 아키텍처(`specs/architecture.md` §12 Open Questions & Risks)에서 이미 범위 밖으로 명시한 것들이다. 아래 조건이 충족되면 다시 꺼내 마일스톤으로 승격한다.

- **자동 bisection (v1.1 fast-follow)** — PRD §6 성공기준(3개월 초기 트랙션: Public 리포 20개+, 유료전환 3~5건)을 충족한 뒤 착수. 기술 타당성은 이미 검증됨(`C03/raw/stage3-c03/bisection-feasibility-analysis.md`, GO 판정). 아키텍처 AR-001(서버리스 함수 실행시간 제약)을 먼저 재검토해야 함.
- **실제 결제/구독(빌링) 연동(Stripe 등)** — PRD OQ-001. TIER 마일스톤(M6)은 접근 제어까지만 다루고, 실제 과금·구독 플랜 변경 UI는 별도 기능(예: `BILL`)으로 PRD에 추가 후 태스크화 필요.
- **Team 등급 다중 시트·팀 대시보드 공유·우선지원** — PRD OQ-002.
- **Enterprise 등급(온프레미스·SSO·Performance Data API)** — architecture.md §11 TIER 관련 결정에서 범위 밖으로 명시.
- **서비스 자체 장애 알림(운영자 대상)** — architecture.md AR-003. 최소 요건으로 Sentry 등 도입 검토.
- **키 로테이션 절차 문서화** — architecture.md AR-005.
- **GitHub App 등록·권한 심사 소요 시간** — architecture.md AR-004. 개발 착수와 병행해 미리 신청 진행 권장(태스크는 아니지만 일정 리스크로 추적).
