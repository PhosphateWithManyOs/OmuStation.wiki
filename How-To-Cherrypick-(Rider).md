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

<img width="595" height="310" alt="image" src="https://github.com/user-attachments/assets/8f5d93a6-c78c-49f0-9fa6-e95490aaa3f5" />

You want to click on **Git**, and then **Manage Remotes...** to see your UI to view remotes. 
<img width="877" height="660" alt="image" src="https://github.com/user-attachments/assets/5f127f15-2021-4aca-aad7-a83b59057878" />

In the new UI, make sure you click on the name of your local repository. In my scenario, it is **OmuStation.**
It will not be cefglue, it will not be Lidgren.Network, it will not be Netserializer, it will not be Robust.LoaderApi, it will not be RobustToolbox OR Xamlx. It will be the name of your "home" codebase. Make sure you click on the header, because otherwise it will default under cefglue and make cherrypicking much harder. (I know from experience, my suffering is to aid on reducing your's). Now you can press the big **"+"** at the top of the table. 
From here, it will open another window that will help you setup your remote. 
<img width="1041" height="358" alt="image" src="https://github.com/user-attachments/assets/16fae363-4970-4ad8-9643-7bd78270fb81" />

In the name section, you can name it whatever you want. Make it something you can remember and easily reference for your own sanity. In the URL section, add the github URL of the server you're trying to grab content from. It will just be https:///github.com/**SERVER-NAME**/**SERVER-OWNER**. It will not have /Pull-Requests, /wiki, /WhateverIsAtTheEndOfYourUrl at the end. Make sure fetch remote is enabled before you hit OK. If you forgot to, that is okay.

<img width="998" height="263" alt="image" src="https://github.com/user-attachments/assets/5e46fab1-782a-4351-9957-52c6a1662c48" />

# Finding the commit to Cherrypick
Before you start, **remember to create a new branch before making changes.**

On the left bar, click on the Git button (separate from the top bar one) and it will open a log and list of changes. By default, it should show your your current history and commits. 
<img width="1374" height="461" alt="image" src="https://github.com/user-attachments/assets/1bb024e2-a1a3-4642-955e-58b4bd69dc60" />

At the top of the timeline, there is a button that says "branch:" with whatever is selected by default. Pressing the button will open a menu and show all remotes added. 
<img width="793" height="374" alt="image" src="https://github.com/user-attachments/assets/59ecfea2-0dda-44c2-82f8-2622bedc75fd" />

These will follow the same naming conventions that you added in your remotes menu. Clicking on the remote name will open a secondary menu that will show each individual branch within the repository. Ideally to cherrypick, you want to find the version that is the most up to date or the "main" branch. Some servers name the main branch differently, sometimes they are named _master_ or _main_. In my situation, the master or main branch is simply just the server name. You can find the name of the main branch by going to the github page and seeing what it says within the branch button under the server's name.
<img width="1139" height="451" alt="image" src="https://github.com/user-attachments/assets/86c733ee-e1cf-41b1-add1-967a7e35f416" />
<img width="916" height="683" alt="image" src="https://github.com/user-attachments/assets/858d09c1-b39f-49fb-9430-602983226ddd" />

Clicking on the main branch will update your timeline and show commits and updates within that server's main branch. If the current timeline isn't currently up to date or not showing anything, you may need to **fetch** the content. 

<img width="1517" height="406" alt="image" src="https://github.com/user-attachments/assets/a48731c3-7d5e-426b-b01a-8f4a44b6673b" />

Once you are on the server's timeline, you can see that each PR merged from the server has the original PR's name and number and combines the commit into one searchable tag. For this demonstration, PR #1571, NS and GSL Mindshields are going to be cherrypicked. 
<img width="981" height="235" alt="image" src="https://github.com/user-attachments/assets/2acc1daf-d43e-44af-8ef1-ed7d9f4281c4" />

The PR must be already merged in order to cherrypick and will not show up otherwise.
In the search field, you can put the PR number into the search field to the left of the branch menu and it will eventually appear. 

<img width="1725" height="394" alt="image" src="https://github.com/user-attachments/assets/c321a4f9-60de-4704-9135-26ccc5928332" />

Ensure it is the right PR but examining the PR contents on the right menu that appears upon clicking on the dot on the timeline. The menu on the left will show all the files added or modified in the change along with the PR's title. It will also show any possible conflicting files if present. 

Ensure you are on a new branch away from master. Once you are, you can press the cherrypick button above the timeline with the PR selected, or right click the selected PR to click the cherrypick option from there.

<img width="1687" height="348" alt="image" src="https://github.com/user-attachments/assets/329390aa-0bf6-42c3-b46f-e75f711e5a94" />

2nd way

<img width="1049" height="694" alt="image" src="https://github.com/user-attachments/assets/96723762-52df-4150-a1fe-54149845deaa" />

If both options yield an error and does not cherrypick the files, you may need to manually cherrypick each commit from the file changed menu.

<img width="513" height="346" alt="image" src="https://github.com/user-attachments/assets/2ea00de9-1784-4539-ad87-ace9a08e9f66" />

You will need to cherrypick for each individual "change group" top to bottom. 




