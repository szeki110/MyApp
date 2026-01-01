const CACHE_NAME = 'xmas-party-game-v1';
const urlsToCache = [
  './',
  './index.html',
  './manifest.json'
  // 如果你有準備圖示，請取消下面這行的註解
  // './icon-192.png', './icon-512.png'
];

// 安裝 Service Worker 並緩存核心資源
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => {
        console.log('Opened cache');
        return cache.addAll(urlsToCache);
      })
  );
});

// 攔截請求：如果有緩存就用緩存，沒有就上網抓
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        // 如果在緩存中找到，直接返回
        if (response) {
          return response;
        }
        // 否則發送網絡請求
        return fetch(event.request);
      })
  );
});

// 更新 Service Worker 時清除舊緩存
self.addEventListener('activate', event => {
  const cacheWhitelist = [CACHE_NAME];
  event.waitUntil(
    caches.keys().then(cacheNames => {
      return Promise.all(
        cacheNames.map(cacheName => {
          if (cacheWhitelist.indexOf(cacheName) === -1) {
            return caches.delete(cacheName);
          }
        })
      );
    })
  );
});

