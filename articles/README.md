# Medium articles

| Methodology | Article source | Medium link |
|---|---|---|
| CRISP-DM | [`crisp-dm-nyc-taxi.md`](crisp-dm-nyc-taxi.md) | [Read on Medium](https://medium.com/@ameya.mathew/from-business-question-to-deployed-prototype-a-crisp-dm-walkthrough-on-nyc-taxi-trip-duration-3a08ab696c95) |
| SEMMA | [`semma-student-performance.md`](semma-student-performance.md) | [Read on Medium](https://medium.com/@ameya.mathew/sample-explore-modify-model-assess-predicting-student-outcomes-with-semma-484bf19cad54) |
| KDD | [`kdd-online-retail.md`](kdd-online-retail.md) | [Read on Medium](https://medium.com/@ameya.mathew/from-541-909-transactions-to-actionable-knowledge-a-kdd-process-case-study-in-online-retail-3f9f4b89df99) |

`images/` contains every Markdown table as a PNG, named `<article>_tableN.png` in order of appearance. Medium does not render Markdown tables, so insert these images where the tables appear.

## Publishing one article on Medium (about 15 minutes each)

1. Open the article on GitHub so that it is **rendered** (not the raw view).
2. On Medium, click **Write**. Paste the H1 line as the title and the italic author line as the subtitle.
3. Select the rendered article body on GitHub from the first `---` down to the end, copy it, and paste it into Medium. Headings, bold text, links, and code blocks usually survive. Check that each figure image came through. If one did not, download it from the repository and drag it in, then paste the *Figure X.* line as its caption.
4. For each table: delete the pasted table text, then drag in `images/<article>_tableN.png` and use the *Table X.* line as its caption.
5. Replace `[YouTube link]` with the video URL. After all three articles are live, replace the `(#)` companion links with the real Medium URLs.
6. Add the five tags listed at the end of the article and publish.
7. Copy the Medium URL into the table above, into the root `README.md`, and into `index.html`.
