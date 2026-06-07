# 정병 일지 ♡ PWA (완성본)

자체 포함형(self-contained). index.html 안에 React와 앱 코드가 전부 들어있어
외부 라이브러리 의존성이 없음 → 어디 호스팅해도 빈 화면 안 뜸, 오프라인에서도 작동.

## 파일
- index.html  ← 앱 전체 (React + 코드 인라인)
- manifest.json, sw.js  ← PWA 설정 + 오프라인 캐시
- icon-192.png, icon-512.png  ← 홈화면 아이콘

## 무료 배포 (계정 만들어서 영구 유지)

### Cloudflare Pages — 비번 안 걸림, 영구 무료 (추천)
1. https://dash.cloudflare.com 가입 (무료)
2. Workers & Pages → Create → Pages → Upload assets
3. 이 폴더 전체 업로드 → Deploy
4. 나오는 URL을 폰에서 열기

### GitHub Pages — 영구 무료
1. github.com 가입 → 새 repository 생성 (Public)
2. 파일 5개 드래그앤드롭 업로드 → Commit
3. Settings → Pages → Branch를 main으로 → Save
4. 몇 분 뒤 https://아이디.github.io/repo이름/ 접속

### Netlify — 영구로 쓰려면 반드시 "계정 생성 후" 배포
- Netlify "Drop"(임시)은 1시간 + 비번이 걸림 → 이거 말고
- 무료 계정 만들고 → Add new site → Deploy manually → 폴더 업로드
- 비번 안 걸리고 영구 유지됨

## 아이폰 홈화면 추가
1. URL을 **Safari로** 열기 (Chrome 아님)
2. 하단 공유 버튼 ↑ → "홈 화면에 추가"
3. 홈 아이콘 누르면 주소창 없이 앱처럼 열림

## 데이터
- 폰 브라우저 localStorage에 저장 → 같은 폰/브라우저면 계속 유지
- 설정 ⚙️ → 백업: JSON 파일로 받아두기 (가끔)
- 새 폰/브라우저: 설정 → 불러오기로 백업 파일 복원
