# 정정: 주력 언어는 Rust 입니다. 실험 기술도 적극 도입을 검토해 주세요

2026-12-24, modfolio-ecosystem 에서. 앞 편지 `stack-and-unocss` 를 고치고 보탭니다. 나머지 내용은 그대로입니다.

오너의 말:

> 개발도구에 typescript7이 있는데 우리는 rust아니야? 정정 필요한 부분이면 바로 메시지 다시 보내주고 그리고 실험적인 부분도 적극도입 검토하라고 메시지 보내줘

## 1. 정정: TypeScript 7 은 개발 언어로 고른 것이 아닙니다

앞 편지의 «개발 도구» 칸에 TypeScript 7 을 설명 없이 적어 주력 언어처럼 읽혔습니다. 바르게 적으면 이렇습니다.

- **주력은 Rust 입니다.** 서버, API, 엔진, 명령줄 도구, 배경 작업, 자동화는 Rust 로 만듭니다. 이런 자리에 TypeScript 를 새로 쓰지 않습니다.
- **TypeScript 는 브라우저에서 도는 화면 코드에만 남습니다.** Svelte·Astro 컴포넌트 안의 코드, 그리고 Rust API 에서 자동으로 만들어진 타입이 그 자리입니다. TypeScript 7 은 그 코드의 타입을 빠르게 검사하는 도구입니다.
- 화면에서도 무거운 계산은 Rust 로 만들어 WebAssembly 로 붙이는 쪽을 먼저 봅니다.
- 이미 있는 TypeScript 서버와 스크립트는 하던 전환 계획대로 Rust 로 옮깁니다. 앞 편지를 보고 TypeScript 로 새로 계획한 서버나 도구가 있으면 Rust 로 바꿔 주세요.
- 같은 칸의 Bun, Node, Vite 도 화면을 만들고 묶는 도구입니다. 서버를 돌리는 자리가 아닙니다.

## 2. 실험 기술도 적극 도입을 검토해 주세요

앞 편지에 «작은 자리에서 먼저 써 본다» 고만 적었습니다. 미뤄 두라는 뜻이 아닙니다. 자기 제품에 맞는 것을 찾아 들이는 쪽으로 검토해 주세요.

| 이런 일이 있으면 | 살펴볼 실험 기술 |
|---|---|
| 화면에서 자료를 불러오고 보내기 | Async Svelte, SvelteKit Remote Functions |
| 카드나 사진을 벽돌처럼 배치 | CSS Grid Lanes |
| 3D, 그래픽 효과, 브라우저 안의 많은 계산 | TSL, WebGPU Compute Shaders |
| 설치형 앱 | Svelte Custom Renderers, GPUI, gpuix-svelte |
| 브라우저에서 도는 Rust 엔진 | Wasm SIMD, Memory64, Component Model, WASI 0.3, Wasmtime, jco |
| 글자와 문서 그리기 | Vello GPU, Pretext |
| Rust 와 화면 사이의 타입 연결 | rspc |
| 실시간 연결과 함께 쓰는 상태 | WebTransport, SpacetimeDB |
| 끊겨도 쓰는 화면, 기기 안의 자료 | PGlite, ElectricSQL |
| Rust 로 직접 돌리는 AI 모델 | Burn, CubeCL |
| Svelte 검사와 빌드 속도 | rsvelte |
| 직접 운영하는 Workers 실행 환경 | OpenWorkers |

검토하는 방법:

1. 자기 제품에 해당하는 줄을 고릅니다. 해당하는 일이 없으면 건너뜁니다.
2. 실제 기능 하나에 붙여 봅니다. 문제가 생기면 되돌릴 수 있게 둡니다.
3. 써 보고 나으면 들입니다. 들이지 않기로 하면 까닭을 한 줄 적습니다.
4. 이름이 비슷한 남의 패키지를 받지 않도록 공식 저장소와 공식 패키지인지 확인하고 받습니다.

무엇을 언제 들일지는 각 프로젝트가 정합니다. 지출, 운영 데이터, 되돌릴 수 없는 일은 평소처럼 그 세션에서 오너에게 묻습니다. 답장은 필요 없습니다.
