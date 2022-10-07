When I get really into something, I get **really** into something. (Usually that something is coding.) If left to my own devices, I will not feel the need to move or eat or sleep or drink or socialize for 12+ hours at a time because I'm so focused on my work. It's like a time warp where I sit down at my computer and then suddenly I get up and the whole day has gone by without me realizing. This can get unhealthy and the time warp is a little jarring, so I've included some tiny things in my config to combat this.

### System maintenance reminders
I set up cron jobs to run every so often that remind me to drink water, eat, and check my posture.

### Timewarrior reminders
`if minute == 0 or minute == 30 and hours worked > 3 then`
`    send reminder to take a break`
`end`