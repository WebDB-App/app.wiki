WebDB store almost all data in user browser, so it combine the flexibility of destructing/update the backend without loosing data and ease the multi-client architecture when publicly exposed

As exception, there is : 
- database versions
- recent dumps
- logs

A cron job clean these folder if they are too big :
- recent dumps -> 1G
- logs -> 100M