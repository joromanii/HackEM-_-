# Speaker notes (Issue #21)

Scripts for the **15-minute** presentation on **Thursday 3 December 2026**, one per slide. The same notes are in the slide deck's presenter view. Assigned split: Aponce0003 presents slides 1–5, elijahmart42 presents slides 6–10, and joromanii presents slides 11–15. Each member should rewrite their lines in their own words and read the key number aloud. Lines in [brackets] are for you to fill in. Which numbers each part explains: `docs/PRESENTATION.md`, "Who says which numbers".

Deck: https://claude.ai/artifact/7dUdrhCngi3MPRgj9UqVaK (private until the owner shares it). Live demo: `scripts/live_demo.py` (runbook §9).

## Aponce0003 — slides 1–5 (4:15): the claim, the paper's blueprint, our build

**1. Hook: the paper's claim**

APONCE0003 (about 0:40). Hey everyone, we’re Team HackEM. Quick question: if someone told you an AI could look at network traffic and spot hackers with 94% accuracy — would you trust it? A 2020 paper by Rajagopal and colleagues says exactly that: their model gets 0.94 accuracy on a famous dataset called UNSW-NB15. That’s their Table 4. Our job: rebuild it ourselves using only what the paper says, and see if we get the same number. Hold on to that question mark — we’ll fill it in. Over the next 15 minutes: the paper’s blueprint, how we built it, what we got, why, and a live demo. Key number: 0.94, the paper’s claim.

**2. The test data**

APONCE0003 (about 0:40). First, the data. UNSW-NB15 is a public dataset of network connections — each row is one connection, labelled normal or attack, like a DoS or an exploit. There’s an official training file the model learns from, 175,341 rows, and an official test file it’s graded on, 82,332 rows. We checked every count against the paper’s Table 1 and all 10 traffic types match exactly. So if our answer is different, it’s not because we used different data. Key number: 82,332 test connections.

**3. The model: three detectives and a judge**

APONCE0003 (about 0:40). Here’s the model, and it’s simpler than it sounds. Think of three detectives looking at the same 11 clues. A random forest, which is a big group of decision trees. KNN, which asks “which past connections look most like this one?” And logistic regression, a simple scoring formula. Each one votes: attack or not. Then a judge — an SVM — learns how much to trust each detective and makes the final call. That’s called a stacking ensemble. We used the exact settings from the paper’s Table 3. But the paper leaves details out, like how to scale the numbers, so we logged 19 choices we had to make rather than quietly guessing. Key number: 19 logged choices.

**4. The paper's blueprint**

APONCE0003 (about 1:15). This is the blueprint from the article itself. Step 1: the paper tests on two datasets, UNSW-NB15 and UGR’16; we reproduce the UNSW-NB15 part, which is their Table 4. Step 2: they clean the data — the paper just says they “made the distribution normal” and scaled the features, without naming methods. Step 3: they pick 11 features using information gain and hashing. Step 4, level zero: three base models with the settings from their Table 3 — random forest with 100 trees, KNN with 5 neighbours, logistic regression with an L2 penalty. Step 5, level one: an SVM with C equal to 1 and an RBF kernel learns from the base models’ cross-validated predictions — that’s their Algorithm 1. Step 6: they evaluate on the test set, with cross-validation and a 10-class table as extras. Key numbers: 11 features, 3 base models, 1 SVM judge.

**5. Our build**

APONCE0003 (about 1:00). And here’s how we built that blueprint. Each step of the paper maps to a script in our repository. The data audit checks the official files against the paper’s Table 1. The preprocessing and the stacking model live in models.py, and the 11 features are listed by name in one config file. Where the paper didn’t say what to do — like which transform makes the data “normal”, or which class counts as positive — we made a choice and logged it, D1 to D19. Two rules we never broke: everything is fitted on training data only, and every run saves its settings, package versions and data checksums, so anyone can rerun it. Key number: seed 42, one config file, every choice logged. Hand over to elijahmart42.

## elijahmart42 — slides 6–10 (4:05): data checks and results

**6. Data checks**

ELIJAH (about 0:40). Before training anything, we checked the data for traps. No missing or infinite values anywhere. But lots of exact duplicate rows: 67,601 extra copies in training, and 4,247 test rows that are copies of a training row. We kept them, because the paper’s counts include them — and later we show that removing the copied test rows barely changes our score. And the most important check: no test-only rows are used to fit the model. An automated check runs our real training code on a 5,000-row sample and finds zero; it also catches a deliberate leak we plant, so we know the check works. Its limits: it’s a sample, and a test row identical to a training row can’t be told apart. Key number: 0 test-only rows used for fitting, in a 5,000-row check.

**7. Warm-up: simple models**

ELIJAH (about 0:40). Before trusting the full model, we tried simple versions on the same test set. Just guessing “attack” every time gets 0.55, because 55% of the test set is attacks — that’s the floor. A random forest on its own gets 0.8675. The full team of three plus the judge gets 0.8648. So on this data, the stacking step doesn’t add accuracy. Hold that thought — here’s the big reveal. Key number: 0.8675, random forest alone.

