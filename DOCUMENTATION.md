# Lingua AI – Language Learning AI Tutor

An internship project: a website where learners practice a foreign language by chatting with an AI tutor that corrects mistakes, explains them, and builds a personal vocabulary list.

## 1. Objectives
- Let learners practice real conversation at their own level.
- Give instant, explained corrections.
- Track progress (XP, streak, daily goal, saved words).
- Provide a clean, responsive website with light and dark mode.

## 2. Features
| Area | Feature |
|---|---|
| Website | Landing page, features, how it works, pricing, FAQ, footer |
| Tutor | Language (7), level (3), scenario (6), explanation language |
| Feedback | Corrected sentence plus short explanation on every message |
| Voice | Text-to-speech on replies, auto-speak toggle, optional mic input |
| Progress | XP, daily streak, 10-message daily goal |
| Vocabulary | New words saved automatically from tutor replies |
| UI | Responsive layout, dark/light theme, accessible labels |

## 3. Technology
- HTML, CSS and vanilla JavaScript in a single file (`src/index.html`), no build step.
- AI: Claude through the Artifact `sample` capability.
- Browser APIs: Web Speech (speechSynthesis), Dictation capability, localStorage.

## 4. How it works
1. The learner picks language, level and scenario, then starts a session.
2. For every message, the page builds one prompt: tutor rules, learner settings, the conversation so far, and the latest message.
3. The model is told to return only JSON:
   `{ reply, translation, correction, explanation, new_words[] }`
4. The page parses the JSON and renders:
   - the tutor reply (with a speaker button),
   - a feedback box (correction and explanation, or "Looks good"),
   - new words added to the vocabulary list.
5. XP (+10 correct, +5 with corrections), the streak and the daily goal update and are saved in localStorage.

The model has no memory, so the full history is sent on every turn.

## 5. Project structure
```
lingua-ai/
├── DOCUMENTATION.md
└── src/
    └── index.html
```

## 6. Running it
- **In Claude:** open the published artifact link. The AI chat works there.
- **Locally:** open `src/index.html` in a browser. The website, theme toggle and layout work, but the AI chat shows a notice because the AI capability is provided by Claude.
- **Standalone deployment:** see section 8.

## 7. Safety and quality
- Model output is inserted with `textContent`, never as HTML (prevents injection).
- Errors (declined access, rate limits, network) show friendly messages.
- Storage access is wrapped in try/catch.
- Limitation: AI answers can contain mistakes; learners should double-check important details.

## 8. Future work
- Backend (FastAPI or Node) that calls an LLM API, so the chat works on any host.
- User accounts and a database for cloud-synced progress.
- Pronunciation scoring, spaced-repetition flashcards, quizzes.
- Personalized lesson plans from the learner's error history.
- Leaderboards, badges, teacher dashboard.

## 9. Testing checklist
- [ ] Start a session in each language and level.
- [ ] Send a correct sentence, then one with a mistake; check the feedback box.
- [ ] Confirm new words appear in Saved Words.
- [ ] Reload the page; XP and words persist.
- [ ] Toggle dark mode; test on a phone-size screen.
