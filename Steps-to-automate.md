i)Got the list of US Index from fncht<br>
ii)Got the index wise list of Stocks from Nasdaq screener https://www.nasdaq.com/market-activity/stocks/screener<br>
iii)Constructing Url and invoking fncht using Python script<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Income Statement<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Ratio<br>
iv)Identify Company Growth Cycle <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stage 1 : Startup - if Revenue 3 or 4 yr CAGR is none/small,if Operating Profit 3 or 4 yr CAGR is negative or expanding, if Dividends/buyback is not provided<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stage 2 : Hyper Growth - if Revenue 3 or 4 yr CAGR >= 25% ,if Operating Profit 3 or 4 yr CAGR is negative or shrinking, if Dividends/buyback is not provided<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stage 3 : Self Funding - if Revenue 3 or 4 yr CAGR >=25% ,if Operating Profit 3 or 4 yr CAGR is near break-even, if Dividends/buyback is not provided<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stage 4 : Operating Leverage - if Revenue 3 or 4 yr CAGR >= 15% or more, if Operating Profit 3 or 4 yr CAGR is fast growth , if Dividends/buyback is not provided<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stage 5 : Capital Return - if 1% < Revenue 3 or 4 yr CAGR < 10%,if Operating Profit 3 or 4 yr CAGR is slow growth , if Dividends/buyback is provided<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stage 6 : Decline - if  Revenue 3 or 4 yr CAGR is declining,if Operating Profit 3 or 4 yr CAGR is declining , if Dividends/buyback is provided<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If a company matches multiple criterias , give preference to "Operating profit" column and provide me the result , second preference to Revenue and third preference to Dividend/buyback<br>

iv)Add filters such as<br> 
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Revenue 5Y CAGR  -> 15% min <br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Revenue on Invested Capital -> 20% min<br>

v)Add Valuation filters based on multiples<br>


i)Docker Desktop(locally installed) -> Superset Docker image -> Mysql Connector -> mysql(locally installed) 


**Taking Backup from Superset using Export Command:**<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Currently Superset UI download and import is not working because its downloading file as a yaml files in a folder , whereas import expects json files in a zip . so instead we are using the following command <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Step 0 : Login to superset bash and go to cd /tmp<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Step 1:** superset export-dashboards<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Step 2: docker cp /tmp/dashboard_export_20250810T145605.zip /Users/vijay/Downloads/chart_export_20250810T065457 <br>
 
**Importing the Superset file to create new Dashboard :** <br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;superset import-dashboards -p /tmp/dashboard_export_20250810T145605.zip -u admin <br>

# High Level Design :<br>

Hit finchat Url -> Chrome extension scraps and downloads page -> Converts Html to Nosql json -> Converts to MySql -> Populate data in Superset