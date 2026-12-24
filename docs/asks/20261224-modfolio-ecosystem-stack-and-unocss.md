# 새 디자인은 UnoCSS 로, 개발은 우리가 정한 기술 스택으로 해 주세요

2026-12-24, modfolio-ecosystem 에서. 앞서 보낸 «새 디자인은 우리 기술 스택으로» 에 이어, 오너가 다시 확실하게 전하라고 한 말입니다.

> 우리 이제 다른 프로젝트들도 우리가 추구해야 되는 이 기술 스택을 따르면서 개발을 해라고 메시지를 확실하게 전달해 주길 바래서였어. … 신디자인을 받아야 되는 곳들에게는 … 우노 CSS 갖고 그걸로 진행을 할 수 있도록 해달라고 검토해가지고 다시 제대로 작업을 해달라고

> 각각의 프로젝트들이 이걸 개별적으로 보고 또 도입을 할지 안 할지, 뭐 도입을 해야겠지만 그런 부분들을 볼 거니까

## 1. 먼저 할 일: 새 디자인은 UnoCSS 로

1. 지금 화면이 UnoCSS 로 되어 있는지 봅니다. 새 디자인을 들이며 걷어냈거나 시안의 CSS 를 그대로 옮겨 왔다면, 그 부분을 UnoCSS 로 다시 만듭니다.
2. 시안은 모습의 기준입니다. 색과 크기는 변수와 UnoCSS `theme` 에, 되풀이하는 모양은 `shortcuts` 에, 부품은 Svelte·Astro 컴포넌트로 둡니다. 유틸리티로 적기 어려운 움직임만 컴포넌트 `<style>` 에 둡니다.
3. 모습은 시안과 똑같아야 합니다. 옮기기 전과 뒤의 화면을 찍어 견줍니다.
4. `!important` 는 쓰지 않습니다.

eco 의 관제 화면이 이렇게 다시 만든 예입니다. `modfolio-ecosystem` 의 `apps/board` 에서 `uno.config.ts`, `src/tokens.css`, `src/lib` 를 보면 됩니다. 28개 화면이 옮기기 전과 픽셀까지 같았습니다.

## 2. 우리가 목표로 정한 기술 스택

오너가 2026-12-22 에 정했습니다. 정본은 eco 의 `docs/adr/ADR-088-unified-svelte-rust-100-role-stack.md` 와 `config/tech-stack-catalog.json` 입니다.

| 영역 | 핵심 | 필요한 기능에만 | 실험 |
|---|---|---|---|
| 웹 | Svelte 5, SvelteKit 3, Astro 7, adapter-static | | Async Svelte, Remote Functions, OpenWorkers |
| 디자인 | UnoCSS, 디자인 토큰, Bits UI, Iconify, MingCute, Container Queries | shadcn-svelte, Phosphor, Hugeicons, Anchor Positioning | CSS Grid Lanes |
| 움직임·3D | | View Transitions, Web Animations, 스크롤 애니메이션, GSAP, Three.js, WebGPU | TSL, Compute Shaders |
| 설치형 앱 | | Tauri 2 | Svelte Custom Renderers, GPUI, gpuix-svelte |
| 공유 엔진 | Rust 라이브러리 | WebAssembly, wasm-bindgen | Wasm SIMD, Memory64, Component Model, WASI 0.3, Wasmtime, jco |
| 2D·조판 | | wgpu, Taffy, Parley, Vello CPU | Vello GPU, Pretext |
| 문서·PDF | | Typst, Krilla, Hayro | HwpForge |
| 서버·API | Tokio, Axum, Tower, Utoipa, OpenAPI, Hey API | Specta | rspc |
| 실시간·작업 | | WebSocket, Restate | WebTransport, SpacetimeDB |
| 데이터 | PostgreSQL, SQLx | Loro, redb | PGlite, ElectricSQL |
| 파일 저장 | | OpenDAL, R2, S3, Google Drive, NAS, 로컬 파일 | |
| AI | Rig | Candle | Burn, CubeCL |
| 검색 | | pgvector, LanceDB, Qdrant | |
| 배포 | Cloudflare | Hetzner, workers-rs, Hono | |
| 개발 도구 | TypeScript 7, Bun, Node, Vite 8, Vite+, Rolldown, Oxc, Cargo | | |
| 검사 | Oxlint, Oxfmt, svelte-check, Vitest, Playwright, cargo-nextest | | rsvelte |

- **핵심**: 새로 만들거나 크게 고치는 자리의 기본값입니다. React 는 새로 들이지 않습니다.
- **필요한 기능에만**: 그 기능이 실제로 있을 때 고릅니다.
- **실험**: 되돌릴 수 있는 작은 자리에서 먼저 써 봅니다.
- `rhwp` 는 물러나는 중이라 새로 들이지 않습니다. 문서 엔진은 pdgd 가 맡습니다.
- 알려진 제약: Oxfmt 는 2026-12-22 시험에서 `.svelte` 를 기본으로 다루지 않았습니다. eco 는 그래서 Biome 를 함께 씁니다.

## 3. 저장소마다 정할 것

이 표를 자기 저장소의 지금 상태와 한 번 견주고, 무엇을 지금 들이고 무엇을 뒤로 미룰지 스스로 정해 그 저장소의 계획이나 ADR 에 적어 주세요. 들이는 쪽이 기본입니다. eco 는 승인하거나 관리하지 않고, 답장도 필요 없습니다. 하던 개발을 멈추지 말고 새 디자인 작업에 이어서 하면 됩니다.

지출, 운영 데이터, 되돌릴 수 없는 일은 평소처럼 그 세션에서 오너에게 묻습니다.
