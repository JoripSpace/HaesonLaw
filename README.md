# 법률사무소 해선

업무 분야, 변호사 소개, 사건 사례, 칼럼, 자주 묻는 질문과 상담 신청을 갖춘 법률사무소 홈페이지 템플릿입니다.

미리보기: https://haeson-law.joripspace.run

## 구성

- 사무소 소개와 상담 안내
- 업무 분야와 담당 변호사
- 사건 사례와 칼럼
- 상담 절차와 준비 자료
- 자주 묻는 질문과 상담 신청

홈페이지 내용과 게시판, 신청 양식은 JoripCMS 관리자(`/admin`)에서 수정합니다.

## 시작하기

```sh
npm ci
npm run verify
```

JoripSpace 템플릿 마켓에서 설치하면 프로젝트에 이 저장소의 코드와 `migrations/`가 함께 들어갑니다. 배포하기 전에 D1 마이그레이션을 적용하세요.

최초 관리자를 만들려면 프로젝트 Secret에 32~128자 영문·숫자·밑줄·하이픈으로 구성한 `ADMIN_SETUP_TOKEN`을 등록하고 `/admin/setup`에서 입력합니다. 첫 계정을 만든 뒤에는 Secret을 삭제해도 됩니다.

## 파일 구조

- `frontend/`: 공개 홈페이지 HTML·CSS·JS와 이미지
- `cms/`: 프로젝트 설정과 CMS 확장
- `src/`: JoripCMS 관리 코드 (템플릿 업데이트로 관리)
- `migrations/`: D1 스키마와 초기 콘텐츠
