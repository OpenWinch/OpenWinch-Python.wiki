# RaspberryPI

_tested on RaspberryPI 1B. based on Rasbian Lite_

## Install

### Enable PWM

```
sudo systemctl disable alsa-state.service
echo "dtoverlay=pwm" >> /boot/config.txt
ls /sys/class/pwm
ls /sys/class/pwm/pwmchip0
cat /sys/class/pwm/pwmchip0/npwm
```

### Enable I2C (for LCD)