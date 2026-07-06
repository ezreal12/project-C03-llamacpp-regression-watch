### TASK-001: 프로젝트 초기 스캐폴딩 (Next.js+Vercel+Neon)

**Milestone:** M1 - 기반 인프라 & 프로젝트 등록
**Component:** Web App
**Estimate:** M

**Goal:**
Next.js(TypeScript) 프로젝트를 Vercel에 배포 가능한 상태로 스캐폴딩하고 Neon PostgreSQL과 연결한다.

**Action Items:**
- [ ] Next.js(TypeScript) 프로젝트 생성, Vercel Pro 프로젝트 연결(Hobby는 상용 서비스에 사용 불가 — Vercel Fair Use 정책 확인됨)
- [ ] Neon PostgreSQL 프로비저닝, **pooled 연결 문자열(`-pooler`)**과 `@neondatabase/serverless` 드라이버로 연결(비-pooled 연결은 서버리스 동시성에서 connection exhaustion 유발, `@vercel/postgres`는 deprecated이므로 사용 안 함)
- [ ] ORM/쿼리 빌더 선택 및 초기 마이그레이션 도구 설정
- [ ] Neon Preview 통합(Vercel Marketplace) 연결 확인 — PR별 DB 브랜치 자동 생성

**Dependencies:**
- Blocked by: None
- Blocks: TASK-002, TASK-003, TASK-004, TASK-005

**Acceptance Criteria:**
- main 브랜치 push 시 Vercel Production 배포가 성공한다
- PR 생성 시 Vercel Preview + Neon DB 브랜치가 자동 생성된다
- 동시 다발 요청(부하 테스트 등)에서 "too many connections" 오류 없이 정상 처리된다
- Typecheck passes

**Related Requirements:** (인프라 기반, 직접 대응하는 PRD ID 없음)
**Related Decisions:** DR-002, DR-003

**Status:** Not Started
