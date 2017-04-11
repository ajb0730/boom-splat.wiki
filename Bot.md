# Bot

|Property|Type|Description|
|--------|----|-----------|
|id|opaque|unique identifier|
|name|string|human readable (duplicates acceptable? or not?)|
|owner|[[User|User]]||
|public|boolean|flag to say if this Bot is available for anyone to copy|
|copiedFrom|opaque|unique identified of the Bot this one was copied from, or `null` if new|
|wins|unsigned||
|total|unsigned||
|code|string|The bot's code. [[Expressions|Expressions]] that send [[Commands|Commands]] to the server.|