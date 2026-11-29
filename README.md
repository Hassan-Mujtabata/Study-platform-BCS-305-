# Study Platform

A study platform for a university course. Professors upload the material. Students read it, ask an AI about it, practise and get scored. The results flow back, so professors can see where students get stuck.

**BCS 305 Software Architecture**, Canadian University Dubai, Fall 2026. Instructor: Dr. Khaled Ammar.

| | |
|---|---|
| Live platform | https://hassan-mujtabata.github.io/Study-platform-BCS-305-/ |
| Code | https://github.com/Hassan-Mujtabata/Study-platform-BCS-305-  |

## Team (Group 2)

Yasmin Akram Issa, Hassan Mujtaba, Leanne Rodrigo

## What it does

Use the **Student / Professor** switch at the top right to see both sides. The **Tour** button walks through the main flow, and **Use cases** shows where each use case lives in the platform.

**Student**
- **Material:** read chapters by topic. Chapters show an *Updated* or *New* tag when the professor changes them.
- **Ask the AI:** answers come only from the professor's material and name the chapter. If the AI cannot help, one button sends the question to the professor.
- **Practice:** pick a chapter, answer questions, ask for a hint, and get a score. Wrong answers show the right answer and open the exact part of the chapter to re-read.
- **Progress:** attempts, average score, best score per chapter, the topics you miss most, and a short study plan.
- **Assignments:** due dates, an *Overdue* tag, a written answer, and the professor's mark and comment.
- **Updates:** new chapters, updated material, new assignments, answers from the professor, and reminders for work due soon.
- **Feedback:** send comments on a chapter to the professor.

**Professor**
- **Analytics:** attempts, average score, chapter opens, AI use, a topic heat map, and a short class report.
- **Students:** attempts, average and the topic each student is stuck on.
- **Course material:** edit and publish updates, summarise a chapter, generate a quiz, and add a chapter by typing it or uploading a `.pptx`, `.txt` or `.md` file (first 20,000 characters).
- **Assignments:** generate and publish an assignment with a due date, mark answers with an AI draft, edit the draft, then release it.
- **Questions:** answer student questions, with an AI-suggested reply to edit.
- **Student feedback:** turn feedback into a suggested chapter update, then publish it.

AI drafts (marks, answers, chapter updates) are always reviewed by the professor before students see them.

## Run it

Open the live link, or download `index.html` and open it in any modern browser. There is nothing to install, no server and no build step.

## Using the AI

Without a key the platform still works, using simple keyword matching on the chapter text. For real AI answers, quizzes, summaries, assignments and marking:

1. Scroll to the bottom of the page and press **AI settings**.
2. Pick a provider and paste your own API key, then press **Save and test**.

| Provider | Free key |
|---|---|
| Google Gemini | https://aistudio.google.com/apikey |
| Groq | https://console.groq.com/keys |
| OpenRouter (free models) | https://openrouter.ai/keys |
| Ollama (runs on your PC, no key) | start it with `OLLAMA_ORIGINS=*` |

- Your key is saved in your browser only and is sent only to the provider you chose. It is not in this repository.
- Free tiers have small limits, and some providers may use prompts to improve their models, so keep private material out.
- Model names change. If the test fails, copy a current model name from the provider into the **Model** box.

## Architecture

- **Style:** layered. Presentation (the screens), application (one handler per use case), domain (chapters, questions, attempts, assignments, feedback) and services (AI adapters and browser storage). Each layer calls only the one below.
- **Decision and trade-off:** the AI answers only from the professor's material. It gains answers that match the course, small prompts and professor control. It costs coverage beyond the material, and keyword search can miss a passage. Unanswered questions go to the professor.
- **Design pattern:** Adapter. The features use one AI interface (send messages, get text or JSON), and adapters translate it for Gemini and for OpenAI-style providers (Groq, OpenRouter, Ollama).

## Data and limits

- Everything is saved in your browser (`localStorage`). Nothing is uploaded except the text sent to the AI provider you choose.
- The demo includes sample class data so the professor pages are not empty. **Reset demo data** at the bottom of the page restores it.
- This is a prototype: there are no accounts and no server, so data is not shared between browsers or devices.
- PDFs cannot be uploaded, and slides that are only images contain no text to import.

## Built with

HTML, CSS and plain JavaScript in a single file. [JSZip](https://stuk.github.io/jszip/) (from a CDN) reads `.pptx` uploads, and Google Fonts provides the typefaces.
