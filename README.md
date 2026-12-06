# 🎥 mediasoup Video Streamer

Bir video dosyasını **FFmpeg** ile H.264'e kodlayıp **RTP** üzerinden bir **mediasoup** SFU'suna gönderen, aynı anda yayını diske kaydeden ve tarayıcıdaki izleyicilere **WebRTC** ile düşük gecikmeli olarak dağıtan bir Node.js projesi.

Proje; birden fazla mediasoup worker'ı ile **yük dağıtımı**, `pipeToRouter` ile **router'lar arası yayın aynalama** ve tek sayfadan **N izleyicili yük testi** gibi özellikleri içerir.

---

## 📑 İçindekiler

- [Özellikler](#-özellikler)
- [Mimari](#-mimari)
- [Veri Akışı](#-veri-akışı)
- [Proje Yapısı](#-proje-yapısı)
- [Gereksinimler](#-gereksinimler)
- [Kurulum](#-kurulum)
- [Yapılandırma (.env)](#️-yapılandırma-env)
- [Çalıştırma](#️-çalıştırma)
- [Kullanım](#-kullanım)
- [REST API](#-rest-api)
- [İstemci Akışı (Signaling)](#-i̇stemci-akışı-signaling)
- [FFmpeg Detayları](#-ffmpeg-detayları)
- [Kayıtlar](#-kayıtlar)
- [Ağ ve Port Ayarları](#-ağ-ve-port-ayarları)
- [Sorun Giderme](#-sorun-giderme)
- [Bilinen Kısıtlar ve Geliştirme Fikirleri](#-bilinen-kısıtlar-ve-geliştirme-fikirleri)
- [Kullanılan Teknolojiler](#-kullanılan-teknolojiler)

---

## ✨ Özellikler

- **Dosyadan canlı yayın:** `public/example.mp4` (veya istediğiniz bir dosya) gerçek zaman hızında (`-re`) ve sonsuz döngüde (`-stream_loop -1`) yayınlanır.
- **Tek encode, iki çıktı:** FFmpeg'in `tee` muxer'ı sayesinde video **bir kez** kodlanır; çıktı hem RTP olarak mediasoup'a gider hem de `.ts` dosyası olarak kaydedilir.
- **Çoklu worker / router:** CPU çekirdek sayısı kadar (en fazla 8) mediasoup worker'ı ve her birine bir router oluşturulur.
- **Router'lar arası aynalama:** Ingest router'daki producer, `pipeToRouter` ile tüm router'lara kopyalanır; böylece her izleyici herhangi bir router'dan yayını alabilir.
- **Round-robin yük dağıtımı:** Her yeni WebRTC transport sıradaki router'a atanır, yük worker'lar arasında eşit dağılır.
- **Düşük gecikme:** `veryfast` preset, `zerolatency` tune, baseline profil ve 30 karelik sabit GOP.
- **Dayanıklı istemci:** Producer henüz hazır değilse istemci `consume` isteğini otomatik olarak tekrar dener.
- **Yük testi arayüzü:** Tek tıkla 1–12 arası izleyiciyi aynı sayfada ızgara (grid) halinde başlatma.
- **Temiz katmanlı yapı:** `routes → controllers → core → services` ayrımı.
- **Graceful shutdown:** `Ctrl+C` ile producer, router ve worker'lar düzgünce kapatılır.

---

## 🏗 Mimari

```mermaid
flowchart LR
    A[example.mp4] -->|-re, loop| B[FFmpeg<br/>libx264]
    B -->|tee| C[RTP / RTCP<br/>127.0.0.1]
    B -->|tee| D[(recordings/<br/>rec_*.ts)]

    subgraph mediasoup
        C --> E[PlainTransport<br/>Router 0 · Ingest]
        E --> P0[Producer]
        P0 -- pipeToRouter --> P1[PipeProducer<br/>Router 1]
        P0 -- pipeToRouter --> P2[PipeProducer<br/>Router 2]
        P0 -- pipeToRouter --> PN[PipeProducer<br/>Router N]
    end

    P0 --> V1[🖥️ İzleyici]
    P1 --> V2[🖥️ İzleyici]
    P2 --> V3[🖥️ İzleyici]
    PN --> V4[🖥️ İzleyici]
```

| Bileşen | Görevi |
|---|---|
| **FFmpeg** | Dosyayı okur, H.264 baseline'a kodlar, RTP + MPEG-TS olarak iki hedefe yazar. |
| **PlainTransport** | FFmpeg'den gelen ham RTP/RTCP paketlerini `comedia` modunda kabul eder. |
| **Producer** | Ingest router üzerinde H.264 video akışını temsil eder. |
| **PipeProducer** | Aynı akışın diğer router'lardaki kopyası. |
| **WebRtcTransport** | Her izleyici için oluşturulan, ICE/DTLS/SRTP konuşan transport. |
| **Consumer** | İzleyicinin bağlı olduğu router'daki (pipe)producer'ı tüketir. |
| **Express** | Frontend dosyalarını sunar ve signaling için REST API sağlar. |

---

## 🔄 Veri Akışı

1. Sunucu başlarken `WORKERS` adet mediasoup worker'ı ve router oluşturulur.
2. İlk router (**ingest router**) üzerinde bir `PlainTransport` açılır ve sabit `SSRC` / `PT` değerleriyle bir H.264 producer yaratılır.
3. FFmpeg başlatılır ve RTP'yi bu transport'un portlarına gönderir; aynı anda `.ts` kaydı başlar.
4. Producer, `pipeToRouter` ile diğer tüm router'lara aynalanır.
5. HTTP sunucusu dinlemeye başlar (`http://localhost:3000`).
6. Tarayıcı bağlandığında router'ların RTP yeteneklerini alır, bir alıcı (recv) transport oluşturur, DTLS el sıkışmasını tamamlar ve yayını tüketir.

---

## 📁 Proje Yapısı

```
mediasoup-assignment/
├── backend/
│   ├── server.js                  # Giriş noktası: medya katmanını başlatır, HTTP sunucusunu açar
│   ├── app.js                     # Express uygulaması, statik dosyalar ve /api rotaları
│   ├── package.json
│   ├── config/
│   │   └── env.js                 # .env okuma ve varsayılan değerler
│   ├── core/
│   │   └── media.js               # Worker/router yönetimi, pipe'lar, transport & consume mantığı
│   ├── controllers/
│   │   └── mediaController.js     # İnce HTTP katmanı
│   ├── routes/
│   │   └── mediaRoutes.js         # REST endpoint tanımları
│   └── services/
│       ├── udpReceiver.js         # PlainTransport + H.264 producer
│       └── recording.js           # FFmpeg süreci (RTP + .ts kayıt)
├── frontend/
│   ├── index.html                 # Tek izleyici + N izleyici arayüzü
│   ├── viewer.js                  # mediasoup-client ile izleyici mantığı
│   ├── style.css
│   └── mediasoup-client.min.js    # Tarayıcı için paketlenmiş mediasoup-client
└── public/
    └── example.mp4                # Örnek giriş videosu
```

---

## 📋 Gereksinimler

| Gereksinim | Not |
|---|---|
| **Node.js** | 18 veya üzeri önerilir. |
| **npm** | Node.js ile birlikte gelir. |
| **FFmpeg** | Ayrıca kurmanıza gerek yok; `ffmpeg-static` paketi platforma uygun binary'yi indirir. |
| **mediasoup derleme araçları** | mediasoup çoğu platform için hazır worker binary'si indirir. İndiremezse kaynaktan derler; bunun için Python 3 ve bir C++ derleyicisi (Windows'ta Visual Studio Build Tools, Linux'ta `build-essential`) gerekir. |
| **Tarayıcı** | WebRTC ve H.264 destekleyen güncel bir tarayıcı (Chrome, Edge, Firefox, Safari). |

---

## 🚀 Kurulum

```bash
# 1. Repoyu klonlayın
git clone https://github.com/SerhatOzdemirr/mediasoup-assignment.git
cd mediasoup-assignment

# 2. Backend bağımlılıklarını yükleyin
cd backend
npm install
```

> 💡 `mediasoup` kurulumu, worker binary'sini indirdiği veya derlediği için ilk seferde birkaç dakika sürebilir.

---

## ⚙️ Yapılandırma (.env)

`.env` dosyası **repo kök dizininde** (`backend/` klasörünün bir üstünde) aranır. Tüm değişkenler isteğe bağlıdır; belirtilmezse aşağıdaki varsayılanlar kullanılır.

```env
# HTTP sunucu portu
PORT=3000

# FFmpeg'in RTP paketlerinde kullanacağı SSRC ve payload type
SSRC=22222222
PT=96

# WebRTC ICE adaylarında istemcilere bildirilecek IP
ANNOUNCED_IP=127.0.0.1

# Yayınlanacak video (repo köküne göre)
INPUT_FILE=public/example.mp4

# Kayıtların yazılacağı klasör (repo köküne göre)
RECORD_DIR=backend/recordings

# Worker RTC port aralığının başlangıcı
WORKER_PORT_BASE=40000

# Worker sayısı (varsayılan: CPU çekirdek sayısı, en az 1, en fazla 8)
WORKERS=4
```

| Değişken | Varsayılan | Açıklama |
|---|---|---|
| `PORT` | `3000` | Express sunucusunun dinlediği port. |
| `SSRC` | `22222222` | RTP akışının SSRC'si. FFmpeg ve producer'da aynı olmalıdır. |
| `PT` | `96` | H.264 için dinamik RTP payload type. |
| `ANNOUNCED_IP` | `127.0.0.1` | İstemcilere ICE adayı olarak bildirilen IP. Yerel ağdan veya internetten erişim için değiştirilmelidir. |
| `INPUT_FILE` | `public/example.mp4` | Yayın kaynağı. Ses, altyazı ve veri akışları atılır; yalnızca ilk video akışı kullanılır. |
| `RECORD_DIR` | `backend/recordings` | `.ts` kayıtlarının klasörü; yoksa otomatik oluşturulur. |
| `WORKER_PORT_BASE` | `40000` | `i`. worker `BASE + i*1000` ile `BASE + i*1000 + 999` arasındaki portları kullanır. |
| `WORKERS` | CPU sayısı | Oluşturulacak worker/router sayısı (1–8 arası sınırlandırılır). |

> Hedef WebRTC bit hızı (`WEBRTC_BITRATE`) kod içinde **2 Mbps** olarak sabittir (`backend/config/env.js`).

---

## ▶️ Çalıştırma

```bash
cd backend
npm start
```

Başarılı bir başlangıçta konsolda şuna benzer çıktılar görürsünüz:

```
✅ 8 worker / 8 router ready
🎯 ingest RTP=4xxxx RTCP=4xxxx @router=...
▶️ FFmpeg → RTP(4xxxx/4xxxx) + record: .../backend/recordings/rec_2026-01-01_12-00-00.ts
🔗 Pipes ready (producer mirrored to all routers)
🌐 http://localhost:3000
[ffmpeg] frame=  120 fps= 30 ...
```

Durdurmak için `Ctrl+C` yeterlidir; producer, router ve worker'lar düzgünce kapatılır.

---

## 🖱 Kullanım

Tarayıcıda **http://localhost:3000** adresini açın.

### Tek izleyici
**"Tek İzleyici Başlat"** butonuna tıklayın. Durum satırı sırasıyla `Bağlanıyor...` → `Transport: connecting` → `Transport: connected` → `Yayın oynuyor` olarak güncellenir.

### Çoklu izleyici (yük testi)
1. **"İzleyici sayısı"** alanına 1–12 arası bir değer girin.
2. **"N İzleyici Başlat"** butonuna tıklayın.
3. Her izleyici kendi `Device`, transport ve consumer'ını oluşturur; transport'lar round-robin ile farklı router'lara (dolayısıyla farklı CPU çekirdeklerine) dağıtılır.

> Videolar tarayıcıların otomatik oynatma kurallarına takılmamak için **sessiz** (`muted`) başlatılır. Yayında zaten ses yoktur.

---

## 🔌 REST API

Tüm uç noktalar `/api` ön eki altındadır ve JSON döner. Hata durumunda `500` kodu ile `{ "error": "..." }` gövdesi döner.

### `GET /api/rtp-capabilities`
Ingest router'ın RTP yeteneklerini döner. İstemci `device.load()` için kullanır.

```json
{ "codecs": [ { "kind": "video", "mimeType": "video/H264", ... } ], "headerExtensions": [ ... ] }
```

### `POST /api/transport`
Round-robin ile seçilen bir router üzerinde yeni bir `WebRtcTransport` oluşturur.

**Yanıt:**
```json
{
  "id": "transport-id",
  "iceParameters": { ... },
  "iceCandidates": [ ... ],
  "dtlsParameters": { ... }
}
```

### `POST /api/transport/connect`
İstemcinin DTLS parametreleriyle transport'u bağlar.

**İstek:**
```json
{ "transportId": "transport-id", "dtlsParameters": { ... } }
```
**Yanıt:** `{ "ok": true }`

### `POST /api/consume`
Transport'un bağlı olduğu router'daki producer (veya pipe producer) için bir consumer oluşturur.

**İstek:**
```json
{ "transportId": "transport-id", "rtpCapabilities": { ... } }
```
**Yanıt:**
```json
{
  "id": "consumer-id",
  "producerId": "producer-id",
  "kind": "video",
  "rtpParameters": { ... }
}
```

---

## 🤝 İstemci Akışı (Signaling)

```mermaid
sequenceDiagram
    participant B as Tarayıcı (viewer.js)
    participant S as Express API
    participant M as mediasoup

    B->>S: GET /api/rtp-capabilities
    S-->>B: routerRtpCapabilities
    B->>B: device.load()
    B->>S: POST /api/transport
    S->>M: router.createWebRtcTransport() (round-robin)
    S-->>B: id, iceParameters, iceCandidates, dtlsParameters
    B->>B: device.createRecvTransport()
    B->>S: POST /api/consume (gerekirse 12 kez, 500 ms arayla tekrar)
    S->>M: transport.consume(pipeProducer)
    S-->>B: consumer id, rtpParameters
    B->>B: transport.consume() → "connect" olayı tetiklenir
    B->>S: POST /api/transport/connect (dtlsParameters)
    S->>M: transport.connect()
    M-->>B: ICE + DTLS + SRTP medya akışı
    B->>B: video.srcObject = MediaStream([track])
```

> `connect` olayı, istemci tarafında ilk `transport.consume()` çağrısıyla tetiklenir. Bu yüzden handler önceden tanımlanır ama beklenmez.

---

## 🎞 FFmpeg Detayları

`backend/services/recording.js` içinde FFmpeg şu parametrelerle başlatılır:

| Parametre | Anlamı |
|---|---|
| `-re` | Dosyayı gerçek zaman hızında oku (canlı yayın simülasyonu). |
| `-stream_loop -1` | Dosyayı sonsuz döngüde oynat. |
| `-an -dn -sn` | Ses, veri ve altyazı akışlarını at. |
| `-c:v libx264` | H.264 ile kodla. |
| `-preset veryfast -tune zerolatency` | Düşük CPU kullanımı ve minimum gecikme. |
| `-profile:v baseline -level 3.1` | WebRTC ile en uyumlu H.264 profili (`profile-level-id: 42e01f`). |
| `-pix_fmt yuv420p` | Tarayıcı uyumlu piksel formatı. |
| `-crf 23` | Kalite/boyut dengesi. |
| `-g 30 -keyint_min 30 -sc_threshold 0` | Her 30 karede bir sabit anahtar kare; yeni izleyiciler hızlı görüntü alır. |
| `-f tee` | Tek encode'u iki farklı çıktıya yaz. |

**Tee çıktısı:**
```
[select=v:f=rtp:ssrc=SSRC:payload_type=PT]rtp://127.0.0.1:RTP?rtcpport=RTCP&pkt_size=1200
|[select=v:f=mpegts]recordings/rec_YYYY-MM-DD_HH-mm-ss.ts
```

`pkt_size=1200`, RTP paketlerinin MTU sınırının altında kalmasını sağlar.

---

## 💾 Kayıtlar

- Kayıtlar varsayılan olarak `backend/recordings/` altına `rec_YYYY-MM-DD_HH-mm-ss.ts` formatında yazılır.
- Her sunucu başlatılışında yeni bir dosya oluşturulur.
- MPEG-TS formatı, süreç beklenmedik şekilde kapansa bile dosyanın oynatılabilir kalmasını sağlar.
- Kaydı MP4'e çevirmek için:

```bash
ffmpeg -i backend/recordings/rec_2026-01-01_12-00-00.ts -c copy output.mp4
```

> ⚠️ Giriş dosyası sonsuz döngüde oynatıldığı için kayıt dosyası sunucu çalıştığı sürece büyümeye devam eder.

---

## 🌐 Ağ ve Port Ayarları

### Yerel ağdan veya internetten erişim
Varsayılan `ANNOUNCED_IP=127.0.0.1` yalnızca aynı makineden izlemeye izin verir. Başka cihazlardan bağlanmak için:

```env
# Yerel ağ için makinenin LAN IP'si
ANNOUNCED_IP=192.168.1.42

# İnternet için sunucunun genel IP'si
ANNOUNCED_IP=203.0.113.10
```

### Güvenlik duvarı
Şu portların açık olması gerekir:

| Port | Protokol | Amaç |
|---|---|---|
| `PORT` (3000) | TCP | HTTP / signaling |
| `40000` – `40000 + WORKERS*1000 - 1` | UDP (ve TCP) | WebRTC medya |

Örneğin 4 worker için: **UDP/TCP 40000–43999**.

> RTP ingest portları yalnızca `127.0.0.1` üzerinde dinlenir; dışarı açılmaları gerekmez.

### HTTPS notu
Tarayıcılar `localhost` dışındaki adreslerde bazı WebRTC özelliklerini yalnızca güvenli bağlamda (HTTPS) sunabilir. Uzaktan erişimde bir reverse proxy (Nginx, Caddy vb.) ile HTTPS kullanmanız önerilir.

---

## 🛠 Sorun Giderme

| Belirti | Olası Neden | Çözüm |
|---|---|---|
| `Input file not found` | `INPUT_FILE` yolu yanlış. | Yolun repo köküne göre doğru olduğundan emin olun. |
| Video siyah ekranda kalıyor | FFmpeg henüz anahtar kare göndermedi veya ICE başarısız. | Birkaç saniye bekleyin; konsolda `[ffmpeg] frame=` çıktısını ve tarayıcıda `Transport: connected` durumunu kontrol edin. |
| `Transport: failed` | `ANNOUNCED_IP` yanlış veya UDP portları kapalı. | IP'yi ve güvenlik duvarı kurallarını kontrol edin. |
| `producer bulunamadı` | Producer/pipe'lar hazır olmadan istek atıldı. | İstemci zaten 12 kez dener; sunucu loglarında `Pipes ready` mesajını bekleyin. |
| `Incompatible rtpCapabilities` | Tarayıcı H.264 baseline desteklemiyor. | Güncel bir Chrome/Edge/Safari deneyin. |
| `mediasoup worker died` | Worker çöktü veya port çakışması var. | `WORKER_PORT_BASE` aralığının başka bir uygulama tarafından kullanılmadığını kontrol edin. |
| `npm install` sırasında mediasoup hatası | Hazır binary indirilemedi ve derleme araçları eksik. | Python 3 ve C++ derleme araçlarını kurup tekrar deneyin. |
| `mediasoup client yüklenemedi` | `mediasoup-client.min.js` sunulamadı. | Sunucunun `frontend/` klasörünü doğru sunduğundan emin olun. |

---

## 🧭 Bilinen Kısıtlar ve Geliştirme Fikirleri

**Mevcut kısıtlar**
- Yalnızca **video** yayınlanır; ses akışı yoktur.
- Tek bir yayın kaynağı vardır; birden çok oda veya kanal desteği yoktur.
- Kapanan izleyicilerin transport ve consumer'ları sunucuda temizlenmez (`recvTransports` haritası büyür).
- Simulcast veya SVC olmadığı için tüm izleyiciler aynı kalitede yayın alır.
- Kimlik doğrulama veya yetkilendirme yoktur.
- Kayıt dosyası için dönüşüm (rotation) veya boyut sınırı yoktur.

**Geliştirme fikirleri**
- [ ] Ses akışı ekleme (Opus).
- [ ] Simulcast ile çoklu kalite katmanı ve otomatik bit hızı uyarlaması.
- [ ] REST yerine WebSocket / Socket.IO tabanlı signaling.
- [ ] Transport `dtlsstatechange` / `close` olaylarında kaynak temizliği.
- [ ] Router seçiminde round-robin yerine en az yüklü worker'ı seçme.
- [ ] Kayıtları belirli sürelerde parçalara bölme (`-f segment`).
- [ ] Docker imajı ve `docker-compose` ile kolay kurulum.
- [ ] İzleyici sayısı, bit hızı ve paket kaybı için istatistik paneli (`getStats()`).

---

## 🧰 Kullanılan Teknolojiler

- [mediasoup](https://mediasoup.org/) — WebRTC SFU
- [mediasoup-client](https://mediasoup.org/documentation/v3/mediasoup-client/) — Tarayıcı tarafı WebRTC istemcisi
- [Express](https://expressjs.com/) — HTTP sunucusu ve REST API
- [FFmpeg](https://ffmpeg.org/) / [ffmpeg-static](https://www.npmjs.com/package/ffmpeg-static) — Kodlama, RTP gönderimi ve kayıt
- [dotenv](https://www.npmjs.com/package/dotenv) — Ortam değişkenleri

---

<p align="center">
  Geri bildirimleriniz ve katkılarınız için issue veya pull request açabilirsiniz. ⭐
</p>
