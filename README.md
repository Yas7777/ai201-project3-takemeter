# TakeMeter: r/Broadway Post Classification

## Project Overview

TakeMeter is a text classification project for **r/Broadway** Reddit posts. The goal is to classify each post into one of four discourse categories based on the post's main purpose:

1. `Production_Update`
2. `Show_Discourse`
3. `In_The_Room`
4. `Fan_Culture`

The project compares a zero-shot Groq baseline against a fine-tuned `distilbert-base-uncased` classifier trained on a manually labeled CSV of r/Broadway posts.

The final result is that the fine-tuned DistilBERT model reached **41.9% accuracy** on the 31-example test set, while the zero-shot Groq baseline reached **48.4% accuracy**. Fine-tuning therefore produced a **6.5 percentage-point regression** compared with the baseline. Earlier fine-tuned runs collapsed into over-predicting `Fan_Culture`, but the final setup with macro-F1 model selection and class-weighted loss stopped that collapse and produced predictions across all four labels. The model is still not deployment-ready, but the final confusion matrix gives a clear view of what the model learned and where it failed.


---

## Community Choice

I chose **r/Broadway** because the community has varied but domain-specific discourse. Posts may report production news, analyze shows, describe live theater experiences, debate audience etiquette, celebrate performers, or participate in fandom humor.

This makes r/Broadway a good fit for a classification task because the classifier must learn the **intent** of a post rather than simply identifying show titles or Broadway-related keywords.

A useful classifier could help organize community discussion by separating production updates, artistic discussion, in-person theater experiences, and fan/community chatter.

---

## Label Taxonomy

### `Production_Update`

A `Production_Update` post primarily shares or discusses informational updates about a show, production, theater, performer schedule, casting, closing, transfer, grosses, rumors, or other industry movement.

Examples:

- **"Rumored Broadway Shows Coming in 2026/27 (And Rumored Theaters)"**  
  This is `Production_Update` even though the information is rumored because the intent is informational.

- **"Evita Rachel Zegler OUT dates"**  
  This is `Production_Update` because the point is performer schedule information.

### `Show_Discourse`

A `Show_Discourse` post primarily discusses a show's artistic qualities, themes, performances, craft, reception, interpretation, or comparative merit.

Examples:

- **"Ragtime firing on all cylinders last night"**  
  This is `Show_Discourse` because the post is mainly a judgment about performance quality.

- **"Sorry not sorry but I LOVED CHESS"**  
  This is `Show_Discourse` because the post evaluates and defends the show.

### `In_The_Room`

An `In_The_Room` post primarily depends on the poster being physically present at a theater event, including seat experiences, audience behavior, rush/lottery experiences, live incidents, etiquette debates, stage door moments, or direct attendance stories.

Examples:

- **"First row dead center at Ragtime post Tonys"**  
  This is `In_The_Room` because the point is the poster's physical live experience.

- **"Mamma Mia Upset Uncle Story Continues"**  
  This is `In_The_Room` because the post is anchored in what happened at the theater.

### `Fan_Culture`

A `Fan_Culture` post primarily expresses fandom, emotion, memes, celebration, community chatter, performer admiration, gossip as a Broadway fan, without being mainly production news, show analysis, or a physical attendance report.

Examples:

- **"So happy for Joshua Henry"**  
  This is `Fan_Culture` because the main purpose is emotional celebration of a performer.

- **"have you seen this bear"**  
  This is `Fan_Culture` because it is community/meme-style Broadway chatter.

---

## Non-Obvious Labeling Decisions

### Etiquette debates belong in `In_The_Room`

A post like **"Should people sing along?"** is not just abstract fan philosophy. It is about behavior inside the theater. Because the post depends on what happens in the physical performance space, I label etiquette debates as `In_The_Room`.

### Attendance does not automatically mean `In_The_Room`

A post like **"Ragtime was firing on all cylinders last night"** mentions attendance, but the main point is artistic judgment. I label that as `Show_Discourse`. By contrast, **"First row dead center at Ragtime post Tonys"** is about the experience of being physically there, so it is `In_The_Room`.

