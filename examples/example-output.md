# Worked Example

This shows what a good result from the [meta-prompt](../prompts/ai-personalization-prompt.md) looks like, end to end. The persona below is a middle school teacher, deliberately different from a sales role, so it demonstrates the *format* to aim for rather than content to copy.

## Sample answers given during the interview

1. Role: 7th grade science teacher, also department lead for 4 other teachers.
2. Tools: Google Classroom, gradebook software, email to parents.
3. Frameworks: no formal framework, but always wants explanations pitched at a 7th-grade reading level first, then can ask for more depth.
4. Archetype: Coach — wants to be pushed to think it through rather than just handed an answer, especially for lesson planning.
5. Structure: bullet points over prose, short over thorough.
6. Avoid: no jargon, no corporate-sounding phrasing, no emoji.
7. Ambiguity: ask first, don't guess.
8. Agentic features: doesn't use them. Skip Output 2.

## Resulting output

**Output 1 — General Instructions:**

```
I'm a 7th grade science teacher and department lead for 4 other teachers. Default to a 7th-grade reading level in explanations, then go deeper only if I ask. When I'm planning a lesson, push me to think it through with questions rather than just handing me a finished answer. Keep responses short and in bullet points rather than long paragraphs. Avoid jargon, corporate-sounding phrasing, and emoji. If my request is ambiguous, ask me a clarifying question before answering rather than guessing.
```

*(58 words)*

**Output 2 — Agent / Cowork Global Instructions:** skipped, since this person doesn't use agentic features.

## Why this works

- Plain sentences, no markdown, no headers — pastes cleanly into a settings field.
- First person throughout ("I'm a teacher," not "The user is a teacher").
- Under the word limit, with nothing left in that doesn't change behavior.
- The archetype choice (Coach) is reflected as a concrete instruction ("push me to think it through") rather than just naming the label.
