# Quant & AI Interview Prep

Practice quantitative finance, machine learning, and ML engineering with searchable flashcards and worked solutions. Choose a problem, work through it before revealing the answer, then mark it solved or star it for review.

[Open the app](https://quant-ai-prep.vercel.app) · [Browse the problem bank](lib/problems) · [Explore the tracks](lib/tracks.ts)

## 13 tracks across three domains

| Domain | Topics |
| --- | --- |
| Quantitative finance | Brainteasers, probability, stochastic calculus, derivatives pricing, calculus and linear algebra, programming and algorithms |
| Machine learning | Classical ML, deep learning, ML system design |
| ML engineering | [Data management](lib/problems/data-management.ts), [model training](lib/problems/training.ts), [automated research](lib/problems/auto-research.ts), [evaluation](lib/problems/evaluation.ts) |

Filter by topic, difficulty, and progress. Solutions use KaTeX for mathematical notation. Starred and solved problems are stored in the current browser.

## Local development

Use Node.js and pnpm.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Visit [localhost:3000](http://localhost:3000). Run `pnpm build` to check the production build.

## Add a problem

1. Choose a track in [lib/problems](lib/problems) and add a question using the [Problem type](lib/types.ts).
2. Give it a unique ID, a worked solution, and a concise takeaway. For a new track, update the [track definitions](lib/tracks.ts) and [problem registry](lib/problems/index.ts).
3. Open the card and check both the question and the rendered solution.

Built with Next.js, TypeScript, Tailwind CSS, React Markdown, and KaTeX.

## References

The problem selection draws on Xinfeng Zhou’s *A Practical Guide to Quantitative Finance Interviews*, John Hull’s *Options, Futures, and Other Derivatives*, and standard ML texts. This independent study aid has no affiliation with an employer or publisher.
