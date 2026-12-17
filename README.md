## 구현 내용
### 1. MCP 서버로 AI가 에셋 검색부터 다운로드 URL까지 직접 가져오게 연결
- 툴 3개: list_categories → search_assets → get_asset_url
- 검색 결과는 id,name만 반환해서 AI 컨텍스트를 적게 차지하게 함

### 2. 검색어, 카테고리, 정렬조건을 조합해 조회하는 에셋 목록 API
- type, category, 검색어 조합에 따라 WHERE 조건을 배열로 쌓아서 SQL 생성

### 3. 무거운 3D 에셋 파일은 R2에 저장하고, DB엔 경로만 저장

### 4. Docker사용하여 서버와 DB 구성

### 5. 보안 처리
- 모든 쿼리 값은 $1 파라미터 바인딩 -> SQL 인젝션 차단
- express-rate-limit으로 구별되는 IP당 분당 100회 제한
- DB 비밀번호 등이 담긴 .env 파일은 GitHub·Docker 이미지에서 제외
- EC2 보안 그룹: 80번 포트(HTTP)는 Cloudflare IP 대역만 허용, 22번 포트(SSH)는 내 IP만 허용

<br>

### <작동 이미지>
<table><tr>
<td><img width="843" height="357" alt="image" src="https://github.com/user-attachments/assets/f9ccf270-a02e-4cce-91fa-a4866e45d2d7" /></td>
</tr></table>

<br>

### <아키텍쳐 이미지>
<img width="1300" height="750" alt="architecture" src="https://github.com/user-attachments/assets/2e94fb18-68ce-4e72-8dfb-1faefbe553f1" />

