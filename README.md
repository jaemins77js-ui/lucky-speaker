# Lucky AI Speaker v3.2 (행운이 AI 스피커 v3.2)

행운이 v3 — 마이크 상시 대기(웨이크워드 "행운아")용 정적 웹 앱입니다.
HTTPS(GitHub Pages)에서 열면 브라우저가 마이크를 허용합니다.

- 공개 주소: https://jaemins77js-ui.github.io/lucky-speaker/
- 파일: `index.html` 단일 파일(강아지 사진 3장 base64 포함)
- **저장된 API 키 없음**: Gemini API 키는 사용자가 화면에 입력하면 자신의 브라우저 `localStorage`에만 저장됩니다.
- v3.2: 🎀 귀여운 목소리 조절 추가 — 한국어 목소리 우선 자동 선택 드롭다운(`#voiceSelect`), 귀여움(음높이) 슬라이더(`0.8~2.0`, 기본 `1.45`), 말속도 슬라이더(`0.8~1.4`, 기본 `1.08`), 🔊 목소리 테스트 버튼. 선택값은 `localStorage`의 `lucky_voice_uri`·`lucky_voice_pitch`·`lucky_voice_rate`에 저장되어 다시 열어도 유지되고 모든 대사(TTS)에 적용됩니다.
- v3.1: Gemini Google 검색 그라운딩(`google_search`)으로 날씨·최신 뉴스를 실시간 반영하고, 검색 한도 초과·미지원 시 자동으로 검색 없이 재시도합니다.
- 사용법: 사이트를 열고 → Gemini API 키 입력 → 시작 → "행운아"라고 부르면 대답합니다.
