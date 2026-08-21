# Unnecessary larp
I was asked to write this on the behalf of a friend, but I'd figure to make it public so they can freely share. The point of this documentation is to be beginner friendly to those that are intimidated by programming jargon. Do not "well actually its called" me, because this guide is not for you. 

This guide was made with JetBrains Rider **2025.3.3** and may not be completely identical to your ui at the time of YOU reading this. If you are having problems, do NOT contact me and consult a fellow contributor or maintainer to aid in troubleshooting. This guide also assumes you know the very basics on creating a PR for this server. 

Also, don't ask me "how hard is it to cherrypick x" because it all varies. I've had issues with cherrypicks that made very small changes, or very large ones being very clean. I've had some where there was simply TOO MUCH packed into one PR, or that one had their content split amongst 5 other PRs. It just depends. 

A big barrier when it comes to cherrypicking is dealing with merge conflicts. As much as I would love to tell you that you can press this magical button to resolve all problems, it can be a difficult process where even I struggle with at times. My advice at the bottom is not a fix all or words you should live by. Its advice and guidance from my peers and passing it onto you. Don't be afraid to reach out to another contributor or maintainer, a lot of them are very happy to help but you need to be **SPECIFIC.** We also likely won't do a merge conflict for you, but we can always provide tips. This is a volunteer project and theres no reason for us to gatekeep skills that give Space Station 14 life. 

Don't LLM your merge fixes either. It only hurts you more. Its fine to ask "hey, what the fuck is a nullable?" but don't just throw your code at it and go, "please fix it."
# Remotes

Remotes are your method of communication of sending and receiving content. In addition to adding remotes for our own fork and target server, we can create remotes for another server's code. 

## Adding a Remote
Make sure you are on your main/master branch, this is just a good habit you should be reinforcing but I have no idea if anything would break if you were to make a remote on a branch.
On the top left of your screen, you'll see a triple horizontal or hamburger menu to the right of the RD logo. When you click on it, it will expand a bunch of text options as shown in the figure below. 

### !!!!!!!!!!!!!!!!!!!image that points to hamburger menu

You want to click on **Git**, and then **Manage Remotes...** to see your UI to view remotes. 

### !!!!!!!!!!!!!!!!!!!image that shows the process on reaching the Git tab

In the new UI, make sure you click on the name of your local repository. In my scenario, it is **Triad_Sector.**
It will not be cefglue, it will not be Lidgren.Network, it will not be Netserializer, it will not be Robust.LoaderApi, it will not be RobustToolbox OR Xamlx. It will be the name of your "home" codebase. Make sure you click on the header, because otherwise it will default under cefglue and make cherrypicking much harder. (I know from experience, my suffering is to aid on reducing your's). Now you can press the big **"+"** at the top of the table. 
From here, it will open another window that will help you setup your remote. 

### !!!!!!!!!!!!!!!!!!!image that shows the process of creating a remote

In the name section, you can name it whatever you want. Make it something you can remember and easily reference for your own sanity. In the URL section, add the github URL of the server you're trying to grab content from. It will just be https:///github.com/**SERVER-NAME**/**SERVER-OWNER**. It will not have /Pull-Requests, /wiki, /WhateverIsAtTheEndOfYourUrl at the end. Make sure fetch remote is enabled before you hit OK. If you forgot to, that is okay.

### !!!!!!!!!!!!!!!!!!!image that shows someone how to get the URL if they somehow don't know how.

### Congrats, you have done part one.

# Finding the commit to Cherrypick

