# AI lesson builder with Google ADK

I tested a Python workflow in Colab using Vertex AI. A researcher gathers sources, a judge requests revisions or approves the findings, and a content builder creates the lesson. The live run produced five sections explaining DHCP and DNS.

Based on [William McLean’s workshop](https://github.com/xbill9/multi-agent-loop). Open the notebook in Colab with a CPU runtime. Use your own Google Cloud project with Vertex AI enabled. Cloud usage can incur charges. The review loop has a limit of three attempts and blocks unapproved content. The live example passed on the first attempt.

[Read the lesson and its sources](Lesson.md)

OpenAI Codex assisted with troubleshooting, validation and documentation.

[View notebook](agent-lesson.ipynb)
