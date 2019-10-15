> Service workers

一个 相关demo: https://github.com/mdn/sw-test/

Service Workers是浏览器和网络之间的虚拟代理.

* 安全：Service Workers 只能在安全的上下文中执行（即 HTTPS ）
* 离线优先
* PWA 渐进增强

> Service Worker 的生命周期

1. 注册Service Worker

如果浏览器支持 service worker API，则使用 ServiceWorkerContainer.register() 方法对该站点进行注册。 其内容在 sw.js 文件中，可以在注册成功后执行。 它是 app.js 文件中唯一的Service Worker代码; 其他关于 Service Worker 的内容都写在 sw.js 文件中。

  ```
if('serviceWorker' in navigator) {
    navigator.serviceWorker.register('/sw.js');
};
```
2. 安装 install

```
self.addEventListener('install', function(e) {
  console.log('[Service Worker] Install');
  e.waitUntil(
    caches.open(cacheName).then(function(cache) {
          console.log('[Service Worker] Caching all: app shell and content');
      return cache.addAll(contentToCache);
    })
  );
});
```
3.响应请求

```
self.addEventListener('fetch', function(e) {
    console.log('[Service Worker] Fetched resource '+e.request.url);
});
```




