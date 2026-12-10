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

- Node.js 20.9 이상과 npm — Gemini 이미지 생성 스크립트 실행
- Windows PowerShell과 사용 가능한 음성 — TTS 오디오 생성
- `ffmpeg`와 `ffprobe` — 이미지와 오디오를 영상으로 조립
- Gemini API 키 — 이미지 생성 기능 사용 시

사용할 기능에 필요한 도구만 준비하면 됩니다. 기획 문서와 대본은 별도 설치 없이 확인할 수 있습니다.

## 공개 저장소 개인정보·보안 안내

이 저장소는 공개되어 있으므로 소스 코드뿐 아니라 문서, 샘플 대본, 이미지, 오디오, 커밋 이력도 누구나 볼 수 있습니다. 공개하면 안 되는 개인정보, 미공개 영상 자료, 계정 정보, 실제 음성 및 이미지가 포함되지 않았는지 푸시 전에 확인하세요.

### API 키와 비밀 정보

- 실제 API 키와 비밀번호는 `.env` 또는 환경 변수에만 저장하고, README, 소스 코드, 프롬프트, 이슈, 커밋 메시지에 넣지 마세요.
- `.env*` 파일은 Git에서 제외됩니다. 로컬에서 `git check-ignore -v .env`로 무시 규칙을 확인할 수 있습니다.
- 비밀 정보가 한 번이라도 커밋되었다면 파일을 지우는 것만으로는 충분하지 않습니다. 해당 키를 즉시 폐기·교체하고, 공개된 Git 이력에서도 제거해야 합니다.

### 개인정보와 로컬 작업 상태

- 개인 이름, 이메일, 전화번호, 주소, 계정 식별자, 비공개 대본·음성·이미지, 생성형 AI 프롬프트의 민감한 내용은 공개 파일에 넣지 마세요.
- 이미지와 오디오에 위치·촬영 정보나 개인을 식별할 수 있는 내용이 포함되지 않았는지 확인하세요.
- `.obsidian/workspace.json`은 최근 열어본 파일과 검색 등 로컬 작업 상태를 기록하므로 저장소에서 제외합니다.
- 파일 삭제나 `.gitignore` 등록만으로 이미 공개된 과거 커밋의 내용이 사라지지는 않습니다. 과거 이력에 실제 비밀 정보가 있다면 즉시 관련 키를 폐기하고, 이력 재작성과 원격 강제 갱신도 진행해야 합니다.
- Git 커밋 작성자 이메일도 공개됩니다. 개인 이메일 대신 GitHub의 noreply 주소를 사용하세요.

### 안전한 HTTPS 연결

Gemini 요청은 기본 TLS 인증서 검증을 사용합니다. 인증서 오류가 발생해도 검증을 비활성화하지 마세요. 조직의 프록시나 자체 인증서를 사용하는 환경에서는 신뢰할 CA 인증서를 준비하고 `NODE_EXTRA_CA_CERTS`로 등록하세요. API 키는 검증되지 않은 연결로 전송하지 마세요.

### 공개 전 점검

1. `git status --short`와 `git diff --cached`로 공개할 파일과 변경 내용을 확인합니다.
2. 소스, 문서, 이미지, 오디오에 비밀 정보와 개인 식별 정보가 없는지 확인합니다.
3. GitHub 저장소의 Security 탭과 비밀 정보 탐지 알림을 확인합니다. 자동 탐지는 모든 민감 정보를 찾아내지 못할 수 있습니다.

### 의존성 설치

저장소 루트에서 실행합니다.

```bash
npm install
```

정기적으로 `npm audit`을 실행해 의존성의 알려진 취약점을 확인하세요. Gemini 이미지 생성 스크립트는 Node.js 20.9 이상이 필요합니다.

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
powershell -NoProfile -File .\tts_script\generate-tts.ps1 -InputDir "tts\40s" -OutputDir "tts_audio\40s"
```

### 영상 조립

먼저 `-PrintPlan`으로 오디오와 이미지의 장면 연결을 확인합니다.

```powershell
powershell -NoProfile -File .\video_script\assemble-video.ps1 -AudioDir "tts_audio\40s" -ImageDir "output\40s" -OutputFile "video_output\40s\video-40s.mp4" -PrintPlan
```

계획이 맞으면 `-PrintPlan`을 빼고 실행합니다. 영상 조립 전 `ffmpeg`와 `ffprobe`를 설치하고 PATH에서 실행 가능한지 확인하세요. 새 장면 이름을 사용할 때에는 `video_script/assemble-video.ps1`의 이미지 매핑도 함께 확인해야 합니다.

## 작업을 이어갈 때

작업 규칙은 `AGENTS.md`를 따릅니다. 현재 단계와 할 일은 `tasks.md`, 결정과 조사 내용은 `findings.md`, 시간순 작업 이력은 `progress.md`에서 확인합니다. 워크플로 기준은 [planning-with-files.md](planning-with-files.md)와 [file-based-planning-workflow.md](file-based-planning-workflow.md)를 참고하세요.
