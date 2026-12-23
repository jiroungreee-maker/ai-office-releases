# AI 오피스 서버판 배포

연구실 서버에서 VS Code(SSH 원격)로 Claude Code·Codex를 쓰는 사람을 위한 "AI 오피스" 서버판의 배포 파일을 올려 두는 곳입니다. 소스 코드는 여기에 없습니다.

## 받기

[가장 최근 배포](../../releases/latest)에서 받습니다.

- **Windows 전용 창** (`AI-Office-Window-Setup-x.y.z.exe`): PC에 설치하고 서버 이름과 작업 폴더를 넣으면 됩니다. 서버에 AI 오피스가 없으면 설치해 줍니다.
- **서버 꾸러미** (`ai-office-server-x.y.z.tar.gz`): 서버에 직접 설치해 브라우저로 쓸 때 받습니다. 방법은 같이 올린 README에 있습니다.

## 업데이트

이미 쓰고 있다면 사무실의 설정 › 업데이트에서 "업데이트 확인" → "지금 업데이트"를 누르면 됩니다.

## 필요한 것

- 서버: Node.js 18 이상(VS Code가 서버에 깔아 둔 것을 찾아 씁니다), VS Code의 Claude Code 확장이나 Codex 확장
- 처음 실행할 때 Claude Agent SDK를 공식 npm 저장소에서 내려받으므로, 서버가 인터넷에 닿아야 합니다.
