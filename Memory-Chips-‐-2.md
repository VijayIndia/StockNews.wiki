**Users of Memory :**<br>
&nbsp;&nbsp;&nbsp;i)LLM<br> 
&nbsp;&nbsp;&nbsp;ii)Physical Humanoid Robots<br>

**LLM:**
  
 |Usage|Advantage/Disadvantage|
 |--|--|
 |1)To Load Entire Model|Model size(Parameters) is not increasing much|
 |2)To load KV Cache|LLM batches the request and passes it to HBM , where KV Cache is processed sequentially|


**How Transition happens from HBM to 3DRAM or HBF:**

