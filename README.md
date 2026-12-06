# 영화 플러스원
<!-- TODO README: 맨 위 제목(사이트 이름), 아래 목록과 표를 내 사이트에 맞게 채우기 -->
- 한 줄 소개 : 영화를 좋아하는 사람들에게, 실시간 인기 영화, 일별 박스오피스 순위, 국내 관광지 정보를 제공
- 만든 사람 : YeirmKim(GitHub 아이디)
- 사이트 주소 : https://yeirmkim.github.io/web-final/
- 저장소 주소 : https://github.com/YeirmKim/web-final
- Velog 글 : https://velog.io/@nanel/posts
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css |TMDB 실시간 인기 영화 목록, 검색, 정렬, 찜 기능|
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css |KOBIS 일별 박스오피스 순위 및 TMDB 포스터 매칭|
| 상세 | detail.html, detail.js, detail.css |영화 상세 정보 및 추가 정보 조회 |
| 플러스원 | pages/yeirmkim/ |한국관광공사 TourAPI 기반 대전,국내 관광지 목록 및 검색 |

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB |The Movie Database|https://api.themoviedb.org/3/movie/popular?api_key=KEY | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 |http://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=KEY | KOBIS_KEY | 박스오피스 |
| 국문 관광정보 서비스 (TourAPI) |한국관광공사(공공데이터포털)|https://apis.data.go.kr/B551011/KorService2/areaBasedList2?serviceKey=KEY |DATA_GO_KR_KEY | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 |완성| 보드 페이지 접속시 인기 영화 목록 로드 |
| 2 요청을 바꾸는 검색 |완성 |검색창에 영화 제목 입력 후 엔터키로 검색|
| 3 정렬 2가지 |완성 |인기순/평점순 선택시 목록 재정렬  |
| 4 상세 두 번째 호출(목록에 없던 정보 2개) |완성 |영화 카드 클릭 시 상세 페이지에서 장르, 상영시간, 줄거리 등 조회 |
| 5 찜과 찜 모두 지우기 |완성 |카드의 찜 버튼 클릭 및 '찜 모두 지우기' 버튼으로 초기화 |
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 |완성 |박스오피스 페이지에서 순위 목록과 매칭된 포스터 확인|
| 플러스원 페이지(키가 필요한 API) |완성 |'내 플러스원' 메뉴 클릭시 대전·국내 관광지 목록 확인 및 검색 |
| 도전 과제(했다면 이름) | 없음| - |

## 주고받은 페이지 -> 못함
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| | |

받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| | | |

## 첫 사용자 의견과 고친 것 -> 못함
- 받은 의견 3줄 :
- 고친 것 1개 :

## 생성형 AI 사용 내역 (없으면 "없음")
- 날짜, 질문 요지, 답변 요약, 채택 여부, 관련 파일 :
2026/12/06 , README 페이지 최종 체크 점검, 양식에 맞춘 표·항목 정리 제안, 채택 ㅇ, README.md