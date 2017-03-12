Activity:
```@Override
    protected void onResume() {
        super.onResume();
        HandlerManager.shared().resume();
    }

    @Override
    protected void onPause() {
        HandlerManager.shared().pause();
        super.onPause();
    }
```

run delay:
```
HandlerWatcher watcher = HandlerManager.shared().makeHandler(new HandlerTask() {
            @Override
            public void complete() {
                System.out.println("run after 5 secs");
            }
        }, 5);
```

destroy:
```
watcher.destroy();
```