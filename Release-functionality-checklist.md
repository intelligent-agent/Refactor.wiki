To check if an image is ready for (pre) release, it is recommended to follow these steps:

1. from the extracted .img.xz file, flash another SD card, and see if the flasher works as expected (cylon lights + poweroff at the end)
2. from the newly flashed image, check that:
   1. octoprint starts
   2. redeem starts (or fails because of a missing SPI file if no replicape connected)
   3. toggle starts
   4. release version in /etc/kamikaze-version is the one generated for that image, and timestamp matches
3. Check file permissions (try to upload redeem local.cfg, stl files, toggle local.cfg)
4. Check that update notifications work and installation of update happens (for octoprint & plugins)
5. Upload image for another dev to test with another BBB or BBB-W (for 2.1.1+) that the above 4 steps function
6. If all feedback is positive, publish as release or pre-release.