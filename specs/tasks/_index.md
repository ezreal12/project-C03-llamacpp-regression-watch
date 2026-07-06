# Tasks — RegressionWatch (C03)

**Last updated:** 2026-07-06
**Source:** `specs/product_specs.md` (PRD), `specs/architecture.md` (아키텍처)

## 개요

이 태스크 목록은 PRD의 6개 기능(BENCH·REGD·DASH·ALRT·FORK·TIER)을 아키텍처의 8개 컴포넌트/결정기록에 따라 6개 마일스톤·27개 태스크로 분해한 것이다. FORK 요구사항은 별도 마일스톤이 아니라 M1(프로젝트 등록은 원본/포크 무관)·M3(커밋조회는 프로젝트 자신의 repo 기준)·M4(이슈제기 대상 repo 설정)에 각각 반영되어 있다(architecture.md §4.1 Key Design Notes 참조).

## 마일스톤 요약

| 마일스톤 | 사용자 관점 결과물 | 태스크 | 관련 PRD 기능 |
|---|---|---|---|
| M1 - 기반 인프라 & 프로젝트 등록 | GitHub App 설치 → 프로젝트 자동 등록 + 티어 배정 | TASK-001~005 | TIER-REQ-001, FORK-REQ-001 |
| M2 - 벤치마크 실행 & 업로드 | `rwatch` CLI/Action 설치 → 첫 벤치마크 결과가 쌓임 | TASK-006~011 | BENCH, TIER-REQ-002 |
| M3 - 회귀 감지 & 원인 힌트 | 인위적 회귀 주입 시 알림 생성 + 의심 파일 태깅 | TASK-012~015 | REGD, FORK-REQ-002 |
| M4 - 대시보드 | 시계열 그래프 확인, 알림 무시/이슈제기 | TASK-016~020 | DASH, FORK-REQ-003 |
| M5 - 알림 | 회귀 시 Slack/이메일 도착(유료 등급) | TASK-021~024 | ALRT |
| M6 - 티어 접근제어 완성 | Public→Private 전환 시 즉시 서비스 중단 | TASK-025~027 | TIER-REQ-003/004 |

**이번 범위 밖(의도적 제외, PRD `specs/product_specs.md` §5 Open Questions 참조):** 실제 결제/구독(빌링) 연동, Team 등급 다중 시트·팀 대시보드 공유, Enterprise 등급, v1.1 자동 bisection. `parking-lot.md` 참조.

## 의존성 그래프

```
M1
001(스캐폴딩) ─┬─→ 002(GitHub App) ─┬─→ 004(Project+티어) ─┬─→ 005(소유권 미들웨어)
               └─→ 003(OAuth 로그인) ─────────────────────┘
                                                            │
M2                                                          ▼
                                                    009(HW/BenchmarkRun+수집API)
                                              ┌──────────┼──────────┬─────────┐
                                              ▼          ▼          ▼         ▼
                                        006(CLI init) 010(HW1개제한) 016(M4) 026(M6)
                                              │
                                              ▼
                                        007(rwatch run) ──→ 011(실패기록)
                                              │
                                              ▼
                                        008(GitHub Action)

M3                                            009
                                               │
                                               ▼
                                        012(이동평균+Alert) ─┬─→ 013(커밋구간,FORK) ─→ 014(파일패턴)
                                                             ├─→ 015(임계값설정) ─────────┐
                                                             └─→ 017(M4) / 022(M5)        │
M4                                                                                        ▼
                                        016(그래프) ─┬─→ 020(Free제한)                 018(이슈링크,FORK)
                                        017(목록+액션,←012,005) ─┬─→ 018 ─┘
                                                                 ├─→ 019(감사로그)
                                                                 └─→ 023(M5)
M5
                                        021(채널등록+암호화,←004,005) ─┬─→ 022(아웃박스,←012) ─→ 023(디스패처,←017) 
                                                                      └─→ 024(Free차단 E2E)

M6
                                        025(웹훅,←002,004) ─┐
                                        026(폴백,←009)     ─┴─→ 027(중단+안내)
```

