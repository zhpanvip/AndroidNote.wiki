WorkManager的实现原理

### 作用

WorkManager是Android jetpack提供执行后台任务的管理组件。使用WorkManager运行的任务，即使退出杀掉APP，也可以保证任务能够正常执行。
如果应用正在运行时执行任务，WorkManager可以在新线程中执行，如果应用为运行，WorkManager会选择一种合适的方式来执行后台任务。使用哪种方式取决于API和包依赖项。WorkManager可能会使用JobScheduler,Firebase JobDispatcher或者AlarmManager

确保重要的后台任务一定会执行（非及时性的任务，如上传日志、同步数据等）

### 简单使用

1.编写执行任务的Worker
```
public class MainWorker1 extends Worker {

    private final static String TAG = MainWorker1.class.getSimpleName();

    public MainWorker1(@NonNull Context context, @NonNull WorkerParameters workerParams) {
        super(context, workerParams);
    }

    // 后台任务 并且 异步的
    @NonNull
    @Override
    public Result doWork() {
        Log.d(TAG, "MainWorker1 doWork: run started ... ");
        try {
            Thread.sleep(8000); // 睡眠
        } catch (InterruptedException e) {
            e.printStackTrace();
            return Result.failure(); // 本次任务失败
        } finally {
            Log.d(TAG, "MainWorker1 doWork: run end ... ");
        }
        return Result.success(); // 本次任务成功
    }
}

```

2.执行任务

```
OneTimeWorkRequest oneTimeWorkRequest =
        new OneTimeWorkRequest.Builder(MainWorker1.class).build();

WorkManager.getInstance(this).enqueue(oneTimeWorkRequest);
```

3.添加约束条件
```

        // 约束条件，必须满足条件，才能执行后台任务 （在连接网络，插入电源 并且 处于空闲时）
    Constraints constraints = new Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED) // 网络链接中...
            /*.setRequiresCharging(true) // 充电中..
            .setRequiresDeviceIdle(true) // 空闲时.. (例如：你没有玩游戏，你没有看片)*/
            .build();

    OneTimeWorkRequest request = new OneTimeWorkRequest.Builder(MainWorker3.class)
            .setConstraints(constraints) // Request关联 约束条件
            .build();

    // 加入队列
    WorkManager.getInstance(this).enqueue(request);
```
4.执行周期任务
OneTimeWorkRequest的任务只能执行一次，如果是周期性的任务可以使用 PeriodicWorkRequest。

```
    //  制定一个每隔1小时执行一次的Request 
    PeriodicWorkRequest periodicWorkRequest
            = new PeriodicWorkRequest.Builder(MainWorker3.class, 1, TimeUnit.HOURS).build();

    // 监听状态
    WorkManager.getInstance(this).getWorkInfoByIdLiveData(periodicWorkRequest.getId())
            .observe(this, new Observer<WorkInfo>() {
                @Override
                public void onChanged(WorkInfo workInfo) {
                    Log.d(MainWorker2.TAG, "状态：" + workInfo.getState().name()); // 这里只会是状态只会是ENQUEUE，因为是周期任务。
                    if (workInfo.getState().isFinished()) {
                        Log.d(MainWorker2.TAG, "状态：isFinished=true 后台任务已经完成了...");
                    }
                }
            });

    WorkManager.getInstance(this).enqueue(periodicWorkRequest);
```


### 实现原理


