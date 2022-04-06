## Dev mode (issues that can happen when running your app in dev mode)


* **Slowness** - while running your application in dev mode you might notice it feels slower in certain cases. Things like changing pages in datatables, opening dialogs, and other cases. This is normal, HTTP requests in dev mode are usually slower, but its nothing to worry about, when running in production this does not happen.


* **<p:dataExporter/> exports multiple duplicate files** - sometimes you may notice that when you click on a button/link that uses a p:dataExporter, multiple duplicate files will be exported. This issue does not always happen, it only happens when you make a change to your code that causes Quarkus' live reload feature to trigger. For example if during development your application reloads 5 times (through the Quarkus live reload feature), then whenever you click a button/link with a p:dataExporter, you will get 5 duplicate files, if your application was reloaded 10 times, then you will get 10 duplicate files and so on. It's unclear at this point whether this is a Primefaces bug or Myfaces bug, but since Quarkus' live reload feature only exists in dev mode, this issue doesn't happen in production.

* **JS code executed from the bean the using ```PrimeFaces.current().executeScript()```** runs multiple times - Just like the issue with the ```<p:dataExporter>```, this only happens in dev mode and the amount of times the JS code runs is equal to the amount of times your application was reloaded by quarkus live reload.

* **Occasional "ViewExpiredException: View "page.xhtml" could not be restored"** - when you make a change to your code that causes Quarkus' live reload feature to reload your application, pages that you have opened on browser will have expired, which is normal and that is what this message means. However, under some rare scenarios (unclear which ones at this point), sometimes right after your application is done being reloaded after you refresh the page you have opened in the browser, you may get this same exception again a few moments later. This doesn't happen very often and the reason behind it is unclear (also does not happen in production)

* **Occasional java.util.concurrent.RejectedExecutionException"** - This issue also seems to be rare. But usually happens after a reload is made and you refresh an expired page you have open in the browser. It's unclear what causes it, but refreshing the page again fixes the issue. Since Quarkus' live reload feature only exists in dev mode, this issue doesn't happen in production.

* **Occasional NullPointerException: Cannot invoke "javax.enterprise.inject.spi.BeanManager.getBeans(java.lang.reflect.Type, java.lang.annotation.Annotation[])" because "bm" is null
    at org.apache.myfaces.cdi.util.CDIUtils.get(CDIUtils.java:49)** - Same as the error above, happens under rare cases after a reload is made and you refresh an expired page you have open in the browser. Refreshing the page again fixes the issue. Since Quarkus' live reload feature only exists in dev mode, this issue doesn't happen in production.


***

## Production
When compiling the final artifact of your application, make sure in your application.properties file **NOT** to include the following line:
```
quarkus.package.type=uber-jar
```
The Myfaces Quarkus extension does not support uber-jar packaging at the moment, you can track the issue here: https://issues.apache.org/jira/browse/MYFACES-4427

## Omnifaces
If you're using the quarkus omnifaces extension, you can track known issues here: https://github.com/adminfaces/quarkus-omnifaces/issues

