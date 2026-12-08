# RoomMate AI

RoomMate AI, üniversite öğrencilerinin ev arkadaşı adaylarını keşfetmesine, yaşam alışkanlıklarına göre uyum skoru görmesine ve ev veya oda ilanı yayımlamasına yardımcı olur.

- Yaşam profili oluşturun, konum ve bütçe tercihlerinizi kaydedin.
- Aday profillerini inceleyin, uyum skorunu ve açıklamalarını görün, özel mesaj gönderin.
- Fotoğraflı ev ve oda ilanlarını şehir, ilçe, kira ve ilan türüne göre filtreleyin. Koordinatı olan ilanları haritada görün.

## Mimari

```mermaid
flowchart LR
    UI["Tarayıcı · React arayüzü"]
    Vite["Vite · geliştirme sunucusu"]
    API["Django REST Framework · /api/"]
    DB[("PostgreSQL")]
    ML["Python uyum hesabı"]
    Model["uyum_modeli.joblib"]
    Maps["Google Maps veya Leaflet / OpenStreetMap"]

    Vite -->|Arayüz dosyaları| UI
    UI -->|API istekleri| Vite
    Vite -->|Geliştirme proxy'si| API
    API -->|Django ORM| DB
    API -->|İki profilin özellikleri| ML
    ML -->|Modeli yükler| Model
    UI -->|Harita görünümü| Maps
```

### Veritabanı ilişkileri

Django migration’larıyla oluşturulan uygulama tabloları ve temel alanları aşağıdadır. İlan fotoğrafları PostgreSQL’de ikili veri olarak saklanır. Mesajlar iki kullanıcı arasındaki gönderen ve alıcı ilişkileri üzerinden konuşma olarak listelenir.

```mermaid
erDiagram
    auth_user ||--o| profil_profil : "profil sahibi"
    auth_user ||--o{ roommate_listing : "yayımlar"
    roommate_listing ||--o{ roommate_listing_photo : "fotoğrafları içerir"
    auth_user ||--o{ mesajlar_mesaj : "gönderir"
    auth_user ||--o{ mesajlar_mesaj : "alır"

    auth_user {
        integer id PK
        varchar username UK
    }
    profil_profil {
        bigint id PK
        integer kullanici_id FK,UK
        varchar aranan_sehir
        jsonb aranan_ilceler
        numeric kira_butcesi_min
        numeric kira_butcesi_max
    }
    roommate_listing {
        bigint id PK
        integer sahip_id FK
        varchar ilan_turu
        numeric aylik_kira
        numeric enlem
        numeric boylam
        boolean yayinda
    }
    roommate_listing_photo {
        bigint id PK
        bigint ilan_id FK
        smallint sira
        varchar mime_turu
        bytea icerik
    }
    mesajlar_mesaj {
        bigint id PK
        integer gonderen_id FK
        integer alici_id FK
        text icerik
        timestamptz gonderilme_tarihi
    }
```

### Uyum hesabı

```mermaid
sequenceDiagram
    actor K as Kullanıcı
    participant R as React
    participant D as Django API
    participant P as PostgreSQL
    participant M as Uyum modeli

    K->>R: Aday için uyumu hesapla
    R->>D: POST /api/profil/uyum/ (aday_profil_id)
    D->>P: Oturum sahibinin profilini ve aktif aday profilini oku
    P-->>D: Profil alanları
    D->>D: Yaş ve yaşam tercihlerini model girdisine dönüştür
    D->>M: İki profil için uyumu hesapla
    M-->>D: Skor ve açıklamalar
    D-->>R: skor, aciklamalar
    R-->>K: Uyum sonucunu göster
```

## Yerel kurulum

Gereksinimler Windows PowerShell, Python 3.13, Node.js 24 ve npm ile PostgreSQL 18 ve `psql`. Aşağıdaki komutları depo kökünde çalıştırın.

### 1. Ortam değişkenlerini ayarlayın

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Örnek dosyada `DB_NAME=roommate_ai`, `DB_USER=roommate_app`, `DB_HOST=localhost` ve `DB_PORT=5433` tanımlıdır. Portu yerel PostgreSQL sunucunuzla eşleştirin. `DB_PASSWORD` alanına uygulama rolünün parolasını girin. `DJANGO_SECRET_KEY` için aşağıdaki komutla bir anahtar üretip `.env` içine kaydedin.

```powershell
py -3.13 -c "import secrets; print(secrets.token_urlsafe(48))"
```

### 2. Veritabanını hazırlayın

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -h localhost -p 5433 -U postgres -d postgres -f .\database\bootstrap.psql
```

Komuttaki portu ve `psql.exe` yolunu gerekirse yerel kurulumunuza göre düzenleyin. Betik, eksikse `roommate_app` rolünü ve `roommate_ai` veritabanını oluşturur. Yeni rolün parolası sorulduğunda `.env` içindeki `DB_PASSWORD` ile aynı değeri kullanın. Betik mevcut rolün parolasını ve mevcut verileri korur.

### 3. Bağımlılıkları kurun ve migration’ları uygulayın

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\database\requirements-runtime.txt
npm.cmd --prefix frontend ci
.\.venv\Scripts\python.exe -B .\database\check_backend_contract.py
.\database\manage.ps1 check
.\database\manage.ps1 migrate --plan
.\database\manage.ps1 migrate --noinput
```

