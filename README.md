# ai-youtube-workflow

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

저장소를 복제한 뒤 프로젝트 폴더로 이동합니다.

```powershell
git clone https://github.com/cyh789/ai-youtube-workflow.git
cd ai-youtube-workflow
```

### 40초 예제 조립

[대본](script/draft-script-40s.md)과 [장면 계획](scene-plan-40s.md)을 바탕으로 만든 예제입니다. 저장소에 들어 있는 이미지 6장과 WAV 13개를 사용하므로 Node.js 설치, Gemini API 키 발급, TTS 생성 없이 시작할 수 있습니다. 프로젝트의 기본 제작 목표는 10~20분입니다.

저장소 루트에서 PowerShell 7로 다음 명령을 실행하면 WAV마다 연결된 이미지가 있는지 검사합니다. 이 단계는 FFmpeg 설치 전에도 실행할 수 있습니다.

```powershell
pwsh -NoProfile -File .\video_script\assemble-video.ps1 -AudioDir "tts_audio\40s" -ImageDir "output\40s" -WorkDir "video_work\40s" -OutputFile "video_output\40s\video-40s.mp4" -PrintPlan
```

13개 장면이 표시되면 'ffmpeg'와 'ffprobe'가 PATH에 있는지 확인하고 같은 명령에서 '-PrintPlan'을 빼고 실행합니다. 스크립트는 'video_work/40s/'에 장면별 영상을 저장하고 'video_output/40s/video-40s.mp4'로 합칩니다. 이미지나 음성을 교체한 뒤에는 '-Overwrite'를 추가해 기존 장면 영상도 다시 만드세요.

현재 확인한 범위는 13개 장면의 파일 매핑까지입니다. 최종 MP4 인코딩은 아직 검증하지 않았습니다. 영상을 만든 뒤에는 [업로드 점검표](upload-checklist-40s.md)로 검수하세요.

### 새 이미지 만들기

Node.js 20.9 이상과 npm을 준비하고 저장소 루트에서 다음 명령을 실행합니다.

```powershell
npm.cmd ci
Copy-Item .env.example .env
```

처음 설정할 때만 환경 파일을 복사하고 '.env'의 'GEMINI_API_KEY'에 발급받은 키를 입력하세요. 스크립트는 'GOOGLE_API_KEY'도 지원합니다. API 사용량과 모델 할당량이 적용될 수 있습니다.

```powershell
npm.cmd run gemini:image -- --prompt "A clean health education studio with soft natural lighting, no labels or text" --output-dir "output/quickstart" --output-file "scene-01-hook.png"
```

이 명령은 별도 폴더에 이미지를 저장합니다. 무료 모델에는 영어 프롬프트를 사용하고 자막은 편집 단계에서 추가하세요. 모델과 출력 규격은 '--model', '--aspect-ratio', '--image-size'로 지정할 수 있습니다. 새 장면 이름을 사용하면 조립 스크립트의 'Get-SceneImageMap'에도 파일명을 등록하세요.

### 내레이션 다시 만들기

'tts/40s/'의 텍스트를 편집한 뒤 Windows PowerShell에서 실행합니다. 기본 음성은 'Microsoft Heami Desktop'입니다. 설치되어 있지 않으면 스크립트가 표시하는 음성 중 하나를 '-VoiceName'으로 지정하세요.

```powershell
powershell -NoProfile -File .\tts_script\generate-tts.ps1 -InputDir "tts\40s" -OutputDir "tts_audio\40s" -Overwrite
```

'-Overwrite'는 예제 WAV를 교체합니다. 누락된 WAV만 생성하려면 이 옵션을 빼세요.

### 생성 파일과 공개 기준

- 대본, 장면 계획, TTS 입력 텍스트와 실행 스크립트는 재현 가능한 프로젝트 자료로 관리합니다.
- 현재 `output/`의 대표 이미지와 `tts_audio/`의 예제 WAV는 파이프라인 예시를 위해 저장소에서 추적합니다. 공개 전에 이미지·음성에 개인정보나 공개 권한이 없는 자료가 없는지 확인하세요.
- 생성된 영상 중간 파일과 최종 MP4는 용량이 크거나 개인 정보가 포함될 수 있으므로 Git에 추가하지 않습니다. `video_work/`와 `video_output/`은 로컬 생성물로 취급하며 `.gitignore`에 포함되어 있습니다.
- 공개가 필요한 최종 영상은 저장소에 넣기보다 적절한 외부 배포 위치에 게시하고, README에는 공개 가능한 링크만 추가하세요.

## 공개 저장소 개인정보·보안 안내

이 저장소는 공개되어 있으므로 소스 코드뿐 아니라 문서, 샘플 대본, 이미지, 오디오, 커밋 이력도 누구나 볼 수 있습니다. 공개하면 안 되는 개인정보, 미공개 영상 자료, 계정 정보, 실제 음성 및 이미지가 포함되지 않았는지 푸시 전에 확인하세요.

### API 키와 비밀 정보

- 실제 API 키와 비밀번호는 `.env` 또는 환경 변수에만 저장하고, README, 소스 코드, 프롬프트, 이슈, 커밋 메시지에 넣지 마세요.
- 공개 설정 예시인 '.env.example'을 제외한 '.env'와 '.env.*' 파일은 Git에서 제외됩니다. 로컬에서 `git check-ignore -v .env`로 무시 규칙을 확인할 수 있습니다.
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

## 작업을 이어갈 때

작업 규칙은 `AGENTS.md`를 따릅니다. 현재 단계와 할 일은 `tasks.md`, 결정과 조사 내용은 `findings.md`, 시간순 작업 이력은 `progress.md`에서 확인합니다. 워크플로 기준은 [planning-with-files.md](planning-with-files.md)와 [file-based-planning-workflow.md](file-based-planning-workflow.md)를 참고하세요.
