# yuchul-bosang-data

앱인토스 미니앱 '유출 보상 모아보기'(yuchul-bosang-app)가 불러오는 유출 목록 데이터 저장소예요. 저장소는 비공개로 두고, Cloudflare Pages가 `public/` 폴더만 공개 주소로 내보내요.

- 목록 파일: `public/compensations.json` (앱 번들의 `data/compensations.json`과 같은 형식)
- 공개 주소: `https://<Cloudflare Pages 프로젝트 이름>.pages.dev/compensations.json`
- 응답 헤더: `public/_headers` (다른 주소에서 읽기 허용, 5분 캐시)
- 앱은 이 주소에서 목록을 불러오고, 실패하면 앱 안에 들어 있는 목록을 보여줘요.
- 새 유출 건은 이 파일만 고쳐서 main에 올리면 Cloudflare Pages가 자동으로 다시 배포해요. 앱 빌드와 검수는 필요 없어요.

## Cloudflare Pages 설정값

- Framework preset: None
- Build command: 비워 둠
- Build output directory: `public`
- Production branch: `main`

목록은 공개된 뉴스 기사를 바탕으로 정리한 내용이에요.
