Here is how your workflow works, step by step.

The big idea: you chat with your Telegram bot. You send it a topic, and it writes posts for LinkedIn, Twitter/X and Instagram. You read them and type APPROVE if you like them. The posts are then saved into your Google Sheet with posting dates. The workflow runs one of two paths, depending on what you send.

Step 1: Telegram Trigger (the doorbell). This step waits for you to message @VinuthashreeBot. Every message you send starts the workflow.

Step 2: Is Approval? (the decision). This step reads your message and asks one question: “Is this message just APPROVE?”

No: it’s a new topic, so the workflow takes Path A and writes drafts.
Yes: you’re approving, so it takes Path B and schedules posts.
Path A: you sent a topic, for example “Announce a free webinar on 12 December…”

Generate Drafts (the writer). Your topic goes to an AI called Groq, which is free to use. It writes three posts: a LinkedIn post, a short Twitter/X thread and an Instagram caption with hashtags.
Parse Drafts (the sorter). The AI sends back all three posts in one block of text. This step splits it into three separate pieces: LinkedIn, Twitter and Instagram.
Send Drafts for Review (the messenger). The bot sends you all three posts in Telegram so you can read them.
Save Pending Draft (the notebook). The posts are saved in the Pending_Drafts tab of your sheet, marked Pending, which means “waiting for your OK.”
If the AI fails at step 3, Notify Generation Failed sends you a Telegram message with your topic so you can try again.

Path B: you sent APPROVE

Get Pending Draft (find the posts). It looks in Pending_Drafts for your posts that are still marked Pending.
Build Calendar Rows (pick the dates). It takes the newest pending set and gives each post a date:
LinkedIn: tomorrow
Twitter/X: the day after
Instagram: the day after that
Add to Publishing Calendar (write the plan). It adds those 3 posts with their dates to the Publishing_Calendar tab.
Mark Draft Approved (tick it off). It changes that set from Pending to Approved, so sending APPROVE again won’t add it twice.
Confirm Approval (say done). The bot messages you: “✅ Approved! All 3 posts have been added…”
Some things to know:

It only works while testing. Right now it only answers your messages while Execute workflow is running in the editor. After you publish it, it answers anytime.
It doesn’t post for you. It plans your posts in the sheet. You still post them on LinkedIn, Twitter/X and Instagram yourself.
Approve before your next topic. APPROVE always picks your newest pending posts. You can also reply APPROVE to a specific drafts message in Telegram to approve exactly that set.
