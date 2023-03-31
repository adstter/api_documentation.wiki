During synchronization, heartbeat, and other recurring operations, it is common to encounter memory leaks or implement functionality in an error-prone manner. The following best practices have been compiled from lessons learned during the development of the Adstter digital signage player to help avoid these issues.


# ScheduledExecutorService

Use the [ScheduledExecutorService](https://developer.android.com/reference/java/util/concurrent/ScheduledExecutorService) this standard service ensures that the recurring tasks such as heart beat and synchronization are being executed using properly the device memory and CPU.

## Example usage:

```
public void prepareStatsSenderTimer(){
    statsSenderSchedule = Executors.newSingleThreadScheduledExecutor();
    statsSenderSchedule.scheduleAtFixedRate(new Runnable() {
        @Override
        public void run() {
           Intent intent = new Intent(EnhancedPlayer.this, StatsSenderService.class);
            startService(intent);
        }
    }, 15, 60 * 60, TimeUnit.SECONDS);
}
```

It is recommended to start the timers on the `onStart()` method:

```
    @Override
    protected void onStart() {
        super.onStart();
        prepareStatsSenderTimer();
        prepareScreenshotSenderTimer();
    }
```

Ensure that if the activity gets stopped the scheduled services are shutdown as well, on the `onStop()` method:

```
    @Override
    protected void onStop() {
        super.onStop();
        if(statsSenderSchedule != null) {
            statsSenderSchedule.shutdownNow();
            statsSenderSchedule = null;
        }
        if(screenshotsSenderSchedule != null) {
            screenshotsSenderSchedule.shutdownNow();
            screenshotsSenderSchedule = null;
        }
    }
```

# Health checkers

The digital signage players are prone to spend days without maintenance, it is important to implement health checks that check certain functionality are up and running such as the VideoView component. 

An Scheduled task can be used to periodically validate the VideoView is reproducing content:

```
public void prepareVideoViewHealthCheck(){
    videoViewHealthCheckerSchedule = Executors.newSingleThreadScheduledExecutor();
    videoViewHealthCheckerSchedule.scheduleAtFixedRate(new Runnable() {
        @Override
        public void run() {
           if (shouldBePlaying() && !videoView.isPlaying()) {
             counter ++;
           } else {
             counter = 0;
           }
           if (counter > threshold) {
              repairVideoView(); // Perform repair operation, which could be creating a new VideoView, restarting the player. 
           }
        }
    }, 15, 60 * 60, TimeUnit.SECONDS);
}
```

Some players have `watchdog` functionality which is a drive which enable to restart the player if a "kick" hasn't been triggered after certain amount of time. The `watchdog` configuration can vary from provider to provider and there is no standard API in Android SDK. Therefore it must be reviewed with the provider of the hardware to review if this functionality exists. 

Example of watchdog implementation with Rk3288 Card:

```
    @Override
    public void startWatchdog() {
        Intent intent = new Intent("android.intent.action.watchdog");
        intent.putExtra("val",1);
        application.sendBroadcast(intent);
    }

    @Override
    public void kickWatchdog() {
        Intent intent = new Intent("android.intent.action.watchdog");
        intent.putExtra("val",2);
        application.sendBroadcast(intent);
    }

   @Override
    public void stopWatchdog() {
        Intent intent = new Intent("android.intent.action.watchdog");
        intent.putExtra("val",0);
        application.sendBroadcast(intent);
    }
```

The method kickWatchdog should be called periodically, if it is not called. The device will automatically restart. 


 