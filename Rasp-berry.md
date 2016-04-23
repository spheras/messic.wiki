# How to Install messic on a Raspberry pi  (WORKING ON IT - NOT FINISHED)

OK, if you are here it means that you want to install messic into a raspberry pi. We recomend install messic only on a raspberry pi 2 or higher.  (it works also on a basic raspberry pi b+, but a bit slow).
The steps to install messic into your raspberry are very easy, but must be explained:

## Download messic from you raspberry pi.
First, go into Downloads folder (for instance, or any other folder where you have permissions)<br>
`$ cd /home/pi/Downloads`<br>
And then download messic (this is the url for the .gz linux version -current version 1.1.0- check if this is the last messic version and get the last url)<br>
`$ wget https://github.com/spheras/messic/releases/download/v1.1.0/messic-1.1.0.app-linux.tar.gz`<br>

## Uncompress the downloaded .gz file
`$ tar -zxvf messic-1.1.0.app-linux.tar.gz messic-1.1.0.app/`<br>

## Check your java client
Last raspbian versions don't need to install java. You can check if the oracle JVM is installed typing the following:<br>
`$ java -version`<br>
If it is installed you will see something similar to:<br>
`java version "1.7.0_60"`<br>
`Java(TM) SE Runtime Environment (build 1.7.0_60-b19)`<br>
`Java HotSpot(TM) Client VM (build 24.60-b09, mixed mode)`<br>
If not, then you'll need to install it manually:<br>
`$ sudo apt-get install oracle-java7-jdk`<br>

## Create messic for raspberry launcher
(pending)
## Modify your configuration
(pending)
## Start messic
(pending)
## Start Messic after boot
(pending)