**8. The plot twist: 0.8648**

ELIJAH (about 1:00). So — the question mark from the start. The paper says 0.94. Built exactly the way the paper describes, on the exact same 82,332 test connections, we get 0.8648. That’s a big gap. And it’s interesting where it comes from: we actually catch MORE attacks than the paper — 98% versus 93%. But when our model raises an alarm, it’s wrong much more often. Our false alarm rate is 27.9%; the paper’s is 5.2%. Fun detail: if you compute the paper’s false alarm rate from its own counts, you get 4.4%, not 5.2% — so even the paper doesn’t fully add up. Key number: 0.8648.

**9. Where the points go**

ELIJAH (about 0:45). Here’s exactly where the points go. Orange is the paper, blue is us. We miss fewer attacks: 810 versus their 2,797. But we flag 10,322 normal connections as attacks — the paper only flags 1,635. That one number is most of the gap. Imagine being the security analyst getting ten thousand fake alerts. So the real question is: why is our model so jumpy about normal traffic? Key number: 10,322 false alarms.

**10. Suspects cleared**

ELIJAH (about 1:00). Before blaming the paper, we checked whether it was our fault. Was it bad luck? We reran with six different random seeds: every run lands between 0.8647 and 0.8662. Was it how we prepared the data? We tried three other reasonable ways — same result, about 0.864. Was it duplicate rows leaking between training and test? Removing those gives 0.8603, basically the same. Is our model just weaker? On the training data, using 10-fold cross-validation like the paper’s Table 5, we score 0.9619 — higher than the paper’s 0.9285, though ours is a little optimistic because the training file has many duplicates. So the model isn’t broken. The gap only shows up on the test set. Over to joromanii. Key number: six seeds all within 0.0016 of each other (0.8647 to 0.8662).

## joromanii — slides 11–15 (4:45): attack types, the clue, live demo, verdict

**11. Attack types (10 classes)**

JOROMANII (about 0:40). The paper also tries a harder task: not just “attack or not”, but which of 10 classes — normal plus 9 attack types. On the full test set we get 0.7533 accuracy. The pattern matches the paper’s Table 6: Generic, Exploits and Reconnaissance are easy for both; DoS, Analysis and Backdoor are hard for both. Two exceptions: we’re better at Shellcode and worse at Normal — which fits the false-alarm story you’re about to see. One caveat: the paper’s Table 6 only covers 51,535 records, not the full test set, so we compare patterns, not exact numbers. Key number: 0.7533.

**12. The clue: sttl = 254**

JOROMANII (about 1:00). Here’s the clue. Every packet carries a number called sttl, its “time to live”. In the training data, when sttl is 254, it’s an attack 90% of the time. So 254 looks like a red flag. But in the test set, normal traffic with sttl 254 doubles — from 20% of normal connections to 41%. And that’s exactly where our errors pile up: 87.4% of all our false alarms have sttl 254. About 60% of normal connections at 254 get flagged. We want to be honest: this shows where the errors concentrate, it doesn’t prove the cause, and since the paper used the same files, we still can’t say how they reached 0.94. But you can see it happen live — let me show you. Key number: 87.4%.

**13. LIVE demo**

JOROMANII (about 1:45, LIVE DEMO). Switch to the browser tab with the demo (start it before class: python scripts/live_demo.py). 1) Press Space to auto-play for about 10 seconds: “Each row is a real connection from the test set the model never trained on. Green is normal, red is attack. Here are the three detectives’ votes and the judge’s score.” Press Space to pause. 2) Press A: “Here’s an attack — all three detectives agree, the judge says attack.” 3) Press T two or three times: “Now the trap — normal traffic with sttl 254. Watch… it gets flagged as an attack. Records like this make up 87.4% of all our false alarms.” (Not every one gets flagged — about 60% do — so press T again if the first is correct, and say so.) 4) Point at the scoreboard: “It only counts the random records, not the ones I picked. And here’s our accuracy on the full test set versus the paper’s.” If the demo fails, play the offline recording instead (Aponce0003’s video of the saved results, plus the live-demo clip once recorded, on the presenting laptop), or say “the same model is in our saved results” and go to the next slide. Key number: 0.8648, the same model live.

**14. Run it yourself**

JOROMANII (about 0:35). Don’t just trust us — everything you’ve seen comes from one command. It starts from the raw data files, audits them, trains the baseline and the stacking model, builds the comparison table, and checks the result matches our saved run. It finishes in about two and a half minutes and prints REPRODUCED. Key number: 147.6 seconds, start to finish.

**15. The verdict**

JOROMANII (about 0:45). So, the verdict. The paper claims 0.94. Using the same data and the method exactly as written, we get 0.8648 — and we showed it’s not luck, not our setup choices, and not a weaker model. Our false alarms pile up on one value, sttl 254. What we can’t say is how the paper got 0.94 — it doesn’t give enough detail. And we only tested one of their two datasets. [Say your team’s lesson here, in your own words.] Thanks — we’re happy to take questions.