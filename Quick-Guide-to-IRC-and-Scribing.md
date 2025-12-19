This group uses IRC to take meeting minutes. Minutes do not need to be an exact transcript of the call, but detailed notes that we can refer back to or helpful for people unable to attend the meeting in person. 

## Using IRC

W3C has its own IRC server, which can be accessed here: https://webirc.w3.org, this server includes an IRC client known as the Lounge, which works well for most users. There are alternatives to the Lounge, including [IRCCloud](https://www.irccloud.com), [Textual 7 (MacOS only)](https://www.codeux.com/textual/), [HexChat](https://hexchat.github.io/), and [KiwiIRC](https://kiwiirc.com/). 

When using IRC, you will need a nickname, try to use the same one so people recognize you (but it does not necessarily need to be your name). 

W3C IRC uses a few tools for minuting, specifically Zakim and RRSAgent, these tools handle everything related to minute taking and managing the meeting, and can be helpful for lots of things. They have a fixed set of commands you can use to interact with them. 

The basics: 
- `present+`: when joining a meeting, type this to add your name to the attendees list
- `q+`: to join the speaking queue
- `q+ to [something]`: to join the queue and leave a reminder for yourself what you wanted to say 
- `qq+`: to jump to the top of the queue, use this sparingly
- `q-`: to remove yourself from the queue 
- `/me [something]`: to make a comment in IRC that will not get included in the minutes 

## Scribing 
Scribing is an essential role in all W3C groups, and while it may seem intimidating, it is important. Scribes take the minutes, but it is not a solo endeavour, there are lots of people who can help you! Don't worry about spelling errors, we can always fix them. 

Scribing comes with its own set of commands and conventions, follow these and tools like Zakim and RRSAgent will do the rest. 
- `scribe+`: to add yourself as a scribe for the meeting, to add someone else follow it with their nickname (i.e. `scribe+ wendyreid`)
- `[nickname]:`: start every new speaker with their IRC nickname followed by a colon, in some clients, just typing the first few letters then pressing TAB will auto-complete, with or without colons. 
- `... [something]`: if someone is speaking and you start a new line, instead of typing their nickname again, you can use an ellipsis to indicate the same speaker is talking 
- `Topic: [something]`: to set a new topic, this populates as a heading in the meeting and helps with navigation 
- `Subtopic: [something]`: to set a subtopic for even better navigation 

In practice, this looks like: 
```
wendyreid: I was taking a photo of my cats the other day,
... when I saw that Phoebe had a whole chunk of kibble stuck to the side of her face
... how did that happen!
```

When scribing, sometimes you might miss something someone said or get lost in cross-talk. You have the power to interrupt any time to ask for clarification, but sometimes, it might also be easier to just put a placeholder in and ask someone to correct. Everyone does it differently, but common ways to do it might be `???` or `[missed]` or something that clearly looks out of place. If you miss multiple things, it is helpful to have different placeholders so they can be corrected later. 

To do corrections, there is a method to make them directly in IRC, which anyone can use to help the scribe: 
```
wendyreid: I was walking down [???] street the other day when I saw a cool sign
s/[???]/King/
```

The syntax is: `s/[text to replace]/[replacement text]`. Make sure you're precise, so it replaces the right thing. It should only replace the last instance of something that matches. 

## Starting Meetings and Saving Minutes 
As mentioned, Zakim and RRSAgent are essential tools for minuting in IRC space. They have commands to operate, and when you use them, they do most of the work for you. This should usually be handled by the chair or whoever is running the meeting, but in the event someone needs to take over, this is good stuff to know. 

Here's the most useful ones: 
- `/invite zakim`: to add Zakim to a meeting in IRC
- `zakim, start meeting`: Zakim will start the meeting, invite RRSAgent, and get things going 
- `meeting: [meeting name]`: to save a meeting name to the minutes 
- `chair:`: to save the chair(s) names
- `regrets:`: where you can list anyone who mentioned they were unable to attend (this is optional)
- `q?`: to see who is on the queue
- `rrsagent, please make minutes`: RRSAgent will only generate the minutes file if you ask it to
- `rrsagent, make logs public`: RRSAgent can sometimes set restrictive permissions by default, for minutes that should be public, use this
- `rrsagent, bye`: to dismiss RRSAgent

Zakim/RRSAgent can help with tracking actions and decisions as well: 
- `ACTION: [nickname] to [do something]`: will record an action in the minutes and assign it to the person named 
- `PROPOSED:`: if the group is doing a poll or making a decision, first you post it as a proposal 
- `+1/0/-1`: in response to a proposal, people can vote +1 (agree), 0 (neutral/no opinion), or -1 (object)
- `RESOLVED:`: if everyone is in agreement, something is resolved, and recorded as a resolution in the minutes for helpful reference later 
- `POLL:`: similar to PROPOSED but you may have multiple options, people may instead respond with an associated letter or number for the responses 

There are some easter eggs/useful if silly things in Zakim as well: 
- `zakim, pick a victim`: if no one is volunteering for something, Zakim can help!
- `zakim, what color is your bike shed?`: Zakim will offer a colour
