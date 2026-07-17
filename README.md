# Personal-Cookbook-Automation
AI-powered automation engine that converts cooking videos into structured recipes. The system searches YouTube using the Data API, extracts the top 5 videos, filters by view count to ensure quality, extracts the transcript via RapidAPI, parses it into raw text, and runs two LLM calls — one to generate the recipe structure, one to format it for readability. The final recipe is automatically appended to a Google Docs cookbook. One keyword input. Zero manual steps. About 30 seconds end-to-end.

When you Google a recipe you get a blog. Blogs are a mess. They're buried under paragraphs of personal story, SEO filler, and ads before you even get to the ingredient list. And if you want the specific way Ranveer Brar makes something — his technique, his proportions — the blog isn't going to give you that. It gives you a generic version of the dish.

My automation gives you the actual recipe from the actual video, structured the way you want it, in your cookbook, in 30 seconds.

The way it works — I type the dish name. Just the dish name, that's the only input. The system searches YouTube, takes the top five most viewed videos for that dish, then passes all five titles to an LLM which picks the one that's actually a recipe video versus a vlog or a short. It pulls that video's transcript, translates it from Hindi to English using the Google Translate API, and then sends it to an LLM that extracts a clean structured recipe. Ingredients with quantities, steps in order, timing, serving size. That gets appended to a central Google Doc — my running cookbook.



Link to the cookbook: https://docs.google.com/document/d/15X82KA0yHbhF3mz2iFZfRUZmzpOl-tzLe-sXepFh2sg/edit?usp=sharing


# Installation & Setup

## Prerequisites

Before running the project, ensure you have the following installed:

* Docker Desktop
* Git
* Google Cloud Project
* OpenAI API Key
* YouTube Data API Key
* RapidAPI Key (YouTube Transcript API)

---

# Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

---

# Step 2: Install Docker

Download and install Docker Desktop:

[https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

Verify the installation:

```bash
docker --version
docker compose version
```

---

# Step 3: Start n8n Using Docker

Create a `docker-compose.yml` file in the project root with the following configuration:

```yaml
version: "3.8"

services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped

    ports:
      - "5678:5678"

    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - TZ=Asia/Kolkata

    volumes:
      - ./n8n_data:/home/node/.n8n
```

Start n8n:

```bash
docker compose up -d
```

Open n8n in your browser:

```
http://localhost:5678
```

---

# Step 4: Import the Workflow

1. Open the n8n dashboard.
2. Click **Import from File**.
3. Select the `recipe-workflow.json` file included in this repository.
4. Save the workflow.

---

# Step 5: Configure the YouTube Data API

1. Go to Google Cloud Console.
2. Create a new project.
3. Navigate to **APIs & Services → Library**.
4. Enable **YouTube Data API v3**.
5. Navigate to **Credentials**.
6. Create an **API Key**.
7. Copy the generated API key.

Open the **YouTube Search** and **Video Statistics** HTTP Request nodes in n8n and replace the placeholder with your API key.

---

# Step 6: Configure the Transcript API

1. Create an account on RapidAPI.
2. Subscribe to the **YouTube Transcript API**.
3. Copy your **X-RapidAPI-Key**.

Open the **Transcript API** HTTP Request node and update the request headers with your RapidAPI credentials.

---

# Step 7: Configure OpenAI

1. Generate an API key from the OpenAI Developer Platform.
2. In n8n, navigate to **Credentials**.
3. Create a new **OpenAI** credential.
4. Paste your API key.
5. Select this credential in both AI nodes used for recipe generation and formatting.

---

# Step 8: Configure Google Docs

### Enable APIs

Within the same Google Cloud project, enable:

* Google Docs API
* Google Drive API

### Create OAuth Credentials

1. Go to **APIs & Services → Credentials**.
2. Create an **OAuth Client ID**.
3. Choose **Web Application**.
4. Add the redirect URI provided by n8n during credential setup.

### Connect Google Docs

In n8n:

1. Create a new **Google Docs OAuth2** credential.
2. Complete the OAuth authentication.
3. Select this credential in the Google Docs node.

---

# Step 9: Create Your Cookbook

1. Create a new Google Document.
2. Name it **My AI Cookbook** (or any name of your choice).
3. Copy the document URL.

Open the **Google Docs** node in the workflow and paste the document URL.

Configure the node to:

* Update an existing document
* Insert content at the end of the document

Every workflow execution will automatically append a newly generated recipe.

---

# Step 10: Run the Workflow

Execute the workflow and provide a recipe keyword.

Example inputs:

```
Paneer Butter Masala

Banana Bread

Chocolate Cake

Butter Chicken
```

The workflow will:

1. Search YouTube for relevant recipe videos.
2. Filter videos based on popularity.
3. Extract the transcript.
4. Generate a structured recipe using AI.
5. Format the recipe.
6. Append it to your Google Docs cookbook automatically.

---

# Workflow Architecture

```
Manual Trigger
        │
        ▼
Set Recipe Keyword
        │
        ▼
YouTube Search API
        │
        ▼
Extract Video IDs
        │
        ▼
Video Statistics API
        │
        ▼
Filter Videos (>100K Views)
        │
        ▼
Transcript Extraction API
        │
        ▼
JavaScript Parser
        │
        ▼
OpenAI Recipe Generation
        │
        ▼
AI Recipe Formatting
        │
        ▼
Google Docs Cookbook
```

---

# Technologies Used

| Component             | Technology                      |
| --------------------- | ------------------------------- |
| Workflow Automation   | n8n                             |
| Containerization      | Docker                          |
| Programming           | JavaScript                      |
| AI                    | OpenAI GPT                      |
| Video Search          | YouTube Data API v3             |
| Transcript Extraction | RapidAPI YouTube Transcript API |
| Document Storage      | Google Docs API                 |

---

# Features

* AI-powered recipe generation from YouTube videos
* Automated transcript extraction
* Popularity-based video filtering
* Structured recipe formatting using LLMs
* Automatic recipe storage in Google Docs
* End-to-end workflow orchestration with n8n
* Containerized deployment using Docker

---

# Future Enhancements

* Multi-video recipe aggregation for improved accuracy
* Personalized recipe recommendations
* Grocery list generation
* Nutritional information extraction
* Recipe categorization and tagging
* Export recipes to Notion, Airtable, or PDF
* Support for multilingual recipe generation

