### Adding a cronjob to schedule a script to run at predetermined intervals

```bash
*/1 * * * * sudo python /home/pi/Desktop/RPiSec_Cam/auto_pthatctrl.py >> /home/pi/Desktop/RPiSec_Cam/pthatcron.log 2>&1
```
Run the following commands on your Raspberry Pi's terminal:
```bash
sudo apt-get install python3-pantilthat
```
```bash
sudo apt-get install python-smbus opencv-python opencv-data
```
```bash
sudo raspi-config nonint do_camera 0
```
