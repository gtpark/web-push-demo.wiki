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

### 4. Push Manager 작성
* Service Worker 등록
* Subscription 등록
* Subscription 해제
```js
const axios = require("axios");

/**
 * @Author: gtpark
 */
class PushService {
    constructor() {
        // JS Singleton
        if (!PushService.instance) {
            this.__byteVapidKey = null;
            this.__reg = null;
            this.__initPromise = this.__registerServiceWorker();
            PushService.instance = this;
        }

        return PushService.instance;
    }

    async __registerServiceWorker() {
        if (!navigator.serviceWorker || !window.PushManager) {
            throw new Error("This browser does not support for push notification");
        }

        console.log("Support for Service worker and Push Manager");
        await Promise.all([
            this.__loadVapidPublicKey()
                .then(publicKey => this.__byteVapidKey = base64ToUint8Array(publicKey)),
            navigator.serviceWorker.register("/js/push/worker.js")
                .then(reg => this.__reg = reg)
        ]);

        console.log("Service worker is registered", this.__reg);

        return this.__reg;
    }

    async __loadVapidPublicKey() {
        return (await axios.get("/push/vapid-keys/public")).data.publicKey;
    }

    onLoaded() {
        return this.__initPromise.then(async (reg) => {
            return !!(await reg.pushManager.getSubscription());
        });
    }

    onFailed() {
        return this.__initPromise.catch(err => {
            return Promise.resolve(err);
        });
    }

    subscribe() {
        return this.__initPromise.then(async (reg) => {
            const subscription = await reg.pushManager.subscribe({
                userVisibleOnly: true,
                applicationServerKey: this.__byteVapidKey
            });

            const response = await axios.post("/push/subscriptions", {
                subscription: JSON.stringify(subscription)
            });

            console.log("subscription response", response);
        });
    }

    unsubscribe() {
        return this.__getSubscription().then(async subscription => {
            const encEndpoint = encodeURIComponent(subscription.endpoint);
            const response = await axios.delete(`/push/subscriptions/${encEndpoint}`);
            await subscription.unsubscribe();
        });
    }

    __getSubscription() {
        return this.__initPromise
            .then(reg => reg.pushManager.getSubscription());
    }

    isSubscribed() {
        return this.__getSubscription()
            .then(subscription => Promise.resolve(!!subscription));
    }
}

/**
 *
 * @reference https://github.com/web-push-libs/web-push#using-vapid-key-for-applicationserverkey
 * @param base64Str
 */
function base64ToUint8Array(base64Str) {
    const padding = "=".repeat((4 - (base64Str.length % 4)) % 4);
    const base64 = (base64Str + padding)
        .replace(/-/g, "+")
        .replace(/_/g, "/");
    const raw = window.atob(base64);
    const outArray = new Uint8Array(raw.length);
    for (let i = 0; i < raw.length; ++i) {
        outArray[i] = raw.charCodeAt(i);
    }
    return outArray;
}

module.exports = PushService;
```