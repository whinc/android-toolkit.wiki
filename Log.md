### How to use

Normal use:
```java
Log.i(TAG, "default output format");

// logcat output 
... I/MainActivity: com.whinc.util.test.MainActivity.testLog(MainActivity.java:91):default output format

Log.i(TAG, "default output format", new Throwable());

// logcat output
... I/MainActivity﹕ com.whinc.util.test.MainActivity.testLog(MainActivity.java:92):default output format
    java.lang.Throwable
            at com.whinc.util.test.MainActivity.testLog(MainActivity.java:92)
            at com.whinc.util.test.MainActivity.onOptionsItemSelected(MainActivity.java:49)
            at android.app.Activity.onMenuItemSelected(Activity.java:2609)
            ......
```

Don't need line information? just disable it like below(In this situation it hehaves same as android.util.Log):
```java
Log.enablePrintLineInfo(false);
Log.i(TAG, "disable print line info");

// logcat outpu
...I/MainActivity: disable print line info
```

Only print log level above "Info" ? Yes, you can
```java
Log.enablePrintLineInfo(false);
Log.level(Log.LEVEL_I);
Log.v(TAG, "verbose");
Log.d(TAG, "debug");
Log.i(TAG, "info");
Log.w(TAG, "warn");
Log.e(TAG, "error");

// logcat outpu
...I/MainActivity: info
...W/MainActivity: warn
...E/MainActivity: error
```

Don't need log? just disable all output like below:
```java
Log.enable(false);
Log.v(TAG, "disable log");

// logcat output none
```

Don't like default log format? Ok, you can define custom formatter like below:
```java
Log.Formatter formatter = new Log.Formatter() {

    @Override
    public String format(String msg, StackTraceElement e) {
        StringBuilder builder = new StringBuilder();
        String threadInfo = String.format("- Thread:%s\n", Thread.currentThread().getName());
        String lineInfo = String.format("- %s.%s (%s:%d)\n", 
                    e.getClassName(), e.getMethodName(), e.getFileName(), e.getLineNumber());
        String msgInfo = String.format("- %s \n", msg);
        builder.append("---------------------------------\n")
                .append(threadInfo)
                .append("---------------------------------\n")
                .append(lineInfo)
                .append("---------------------------------\n")
                .append(msgInfo)
                .append("---------------------------------\n");
        return builder.toString();
    }
};
Log.setFormatter(formatter);
Log.i(TAG, "custom formatter");

// logcat output
...I/MainActivity: ---------------------------------
...I/MainActivity: - Thread:main
...I/MainActivity: ---------------------------------
...I/MainActivity: - com.whinc.util.test.MainActivity.testLog (MainActivity.java:125)
...I/MainActivity: ---------------------------------
...I/MainActivity: - custom formatter 
...I/MainActivity: ---------------------------------
```

Other use:

```
// print specified depth call stack info 
Log.printCallStack(2);

// logcat output
... V/﹕ com.whinc.util.test.MainActivity.testLog(MainActivity.java:130)
    com.whinc.util.test.MainActivity.onOptionsItemSelected(MainActivity.java:49)
```

reference to

[https://github.com/orhanobut/logger](https://github.com/orhanobut/logger)