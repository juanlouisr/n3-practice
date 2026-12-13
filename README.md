# N3 Drill Room

JLPT N3 practice in the browser: vocabulary, grammar, reading and listening drills, with an
explanation for every choice. It works on phone and desktop, like
[N2 Drill Room](https://juanlouisr.github.io/n2-practice/),
[N4 Drill Room](https://juanlouisr.github.io/n4-practice/) and
[N5 Drill Room](https://juanlouisr.github.io/n5-practice/), but with an N3 question bank.

**Open it:** https://juanlouisr.github.io/n3-practice/

## What's inside

| Section | Question types | Built-in |
|---|---|---|
| 文字・語彙 Vocabulary | 漢字読み, 表記, 文脈規定, 言い換え類義, 用法 | 132 |
| 文法 Grammar | 文の文法1 (covers the 182 N3 grammar points), 文の文法2 (並べ替え), 文章の文法 | 219 |
| 読解 Reading | 内容理解 (短文・中文・長文), 情報検索 | 68 questions in 34 passages |
| 聴解 Listening | 課題理解, ポイント理解, 概要理解, 発話表現, 即時応答 | 61 |

All questions are original and were written for this app. Every question was checked by
two blind solves and a review pass. Any question the solvers missed, or that the review
found had a second possible answer, was dropped or fixed, and every fix was solved blind
again. Listening audio is Gemini text-to-speech, with a different random cast for every
item. In 発話表現, the booklet's picture is described in words.

- **Practice** shows the answer and explanations after each question. In listening you can
  replay the audio and slow it down. After you answer, the transcript appears with English;
  tap a line to replay it.
- **Mock tests** follow the real paper. There are three sections, each on its own clock:
  言語知識（文字・語彙） 30 min, 言語知識（文法）・読解 70 min and 聴解 40 min. You can take a
  section alone, or take the full test with a break between sections. As in the real test,
  you can change your answers until you hand in a section, results come only at the end,
  and listening plays each item once.
- **Results** show an estimated JLPT score for the three sections, each out of 60. The N3
  pass mark is 95 of 180, with at least 19 in each section.
- **Custom test:** choose how many 言語知識, 読解 and 聴解 questions you want. They're mixed
  in the real paper's proportions and order, as an exam or as practice.
- **Home** shows your estimated score per section and in total.
- **Progress** shows:
  - an estimated score per section against the pass marks
  - the question types costing you the most points
  - daily activity and streak, and weekly accuracy
  - every type's accuracy, trend and speed against exam pace
  - grammar points you keep missing
  - exam accuracy against practice accuracy, and coverage

  It's all kept in your browser, separately from the other levels. Use Export / Import on
  the Progress page to back it up or move it.
- **Furigana:** readings appear on the sentence, choices, passages, explanations and
  transcript once a question is answered. You can also turn them on before you answer for
  grammar, reading and listening questions (off by default). They never appear before answering in
  文字・語彙, where the reading is the question, or in exams. Both settings are under Aa.
- **Text size and font:** Aa in the top bar makes questions and passages bigger or smaller.
  It also switches the Japanese font between 明朝, ゴシック, UDゴシック and 教科書体. An English
  translation appears once a question is answered; you can turn it off under Aa.
- **Fresh questions:** add your own Gemini API key in Settings to generate new sets on
  demand. The key stays in your browser and is sent only to Google.

## Files

- `index.html`, `style.css`, `app.js`: the app (no build step).
- `data/bank.json`: the question bank. `audio/`: listening audio.
- Generation scripts and drafts live outside this repository.
