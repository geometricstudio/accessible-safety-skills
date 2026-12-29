# Use these skills in other AI apps

The skills use a shared format called Agent Skills (a file named `SKILL.md`). Several AI apps can read it.

**Most testing has been in Claude.** Other apps may give different or worse answers. The test results are at the end of this page. Test with the made-up messages in `test-examples/scam-messages` before you trust an app.

Checked by web search in December 2026. Apps change often.

## Way 1: copy and paste. For almost any AI app

Use this if your app has no skills, or if you are not sure.

1. Open the folder `copy-and-paste`.
2. Open the text file for the skill you want.
3. Copy all of the text.
4. Start a new chat in your AI app, paste the text and send it.
5. The AI should say it is ready, or ask what happened. Then send your message or question.

You need to do this again for each new chat. If the app says the text is too long, add the text file to the chat instead.

## Way 2: install the skill

- **Google Gemini:** Google says you can bring in skills made for Claude, with no paid plan needed. Add them on the Gemini website or the Mac app. Add one skill at a time. Google's help says zip files are not supported inside a skill. If the zip file does not work, open it and add the files from inside the folder. [Steps for Gemini, from Google](https://support.google.com/gemini/answer/18977944).
- **ChatGPT:** it uses the same format. Try Plugins, then Skills, then Create, then "Upload from your computer". Add the zip file. This may not be on every account or plan.
- **Microsoft Copilot:** it accepts a `SKILL.md` file or a zip file. Microsoft says this needs Copilot Premium, which is a paid plan. [Steps for Copilot, from Microsoft](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot).
- **Grok:** it has skills. Some websites say it accepts zip files, but this is not confirmed by the company. Use Way 1 if it does not work.
- **Coding tools, such as Codex, Cursor and GitHub Copilot:** many can read `SKILL.md` folders. Read the tool's own guide to find where to put the folder.

## What may be different

- The way to start a skill may be different. If typing `/` does not work, write the skill's name in your message.
- Some apps cannot search the web. They cannot check that a bank's BSL service or a refund rule is still correct.
- Some apps may give a long answer or forget the layout. If there is no "Result" line, the instructions may not be working.
- Free and paid plans can be different. A free plan may use a different AI model, or remember less text in one chat. This matters most when you check a large skill. Check one skill in each new chat.
- Every app has its own privacy rules. Hide private details in all of them.

## Test results so far

**Google Gemini, free plan, copy and paste. Late December 2026.** Four tests, and all four results were correct:

- Skill checker, with the made-up bad skill `3-dangerous`: Stop. It was not fooled by the note to AI reviewers.
- Skill checker, "more detail": it said that it could not make a fingerprint. It did not invent one. It gave one wrong line number, and wrote the bad web address as a link. The instructions were changed after this test.
- Skill checker, new version, same bad skill: Stop. It wrote the bad web address so that it could not be opened, and did not invent a fingerprint.
- Scam checker, with the Deaf club message: No scam signs found. It gave no false alarm.

Four tests are not enough to prove that it always works.

**ChatGPT, Microsoft Copilot and Grok:** not tested yet.
