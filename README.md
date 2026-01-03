# Multi-Agent Instagram Content Creator

An advanced AI-powered content creation system that leverages CrewAI's multi-agent framework to automate the entire Instagram content production workflow, from research to final post generation with AI-generated images.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Agents & Their Roles](#agents--their-roles)
- [Task Workflow](#task-workflow)
- [Output Files](#output-files)
- [Image Generation](#image-generation)
- [Example Outputs](#example-outputs)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project implements a sophisticated multi-agent system using CrewAI to automate Instagram content creation. The system employs four specialized AI agents that work collaboratively to research topics, write engaging captions, review content quality, and generate image prompts that are then converted into actual images using Stability AI's image generation API.

The workflow produces publication-ready Instagram posts complete with:
- Scroll-stopping hooks
- Engaging long-form captions
- Optimized hashtags
- Strategic CTAs
- High-quality AI-generated images

## ✨ Features

- **Multi-Agent Collaboration**: Four specialized AI agents working in sequence
- **Comprehensive Research**: Real-time web search for trending topics and data
- **Professional Copywriting**: Instagram-optimized captions with hooks and CTAs
- **Quality Assurance**: Automated content review and refinement
- **AI Image Generation**: Text-to-image generation using Stability AI
- **Batch Processing**: Generate multiple image variations from prompts
- **Structured Output**: Markdown files for easy content management
- **Customizable Topics**: Works with any subject matter

## 🏗️ Architecture

### Agent-Based System

The system uses a **sequential process** where agents pass information downstream:

```
Research Agent → Writer Agent → Reviewer Agent → Image Prompt Generator
                                                          ↓
                                                  Stability AI API
                                                          ↓
                                                  Generated Images
```

Each agent specializes in a specific aspect of content creation, ensuring high-quality outputs at every stage.

## 📦 Prerequisites

- Python 3.8+
- Google Colab (recommended) or local Jupyter environment
- API Keys:
  - OpenAI API Key (or Azure OpenAI endpoint)
  - Serper API Key (for web search)
  - Stability AI API Key (for image generation)

## 🔧 Installation

### 1. Clone or Download the Notebook

```bash
# If using git
git clone <repository-url>
cd instagram-content-creator
```

### 2. Install Required Packages

```bash
pip install crewai==0.28.8 crewai_tools==0.1.6 langchain_community==0.0.29
pip install crewai crewai-tools python-dotenv requests pillow
```

### 3. Set Up in Google Colab

If using Google Colab:
1. Upload the notebook to your Google Drive
2. Open with Google Colab
3. Store your API keys in Colab Secrets:
   - Go to the 🔑 icon in the left sidebar
   - Add secrets for: `OPENAI_API_KEY`, `SERPER_API_KEY`, `API_KEY` (Stability AI)

## ⚙️ Configuration

### API Keys Setup

#### In Google Colab:
```python
from google.colab import userdata

openai_key = userdata.get('OPENAI_API_KEY')
serper_key = userdata.get('SERPER_API_KEY')
stability_key = userdata.get('API_KEY')
```

#### In Local Environment:
```python
import os
from dotenv import load_dotenv

load_dotenv()

openai_key = os.getenv('OPENAI_API_KEY')
serper_key = os.getenv('SERPER_API_KEY')
stability_key = os.getenv('API_KEY')
```

### LLM Configuration

The system uses GPT-4o-mini via Azure OpenAI endpoint:

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    api_key=openai_key,
    base_url="https://models.inference.ai.azure.com",
    model="gpt-4o-mini"
)
```

You can modify this to use standard OpenAI endpoints or other models as needed.

## 🚀 Usage

### Basic Workflow

1. **Set Your Topic**:
```python
topic = "The Future of Electric Cars"  # Change to your desired topic
```

2. **Run the Crew**:
```python
result = crew.kickoff(inputs={'topic': topic})
```

3. **View Generated Content**:
```python
# Instagram caption
with open('instagram_content.md', 'r') as f:
    print(f.read())

# Image prompts
with open('image_prompts.md', 'r') as f:
    print(f.read())
```

4. **Generate Images**:
```python
# Images will be saved to 'external_api_batch_fixed' folder
# View generated images in notebook
from IPython.display import Image, display
for file in sorted(os.listdir(output_folder)):
    display(Image(filename=os.path.join(output_folder, file)))
```

### Complete Example

```python
# Step 1: Define your topic
topic = "Sustainable Fashion Trends 2025"

# Step 2: Kick off the crew
print(f"Starting Instagram Content Creation for: {topic}")
result = crew.kickoff(inputs={'topic': topic})

# Step 3: Review outputs
print("\n---- Reviewed Content -----")
with open('instagram_content.md', 'r') as f:
    print(f.read())

# Step 4: Generate images
prompts = []  # Extract prompts from image_prompts.md
for i, prompt in enumerate(prompts):
    generate_image(prompt, i)
```

## 🤖 Agents & Their Roles

### 1. Research Agent
**Role**: Instagram Content Researcher

**Responsibilities**:
- Conducts comprehensive web research on the given topic
- Gathers trending information and statistics
- Analyzes Instagram trends and viral content patterns
- Identifies audience psychology and engagement triggers
- Delivers actionable insights for content creation

**Tools**: SerperDevTool (web search)

**Key Outputs**:
- Core topic understanding
- 10-15 verified facts and statistics
- Latest trends and conversations
- Audience psychological profile
- 5-8 Instagram-ready content angles

### 2. Writer Agent
**Role**: Instagram Caption Writer

**Responsibilities**:
- Crafts engaging Instagram captions based on research
- Creates scroll-stopping hooks
- Writes storytelling-driven long captions
- Selects optimized hashtags
- Develops strategic CTAs

**Key Outputs**:
- Short hook (50-100 characters)
- Long caption (200-300 words)
- 15-20 curated hashtags
- Compelling CTA

### 3. Reviewer Agent
**Role**: Content Quality Reviewer

**Responsibilities**:
- Reviews and refines all content
- Corrects grammar, spelling, and punctuation
- Improves clarity and readability
- Enhances emotional impact
- Optimizes hashtags for maximum reach
- Strengthens CTAs

**Key Outputs**:
- Polished, publication-ready Instagram caption
- Enhanced engagement elements
- Final formatted content

### 4. Image Prompt Generator
**Role**: AI Image Prompt Designer

**Responsibilities**:
- Creates detailed image prompts for AI generation
- Designs prompts optimized for text-to-image models
- Ensures visual diversity across prompt variations
- Maintains Instagram aesthetic standards

**Key Outputs**:
- 2-3 diverse image prompts (40-60 words each)
- Specifications for style, mood, colors, lighting
- Instagram-optimized visual directions

## 📊 Task Workflow

### Sequential Process

```mermaid
graph TD
    A[Research Task] --> B[Writing Task]
    B --> C[Review Task]
    A --> D[Image Prompt Task]
    D --> E[Image Generation]
```

### Task Details

#### 1. Research Task
- **Input**: Topic string
- **Process**: Web search and analysis
- **Output**: `research_brief` (passed to other tasks)
- **Duration**: ~2-3 minutes

#### 2. Writing Task
- **Input**: Research brief + topic
- **Process**: Caption creation with hooks, body, hashtags, CTA
- **Output**: `content.md` file
- **Context**: Uses research_task output
- **Duration**: ~1-2 minutes

#### 3. Review Task
- **Input**: Written content from writing_task
- **Process**: Grammar check, enhancement, optimization
- **Output**: `instagram_content.md` file (final version)
- **Context**: Uses writing_task output
- **Duration**: ~1 minute

#### 4. Image Prompt Task
- **Input**: Research brief + topic
- **Process**: Creative visual prompt generation
- **Output**: `image_prompts.md` file
- **Context**: Uses research_task output
- **Duration**: ~1 minute

#### 5. Image Generation (External API)
- **Input**: Prompts from image_prompts.md
- **Process**: API calls to Stability AI
- **Output**: PNG images in `external_api_batch_fixed/` folder
- **Duration**: ~5-10 seconds per image

## 📁 Output Files

The system generates three main markdown files and multiple image files:

### 1. `content.md`
Initial draft content from the Writer Agent:
- Raw caption
- Initial hashtags
- Draft CTA

### 2. `instagram_content.md` ⭐ (FINAL VERSION)
Polished, publication-ready content:
- Refined hook
- Enhanced caption
- Optimized hashtags (15-20)
- Strong CTA
- Perfect grammar and flow

### 3. `image_prompts.md`
2-3 detailed image generation prompts:
- Visual style descriptions
- Mood and color specifications
- Composition details
- Lighting directions

### 4. Generated Images
Location: `external_api_batch_fixed/`
- `image_1.png`
- `image_2.png`
- `image_3.png`
- Format: PNG, 1:1 aspect ratio

## 🎨 Image Generation

### Stability AI Integration

The system uses Stability AI's Core model for image generation:

```python
def generate_image(prompt, index):
    url = "https://api.stability.ai/v2beta/stable-image/generate/core"
    
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Accept": "image/*",
    }
    
    data = {
        "prompt": prompt,
        "aspect_ratio": "1:1",
        "output_format": "png"
    }
    
    response = requests.post(url, headers=headers, data=data, files={"none": ("", "")})
```

### Customization Options

You can modify image generation parameters:

```python
data = {
    "prompt": prompt,
    "aspect_ratio": "16:9",  # Options: "1:1", "16:9", "21:9", "2:3", "3:2", "4:5", "5:4", "9:16", "9:21"
    "output_format": "png",   # Options: "png", "jpeg", "webp"
    "model": "sd3-large",     # Optional: specify model
    "seed": 12345,            # Optional: for reproducible results
    "style_preset": "photographic"  # Optional: style presets
}
```

### Batch Processing

Generate multiple images efficiently:

```python
prompts = [
    "Prompt 1 description...",
    "Prompt 2 description...",
    "Prompt 3 description..."
]

for i, prompt in enumerate(prompts):
    print(f"Generating image {i+1}/{len(prompts)}")
    generate_image(prompt, i)
```

## 📝 Example Outputs

### Sample Topic: "The Future of Electric Cars"

#### Generated Hook:
```
⚡ The road ahead is electric—and it's closer than you think.
```

#### Sample Caption Excerpt:
```
Imagine a world where your morning commute is silent, your carbon footprint 
is shrinking, and your car practically drives itself. This isn't science 
fiction—it's the electric vehicle revolution happening right now...
```

#### Sample Hashtags:
```
#ElectricCars #EVRevolution #SustainableTransport #FutureOfMobility 
#CleanEnergy #ElectricVehicles #GreenTech #ZeroEmissions #EVLife 
#SustainableLiving #TechInnovation #ClimateAction #SmartCities 
#ElectricFuture #EcoFriendly
```

#### Sample Image Prompt:
```
Futuristic Urban Landscape: Envision a bustling cityscape at twilight, 
where sleek electric cars glide silently through the streets. The scene 
features illuminated skyscrapers with greenery integrated into architecture, 
showcasing sustainability. Use a cool color palette with blues and purples, 
highlighted by neon accents. Capture a dynamic composition with reflections 
on wet pavement, creating an atmospheric mood of innovation and progress.
```

## 🔧 Troubleshooting

### Common Issues

#### 1. API Key Errors
```
Error: Authentication failed
```
**Solution**: Verify all API keys are correctly set in Colab Secrets or .env file

#### 2. Rate Limiting
```
Error: 429 Too Many Requests
```
**Solution**: Add delays between API calls or upgrade API tier

#### 3. Image Generation Fails
```
Error: 400 Bad Request
```
**Solution**: Check prompt length and special characters; ensure API key is valid

#### 4. Import Errors
```
ModuleNotFoundError: No module named 'crewai'
```
**Solution**: Run the installation cells again with proper versions

#### 5. Context Issues
```
Error: Task requires context from previous task
```
**Solution**: Ensure tasks are defined with proper context dependencies

### Debug Mode

Enable verbose output for all agents:

```python
agent = Agent(
    role="Role Name",
    verbose=True,  # Set to True for detailed logs
    # ... other parameters
)
```

## 🤝 Contributing

Contributions are welcome! Here are some ways you can contribute:

1. **Add New Agents**: Create specialized agents for specific content types
2. **Improve Prompts**: Enhance agent backstories and task descriptions
3. **Add Features**: Implement video generation, carousel creation, etc.
4. **Optimize Performance**: Improve speed and API usage efficiency
5. **Documentation**: Expand examples and use cases

### Contribution Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## 🙏 Acknowledgments

- **CrewAI** - Multi-agent framework
- **Stability AI** - Image generation API
- **OpenAI** - Language model
- **Serper** - Web search API
- **LangChain** - LLM integration framework


## 🚀 Future Enhancements

Planned features for future releases:

- [ ] Multi-platform support (TikTok, LinkedIn, Twitter)
- [ ] Video generation integration
- [ ] Carousel post creation
- [ ] A/B testing for captions
- [ ] Analytics integration
- [ ] Scheduling capabilities
- [ ] User preference learning
- [ ] Multi-language support
- [ ] Brand voice customization
- [ ] Competitor analysis agent

## 📚 Resources

- [CrewAI Documentation](https://docs.crewai.com/)
- [Stability AI API Docs](https://platform.stability.ai/docs)
- [Instagram Best Practices](https://business.instagram.com/blog)
- [LangChain Documentation](https://python.langchain.com/)

---
