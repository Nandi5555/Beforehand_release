<img src="pictures/banner.webp" width="100%" alt="Beforehand. Prepare how to speak. Remember how to answer.">

# Beforehand

Beforehand is a desktop app for the days before an interview or a talk. You ask a question, and you get an answer that is written to be spoken. Then you practise it until you can say it in your own words.

**[Website](https://beforehand-two.vercel.app)** &nbsp;&nbsp;&nbsp; **[Try it in the browser](https://beforehand-two.vercel.app/#try)** &nbsp;&nbsp;&nbsp; **[Download for Mac](https://beforehand-two.vercel.app/download/mac)**

![A question and its answer in Beforehand](pictures/answer.webp)

## One question, two ways to learn it

**Interview** gives only what was asked, short enough to say aloud. **Teacher** takes the same question and teaches it: an everyday example, the steps, and the mistake most people make.

## Code you can explain

Every comment is a sentence you could say while you write that line. Below the code you see what it prints. A bug is shown as two lines, the old one and the new one, with the reason.

![Code that is explained step by step, with the values after each line](pictures/steps.webp)

## Systems you can draw

Ask how to design something and the answer comes with a diagram. Open it large and go through it box by box.

![A system design that is explained box by box](pictures/diagram.webp)

## Practice

A saved answer hides its text. You say it aloud first. Then you open it, compare, and mark whether you knew it.

![A saved answer, opened after saying it aloud](pictures/practice.webp)

## It stays beside your work

The window is small and stays in front of your editor or your notes while you practise. Keys move it, hide it, scroll the answer and ask the question, and you can change every one of them. In the settings you can also make it an ordinary window.

![The keys of Beforehand, shown on a keyboard](pictures/keys.webp)

## Your choice of model

Beforehand works with models from OpenAI, Anthropic, Google, xAI and DeepSeek. If you use [Ollama](https://ollama.com), the models on your computer are in the same menu, and a question to one of them stays there. Ollama's own cloud models are marked.

![The model menu, with the models of Ollama at the end](pictures/models.webp)

## Where your things are

| Place | What is there |
| --- | --- |
| Your computer | Chats, saved answers, your files and your settings |
| The Beforehand server | Your account, and how many questions you asked today |
| The AI company you choose | The question, with its pictures and the parts of your files that fit |
| A speech service | Your voice, while the microphone button is on |

The server passes a question on and does not keep it. The AI keys stay on the server and never come to the app. You sign in on the website, in your own browser, so the app never sees your password.

## Install it on a Mac

It needs a Mac with an Apple chip. The version for Windows comes next.

1. [Download the app](https://beforehand-two.vercel.app/download/mac), open the file, and drag Beforehand into Applications.
2. Open it once and close the warning. It appears because Apple has not checked the app.
3. Go to System Settings, Privacy & Security, and press "Open Anyway".

Then create an account in the app: your browser opens, and a code comes by e-mail. Real answers open one account after the other. Until then, and also without an account, you can look around with sample answers and see the whole app.

## Made with

The app is made with Electron, Lit and plain JavaScript, the website with React, TypeScript and WebGL, and the server with Node.js, Express and PostgreSQL. The app has 567 automatic tests. They run against a small pretend server, so no test ever calls a real AI.

This repository holds the finished app of every version, see [Releases](../../releases). The source code is private.
