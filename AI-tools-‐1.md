** Phase 1:**<br><br>
**Data Challenges :**<br>
&nbsp;i)Wanted SA content and MF content<br>
    &nbsp;&nbsp;a)As Claude project is not able to open all the urls and doing Scrapping is not done at runtime , i wanted to scrap these articles and upload to the project
    &nbsp;&nbsp;b)SA Pages can't be webscrapped as its able to identify bots, so i bought data via Rapidapi extracting all tickers articles and details<br>
    &nbsp;&nbsp;c)Motley fool article urls are webscrapped ("Playwright" to extract), needed to identify quality articles and add it to context<br>

**Claude Project :**<br>
     &nbsp;&nbsp;i)Adding all files for all tickers as Project is tedious process is difficult as maintenance is an overhead Adding/deleting files is difficult<br>
    &nbsp;&nbsp;ii)There are options Claude Projects can access files from Github and Google drive - Needed to explore these options<br>

**Claude Model :**<br>
     &nbsp;&nbsp;i)We can choose more advanced models like "opus"<br>
    &nbsp;&nbsp;ii)Select options such as "Research"<br>
   &nbsp;&nbsp;iii)Select options such as "Extended thinking"<br>

**Context Window :**<br>
      &nbsp;&nbsp;i)Context Window has a limited size ,so only quality contents can be uploaded to project<br>
     &nbsp;&nbsp;ii)Repetitive Content needed to be avoided from being stored <br>
    &nbsp;&nbsp;iii)Content needed to be stored <br>
    &nbsp;&nbsp;iv)Maintaining Large context window is a challenge <br>
           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Google Drive - Only through RAG search which searches only by keywords<br>
           &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Embedding data in chromaDB - Need to try<br>

Claude Desktop | Claude Code | Claude Web UI
--|---|--
Has Claude Connectors to "control chrome" Websites using and local directories<br> | Write only code in local files<br> | N/A
To open multiple Claude Desktop instance "open -n -a "Claude" --args --new-instance"|||

**Claude Desktop:**<br>
&nbsp;&nbsp;i)Claude Code is installed in Desktop (local machine) which has more context and able to fix the issues in Agentic mode.<br>
&nbsp;&nbsp;ii)Claude Desktop has 'Control Chrome' connectors is able to make<br> 
&nbsp;&nbsp;&nbsp;**Step 1:** https://www.upgrowth.in/claude-chrome-integration/<br>
&nbsp;&nbsp;&nbsp;**Step 2:** View > Developer > Allow JavaScript events<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Ref:https://www.reddit.com/r/ClaudeAI/comments/1m2cn1p/browser_automation_connector_issues_claude_cant/)<br>
&nbsp;&nbsp;This is able to read data from website(authenticated sites, as our chrome had login sessions of those authenticated sites)<br>

** Phase 2 : **<br>
&nbsp;&nbsp;i)Will use MCP server to connect to Local DB and query using Claude. Table Design yet to be finalized.<br>


# Existing Problems : 
  ii)Loading that url and scrapping that article context not able to do it in parallel<br>


# Chroma DB : 
 i) Its a Vector DB which can be interacted with Claude via MCP. Advantage of using Vector DB is it uses semantic search(it searches Same word with similar meaning)<br>
ii)Loading data and retrieval from this DB is usual<br>
iii)Tagging required for our articles requires a lot of work to use Transformers<br>
iv)Chroma DB ui is http://localhost:8000/docs/#/default/get_collection (Its swagger)<br>
v)To start Chroma DB -> chroma run --path ./chroma_data<br>



