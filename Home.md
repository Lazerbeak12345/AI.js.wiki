#Welcome to the AIR-bot wiki!
##Setup (help wanted for documentation)
For websites you can use this:
```
<script src="path/to/AI.js"></script>
```

For node you can use this(review needed):
```
const Ai = require("path/to/AI.js");
```

> Sometime in the future there may be a way to hybrid AIR bot and Hubot.
This will require another repo.

##Making a new bot
You can make a new bot(with no knowledge or training) with code like this:
```
var myAI= new AI("Your robots name here");
```
###Configuring your bot
####Allowed input types
By default your bot can take strings for a chat-bot setting, but let's say that you want it to take an object describing something.
Code like this will work:
```
var myAI= new AI("Your robots name here",{
    inputTypes:{
        "object":function(input) {
            return JSON.stringify(input);//It must return a string
        },
    }
});
var response myAI.respondTo({foo:"bar"});
```
As you may have noticed, it automatically detects what type it is.
But, this uses the `typeof` operator, and can be risky, so you can do this instead:
```
var myAI= new AI("Your robots name here",{
    inputTypes:{
        "my custom type":function(input) {
            return JSON.stringify(input);//It must return a string
        },
    }
});
var response myAI.respondTo({foo:"bar"},"my custom type");
```
####Default responses
Let's say you want to set default responses for your bot.
Here is an example of how that may work:
```
var myAI= new AI("Your robots name here",{
    defaultResponces:{
        "Who programmed you?":"That awesome dude who goes by Lazerbeak12345 on GitHub"
    }
});
```
###Interacting with your bot
To chat with your bot you can simply run something like this:
```
var myAI= new AI("Your robots name here"",{
    defaultResponces:{
        "Who programmed you?":"That awesome dude who goes by Lazerbeak12345 on GitHub."
    }
});
var response=myAI.respondTo("Who programmed you?");
console.log(response);
```
In the console you should see `"That awesome dude who goes by Lazerbeak12345 on GitHub."`
####Punishments and rewards
At any point in time, if a response from your bot deserves a reward, you can use this(assuming that your AI is in the myAI object):
```
myAI.reward();
```
> When used appropriately, the AI will associate input with punishments and rewards.

You can also use `myAI.punish();` to punish the robot.