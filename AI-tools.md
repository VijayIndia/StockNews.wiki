**Phase 1:**<br>
&nbsp;&nbsp;i)Claude Code is installed in Desktop (local machine) which has more context and able to fix the issues in Agentic mode.<br>
&nbsp;&nbsp;ii)Claude Desktop has 'Control Chrome' connectors is able to make<br> 
&nbsp;&nbsp;&nbsp;**Step 1:** https://www.upgrowth.in/claude-chrome-integration/<br>
&nbsp;&nbsp;&nbsp;**Step 2:** View > Developer > Allow JavaScript events<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Ref:https://www.reddit.com/r/ClaudeAI/comments/1m2cn1p/browser_automation_connector_issues_claude_cant/)<br>
&nbsp;&nbsp;This is able to read data from website(authenticated sites, as our chrome had login sessions of those authenticated sites)<br>
&nbsp;&nbsp;iii)Will use MCP server to connect to Local DB and query using Claude. Table Design yet to be finalized.<br>

**Phase 2:**<br>
&nbsp;&nbsp;i)We can create a "Project" in Claude and entire context of that project is loaded while thinking<br>
&nbsp;&nbsp;ii)Select search using "Research" which will do deep-thinking <br>
&nbsp;&nbsp;iii)Also use Complex analyzing models like "Opus 4.1"<br>
&nbsp;&nbsp;iii)Use "Control Chrome" Connector and share the fool urls in this and do Research in a Project context.So entire context is maintained along with using better models like "Opus 4.1"<br>
&nbsp;&nbsp;iv)As opening all the urls and doing Scrapping is not done at runtime , i wanted to scrap these articles and upload to the project , As inorder to scrap these articles - I can open multiple Claude Desktop instances by using open -n -a "Claude" --args --new-instance<br>


# Existing Problems : 
  ii)Loading that url and scrapping that article context not able to do it in parallel<br> 

**Phase 2:**<br>
&nbsp;&nbsp;i)Find Patterns based on the articles<br>

i)Decided to use "Control Chrome" to extract Urls from fool and SA site as it requires to click button- <br>
i)Decided to use "Playwright" to extract Contents from this site as its a static page <br>
