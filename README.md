# 멍무름101 알림장

전남 장흥 **멍무름101** 애견미용·호텔·유치원의 알림장·사진 페이지입니다.

- 사이트: https://tmd9910-ux.github.io/mmr101-notes/
- `robots.txt`로 검색엔진 수집을 막아 두었습니다 (`Disallow: /`, `noindex`).

## 파일 올리기

볼트의 `GITHUB_NOTES_TOKEN`(이 저장소 전용, Contents 읽기/쓰기) 환경변수로 업로드합니다.

```bash
GITHUB_NOTES_TOKEN="$GITHUB_NOTES_TOKEN" python3 upload.py --file index.html --path index.html --message "알림장 갱신"
```