---

## Data Collection and Labeling Process

I collected public r/Broadway posts and saved them in a single labeled CSV with at least these columns:

- `text`
- `label`
- `notes`

The final CSV contains **203 labeled examples**.

### Label Distribution

| Label | Count | Percent |
|---|---:|---:|
| `Fan_Culture` | 77 | 37.9% |
| `In_The_Room` | 52 | 25.6% |
| `Production_Update` | 44 | 21.7% |
| `Show_Discourse` | 30 | 14.8% |

No single label is above 70% of the dataset. The largest label is `Fan_Culture`, but it is still under 40% of the examples.

### Difficult-to-Label Examples

| Example | Final label | Why it was difficult | Decision |
|---|---|---|---|
| "Rumored Broadway Shows 2026/27" | `Production_Update` | Rumors are not confirmed facts. | I labeled by informational intent, so it belongs in `Production_Update`. |
| "Ragtime firing on all cylinders last night" | `Show_Discourse` | The poster attended, so it could look like `In_The_Room`. | The description is artistic judgment, so it belongs in `Show_Discourse`. |
| "Mamma Mia Upset Uncle Story Continues" | `In_The_Room` | The post is from a PSM rather than a normal audience member. | The post is still anchored in what happened in the room, so it belongs in `In_The_Room`. |
| "So happy for Joshua Henry" | `Fan_Culture` | It contains strong performer emotion. | The poster is reacting as a fan from outside the room, so it belongs in `Fan_Culture`. |

---

## Baseline Classifier

The baseline classifier used Groq as a zero-shot LLM classifier. I originally attempted the larger Groq model, but rate limits made repeated test-set evaluation difficult, so the final notebook used `llama-3.1-8b-instant` with a short classification prompt. The baseline was evaluated on the **same 31-example test set** as the fine-tuned DistilBERT model. The prompt defined the four labels and instructed the model to output exactly one clean label name. I then parsed the model output into one of the four labels and calculated accuracy, precision, recall, and F1. The final baseline had **31/31 parseable responses**.

The prompt defined the four labels and instructed the model to output exactly one clean label name.

### Baseline Prompt

```text
Classify r/Broadway Reddit posts into exactly one label.

Valid labels:
Production_Update
Show_Discourse
In_The_Room
Fan_Culture

Definitions:
Production_Update: informational updates about shows, productions, theaters, casting, schedules, closings, transfers, grosses, rumors, or industry movement.
Show_Discourse: discussion of a show's artistic qualities, themes, performances, craft, reception, interpretation, or comparative merit.
In_The_Room: posts based on being physically present at a theater event, including seat experiences, audience behavior, rush/lottery, live incidents, etiquette, stage door, or attendance stories.
Fan_Culture: fandom, emotion, memes, celebration, community chatter, performer admiration, gossip, or Broadway fan identity.

Rules:
Rumors about productions are Production_Update.
Etiquette debates are In_The_Room.
Attendance plus artistic judgment is Show_Discourse if the show analysis is the main point.
Emotional celebration from outside the theater is Fan_Culture.

Output exactly one label name and nothing else.
```

### Baseline Result

| Model | Accuracy | Test examples |
|---|---:|---:|
| Zero-shot Groq baseline | 0.4839 | 31 |

### Baseline Per-Class Metrics

| Label | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| `Production_Update` | 0.55 | 0.86 | 0.67 | 7 |
| `Show_Discourse` | 1.00 | 0.50 | 0.67 | 4 |
| `In_The_Room` | 0.50 | 0.25 | 0.33 | 8 |
| `Fan_Culture` | 0.36 | 0.42 | 0.38 | 12 |
| **Accuracy** |  |  | **0.48** | 31 |
| **Macro avg** | 0.60 | 0.51 | 0.51 | 31 |
| **Weighted avg** | 0.52 | 0.48 | 0.47 | 31 |

---

