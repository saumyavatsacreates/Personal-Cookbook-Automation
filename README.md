# Personal-Cookbook-Automation
AI-powered automation engine in n8n that converts cooking videos into structured recipes. The system searches YouTube using the Data API, extracts the top 5 videos, filters by view count to ensure quality, extracts the transcript via RapidAPI, parses it into raw text, and runs two LLM calls — one to generate the recipe structure, one to format it for readability. The final recipe is automatically appended to a Google Docs cookbook. One keyword input. Zero manual steps. About 30 seconds end-to-end.

When you Google a recipe you get a blog. Blogs are a mess. They're buried under paragraphs of personal story, SEO filler, and ads before you even get to the ingredient list. And if you want the specific way Ranveer Brar makes something — his technique, his proportions — the blog isn't going to give you that. It gives you a generic version of the dish.

My automation gives you the actual recipe from the actual video, structured the way you want it, in your cookbook, in 30 seconds.

The way it works — I type the dish name. Just the dish name, that's the only input. The system searches YouTube, takes the top five most viewed videos for that dish, then passes all five titles to an LLM which picks the one that's actually a recipe video versus a vlog or a short. It pulls that video's transcript, translates it from Hindi to English using the Google Translate API, and then sends it to an LLM that extracts a clean structured recipe. Ingredients with quantities, steps in order, timing, serving size. That gets appended to a central Google Doc — my running cookbook.

The whole pipeline runs on n8n. YouTube Data API for search and transcript extraction, Google Translate API for Hindi to English, an LLM for both video selection and recipe extraction, and Google Docs API for the final sync. Each of those is a node in the n8n workflow. Fully automated after I type the dish name.

Link to the cookbook: https://docs.google.com/document/d/15X82KA0yHbhF3mz2iFZfRUZmzpOl-tzLe-sXepFh2sg/edit?usp=sharing
