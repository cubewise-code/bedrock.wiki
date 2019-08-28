## Description
   
 This Bedrock TM1 TI will put a process in a wait state for time specified in seconds.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pWaitSec`|Numeric|`0`|Required: Wait time in seconds|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |[`}bedrock.server.wait`](}bedrock.server.wait)|Y|N|
  