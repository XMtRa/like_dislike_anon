# Comments and their coding

To protect the privacy of the participants, the text of the comments is not publicly available. The results of the paper can be reproduced without them, because the analyses only use the codes of the comments.

## Files in the repository (no text)

| File | Content |
|---|---|
| `final/comments_classified_final.csv` | Final codes of all 1,189 comments (`coded_by`: 150 by humans, 1,039 by the LLM), used in all analyses |
| `icr1.xlsx`–`icr4.xlsx` | Intercoder reliability; `icr4.xlsx` is the final result |
| `eval_report_coding_v*.xlsx` | Performance of the classifiers |
| `codes_reliability.csv` | Codes of both coders for the 150 comments of the reliability test; `04c_manual_coding.qmd` uses them to compute the reliability |
| `system_prompt.txt` | System prompt of the LLM, needed for `04f` and `04h` |

## Files with restricted access

The following files contain the text of the comments, or are derived from it. Researchers can request access for scientific purposes by sending us an email. Please briefly describe the purpose of the analysis. The contact details are provided in the paper.

Once you have received the files, please save them in this folder (`data/comments/`), without changing their names.

| File | Content | Needed for |
|---|---|---|
| `data_posts_VM1.csv`, `data_posts_VM2.csv`, `data_posts_VM3.csv` | Comments of the three websites (control; like; like & dislike), with pseudonyms instead of usernames | `04c`, `04f`, `04h` |
| `comments_relij_coded.xlsx`, `comments_reliy_coded.xlsx` | Codes of the two coders | `04c` |
| `comments_manual_coding.xlsx` | Final manual codes of the 150 comments | `04c`, `04d` |
| `eval_predictions_qwen3_8_27b-q4_K_M.xlsx` | Saved predictions for the 150 comments (optional; without them, `04f` runs the LLM) | `04f` |
| `final/llm_codes_final.csv` | Saved codes of the LLM for all comments (optional; without them, `04h` runs the LLM) | `04h` |

In these files, usernames are replaced by pseudonyms: `P` = participants (identical to `id` in `data/data/data.csv`), `C` = users without survey data, `S` = accounts of the research team that wrote the first posts, `R` = users who only reacted, `X` = post without username. Of the timestamps, only the dates are kept.

Git ignores all files in this folder except for those listed in the first table. The comments can hence not be committed by accident. Please use the comments for scientific purposes only, do not try to identify participants, and do not share the files with others.

## Reproduce

Run the following steps in this order, from the main folder of the repository:

1. `quarto render 04c_manual_coding.qmd` prepares the comments, draws the sample, and computes the reliability. The page notices that the comments are available and runs all code. It creates `comments.csv` and `comments_eval.xlsx`, which the next steps need. Please render the page individually: When rendering the whole website, Quarto uses the saved version of the page.
2. `04d_pretrained_model.ipynb` tests the pretrained model.
3. `04f_llm_classification.ipynb` evaluates the LLM. This needs [Ollama](https://ollama.com/).
4. `04h_final_classification.ipynb` classifies all comments and checks whether the codes match `final/comments_classified_final.csv`.
