# Voice program v2: "Porto Studio" (starts Monday 2026-12-07)

## The big idea
You are not doing lessons. You are playing a story. You are an architect who moves to Porto and opens a small studio. Every day is a short MISSION in this story, with real people (a cafe owner, a landlord, a first client). You earn XP, level up, keep a streak, and beat a BOSS every Saturday. The English you need for real life and real clients is the "weapon" you use in each mission.

## The loop
1. Vox gives you one ready-to-paste MISSION instruction (with a score card and the story so far).
2. You paste it into a NEW voice chat (Claude voice or ChatGPT project voice). 20 minutes.
3. The voice AI writes a SESSION SUMMARY (fixed format, with counts).
4. You paste it here. Vox: counts XP, updates level/streak/badges, saves mistakes and words, writes tomorrow's mission with a new twist and a cliffhanger.
The voice AI has no memory. So the instruction carries: story so far, your 2 focus mistakes, 3-5 target phrases, review items, and the score card.

## Weekly rhythm (Mon-Sat, 20 min; Sunday rest)
| Day | Name | What happens | Skill |
|---|---|---|---|
| Mon | Mission 1 | story role-play + twist | speaking, small talk |
| Tue | Voicemail | AI plays a character's voice message, you answer 3 questions, retell, then reply | listening, understanding others |
| Wed | Mission 2 | role-play + Speed round (same story 3 times, shorter) | fluency |
| Thu | Voice Lab | repeat after AI, "th", -ing, word stress, rehearse a short pitch | pronunciation |
| Fri | Mission 3 | opinions, small disagreement, "say it another way" | natural phrases |
| Sat | BOSS day | boss scene with NO hints + 5 review questions from the week + fix old mistakes | retrieval, grammar |
| Sun | Rest | optional 10 min listening | - |

Month 1 theme: Daily basics (the story: settling in Porto). Later months follow the plan: 2 My life and work, 3 Client talk, 4 Opinions, 5 Problems and plans, 6 Free conversation. Month-end: 10-minute "Final Exam" scene. Optional: 1-minute self-recording daily.

## Game rules (Vox keeps the score)
XP (the voice AI reports counts, Vox calculates):
- Mission finished: +20
- Each target phrase used naturally: +3 (max 5 = +15)
- Each review item correct: +5
- An old mistake fixed (correct twice in a row): +10
- Speed round done (3 times): +10
- Handled the twist with no Persian: +5
- Boss beaten (Saturday, passed): +40
Levels: 1 Newcomer 0 XP, 2 Resident 150, 3 Regular 400, 4 Local 800, 5 Insider 1300, 6 Partner 2000, 7 Studio Owner 3000.
Streak: days in a row Mon-Sat. Sunday does not break it. One "freeze" a week: if you miss one day, the streak stays.
Badges: First Word (Day 1), No-Persian Day, Twist Master (3 twists handled), Comeback (return after a missed day), 6-Day Week, Boss Slayer, Prepositions Fixed (3 correct uses of focus preposition on 3 days).
Honest numbers (not only fun): Vox also tracks your speed in the Speed round (words per minute, estimated by the AI), your longest answer without stopping, and how many old mistakes are fixed. XP is a game. These numbers show real progress.

## Why more motivating
- Story + cliffhanger: you want to know what happens tomorrow (the narrative effect).
- Surprise: a "twist card" the AI reveals in the middle (you cannot prepare for it, like real life).
- Visible progress: level, streak, badges, boss, and honest numbers.
- Choice: each day you pick 1 of 2 side options (topic angle or role). Choice supports motivation (autonomy).
- Real-life goal: each mission is something you could really do abroad or with a client.
- Mastery feeling: Saturday boss shows what you can do now that you could not do on Monday.

## Why it works (evidence, short)
- Gamification: meta-analyses show a medium effect on motivation (g about 0.5 in general; a bit lower for language learning, thinner evidence). [Meta-analysis](https://www.ceeol.com/search/article-detail?id=1084268), [Korea EFL meta-analysis](https://mdpi.com/2071-1050/15/14/11325)
- Speaking with generative AI: more chances to talk, higher willingness to communicate, less anxiety; self-confidence in speaking is the strongest driver. [Yamaguchi study](https://ypir.lib.yamaguchi-u.ac.jp/yp/1885), [Frontiers 2026](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2026.1754495/full), [UCL 2025](https://discovery.ucl.ac.uk/id/eprint/10212346)
- Repeating the same task (Speed round): a 2025 meta-analysis found good effects on accuracy and fluency, and smaller effects when repetitions are far apart in time, so we repeat inside the same session. [Task repetition](https://www.cambridge.org/core/journals/language-teaching/article/interaction-between-task-repetition-and-oral-task-enjoyment-effects-on-speech-complexity-accuracy-and-fluency/D8C1FD395F5275FF3F3AC2356FB15A45); 4/3/2 study: [Iranian EFL, 2024](https://sanad.iau.ir/Journal/jal/Article/1120204/FullText). Our version is shorter (90/60/45 seconds), so the effect may be smaller. We measure it.
- Feedback: recasts vs explicit correction is mixed. We use recasts during talk and 2 explicit corrections at the end. [Cambridge Handbook](https://cambridge.org/core/books/abs/cambridge-handbook-of-corrective-feedback-in-second-language-learning-and-teaching/explicit-and-implicit-oral-corrective-feedback/0BB36FB949CBA87F683CBC825133DE4F)
- Spaced retrieval: better than repeated reading (meta-analysis g = 0.74). Review items return after 1, 3, 7, 14 days, and the AI asks cold (no hint first). [EFL review](https://riset.unisma.ac.id/index.php/JREALL/article/view/25562)
- Prompt design for voice AI: short labeled sections, clear trigger-action rules, state the language, avoid overlapping rules. [OpenAI voice prompting guide](https://developers.openai.com/api/docs/guides/realtime-models-prompting)
- Honest limit: I found no study of this exact loop. We test it with the monthly exam and the WPM numbers.

## Hard limit: 8000 characters
ChatGPT accepts at most 8000 characters in an instruction. Every daily instruction must be under 8000 characters (aim for 7500). Vox checks the text between START and END with a character count (wc -m) before delivering. Keep the fixed rules short and put only today's facts in the filled parts.

## File rule (from the user)
Each daily instruction file is PURE paste-ready text: no title, no notes, no START/END markers, no comments. Select all, copy, paste. Extra info goes in the file name: day-NNN-weekday-topic-NNNNchars.md (the number is the character count, must be under 8000).

## Robust voice instruction: how it is built
- FIRST ACTION line: the AI must say a fixed opening and wait for you.
- 5 phases with turn counts (the AI cannot see a clock). You set a phone timer for 18 minutes; when it rings, say "finish".
- Trigger-action rules ("If I say X, you do Y").
- Your control words: "check plan" (AI says the current phase and what is next), "next" (go to next phase), "just tell me" (AI gives the answer, counted), "finish" (go to ending).
- If the AI drifts, say "check plan". If it cannot write text in voice mode, end voice and type "summary".

## What Vox does with each summary
1. Count XP, update level/streak/badges (scoreboard.md).
2. Save mistakes (counts), words, WPM, level guess to the practice log and memory.
3. Set review items by spacing (1/3/7/14 days).
4. Write tomorrow's mission: new twist, cliffhanger from today's story state, new choices.
