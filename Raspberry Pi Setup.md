## Server Setup
### Adding a cronjob to schedule a script to run at predetermined intervals

```bash
*/1 * * * * sudo python /home/pi/Desktop/RPiSec_Cam/auto_pthatctrl.py >> /home/pi/Desktop/RPiSec_Cam/pthatcron.log 2>&1
```
