# Project 3 Planning:

## 1. Community

I chose **r/Broadway**, a Reddit community where people discuss Broadway, Off-Broadway, touring productions, casting news, Tony Awards, audience behavior, ticketing, rush/lottery experiences, celebrity casting, reviews, and fan reactions.

This community is a good fit for a classification task because the discourse is varied but still domain-specific. Posts are incredibly varied: some are reporting production news, some are reviewing or analyzing shows, some are describing what happened in the theater, and some are expressing fan emotion. 

The community is also a good domain because r/Broadway threads often mix facts, opinions, personal experiences, and reactions. 
---

## 2. Label Set

I will use **four labels**:

1. `Production_Update`
2. `Show_Discourse`
3. `In_The_Room`
4. `Fan_Culture`

These labels are designed to avoid one large generic bucket and extract the post's main purpose: reporting production information, discussing the show as art, describing an in-person theater experience, or participating in fandom.

### Label 1: `Production_Update` 

A `Production_Update` post primarily shares or discusses informational updates about a show, production, theater, performer schedule, casting, closing, transfer, grosses, rumors, or other industry movement. 

Examples: 
- **["Rumored Broadway Shows Coming in 2026/27 (And Rumored Theaters)"](https://www.reddit.com/r/Broadway/comments/1u3clpf/rumored_broadway_shows_coming_in_202627_and/)** This is labeled `Production_Update` even though the information is rumored, because the intent is informational and industry-focused. 
- **["Evita Rachel Zegler OUT dates"](https://www.reddit.com/r/Broadway/comments/1to6n6e/evita_rachel_zegler_out_dates/)** This is labeled `Production_Update` because the main payload is schedule/casting availability information, even if comments may include opinions. 

### Label 2: `Show_Discourse` 

A `Show_Discourse` post primarily discusses a show's artistic qualities, themes, performances, craft, reception, interpretation, or comparative merit. 

Examples: 
- **["Ragtime firing on all cylinders last night"](https://www.reddit.com/r/Broadway/comments/1tx6cek/ragtime_was_firing_on_all_cylinders_last_night/)** This is labeled `Show_Discourse` because the poster may have attended, but the payload is artistic judgment about the show and the performance. 
- **["Sorry not sorry but I LOVED CHESS"](https://www.reddit.com/r/Broadway/comments/1u3ht44/sorry_not_sorry_but_i_loved_chess/)** This is labeled `Show_Discourse` because the post is mainly about evaluating and defending the show as a piece of theater. 

### Label 3: `In_The_Room` 

An `In_The_Room` post primarily depends on the poster being physically present at a theater event and includes seat experiences, audience behavior, rush/lottery experiences, live incidents, etiquette debates, stage door moments, or direct attendance stories. 

Examples: 
- **["First row dead center at Ragtime post Tonys"](https://www.reddit.com/r/Broadway/comments/1u1rqz9/first_row_dead_center_at_ragtime_post_tonys/)** This is labeled `In_The_Room` because the point of the post is the poster's physical seat and live experience. 
- **["Mamma Mia Upset Uncle Story Continues"](https://www.reddit.com/r/Broadway/comments/1q5xwt5/mamma_mia_upset_uncle_story_continues/)** 
This is labeled `In_The_Room` because the vantage point is different, but the post is still anchored in what happened in the physical theater environment. 

### Label 4: `Fan_Culture` 
A `Fan_Culture` post primarily expresses fandom, emotion, memes, celebration, community chatter, performer admiration, gossip, or Broadway fan identity, without being mainly production news, show analysis, or a physical attendance report. 

Examples: 
- **["So happy for Joshua Henry"](https://www.reddit.com/r/Broadway/comments/1tzwsgw/so_happy_for_joshua_henry/)** This is labeled `Fan_Culture` because the post is emotionally celebrating a performer, and the poster is reacting from outside the room. 
- **["have you seen this bear"](https://www.reddit.com/r/Broadway/comments/1u5r2sh/have_you_seen_this_bear/)** This is labeled `Fan_Culture` because the post is community/meme-style Broadway chatter rather than production information or show critique.

---

## 3. Non-Obvious Labeling Decisions

### Decision 1: Etiquette debates belong in `In_The_Room`, not `Fan_Culture`.

A post like **"Should people sing along?"** is not just abstract. It is written by people who attend shows and is about what happens inside the theater. The anchor is the same as an attendance story: behavior in the room. For that reason, audience etiquette debates will be labeled `In_The_Room`.

This matters because the old taxonomy would have buried these posts inside a large fan/community bucket. The new taxonomy keeps theater-behavior posts separate because they are about the lived audience environment.

### Decision 2: `Show_Discourse` and `In_The_Room` split what one broad "Lived_Experience" label tried to do alone.

A post like **"Ragtime was firing on all cylinders last night"**  is labeled `Show_Discourse` because the main payload is artistic judgment. Attendance is the occasion, but not the point.

A post like **"First row dead center at Ragtime post Tonys"** is labeled `In_The_Room` because being there is the point. The classifier should learn that first-person attendance does not automatically mean `In_The_Room`; the deciding factor is whether the post is mainly about the live experience or about the show as art.

---

## 4. Hard Edge Cases

Some posts are ambiguous because Broadway discussion often combines personal attendance, artistic judgment, and fan emotion in the same post.

### Edge case A: `Show_Discourse` vs. `In_The_Room`

A post may begin with "I saw this last night" but then spend most of its content analyzing performances, staging, book, music, or themes.

Handling rule:  
If attendance is only the occasion and the main description is artistic evaluation, label it `Show_Discourse`. If the main description is the seat, audience, live incident, rush process, stage door, or what it felt like to physically be there, label it `In_The_Room`.

Example decisions:

- **"Ragtime firing on all cylinders last night"** - `Show_Discourse`  
  The post is about craft and performance quality.

- **"First row dead center at Ragtime post Tonys"**  - `In_The_Room`  
  The post is about the experience of being there.

### Edge case B: `Production_Update` vs. `Fan_Culture`

A post may share a casting update or closing announcement but include emotional reactions like "I'm devastated" or "I'm so excited."

Handling rule:  
If the post is primarily communicating new industry information, label it `Production_Update`. If the update is only a jumping-off point for celebration, disappointment, jokes, or community identity, label it `Fan_Culture`.

Example decision:

- **"Tracee Ellis Ross will make her Broadway debut in Every Brilliant Thing"** 
`Production_Update`  
  The central information is a casting/debut announcement.

### Edge case C: `Fan_Culture` vs. `Show_Discourse`

A post may praise a performer or show, but not every positive reaction is show analysis.

Handling rule:  
If the post explains why the work succeeds artistically, label it `Show_Discourse` . If it mainly celebrates a person, award, meme, fandom moment, or emotional reaction, label it `Fan_Culture`.

Example decision:

- **"So happy for Joshua Henry"** 
`Fan_Culture`  
  The post is about performer celebration and fan emotion, not a structured critique of the production.

### Edge case D: Rumors and unconfirmed information

Rumors are not facts, but some rumor posts are still informational.

Handling rule:  
Rumor posts are labeled by intent, not by certainty. If the post is organized around possible theaters, transfers, casting, or future production plans, label it `Production_Update` and note that the information is rumored.

Example decision:

- **"Rumored Broadway Shows 2026/27"**[] - `Production_Update`  
  The content is not verified, but it is still production-information discourse.

---

## 5. Data Collection Plan

I will collect examples from **public r/Broadway posts**. The dataset will contain the post text, the assigned label, and notes for difficult or non-obvious examples.

The current labeled CSV has **203 examples**, which satisfies the requirement of at least 200 labeled examples. The distribution is:

| Label | Count | Percent |
|---|---:|---:|
| `Fan_Culture` | 77 | 37.9% |
| `In_The_Room` | 52 | 25.6% |
| `Production_Update` | 44 | 21.7% |
| `Show_Discourse` | 30 | 14.8% |

No single label is above 70% of the dataset, so the dataset is not dominated by one category. The most common label is `Fan_Culture`, but it is still only 37.9% of the dataset.

### Target collection balance

The ideal target is at least **40 examples per label**, because that gives the model more examples of each category and makes the validation/test split more meaningful. The current dataset already has enough examples overall, but `Show_Discourse` is the most underrepresented label with 30 examples.

### If a label is underrepresented after 200 examples 

If a label is underrepresented, I will collect more examples targeted to that label rather than changing the label definitions to force balance.

For `Show_Discourse`, I would search r/Broadway for posts containing terms such as:

- "review"
- "thoughts"
- "loved"
- "hated"
- "darkest ending"
- "best performance"
- "overrated"
- "underrated"
- "book"
- "score"
- "staging"

If the label is still naturally less common, I will keep the real distribution but evaluate with macro-F1 and per-label recall so the model cannot ignore the smallest class.

### Train/validation/test split

The final modeling notebook will split the single labeled CSV into train, validation, and test sets using a **stratified 70/15/15 split**. I will not pre-split the raw CSV file because the project requirement says the labeled examples should be saved in a single CSV file.

---

## 6. Evaluation Metrics

I will evaluate the model using:

### Accuracy

Accuracy alone is not enough for this task because the label distribution is uneven and because a model could appear successful by over-predicting the largest or broadest class. I will use macro-F1, per-label precision/recall, and the confusion matrix to check whether the model is learning all four labels rather than collapsing into one category.

### Macro-F1

Macro-F1 gives equal weight to each label. This is important because `Show_Discourse` has fewer examples than `Fan_Culture`, but it still matters for the classifier. Macro-F1 will show whether the model is learning all four categories instead of just the biggest one.

### Per-label precision and recall

Per-label precision and recall will help identify which labels are being confused.

For this task, recall is especially important for `Production_Update` and `In_The_Room`:

- Low recall for `Production_Update` would mean the tool misses informational news posts.
- Low recall for `In_The_Room` would mean the tool fails to separate attendance and etiquette posts from general fan chatter.

Precision is also important:

- Low precision for `In_The_Room` would mean the classifier over-labels any first-person post as attendance-based, even when the post is really artistic analysis.
- Low precision for `Production_Update` would mean the classifier incorrectly treats rumors, jokes, or fan reactions as factual update posts.

### Confusion matrix

I will use a confusion matrix to inspect where the model is making mistakes. The most important confusion pairs to watch are:

- `Show_Discourse` vs. `In_The_Room`
- `Fan_Culture` vs. `Production_Update`
- `Fan_Culture` vs. `Show_Discourse`

These are the label pairs that are conceptually closest, so they are the best test of whether the taxonomy is actually learnable.

---

## 7. Definition of Success

A genuinely useful classifier for this community should do more than produce a decent overall accuracy number. It should correctly separate the main discourse functions in r/Broadway.

### Strong success threshold

I would consider the classifier genuinely useful if it reaches:

- **Accuracy of at least 75%**
- **Macro-F1 of at least 0.72**
- **No individual label F1 below 0.60**
- A confusion matrix that does not show systematic collapse between `Show_Discourse` and `In_The_Room`

This would mean the classifier is not only getting many examples right overall, but also performing reasonably across all four labels.

### Good-enough deployment threshold

For a real community tool with human review, I would accept:

- **Accuracy of at least 70%**
- **Macro-F1 of at least 0.65**
- **No individual label F1 below 0.50**
- Clear documentation of the most common failure cases

This would be good enough for a tagging aid or moderation helper, but not good enough for fully automated moderation decisions.

### Evaluation plan check

These success criteria are specific enough to objectively determine whether the classifier worked. At the end of the project, I can compare the final test-set accuracy, macro-F1, per-label F1, and confusion matrix against these thresholds. If the model does not meet the thresholds, I will use the errors to decide whether the issue is label definition, data imbalance, or model choice.

---

## 8. AI Tool Plan

This project is not mainly about generating code, so I will use AI tools for label design, annotation support, and failure analysis rather than implementation.

### 8.1 Label stress-testing

I will give an AI tool my four label definitions, the two non-obvious design decisions, and the edge-case rules. I will ask it to generate 5–10 realistic r/Broadway-style posts that sit near the boundary between two labels.

I will specifically ask for boundary examples between:

- `Show_Discourse` and `In_The_Room`
- `Fan_Culture` and `Production_Update`
- `Fan_Culture` and `Show_Discourse`

If the AI generates examples that I cannot classify cleanly, I will tighten the label definitions before continuing annotation. For example, if too many first-person review posts are unclear, I will strengthen the rule that the main payload matters more than whether the poster attended.


### 8.2 Failure analysis

After training the classifier, I will ask the AI tool to identify patterns in the mistakes, such as:

- The model treats all first-person posts as `In_The_Room`
- The model confuses casting rumors with fan speculation
- The model struggles with short emotional posts
- The model overuses `Fan_Culture` as a catch-all label

I will verify any pattern myself by reading the actual misclassified posts. I will not accept the AI's failure analysis automatically. I will use it as a way to find possible patterns faster, then confirm them manually before writing my evaluation.

---

## 9. Annotation Notes and Quality Control

During annotation, I will use the notes column for posts that are difficult, ambiguous, or important for explaining my label design.

At minimum, I will document at least three difficult examples. Current documented examples include:

| Example | Final label | Why it was difficult | Decision |
|---|---|---|---|
| "Rumored Broadway Shows 2026/27" | `Production_Update` | Rumors are not confirmed facts. | Label by informational intent, so it belongs in `Production_Update`. |
| "Ragtime firing on all cylinders last night" | `Show_Discourse` | The poster attended, so it could look like `In_The_Room`. | The payload is artistic judgment, so it belongs in `Show_Discourse`. |
| "Mamma Mia Upset Uncle Story Continues" | `In_The_Room` | The post is from a PSM rather than a normal audience member. | The post is still anchored in what happened in the room, so it belongs in `In_The_Room`. |
| "So happy for Joshua Henry" | `Fan_Culture` | It has deep emotion and references a performer. | The poster is reacting as a fan from outside the room, so it belongs in `Fan_Culture`. |

These examples help make the label rules reproducible. If two annotators read the definitions, they should agree on most examples because the labels are based on the post's primary purpose, not just surface keywords.

---

## 10. Modeling Update After Final Evaluation

After running the fine-tuning notebook, I updated the modeling plan based on the actual evaluation results. This section records what I learned from the model behavior and how I adjusted the experiment while keeping the CSV fixed.

### 10.1 Baseline vs. fine-tuned result

The zero-shot Groq baseline achieved **48.4% accuracy** on the 31-example test set. The final fine-tuned DistilBERT model achieved **41.9% accuracy**, so the fine-tuned model performed **6.5 percentage points worse** than the baseline.

Earlier runs were less useful:

- A default-style 3-epoch DistilBERT run achieved **32.3% accuracy** and predicted only a limited set of labels.
- A 5-epoch run achieved **38.7% accuracy**, but the confusion matrix showed that it predicted `Fan_Culture` for every test example. That score matched the majority-class baseline rather than showing real learning.

The final run improved the modeling setup by using:

- `num_train_epochs=4`
- `per_device_train_batch_size=8`
- `learning_rate=2e-5`
- `warmup_ratio=0.1` instead of `warmup_steps=50`
- `metric_for_best_model="macro_f1"`
- class-weighted loss through a custom `WeightedTrainer`

The main benefit of the final setup was not a higher accuracy number. The main benefit was that the model stopped collapsing into one label and began predicting all four labels. However, the final model still did not beat the zero-shot Groq baseline.

### 10.2 Final confusion matrix

The final fine-tuned model produced this confusion matrix on the 31-example test set:

| True label | Predicted `Production_Update` | Predicted `Show_Discourse` | Predicted `In_The_Room` | Predicted `Fan_Culture` |
|---|---:|---:|---:|---:|
| `Production_Update` | 4 | 2 | 0 | 1 |
| `Show_Discourse` | 1 | 3 | 0 | 0 |
| `In_The_Room` | 1 | 3 | 3 | 1 |
| `Fan_Culture` | 4 | 5 | 0 | 3 |

This is better than the earlier `Fan_Culture` collapse because the classifier predicts all four labels. However, the final matrix still shows serious confusion between conceptually close categories.

The model correctly classified:

- 4 out of 7 `Production_Update` examples
- 3 out of 4 `Show_Discourse` examples
- 3 out of 8 `In_The_Room` examples
- 3 out of 12 `Fan_Culture` examples

The largest failure pattern was `Fan_Culture` being misclassified as either `Production_Update` or `Show_Discourse`. Out of 12 true `Fan_Culture` examples, only 3 were classified correctly; 4 were predicted as `Production_Update` and 5 were predicted as `Show_Discourse`.

### 10.3 What the final results show

The final model did not beat the Groq baseline. The Groq baseline had **48.4% accuracy**, while the fine-tuned model had **41.9% accuracy**. The Groq baseline also had a stronger macro-F1 score of **0.51**, compared with about **0.43** for the fine-tuned model.

The fine-tuned model's strengths:

- It predicted all four labels instead of collapsing into one class.
- It performed above the majority-class baseline.
- It showed some ability to identify `Show_Discourse`, correctly classifying 3 of 4 test examples.
- It had high precision for `In_The_Room`, meaning that when it predicted `In_The_Room`, it was usually correct.

The fine-tuned model's weaknesses:

- It underperformed the Groq baseline overall.
- It had low recall for `Fan_Culture`, correctly identifying only 3 of 12 true examples.
- It had low recall for `In_The_Room`, correctly identifying only 3 of 8 true examples.
- It often confused fan/community posts with production updates or show discourse.
- It struggled with short posts and noisy scraped text.

This confirms that accuracy alone is not enough. The final fine-tuned accuracy was only **41.9%**, and the confusion matrix shows that the model was not reliable across the full label set.

### 10.4 Likely causes of remaining errors

The most likely causes are:

1. **Small training set:** after the 70/15/15 split, the model only trained on about 142 examples.
2. **Subtle label boundaries:** `Show_Discourse`, `In_The_Room`, and `Fan_Culture` often share first-person, emotional, and show-specific language.
3. **Short or low-context posts:** titles like "Megan Hilty Out" or "I Cant Be The Only One Seeing This" do not provide enough context for a small model.
4. **Smallest class issue:** `Show_Discourse` is the smallest label, making it harder for DistilBERT to learn consistently.

### 10.5 Revised definition of success after seeing the model behavior

The original success criteria still apply, but I would add two more required conditions:

- The model must predict every label at least once on the test set, unless the label has zero test examples.
- The model must beat both the majority-class baseline and the zero-shot baseline.

The final model satisfies the first diagnostic check because it predicts every label at least once. It also beats the majority-class baseline. However, it fails the second diagnostic check because it does not beat the zero-shot Groq baseline.

### 10.6 What this means for deployment

The current fine-tuned model is **not deployment-ready**. It is more informative than the collapsed earlier model, but it is still weaker than the zero-shot Groq baseline. A real community tool would need more data, cleaner text, stronger examples for `Fan_Culture` and `In_The_Room`, and a human-in-the-loop workflow.

The final result shows that the taxonomy is partially learnable, but the hardest boundaries require more evidence than this 203-example dataset can provide.
