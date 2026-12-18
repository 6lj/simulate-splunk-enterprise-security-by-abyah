# simulate splunk enterprise security by abyah

This is my SOC training desk. I changed it so it feels like Security Control. It is closed source.

Open it here: https://soc.4ctf.com/

## What the shift feels like

You get a queue, a timer, a search page, and a mailbox. The mailbox is mostly normal company mail, and somewhere in it there is one change ticket that actually matters.

You open the alert, get it out of New before the SLA dies, check the host and the user and the MITRE technique, search the events, and see if the company already approved it. Then you pick true positive or false positive. If it is real you email the SOC manager, wait for the company, write what you found, and close it or mark it reported.

The page will not tell you the answer. If the alert is a false positive I added one extra detail, plus a failed login on the same host from another user. The real host, user, and source stay the same. You find the proof in the change mail.

## Clients

There are 20 companies: Evermont, Goldcrest, Westbrook, Oakridge, Fairhaven, Silverton, Brookfield, Ashford, Rosewood, Kingswell, Whitestone, Greenfield, Northvale, Bellmont, Crestwood, Redstone, Glenwood, Highbury, Woodhaven, and Brighton. The company name is in the alert title, and each one has its own security mailbox. When you escalate, the Cc is locked to that company.

The shared mailbox has 360 messages. A lot of it is junk work mail: invoices, meetings, visitors, rotas, parking, training, deliveries. A change approval only shows up when the activity was already allowed. If the host, account, or source is actually bad, it will not be in that mail.

## Your desk

Each browser has its own desk. Your alerts, comments, sent mail, replies, and closed cases stay on your browser. Someone else who opens the site gets a different queue.

Your name starts as beta-abyah plus four digits, like beta-abyah-8267. You can change the name in Settings. That name shows in the header, in Owned by me, and on mail you send. The four digits stay.

The old company mail is the same for everybody. The mail you send, and the replies on your alerts, are only yours.

After 4 hours the desk starts over. You get new alerts and your attempts go back to zero. The shared mailbox stays. Restarting your desk does not restart anyone else's. You can also restart your own desk right away, and the 4 hours start again.

## The queue

A new alert shows up about once a minute, until you have 20. The page refreshes every few seconds, so you see it soon after it lands.

The title looks like this:

`UC-107 Goldcrest: Large file copy on the backup server`

There are 320 use cases. Your desk picks 20 of them at random. At most 2 are High, and those are at the end. 4 of the 20 are actually malicious. The other 16 were already approved by the company. The screen does not label which is which.

The checkbox is gray and sits on the left of the alert name, and on the left of Alert Name. Edit stays hidden until you select something, then you can set the owner, the status, or both. Disposition starts as Undetermined until you set True Positive or False Positive. Owner can be Unassigned, you, or Sam Smith. Search, the status chips, and the time range filter the table, and Clear all wipes those filters. Security content is the use-case library and the threat intel for your desk. If you edit something there, it only changes your alerts.

![Analyst queue](images/queue.png)

## Opening an alert

Click the name. A panel opens on the side and the queue stays where it is.

You will see host, source, destination, MITRE ATT&CK, then user.

You can't change the urgency. You can change owner, status, and disposition. If it is still New, move it to In Progress before the response timer ends. Drill-down search does that for you if it is still New.

![Alert side panel](images/alert.png)

## SLA

There are two timers. Response is how long you have to leave New. Resolution is how long you have to close it, counted from when the alert showed up. The last part of a timer turns amber, and when it is gone it goes red. Closed and reported items say Met.

Critical has to leave New in 3 minutes and close in 15. High is 10 minutes and 45. Medium is 30 minutes and 3 hours. Low is 2 hours and 8 hours.

If the response timer ends and the alert is still New, you can't move it to In Progress and you can't close it. You also can't change the urgency. Status goes New, then In Progress, then Closed or Reported.

![SLA clocks](images/sla.png)

## Search

Drill-down search opens Search in a new tab and runs a query for that company and host. If you click Search in the bar, you get an empty page until you search yourself.

The events and the field list scroll. The search bar, timeline, and job bar stay put. Open a row if you want the raw event and the fields. Enter runs the search again.

On a false positive the story is a bit messy on purpose. There is one extra detail, and a failed sign-in on the same host by someone else, from another address. The real host, user, and source don't change. A true positive is written clean. It will not say "approved" or "malicious" for you.

![Drill-down search](images/search.png)

## Mail

Open email opens the mailbox in a new tab. The normal company mail is shared.

If the activity was allowed, you can find a change ticket with that host, that account, and that source. It reads like scheduled maintenance that stays approved while the change is open. Bad hosts, accounts, and sources are not in there. The rest is normal office mail, so you have to look.

Your address is your name at alerts@4ctf.com.

You can search, switch Focused and Other, and use the folders. One click opens one message.

![Mailbox](images/mail.png)

## Escalating

Create Short ID gives you one id, like INC-24241. Sending the email does not create it.

Send Email Alert opens the compose window. To stays admin@4ctf.com, the SOC manager. Cc is locked to that alert's company, for example Ashford Security at security@ashford.com. You can't swap the company. It comes from the alert.

Write something that is actually about this incident. Host, user, company, or the Short ID is enough if you have them. You get two email tries on each alert.

![Escalate to the SOC manager](images/escalate.png)

## What comes back

The SOC manager replies in about a minute. If the note is empty, or it is about another incident, it comes back to you and the subject is fail. Anything else passes. That reply goes to the company, and you are on Cc. Right after a pass, the company replies once and says there is no change request for that host and nobody approved it. If you reply again in the thread, that one is graded about a minute later too, and the company does not send a second letter.

Show reply shows up on the alert after a reply exists. It opens the latest one, and the older messages are under it.

![SOC manager and company replies](images/replies.png)

## Comments

This box is where you write what you decided. Two comments per alert. It gets graded when you hit Send. Correct means the disposition and the reason are mostly right. Partially correct still counts. Rough wording is fine, and missing one detail is fine, as long as you are on the right track. Around 40% is enough. Incorrect means it is empty, off topic, or the disposition is the wrong way.

It will not give you the answer. Look at the events and the mail, then say what you think and why.

![Comment and evaluation](images/comment.png)

## Closing

Set the disposition, then set the status to Closed or Reported. You have to have left New before the response time ran out.

For a false positive, your latest comment has to be correct or partially correct. Point at the mail, like an approved change on that host.

For a true positive you send the email, wait until the SOC manager passes it (a fail does not count), wait for the company reply after that pass, comment that the company replied and mention the company, then close.

## If an alert disappears

Two wrong comments, or two emails that both come back as fail, and the alert is gone. A correct comment, a partially correct comment, or a pass from the SOC manager keeps it. On email, it waits until every message you sent has a grade. If one of them passed, it stays.

Three removed alerts lock your desk. After that, clicks take you to a page that says the queue is closed and you used your attempts. You can come back after 4 hours. The page points you at CyberDefenders and at getting certifications. Coming back early does not turn it back on. When the 4 hours end, or you restart this desk, the lock is gone and you get a new queue. The shared mailbox is still there.

## The guide

Guide is in the bar, right before Open email, and it opens in a new tab. It covers the queue, the panel, the timers, search, mail, escalation, replies, comments, closing, and the two attempts. It does not mention the 4 hour restart.

![Analyst guide](images/guide.png)

---

by abyah or endup