## Fine-Tuning Approach

The fine-tuned model used:

- Base model: `distilbert-base-uncased` 
- Training platform: Google Colab with Hugging Face Transformers `Trainer` 
- Runtime: T4 GPU 
- Task: sequence classification with 4 labels 
- Train/validation/test split: stratified 70/15/15 
- Training examples: 142 
- Test examples: 31

### Final Training Setup

| Setting | Value |
|---|---:|
| Epochs | 4 |
| Learning rate | 2e-5 |
| Train batch size | 8 |
| Eval batch size | 32 |
| Weight decay | 0.01 |
| Warmup | `warmup_ratio=0.1` |
| Best model metric | `macro_f1` |
| Loss | Class-weighted cross-entropy using a custom `WeightedTrainer` |

### Hyperparameter Decisions

The early notebook used accuracy as the best-model metric and `warmup_steps=50`. That was a poor fit for this small dataset because a model could get acceptable accuracy by over-predicting the largest class. I changed the setup to use macro-F1, which gives each label equal importance, and `warmup_ratio=0.1`, which scales the warmup period to the actual training run.

The final run also used class-weighted loss. This was added after earlier runs collapsed into predicting `Fan_Culture` for every test example. Class weights penalize the model more when it ignores smaller labels such as `Show_Discourse`.

---

## Evaluation Report

### Overall Comparison

| Model | Accuracy | Test examples |
|---|---:|---:|
| Zero-shot Groq baseline | 0.4839 | 31 |
| Fine-tuned DistilBERT | 0.4194 | 31 |
| Majority-class baseline | 0.3871 | 31 |

The final fine-tuned model did **not** beat the Groq baseline. The Groq baseline reached **48.4% accuracy**, while the fine-tuned DistilBERT model reached **41.9% accuracy**, which is a **6.5 percentage-point regression**. The fine-tuned model still performed slightly above the majority-class baseline, but the result shows that fine-tuning on this small dataset did not add value over the zero-shot baseline.

### Fine-Tuned Model Per-Class Metrics

| Label | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| `Production_Update` | 0.40 | 0.57 | 0.47 | 7 |
| `Show_Discourse` | 0.23 | 0.75 | 0.35 | 4 |
| `In_The_Room` | 1.00 | 0.38 | 0.55 | 8 |
| `Fan_Culture` | 0.60 | 0.25 | 0.35 | 12 |
| **Accuracy** |  |  | **0.42** | 31 |
| **Macro avg** | 0.56 | 0.49 | 0.43 | 31 |
| **Weighted avg** | 0.61 | 0.42 | 0.43 | 31 |

### Baseline vs. Fine-Tuned Per-Class Takeaways

The Groq baseline performed better overall than the fine-tuned DistilBERT model. The baseline reached **48.4% accuracy** and a macro-F1 of **0.51**, while the fine-tuned model reached **41.9% accuracy** and a macro-F1 of about **0.43**.

The fine-tuned model did not collapse into one label, which is an improvement over earlier failed training runs. However, it still had major boundary problems. It had high precision for `In_The_Room`, meaning that when it predicted `In_The_Room`, it was usually right. But its recall for `In_The_Room` was only **0.38**, meaning it missed many true `In_The_Room` examples. The model also struggled badly with `Fan_Culture`, correctly identifying only **3 out of 12** true `Fan_Culture` examples.

### Fine-Tuned Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True label | Predicted `Production_Update` | Predicted `Show_Discourse` | Predicted `In_The_Room` | Predicted `Fan_Culture` |
|---|---:|---:|---:|---:|
| `Production_Update` | 4 | 2 | 0 | 1 |
| `Show_Discourse` | 1 | 3 | 0 | 0 |
| `In_The_Room` | 1 | 3 | 3 | 1 |
| `Fan_Culture` | 4 | 5 | 0 | 3 |

The final confusion matrix shows that the model predicted all four labels, so it avoided the earlier single-label collapse. However, the errors were still substantial. The model correctly classified only **13 out of 31** test examples.

