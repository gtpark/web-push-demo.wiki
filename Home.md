본 문서에서는 Web Push를 구현하기 위한 절차를 기술한다.

## 0. Web Push
* Mobile/PC Browser를 통해 동작하는 Push Service
* [Service worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)를 통한 Push Notification 제공 
* [RFC8030](https://tools.ietf.org/html/rfc8030)
* [js web-push library](https://github.com/web-push-libs/web-push)
* [Web push protocol](https://developers.google.com/web/fundamentals/push-notifications/web-push-protocol)

## 1. 사용법
### 1.1 FCM 프로젝트 생성
* https://console.firebase.google.com/
* 프로젝트 생성
* 설정 - 클라우드 메시징 - 서버 키 확보

### 2. Service Worker 로직 작성
* 서비스 워커의 동작과 관련된 로직 작성
```js
// sw.js
self.addEventListener("push", (event) => {
    const payload = event.data.json();
    const {title, body, params: data} = payload;
    const options = {
        body,
        icon: "/images/fav.ico",
        badge: "images/badge.png",
        vibrate: [200, 100, 200, 100, 200, 100, 400],
        data
    };

    event.waitUntil(self.registration.showNotification(title, options));
});

self.addEventListener("notificationclick", (event) => {
    const {url} = event.notification.data;
    event.notification.close();
    event.waitUntil(clients.openWindow(url));
})
```

### 3. manifest.json 작성
```json
{
  "name": "Web Push Demo",
  "short_name": "web-push",
  "start_url": "/",
  "icons": [
    {
      "src": "/images/push-logo.png",
      "sizes": "192x192",
      "type": "image/png"
    }
  ]
}
```

### 4. Service worker 등록
