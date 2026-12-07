# 중학단어2000

중학·고1 필수 영단어 2,000개 학습 웹앱 (PWA). 20단어 × 100강.

- 단어·뜻·영영 정의·예문: Supabase `middle_words` 테이블 2,000행 (수능단어2000과 같은 Supabase 프로젝트, 테이블만 분리)
- 예문 그림 `img/{번호 4자리} {단어}.jpg` 2,000장
- 음원 `audio/{번호 4자리} {단어}_word.mp3`, `audio/{번호 4자리} {단어}_defex.mp3` 4,000개
- 로그인/진도/퀴즈 기록: Supabase Auth(학생 계정 공유) + `profiles`, `middle_progress`, `middle_quiz_results`, `middle_day_done`
- 원본 단어 데이터 사본: `words_middle_2000.csv`

## 배포

GitHub Pages, `main` 브랜치 루트 → https://iboramgimpo4.github.io/Middle2000/

## 설정

`config.js`의 `SB_URL`, `SB_KEY`는 Supabase 프로젝트 URL과 anon public 키입니다(공개되어도 되는 키이며, RLS로 보호됩니다).
