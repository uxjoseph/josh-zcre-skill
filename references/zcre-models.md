# 지크 모델 요약 (2026-12-14 스키마 기준)

> 요약일 뿐이다. 생성 전에는 항상 `query_zcre {action:"model", model_name:"..."}`로 최신 스키마를 다시 읽는다.

## 지크 MCP 호출 순서

```
balance → model(스키마) → quote(무료 견적, 15분 유효) → 사용자 승인
→ create_generation(같은 input · idempotency_key · quote_token)
→ status(wait_seconds 10씩) → show_outputs(결과 보여 주기)
```
- 이전 결과를 다음 생성의 참조로 쓸 때: `image_urls`/`image_url`에 결과 URL, `input_assets`에 같은 field·index로 `source:{kind:"output", output_id}`를 함께 넣는다.
- 연결이 끊겨 생성 성공 여부를 모르면 **새 키로 다시 생성하지 않는다** — `history`/`status`로 먼저 확인.
- 서명 URL은 사용자에게 그대로 출력하지 않는다.

## nano-banana-3 (이미지)

| 항목 | 값 |
|---|---|
| prompt | 최대 8000자 |
| image_urls | 참조 최대 14장 (있으면 편집 모드) |
| num_images | 1~4 (장마다 과금) |
| resolution | 1K · 2K · 4K · 8K |
| aspect_ratio | auto · 1:1 · 16:9 · 9:16 · 4:5 · 3:4 · 4:3 · 21:9 등 |
| seed | 고정 가능 |
| mask_url | 첫 참조 이미지의 일부만 고치기 |
| 참고 비용 | 2K 1장 약 6크레딧, 4장 약 23크레딧 (견적으로 확인) |

## happywan (영상)

| 항목 | 값 |
|---|---|
| prompt | 최대 20000자 |
| image_url / end_image_url | 첫 프레임 / 끝 프레임 |
| image_urls | 참조 이미지 최대 50장 |
| video_urls / audio_urls | 참조 영상·오디오 각 2~45초, 합계 45초 이하. **첫·끝 프레임과 함께 못 씀.** 영상 편집·이어 붙이기도 video_urls로 |
| duration | 2~45초 또는 "auto"(45초 기준 예약 후 실제 길이 정산) |
| resolution | 480p · 720p(기본) · 1080p |
| aspect_ratio | adaptive · 21:9 · 16:9(기본) · 4:3 · 1:1 · 3:4 · 9:16 |
| generate_audio | 기본 true (대사·환경음 같이 생성) |
| seed | 없음 — 같은 결과를 다시 못 뽑으니 좋은 테이크는 바로 저장 |

## 참고 비용 (2026-12-14 견적)
- happywan 720p: 5초 39크레딧(초당 약 7.8) · 1080p: 5초 77크레딧(초당 약 15.4)
- nano-banana-3 2K: 1장 약 6 · 4장 약 23
