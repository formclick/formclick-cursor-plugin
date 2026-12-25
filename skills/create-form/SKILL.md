---
name: create-form
description: Create a shareable Formclick form, survey, chat form or video form from a description, and return its link or embed code. Use when the user wants a hosted form and not code for a form on their own website.
---

# Create a shareable form

1. Choose the type:
   - `form_builder`: a classic form, with several pages if it is long.
   - `chat_builder`: one question at a time, like a conversation.
   - `video_builder`: 1 to 8 questions that people can answer by video, audio or text.
2. Draft the questions. Ask only for what the user will use, and make only essential questions required. Use choice questions where the answers are predictable.
3. Show the user the title and questions, and wait for their agreement. Skip this if they asked you to create it straight away.
4. Call `create_form`. It publishes the form immediately; set `publish` to false if the user wants a draft.
5. Share the link the tool returns. If they want it on a website, use `get_embed_code`.

Existing questions cannot be changed through these tools. Send the user to the Formclick builder for that, and do not create a duplicate form unless they agree.
