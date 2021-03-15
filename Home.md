###  Simple test
Added the following test implementations to build.gradle:
```
    testImplementation 'androidx.test:core:1.3.0'
    testImplementation 'androidx.test.ext:junit:1.1.2'
    testImplementation 'org.robolectric:robolectric:4.5.1'
```
and set `testOptions.unitTests.includeAndroidResources = true`.
```
@RunWith(AndroidJUnit4.class)
public class CopiesAdapterTest {
    @Test public void dummy(){}
}
```
results in 
```
java.lang.IllegalStateException: WorkManager is not initialized properly.  You have explicitly disabled WorkManagerInitializer in your manifest, have not manually called WorkManager#initialize at this point, and your Application does not implement Configuration.Provider.

	at androidx.work.impl.WorkManagerImpl.getInstance(WorkManagerImpl.java:156)
	at androidx.work.WorkManager.getInstance(WorkManager.java:184)
	at de.geeksfactory.opacclient.reminder.SyncAccountJob.scheduleJob(SyncAccountJob.java:73)
	at de.geeksfactory.opacclient.OpacClient.onCreate(OpacClient.java:404)
```
Note that when I comment out `SyncAccountJob.scheduleJob(this);` everything works fine except for the following error which doesn't, however, affect the tests:
```
java.io.IOException: socket not created
	at android.net.LocalSocketImpl.bind(LocalSocketImpl.java:309)
	at android.net.LocalServerSocket.__constructor__(LocalServerSocket.java:49)
	at android.net.LocalServerSocket.<init>(LocalServerSocket.java)
	at com.facebook.stetho.server.LocalSocketServer.bindToSocket(LocalSocketServer.java:142)
	at com.facebook.stetho.server.LocalSocketServer.listenOnAddress(LocalSocketServer.java:78)
	at com.facebook.stetho.server.LocalSocketServer.run(LocalSocketServer.java:74)
	at com.facebook.stetho.server.ServerManager$1.run(ServerManager.java:40)
```
So let's ignore that error for the time being.

###  Intitialize test work manager

    testImplementation 'androidx.work:work-testing:2.5.0'