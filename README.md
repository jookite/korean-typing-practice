# Korean Typing Practice

**A typing program that learns which letters you get wrong.**

Most typing programs make everyone repeat the same sentences. This one looks at your typos and recommends the next sentence based on them.

## How it works

1. Compare what you typed with the sentence on screen, one character at a time.
2. Use Unicode to split each wrong syllable into its initial consonant, vowel and final consonant.
3. Count the errors for each letter.
4. Recommend sentences that contain the letters you miss most.

You can also add your own sentences and choose how many to practice.

## Result

Eight students each typed ten sentences. On average, typing speed rose by about 30 strokes per minute and the typo rate improved by 32.5%.

## Paper

**Design and Implementation of Hangul Typing Practice System Reflecting User's Mistakes**

서주연, 윤지원, 엄수환, 이종찬, 최성용, 송특섭, "사용자 오타를 반영한 한글 타이핑 연습프로그램 설계 및 구현," *한국정보통신학회논문지*, vol. 27, no. 4, pp. 558–564, 2023.
[DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11402121) · [DOI](https://doi.org/10.6109/jkiice.2023.27.4.558)

## About

A high school Research & Education (R&E) project from 2022, written in Java. See also the [research poster](./R%26E_Research%20Poster.pdf). This repository holds the compiled classes and the poster.

---

## 한국어

**내가 자주 틀리는 글자를 찾아 연습시켜 주는 한글 타자 프로그램입니다.**

기존 타자 프로그램은 정해진 문장을 반복합니다. 이 프로그램은 틀린 글자를 유니코드로 초성, 중성, 종성으로 나누어 오타를 세고, 자주 틀리는 자모가 많이 든 문장을 다음 연습으로 추천합니다. 원하는 문장을 추가하고 연습할 문장 수도 정할 수 있습니다.

학생 8명이 10문장씩 연습한 실험에서 분당 타이핑 속도는 평균 약 30타 늘고, 오타율은 평균 32.5% 개선되었습니다.

2022년 고등학교 R&E 연구로 진행했으며, 결과를 한국정보통신학회논문지(2023)에 게재했습니다.