The largest failure pattern was `Fan_Culture` being misclassified as either `Production_Update` or `Show_Discourse`. Out of 12 true `Fan_Culture` examples, only 3 were classified correctly; 4 were predicted as `Production_Update` and 5 were predicted as `Show_Discourse`.

The model also struggled with `In_The_Room`. Out of 8 true `In_The_Room` examples, only 3 were classified correctly. The most common mistake for this label was predicting `Show_Discourse`, which happened 3 times. This suggests that the model had trouble separating live attendance posts from artistic commentary when the text included both experience and evaluation.


---

## Error Analysis

The final model made **18 wrong predictions out of 31** test examples. The main failure pattern was not a single-label collapse. Instead, the model confused nearby discourse categories, especially `Fan_Culture`, `Show_Discourse`, and `Production_Update`.

### Wrong Prediction 1

| Field | Value |
|---|---|
| Text | "Cute nugget in the Maybe Happy Ending playbill 🌱" |
| True label | `Fan_Culture` |
| Predicted label | `Show_Discourse` |
| Confidence | 0.26 |

This should be `Fan_Culture` because the post is a small community observation about a playbill detail and HwaBoon. The model likely treated words like "playbill" and the show-specific context as evidence of show discussion, even though the main purpose was fan/community chatter.

### Wrong Prediction 2

| Field | Value |
|---|---|
| Text | "Megan Hilty Out" |
| True label | `Production_Update` |
| Predicted label | `Fan_Culture` |
| Confidence | 0.27 |

This should be `Production_Update` because it is communicating performer availability information. The model may have struggled because the text is extremely short and lacks context. Without more words like "schedule," "cast," or "out dates," the model treated the performer name as fan chatter instead of production information.

### Wrong Prediction 3

| Field | Value |
|---|---|
| Text | "2 Days 4 Shows A Few Unpopular Takes" |
| True label | `Show_Discourse` |
| Predicted label | `Production_Update` |
| Confidence | 0.26 |

This should be `Show_Discourse` because "unpopular takes" signals opinions and evaluation of shows. The model may have focused on the list-like structure and the phrase "4 Shows," treating it as informational rather than recognizing that the post was about artistic or opinion-based discussion.

### Wrong Prediction 4

| Field | Value |
|---|---|
| Text | "Two people carrying the cake across New York was such a privilege to see. What pure joy." |
| True label | `In_The_Room` |
| Predicted label | `Show_Discourse` |
| Confidence | 0.26 |

This should be `In_The_Room` because the post depends on the poster being physically present and describing the live experience. The model likely focused on evaluative language like "pure joy" and "theatre at its best," which made it look like show analysis. This is a hard boundary case because the post contains both attendance experience and artistic judgment.

---

## Sample Classifications

The table below shows representative fine-tuned model outputs from the final run. These examples include both correct and incorrect predictions so the model behavior is visible beyond the aggregate accuracy score.

| Example post | True label | Predicted label | Confidence | Result |
|---|---|---|---:|---|
| "Meg Stalter to be the Next Mary in Oh, Mary! Starting 7/6/26" | `Production_Update` | `Production_Update` | 0.26 | Correct |
| "new administration drops tonight!! John Cameron Mitchell and Simu Liu star in Oh, Mary" | `Production_Update` | `Production_Update` | 0.27 | Correct |
| "Cute moment at Every Brilliant Thing last night" | `In_The_Room` | `In_The_Room` | 0.27 | Correct |
| "Megan Hilty Out" | `Production_Update` | `Fan_Culture` | 0.27 | Incorrect |
| "Cute nugget in the Maybe Happy Ending playbill 🌱" | `Fan_Culture` | `Show_Discourse` | 0.26 | Incorrect |
| "Two people carrying the cake across New York was such a privilege to see. What pure joy." | `In_The_Room` | `Show_Discourse` | 0.26 | Incorrect |

