# POTMOS 홍보용 (demo.potmos.kr)

홍보 자료를 만들 때 쓰는 사이트. 운영 사이트(potmos.kr) · 운영 서버와 따로 — **시험 서버(Supabase potmos-staging)** 에 연결돼 있음.

- '이메일 로그인' 버튼 = 비밀번호 없이 홍보 계정 **Zany** 로 바로 입장(꾸미기 전부 · 운영자 아님). 회원가입 · 소셜 로그인은 숨김.
- 좌하단 **[관리자]** = 세계 바꾸기 · lm 10,000 받기 · 숙성 단계 · 질량 · 미니게임 횟수 초기화(홍보 계정에서만 · 시험 서버에서만 켜짐).
- 더미 키퍼 40명 · 위스키 · 와인 · 시계 · 탈것 POT 각 24 ~ 30 · 명소 레벨1 38곳(국내 16 시·도 + 해외 22 나라)이 채워져 있음(potmos-source tools/promo_seed.py).
- 검색 엔진에 안 잡히게 막아 둠(robots.txt · noindex). 이 저장소 파일은 potmos-source 의 tools/build_demo_site.sh 로 만든 것(직접 고치지 않음).
