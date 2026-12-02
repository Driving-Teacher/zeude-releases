# zeude-releases

Zeude 클라이언트(claude·codex shim, zeude doctor)의 **빌드된 실행 파일만** 올리는 공개 저장소입니다. 소스 코드는 비공개 저장소에 있습니다.

- 최신 파일 주소: `https://github.com/Driving-Teacher/zeude-releases/releases/latest/download/<파일 이름>`
- 릴리스마다 `version.txt`, `SHA256SUMS`, `install.sh`, `install.ps1` 과 플랫폼별 실행 파일이 들어 있습니다.
- 예전에는 Supabase Storage 공개 버킷에서 배포했지만, 내려받기가 Supabase 무료 전송량을 써서 2026-12 에 옮겼습니다.

릴리스는 비공개 저장소의 `zeude/scripts/publish-release.sh` 로만 올립니다. 이 저장소에 직접 커밋하지 마세요.
