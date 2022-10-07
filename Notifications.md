When I get really into something, I get **really** into something. (Usually that something is coding.) If left to my own devices, I will not feel the need to move or eat or sleep or drink or socialize for 12+ hours at a time without realizing. It's like a time warp where I sit down at my computer at 9am and then 30 minutes later it's suddenly 9pm. This can get unhealthy and the time warp is a little jarring, so I've included some tiny things in my config to combat this.

### System maintenance reminders
I set up cron jobs to trigger notifications every so often that remind me to drink water, eat, and check my posture. If it's past 12am, every half hour it suggests that I go to sleep.

### Timewarrior reminders
A healthy work session for me is around 3-4 hours. Past that I should take a break. If my system detects that 3 hours have gone by in a Timewarrior session, it tells me how long I've been working and suggests that I take a break. It also re-notifies me every half hour after that.

### Habit reminders
As a bonus I also added notifications to encourage me to complete some of my habits like journaling and updating my [ledger](Ledger). These fire every so often with a cron job. If it detects that the habit has not been completed yet, it triggers a little pop up that gives me the option to quick-open my journal/ledger files or ignore the notification. If I ignore it, it gets mad at me.

https://user-images.githubusercontent.com/50887322/194676245-47bfa26d-4f76-4917-9ad3-a1710b4630b8.mp4

This is why I think Linux is so cool - I can do anything with it, and I've turned it into a tool to make my life better.