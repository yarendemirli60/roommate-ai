# RoomMate AI diyagramları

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


[Proje README’sine dön](../README.md)
