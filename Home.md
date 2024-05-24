## 학습 내용
- ORM(Object Relational Mapping)이란 객체와 관계형 데이터베이스의 데이터를 자동으로 매핑(연결)해주는 것을 말합니다.
- Prisma는 데이터베이스 액세스를 위한 ORM 도구입니다.
- PostgreSQL은 관계형 데이터베이스 관리 시스템 중 하나입니다.
- page.tsx 파일만 있으면 이 파일이 어떤 페이지를 위한 파일인지 파악하기 어렵기 때문에 (home) 폴더를 생성하여 홈페이지를 위한 파일이라는 것을 알려줍니다. (home) 폴더 이름은 소괄호 처리가 되어 있기 때문에 경로에는 포함되지 않습니다.
- 서버 컴포넌트에서 URL 파라미터(URL 중에서 물음표 이후 문자열)를 받아오고 싶다면 page.tsx 파일에서 props로 searchParams를 받아오면 됩니다. 서버 컴포넌트일 때 Next.js는 URL 파라미터를 props의 searchParams로 자동으로 전달해주기 때문입니다. 만약 클라이언트 컴포넌트에서 URL 파라미터를 받아오고 싶다면 useSearchParams 훅을 사용하여 받아오면 됩니다.
- Prisma에서 include를 사용하지 않으면 연관된 데이터를 가져오지 않습니다. include를 사용하지 않으면 Prisma는 해당 모델에 대한 필드만을 가져옵니다.
