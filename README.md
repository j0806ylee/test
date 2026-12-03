# GitHub Pages 링크 동작 테스트

이 저장소는 GitHub Pages 배포 시 링크 및 페이지 이동이 정상 작동하는지 확인하기 위한 테스트 템플릿입니다.

## 파일 구성
- `index.html`: 메인 테스트 페이지 (현재 URL 자동 진단, 상대경로/앵커/외부 링크 검증)
- `subpage.html`: 상대 경로 이동 테스트를 위한 보조 페이지
- `README.md`: 사용 안내

## 빠른 깃헙 업로드 및 Pages 활성화 가이드

바탕화면의 `gh-pages-test` 폴더에서 터미널(PowerShell 또는 Git Bash)을 열고 아래 명령어를 순서대로 실행하세요.

```bash
# 1. 깃 초기화 및 커밋
git init
git add .
git commit -m "feat: Add GitHub Pages link test files"

# 2. 기본 브랜치 이름을 main으로 설정
git branch -M main

# 3. 본인의 GitHub 리포지토리 주소 연결
# (GitHub 웹에서 새 리포지토리를 먼저 생성해 주세요)
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>.git

# 4. 푸시
git push -u origin main
```

### GitHub Pages 켜기
1. 해당 리포지토리 페이지 상단 **Settings** 클릭
2. 좌측 메뉴의 **Pages** 클릭
3. **Build and deployment > Branch**:
   - `main` 브랜치 선택
   - `/ (root)` 폴더 선택
   - **Save** 클릭
4. 1~2분 뒤 상단에 나타나는 `https://<username>.github.io/<repo>/` 링크로 접속하여 테스트합니다.
