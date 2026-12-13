# NL_GP-AI-workflow-N

## Original description

Introduction - It's AI-powered product discovery workflow built using n8n that analyses publicly available customer reviews and feedback to identify recurring pain points, customer expectations, repeat-booking drivers, and unmet needs.
Function - The workflow helps to generate data-driven product insights, with a special focus on improving customer retention and the 90-day repeat booking rate for Urban Company.
How it works - First, after receiving the chat message - - - -the query is analysed & extract the information from the file in the google drive tool - - - - - then, AI Agent ( as per the instruction given in the prompt ) analyze all the required data - - - - - and use the Open AI Chat Model to present the data - - - - - AI agent also use Simple memory to remember the recent queries asked to maintain the flow - - - - - & AI agent is also connected with the tool i.e. GitHub MCP Client ( workflow calls the GitHub MCP Client if asked specifically ).
AI workflow Discovery Engine Test Link - nl-gp-ai-workflow-n.vercel.app.
