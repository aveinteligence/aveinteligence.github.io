# Ave AI website

A static site with no build step.

- `index.html`: the homepage
- `chat.html`: the chat page. No AI is connected. Chats stay in the visitor's browser. To connect a model later, make `getReply` in its script return the model's answer.
- `logo.svg`: vector redraw of the logo; the pages have their own inline copy

To publish on GitHub Pages, put these files in the root of a repository and turn on Pages for the main branch. Any static host works too, including a Hugging Face static Space.
The font (Familjen Grotesk) loads from Google Fonts.