The correct `Production_Update` examples show that the model sometimes recognizes casting and schedule information. The correct `In_The_Room` example also shows that the model can identify live theater experience when the context is clear.

The incorrect examples show the model's main remaining weakness. It often confuses fan/community posts, short production updates, and live-experience posts with show discourse. This means the model is not consistently using the post's primary purpose, which was the central idea behind the label taxonomy.

---

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn four discourse functions: production information, artistic discussion, in-person theater experience, and fan/community culture.

The final model partially learned this, but not strongly enough to beat the zero-shot baseline. It avoided the earlier problem where the model collapsed into predicting only one label, and it did predict all four labels on the test set. However, the overall result was still weak: **41.9% accuracy**, compared with **48.4%** for the Groq baseline.

The biggest gap is that the model did not reliably capture the difference between a post's surface words and its actual purpose. For example, `Fan_Culture` posts that mentioned playbills, performers, awards, or Broadway news were often pulled into `Production_Update` or `Show_Discourse`. Similarly, `In_The_Room` posts with emotional or evaluative language were sometimes treated as `Show_Discourse`.

This shows that the taxonomy is conceptually meaningful, but the fine-tuned DistilBERT model needed more examples and cleaner text to learn the boundaries. The zero-shot Groq baseline performed better because it could directly apply the written label definitions at inference time, while DistilBERT had to infer those rules from only about 142 training examples.

---

## What I Would Change Next

I kept the CSV fixed for this submission and improved the modeling setup rather than changing the data. The final setup used macro-F1 selection and class-weighted loss. Those changes helped avoid single-label collapse, but they were not enough for the fine-tuned model to beat the Groq baseline.

If I could continue improving the project, I would:

- Clean noisy scraped text
- Increase the sample set from 200 to 1000
- Keep class-weighted loss and macro-F1 model selection
- Try a stronger base model

---

## Spec Reflection

### One way the spec helped

The spec forced me to compare a fine-tuned model against a baseline instead of only reporting the fine-tuned model's accuracy. That comparison was important because the final fine-tuned model underperformed the Groq baseline. Without the baseline, 41.9% accuracy might have looked like a standalone result, but the comparison showed that fine-tuning did not add value over the zero-shot baseline.

The spec also required per-class metrics and a confusion matrix. That was the most useful part of the evaluation because the confusion matrix showed that the final model learned `Production_Update` well but struggled with `Show_Discourse`, `In_The_Room`, and `Fan_Culture` boundaries.

### One way my implementation diverged from the spec

The starter notebook described the Groq baseline using `llama-3.3-70b-versatile`, but I switched the final baseline call to `llama-3.1-8b-instant` after repeatedly hitting Groq token-per-day limits while debugging Section 5. I kept the task the same: a zero-shot Groq baseline using the same label definitions and clean label-only output format.

I also modified the fine-tuning setup beyond the starter defaults. After earlier runs collapsed into one label, I changed the training setup to use macro-F1 model selection, a smaller batch size, `warmup_ratio=0.1`, and class-weighted loss. I made these changes because the default accuracy-based setup rewarded majority-class behavior.

---

## AI Usage

### AI use 1: Label stress-testing

I used ChatGPT to stress-test the four-labels. I gave it my labels, edge-case examples, and non-obvious decisions such as whether etiquette debates should be `Fan_Culture` or `In_The_Room`. It helped identify that etiquette debates should stay in `In_The_Room` because they are about what happens in the theater, not just abstract fan behavior.

I revised the labels myself by making the deciding rule the post's main purpose rather than keywords or emotional tone. I did not use AI-generated examples as training data.

### AI use 2: Groq prompt and parser debugging

I used ChatGPT to debug Section 5 of the notebook after the baseline produced unparseable outputs and API errors. The AI helped identify two issues: the parser was lowercasing label outputs while comparing them to capitalized label keys, and Groq rate-limit errors.

I changed the code by shortening the prompt, switching to `llama-3.1-8b-instant`, and using a slower loop delay. I manually verified the fix by running one test example before running the full baseline.

---
