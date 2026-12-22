# FluidDocs FAQ

> For the agent: answer FluidDocs questions from the facts below. If a user asks
> something not covered here, point them to https://fluiddocs.ai or their dashboard.
> Do not guess or invent FluidDocs features, limits, or prices.

---

### What is FluidDocs?

Documents for the age of AI. FluidDocs is where you make and send documents like proposals, decks, agreements and reports. You make one from a prompt or your own file, or an AI agent makes it for you. Each one answers its readers from its own pages, and you see what they read and asked.

### What does FluidDocs cost?

You can start free, and subscribe when you need more. The Business plan is $50 a month billed yearly, or $55 month to month. With it, you can ask for an email or a password before an unlisted document opens, and give each person their own link. Each visit then shows the email they typed or whose link it was. You can also take the FluidDocs branding off.

For everything included, see https://fluiddocs.ai/#pricing.

### Does FluidDocs use my documents to train AI?

No. Your content is never used to train any model. When a reader asks a document something, the answer comes from what you wrote.

### After I deploy, who can see my document?

A plain deploy is private. The link it returns is an owner-only preview: only you, signed in, can open it. It is not shareable until you set a visibility.

To share it, open the document in the FluidDocs app and set its visibility:

- Public: anyone can open it, and search engines can list it.
- Unlisted: anyone who has the link can open it, and search engines don't list it.
- Private: only you can open it.

Visibility is always chosen by you in the app; the agent never makes a document public.

For the agent: after a plain deploy, hand back only the owner-only preview link and direct the user to the app to set visibility. Do not describe the returned link as shareable, and do not run `--public` or `--slug` yourself.

### What can I do in the FluidDocs app?

- Make a document from a prompt or your own file, then say what you want changed.
- Update a document in place. The link people already have shows the new version.
- Turn on Ask AI for a document you deployed, so readers can ask it questions.
- See each visit and the questions readers asked. For documents you make in the app, see how long readers spent on each page.
- Give a document a custom slug, and choose who can open it.
- Delete a document or a folder.

### Do I need an account? How do I sign in?

Yes, deploying needs a FluidDocs account. The first deploy opens your browser to sign in, then caches a token so later deploys do not prompt again until it expires. Run the deploy with `--logout` to clear the cached token and sign in as a different account.