Başlatma betikleri varsa kök `.venv` ortamına öncelik verir ve alternatif olarak `backend/.venv` ortamını destekler. `manage.ps1`, `.env` değerlerini Django sürecine aktarır.

### 4. Uygulamayı başlatın

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\start.ps1
```

Tarayıcıda [http://127.0.0.1:5173](http://127.0.0.1:5173) adresini açıp bir deneme hesabı oluşturun. Django API `127.0.0.1:8000` adresinde çalışır. Başlatma betiği günlükleri `.local/` klasörüne yazar.

İki ayrı terminal kullanmak için depo kökünde birinde `.\database\run-backend.ps1`, diğerinde `npm.cmd --prefix frontend run dev` çalıştırın.

### Harita

Harita varsayılan olarak Leaflet ve OpenStreetMap kullanır. Google Maps için Maps JavaScript API’yi etkinleştirin ve kök `.env` dosyasında web adresiyle sınırlandırılmış `VITE_GOOGLE_MAPS_API_KEY` değerini tanımlayın. `VITE_GOOGLE_MAPS_MAP_ID` isteğe bağlıdır. Yerel denemede varsayılan `DEMO_MAP_ID` kullanılır. Değişiklikten sonra Vite’ı yeniden başlatın.

## API özeti

Vite, geliştirme ortamındaki `/api/` isteklerini Django’ya yönlendirir. Yazma istekleri için istemci `GET /api/session-csrf/` ile CSRF çerezini alır ve uygun isteklerde `X-CSRFToken` başlığını gönderir.

| Yol | İşlev |
| --- | --- |
| `/api/kayit/`, `/api/giris/`, `/api/cikis/` | Kayıt ve Django oturum yönetimi |
| `/api/profil/`, `/api/profil/olustur/` | Kendi yaşam profilini görüntüleme, güncelleme ve oluşturma |
| `/api/profil/adaylar/`, `/api/profil/adaylar/{id}/` | Aday listesi ve detay. `?page=1` ile sayfalama açılır |
| `POST /api/profil/uyum/` | `aday_profil_id` ile uyum skoru ve açıklamalar |
| `/api/mesajlar/`, `/api/mesajlar/{aday_profil_id}/` | Konuşma listesi ve adayla mesajlaşma |
| `GET /api/ilanlar/`, `GET /api/ilanlar/{id}/` | Yayındaki ilanlar ve ilan detayı |
| `POST /api/ilanlar/` | Fotoğraflı ilan yayımlama |

İlan listesi 20’şer kayıt döndürür. `sehir`, tekrarlanabilir `ilce`, `min_kira`, `max_kira`, `ilan_turu`, `oda_turu` ve `page` parametrelerini destekler. `harita=true` aynı filtreleri uygular ve koordinatlı ilanları döndürür.

İlan oluşturma isteği `multipart/form-data` biçiminde `baslik`, `aciklama`, `ilan_turu`, `oda_turu`, `sehir_kodu`, `ilce_kodu`, `aylik_kira`, `esyali` ve `alan_m2` alanlarını içerir. `fotograf_dosyalari` alanı bir ile beş JPEG, PNG veya WebP dosyası için tekrarlanır. Konum eklenirse `enlem` ve `boylam` birlikte gönderilir. Fotoğraf bağlantıları oturum gerektirir.

## Kontroller

```powershell
npm.cmd --prefix frontend run lint
npm.cmd --prefix frontend run build
.\database\verify.ps1
```

Sistem doğrulaması için servisler çalışıyor olmalı ve arayüzden en az bir deneme hesabı oluşturulmalıdır. Betik doğrulama hesabını ve raporu `.local/` üzerinden yönetir.

## Kaynaklar

| Yol | İçerik |
| --- | --- |
| [frontend/](frontend/) | React ekranları ve API istemcisi |
| [backend/](backend/) | Django API, modeller ve migration’lar |
| [ai/](ai/) | Model eğitimi, veri dosyaları ve uyum tahmini |
| [database/](database/) | PostgreSQL kurulumu, çalışma zamanı betikleri ve belgeler |
| [Sunum rehberi](SUNUM_REHBERI.md) | Sunum öncesi hazırlık ve demo |
| [API ve veri sözleşmesi](database/common_data_contract.md) | Entegrasyon ayrıntıları |
| [Ek SQL şemasının ER diyagramı](database/ER_Diagram.md) | `messaging_matches.sql` ile kurulabilen isteğe bağlı eşleşme ve konuşma tabloları |

**Katkılar.** Beyhan frontend, veritabanı şeması, bağlantı ve kurulum betikleri ile belgeler üzerinde çalıştı. Yaren backend, API’ler ve uyum algoritması üzerinde çalıştı.
