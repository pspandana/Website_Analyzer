# Website Analyzer AI - Lens AI

An intelligent AI-powered website analysis tool that provides comprehensive insights and strategic recommendations for website improvement. Built with LangChain and OpenAI's GPT-4, this tool acts as an expert consultant to analyze websites from multiple professional perspectives.

## 🤖 About Lens AI

Lens AI is your digital photography business strategist that transforms into different expert roles to provide specialized website analysis. Whether you need business insights, marketing expertise, or UX design recommendations, Lens AI adapts to your needs.

## ✨ Features

- **Multi-Perspective Analysis**: Choose from Business Analyst, Marketing Expert, or UX Designer perspectives
- **Comprehensive Website Analysis**: Analyzes website content and provides detailed insights
- **Strategic Recommendations**: Offers budget-friendly business strategies
- **Interactive Follow-up**: Ask questions and get detailed responses based on the initial analysis
- **Homepage Redesign Guidance**: Provides actionable prompts for web designers
- **Real-time Web Scraping**: Automatically extracts and analyzes website content

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- OpenAI API key
- Internet connection

### Installation

1. **Clone or download the project**
   ```bash
   # Navigate to the project directory
   cd website_analyzer
   ```

2. **Install required dependencies**
   ```bash
   pip install langchain-openai langchain-core langchain-community python-dotenv pydantic
   ```

3. **Set up your environment variables**
   
   Create a `.env` file in the project directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

### Usage

1. **Run the analyzer**
   ```bash
   python website_analyzer.py
   ```

2. **Enter the website URL** you want to analyze

3. **Choose an expert role**:
   - **1: Business Analyst** - Focus on business strategy and market positioning
   - **2: Marketing Expert** - Emphasize marketing effectiveness and customer engagement
   - **3: UX Designer** - Concentrate on user experience and design optimization

4. **Review the analysis** which includes:
   - Key strengths of the website
   - Areas for improvement
   - Strategic recommendations
   - Homepage redesign guidance

5. **Ask follow-up questions** to dive deeper into specific aspects

## 📊 Analysis Output

The tool provides a comprehensive analysis with the following sections:

### 🔑 Key Strengths
Identifies the top 3 strengths of the current website content

### ⚠️ Areas for Improvement
Highlights 3 primary areas that need enhancement

### 🚀 Strategic Recommendations
Provides 4 high-level, budget-friendly business strategies

### 🎨 Homepage Redesign Prompt
Offers detailed, actionable guidance for web designers

## 💬 Interactive Features

After the initial analysis, you can:
- Ask specific questions about the analysis
- Request clarification on recommendations
- Discuss implementation strategies
- Get additional insights on any aspect

Type `exit` or `quit` to end the session.

## 🛠️ Technical Details

### Architecture
- **LangChain Framework**: Powers the AI analysis pipeline
- **OpenAI GPT-4**: Provides intelligent analysis and responses
- **Web Scraping**: Uses WebBaseLoader to extract website content
- **Pydantic Models**: Ensures structured, reliable output
- **JSON Parsing**: Maintains consistent data format

### Key Components

1. **WebsiteAnalysis Model**: Defines the structure for analysis output
2. **Initial Analysis Chain**: Performs the main website analysis
3. **Follow-up Conversation Chain**: Handles interactive Q&A
4. **Content Processing**: Limits content to 15,000 characters for optimal performance

## 🔧 Customization

### Adding New Expert Roles
To add new expert roles, modify the `roles` dictionary in the `main()` function:

```python
roles = {
    "1": "Business Analyst",
    "2": "Marketing Expert", 
    "3": "UX Designer",
    "4": "SEO Specialist"  # Add new roles here
}
```

### Modifying Analysis Structure
Update the `WebsiteAnalysis` Pydantic model to include additional analysis fields:

```python
class WebsiteAnalysis(BaseModel):
    # Add new fields as needed
    new_field: str = Field(description="Description of the new field")
```

## 🚨 Troubleshooting

### Common Issues

1. **"OpenAI API key not found"**
   - Ensure your `.env` file exists and contains the correct API key
   - Verify the API key is valid and has sufficient credits

2. **"Couldn't load or read that website"**
   - Check if the URL is accessible
   - Ensure the website doesn't block web scraping
   - Try a different URL

3. **Import errors**
   - Run `pip install -r requirements.txt` to install all dependencies
   - Ensure you're using Python 3.8 or higher

### Performance Tips

- The tool processes up to 15,000 characters of website content
- For large websites, the most important content is prioritized
- Consider the analysis time for complex websites

## 📝 Example Usage

```
Please enter the website URL you want to analyze: https://example.com

Please choose an expert role for the analysis:
1: Business Analyst
2: Marketing Expert  
3: UX Designer

Enter your choice: 2

🤖 Activating Lens AI as a Marketing Expert to analyze https://example.com...

==================================================
Lens AI: Hello! I'm Lens AI, your photography business strategist...

🔑 KEY STRENGTHS
-----------------
• Strong visual branding with consistent color scheme
• Clear call-to-action buttons throughout the site
• Professional portfolio showcasing high-quality work

⚠️ AREAS FOR IMPROVEMENT
------------------------
• Limited customer testimonials
• Missing pricing information
• No blog or content marketing section

🚀 STRATEGIC RECOMMENDATIONS
----------------------------
• *Implement a customer testimonial section to build trust*
• *Add transparent pricing packages to reduce friction*
• *Create a blog to improve SEO and demonstrate expertise*
• *Develop email marketing campaigns for lead nurturing*

🎨 KEY PROMPT FOR HOMEPAGE REDESIGN
------------------------------------
[Detailed redesign guidance...]
```

## 🤝 Contributing

Feel free to contribute to this project by:
- Reporting bugs
- Suggesting new features
- Improving documentation
- Adding new expert roles

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Built with [LangChain](https://langchain.com/)
- Powered by [OpenAI GPT-4](https://openai.com/)
- Inspired by the need for accessible website analysis tools

---

**Note**: This tool is designed for educational and professional use. Always respect website terms of service and robots.txt when analyzing websites. 