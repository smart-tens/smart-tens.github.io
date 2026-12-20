# Smart TENS: live monitor

Online dashboard for a closed-loop, bio-adaptive TENS bench prototype (SRP Group 08).

The ESP32 prototype measures heart rate (MAX30102), movement (MPU6050) and skin conductance, and automatically lowers
stimulation when signs of discomfort appear. Its readings travel through a phone hotspot to a public MQTT relay
(HiveMQ), and this page shows them live. The page is view-only; the output can only be controlled on the device.

Bench prototype on an electrical dummy load (LED). Not a medical device and not connected to a person.

- Live: https://gokulsooraj53-star.github.io/smart-tens/
- Demo with scripted data: https://gokulsooraj53-star.github.io/smart-tens/?demo
