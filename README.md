# ChatGPT 기반 유튜브 영상 제작 프로젝트

ChatGPT와 프로젝트별 스크립트를 활용해 영상 기획부터 대본, 이미지, 내레이션, 영상 조립, 업로드 점검까지 이어가는 제작 워크플로입니다. 현재는 이미지와 TTS를 활용한 페이스리스 영상 제작을 중심으로 자료와 자동화 스크립트를 관리합니다.

## 제작 흐름

1. **주제 조사와 참고 자료 분석** — 참고 대본을 `refer/`에 모으고 `benchmark-template.md`를 활용해 구성과 전달 방식을 분석합니다.
2. **대본 작성과 검수** — 영상 방향을 정한 뒤 대본을 `script/`에 작성하고 사실관계와 흐름을 점검합니다.
3. **장면 계획** — 대본을 장면별 이미지와 내레이션으로 나누어 `scene-plan-*.md`에 정리합니다.
4. **이미지 생성** — `gemini/`의 Gemini 스크립트로 이미지를 생성해 `output/`에 저장합니다.
5. **TTS 텍스트와 오디오 생성** — 장면별 텍스트를 `tts/`에 준비하고 PowerShell 스크립트로 WAV 파일을 `tts_audio/`에 만듭니다.
6. **영상 조립** — 장면 이미지와 오디오를 `video_script/`의 스크립트로 조립합니다. 중간 파일은 `video_work/`, 결과물은 `video_output/`을 사용합니다.
7. **업로드 전 점검** — 제목, 설명, 썸네일, 자막 등을 `upload-checklist-40s.md` 기준으로 확인합니다.

## 저장소 구성

| 경로 | 용도 |
| --- | --- |
| `AGENTS.md` | 에이전트 작업 규칙과 파일 배치 기준 |
| `tasks.md`, `findings.md`, `progress.md` | 계획, 조사·결정, 세션 진행 기록 |
| `CHATS.md` | 세션 간 이어볼 대화 맥락 |
| `refer/` | 참고·벤치마킹용 대본 |
| `script/` | 작성 중인 영상 대본 |
| `scene-plan-*.md` | 장면별 이미지와 내레이션 계획 |
| `gemini/` | Gemini 이미지 생성 스크립트 |
| `output/` | 생성 이미지와 썸네일 |
| `tts/` | 장면별 TTS 입력 텍스트 |
| `tts_script/` | TTS 오디오 생성 스크립트 |
| `tts_audio/` | 생성된 WAV 오디오 |
| `video_script/` | 영상 조립 스크립트 |
| `video_work/`, `video_output/` | 중간 작업물과 최종 영상 |
| `benchmark-template.md`, `upload-checklist-40s.md` | 참고 영상 분석 및 업로드 점검 양식 |

## 시작하기

### 필요한 도구

- Node.js와 npm — Gemini 이미지 생성 스크립트 실행
- Windows PowerShell과 사용 가능한 음성 — TTS 오디오 생성
- `ffmpeg`와 `ffprobe` — 이미지와 오디오를 영상으로 조립
- Gemini API 키 — 이미지 생성 기능 사용 시

사용할 기능에 필요한 도구만 준비하면 됩니다. 기획 문서와 대본은 별도 설치 없이 확인할 수 있습니다.

### 의존성 설치

저장소 루트에서 실행합니다.

```bash
npm install
```

### Gemini API 키 설정

저장소 루트에 `.env` 파일을 만들고 API 키를 설정합니다. 스크립트는 `GEMINI_API_KEY` 또는 `GOOGLE_API_KEY`를 읽습니다.

```dotenv
GEMINI_API_KEY=여기에_발급한_API_키
```

`.env`는 Git에서 제외되어 있습니다. 실제 키를 README, 소스 코드, 커밋에 넣거나 공개하지 마세요.

### 이미지 생성

```bash
npm run gemini:image -- --prompt "따뜻한 조명의 스튜디오에서 제품을 촬영한 장면" --output-dir "output/40s" --output-file "scene-01-hook.png"
```

모델, 화면 비율, 이미지 크기는 `--model`, `--aspect-ratio`, `--image-size` 옵션으로 지정할 수 있습니다. 무료 이미지 모델을 사용할 때는 프롬프트에 한글이나 이미지 안에 표시할 문구를 넣지 말고, 필요한 글자는 편집 단계에서 추가합니다.

### TTS 오디오 생성

`tts/40s/`의 텍스트를 `tts_audio/40s/`에 WAV 파일로 변환하는 예시입니다. 기본 음성은 `Microsoft Heami Desktop`이며, 해당 음성이 설치되어 있지 않다면 시스템에서 사용 가능한 음성 이름을 `-VoiceName`으로 지정하세요.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tts_script\generate-tts.ps1 -InputDir "tts\40s" -OutputDir "tts_audio\40s"
```

### 영상 조립

먼저 `-PrintPlan`으로 오디오와 이미지의 장면 연결을 확인합니다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\video_script\assemble-video.ps1 -AudioDir "tts_audio\40s" -ImageDir "output\40s" -OutputFile "video_output\40s\video-40s.mp4" -PrintPlan
```

계획이 맞으면 `-PrintPlan`을 빼고 실행합니다. 영상 조립 전 `ffmpeg`와 `ffprobe`를 설치하고 PATH에서 실행 가능한지 확인하세요. 새 장면 이름을 사용할 때에는 `video_script/assemble-video.ps1`의 이미지 매핑도 함께 확인해야 합니다.

## 작업을 이어갈 때

작업 규칙은 `AGENTS.md`를 따릅니다. 현재 단계와 할 일은 `tasks.md`, 결정과 조사 내용은 `findings.md`, 시간순 작업 이력은 `progress.md`에서 확인합니다. 워크플로 기준은 [planning-with-files.md](planning-with-files.md)와 [file-based-planning-workflow.md](file-based-planning-workflow.md)를 참고하세요.
