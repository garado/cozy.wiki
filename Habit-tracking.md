I use [Pixela](https://pixe.la/) to manage my habits. It's a habit-tracking system that works entirely through API calls, which means it's incredibly easy to integrate into anything. I've integrated it into my dashboard.

As you can see I haven't done so great this past week lol.
![](https://user-images.githubusercontent.com/50887322/194670453-1f0f9cec-3e8e-40db-ae2e-a3ec2c830bdb.png)

I can navigate through the habit list with the keyboard. Clicking or pressing enter on a day toggles the completion status for that habit for that day. It tries to make an API call to the habit accordingly and sends a notification for if the call was successful or not.

As a bonus, there's an iOS app for Pixela so I can update my habits anywhere. A cronjob on my laptop fetches and caches habit data from Pixela a few times every day to keep my dashboard synced.