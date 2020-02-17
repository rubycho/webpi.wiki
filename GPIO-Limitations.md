## Available pins

You can check controllable GPIO pins (BCM) in [here](https://github.com/rubycho/webpi/blob/master/api/utils/gpio.py):
```python3
    GENERAL_PINS = [5, 6, 16, 17, 22, 23, 24, 25, 26, 27]
    HW_PWM_PINS = [12, 13, 18, 19]
```

If you make an request with other pins, webpi will respond with 400 error.