**핵심 경로(Critical Path, 약 8단계):** TASK-001 → 002 → 004 → 005 → 009 → 012 → 017 → (018 또는 023) — 프로젝트 등록 인프라(M1)와 수집 API(TASK-009)가 이후 모든 마일스톤의 공통 병목이므로 최우선으로 진행해야 한다.

**병렬 가능 트랙:** M2의 CLI(006~008)와 Web App 수집 API(009~011)는 API 계약(DR-008)만 먼저 고정하면 이후 서로 다른 개발자가 병렬 진행 가능. M4(대시보드 UI)와 M5(알림 백엔드)는 TASK-012 완료 후 서로 독립적으로 병렬 진행 가능.

## Task Status

| # | Task | Milestone | Status | Blocked by |
|---|------|-----------|--------|------------|
| TASK-001 | 프로젝트 초기 스캐폴딩(Next.js+Vercel+Neon) | M1 | Not Started | None |
| TASK-002 | GitHub App 매니페스트 & 설치 플로우 | M1 | Not Started | TASK-001 |
| TASK-003 | GitHub OAuth 로그인 + 세션 | M1 | Not Started | TASK-001 |
| TASK-004 | 설치 웹훅으로 Project 생성 + 티어 자동배정 | M1 | Not Started | TASK-002 |
| TASK-005 | 프로젝트 소유권 기반 API 접근제어 미들웨어 | M1 | Not Started | TASK-003, TASK-004 |
| TASK-006 | rwatch CLI 스캐폴딩 + `rwatch init` | M2 | Not Started | TASK-009 |
| TASK-007 | llama-bench 실행 래퍼 + JSON 변환(`rwatch run`) | M2 | Not Started | TASK-006, TASK-009 |
| TASK-008 | regressionwatch-action(GitHub Action) | M2 | Not Started | TASK-007 |
| TASK-009 | HardwareProfile/BenchmarkRun 스키마 + 수집 API | M2 | Not Started | TASK-004, TASK-005 |
| TASK-010 | Free 등급 HardwareProfile 1개 제한 | M2 | Not Started | TASK-009 |
| TASK-011 | 업로드 실패 처리 & CI 로그 기록 | M2 | Not Started | TASK-007 |
| TASK-012 | 이동평균 비교 + RegressionAlert 생성 | M3 | Not Started | TASK-009 |
| TASK-013 | 커밋 구간 조회(프로젝트 자신 repo 기준) | M3 | Not Started | TASK-012 |
| TASK-014 | GGML 파일패턴 매칭 & 의심파일 태깅 | M3 | Not Started | TASK-013 |
| TASK-015 | 커스텀 임계값/윈도우 설정 API | M3 | Not Started | TASK-005, TASK-012 |
| TASK-016 | 시계열 그래프 + 필터 UI | M4 | Not Started | TASK-009, TASK-005 |
| TASK-017 | RegressionAlert 목록 + 무시/이슈제기 액션 | M4 | Not Started | TASK-012, TASK-005 |
| TASK-018 | 이슈제기 딥링크 + issue_target_repo 설정 API | M4 | Not Started | TASK-017, TASK-015 |
| TASK-019 | AlertActionLog 기록 | M4 | Not Started | TASK-012, TASK-017 |
| TASK-020 | Free 등급 대시보드 표시 제한 | M4 | Not Started | TASK-016, TASK-010 |
| TASK-021 | NotificationChannel 등록 API + 암호화 | M5 | Not Started | TASK-005, TASK-004 |
| TASK-022 | pending_notifications 아웃박스 적재 | M5 | Not Started | TASK-012, TASK-021 |
| TASK-023 | Cron 디스패처(발송+재시도+실패기록) | M5 | Not Started | TASK-022, TASK-017 |
| TASK-024 | Free 등급 알림채널 차단 확인(E2E) | M5 | Not Started | TASK-021 |
| TASK-025 | GitHub 웹훅(가시성 변경) 리시버 | M6 | Not Started | TASK-002, TASK-004 |
| TASK-026 | 업로드 시점 가시성 재확인 폴백 | M6 | Not Started | TASK-009 |
| TASK-027 | Private 전환 시 서비스 중단 + 업그레이드 안내 | M6 | Not Started | TASK-025, TASK-026 |
