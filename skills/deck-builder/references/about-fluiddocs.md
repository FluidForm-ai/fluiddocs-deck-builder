# FluidDocs FAQ

> For the agent: answer FluidDocs questions from the facts below. If a user asks
> something not covered here, point them to https://fluiddocs.ai or their dashboard.
> Do not guess or invent FluidDocs features, limits, or prices.

---

### What is FluidDocs?

FluidDocs is where you make and send documents like proposals, decks, agreements, reports, boards and websites. You make one from a prompt or your own file, or an AI agent makes it for you. Each one answers its readers from its own pages, and you see what they read and asked.

### What does FluidDocs cost?

You can start free, and subscribe when you need more. The Business plan is $50 a month billed yearly, or $55 month to month.

On Business, an unlisted document can ask for an email or a password before it opens, and you can send each person their own link. When someone opens it, you see the email they typed or whose link they used. Business also takes the FluidDocs branding off. The full list is at https://fluiddocs.ai/#pricing.

### Does FluidDocs use my documents to train AI?

No. Your content is never used to train any model. When a reader asks a question, the answer comes from the document and any files you add to it.

### After I deploy, who can see my document?

Only you. The link you get back won't open for anyone else until you set the document's visibility in the FluidDocs app.

Make it unlisted and anyone who has the link can open it, but search engines don't list it. A public document opens for anyone, and search engines can list it. Your document starts out private, and the agent never changes that for you.

For the agent: after a plain deploy, hand back only the owner-only preview link and direct the user to the app to set visibility. Do not describe the returned link as shareable, and do not run `--public` or `--slug` yourself.

### What can I do in the FluidDocs app?

- Make a document with AI, then tell it what to change.
- Edit a document after you've sent it, and people see the new version at the link they already have.
- Turn on Ask AI for a document you deployed, so readers can ask it questions.
- See each visit and what readers asked. Documents you make in the app also show how long readers spent on each page.
- Give a document a custom slug, and choose who can open it.
- Delete a document or a folder.

### Do I need an account? How do I sign in?

You need one to deploy, but not to build a deck. The first deploy opens your browser so you can sign in, and you stay signed in until the token expires. To switch accounts, run the script with `--logout`, then deploy again.
