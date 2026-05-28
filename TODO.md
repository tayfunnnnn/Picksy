# PICKSY — MASTER TODO

> Multiplayer sosyal seçim oyunu. Çoğunluğu tahmin et, kazanan ol.
> Oluşturulma: 2026-05-28 | Yaklaşım: MVP-first, vibe coding dostu

---

## OYUN ANALİZİ & MİMARİ KARARLAR

### Oyun Özeti
- 2–20 oyuncu aynı anda aynı iki seçenek görür
- Çoğunluğun seçtiğini seçen oyuncular puan kazanır
- Beraberlikte kimse puan alamaz
- Bracket turnuvası: 64→32→16→8→4→2→Final

### Kritik Mimari Kararlar

**1. Server-Authoritative Timer**
Timer'lar client'ta değil, server'da çalışmalı. Aksi halde oyuncular farklı zamanlarda vote eder, hile kapısı açılır.
→ Supabase Edge Function + server timestamp + countdown broadcast

**2. Room State Machine**
Oda şu state'leri geçer:
```
LOBBY → COUNTDOWN → QUESTION → REVEAL → BRACKET_UPDATE → NEXT_ROUND → GAME_OVER
```
Her state geçişi server'dan broadcast edilmeli. Client sadece state'i tüketir.

**3. Optimistic UI + Server Confirmation**
Oyuncu seçim yaptığında UI hemen güncellenir, server confirm etmezse rollback. Gecikme hissi azalır.

**4. Bracket Generator**
Item sayısına göre dinamik bracket üretilmeli. 64 item her zaman gelmeyebilir.
→ Eliminations bracket, bye rounding ile birlikte

**5. Vote Race Condition**
10 saniyede 20 oyuncu aynı anda vote gönderirse → Supabase'de atomic increment kullan, son tick'te snapshot al.

---

## ÖNERİLEN MVP TECH STACK

### Neden Bu Stack?

| Katman | Seçim | Neden |
|--------|-------|-------|
| Frontend | **Next.js 14 (App Router)** | Web-first, deploy kolaylığı, SSR/SSG, Vercel entegrasyonu |
| Styling | **Tailwind CSS + Framer Motion** | Hızlı dark UI, akıcı animasyonlar |
| Realtime | **Supabase Realtime** | WebSocket built-in, kurmak yok, vibe coding dostu |
| Database | **Supabase (PostgreSQL)** | Tek platform, RLS, auth, realtime hepsi burada |
| Auth | **Supabase Auth** | Google login, guest (anonymous) built-in |
| Deploy | **Vercel** | Next.js için native, 0 config |
| State (client) | **Zustand** | Basit, hook-based, Redux değil |

### Neden Firebase Değil?
- Supabase SQL tabanlı → bracket logic, complex queries daha kolay
- Supabase RLS → güvenlik aynı yerde
- Firebase Realtime Database pricing'i tahmin etmek zor

### Neden React Native değil?
- MVP için web yeterli, mobil browser'da çalışır
- App store süreci geciktirir
- Sonra Expo ile native'e geçilebilir
- `next-pwa` ile PWA yapılabilir

### Neden Socket.io değil?
- Ayrı server kurmak, maintain etmek gerektirir
- Supabase Realtime ücretsiz tier'da yeterli
- Vibe coding için daha az yönetim

---

## EN RİSKLİ TEKNİK NOKTALAR

### 🔴 CRITICAL RISKS

1. **Timer Senkronizasyonu**
   - Risk: Client clockları farklı, timer drift oluşur
   - Çözüm: Server'dan unix timestamp gönder, client offset hesaplasın
   - Fallback: Son 1 saniyede vote kabul etme

2. **Race Condition — Vote Submission**
   - Risk: Aynı anda 20 vote gelirse sayım bozulabilir
   - Çözüm: `votes` tablosuna `upsert` + round_id bazlı aggregate
   - Test: Supabase'de concurrent insert test et

3. **Disconnection Handling**
   - Risk: Oyuncu browser'ı kapatırsa oda bozulur
   - Çözüm: Presence tracking ile `DISCONNECTED` state, 30s timeout sonra elenir
   - Host disconnect: Otomatik host transfer

4. **Bracket State Corruption**
   - Risk: Partial updates → tutarsız bracket state
   - Çözüm: Tüm bracket update'i tek Supabase transaction içinde yap

### 🟡 MEDIUM RISKS

5. **Supabase Realtime Limits**
   - 200 concurrent connections free tier'da
   - MVP için yeterli, scale gerekirse Realtime server sayısı artırılabilir

6. **Mobile Performance**
   - Framer Motion animasyonları düşük end telefonda lag yapabilir
   - Çözüm: `useReducedMotion` hook, basit CSS transition fallback

7. **Content Yönetimi**
   - Hardcoded items → uzun vadede sürdürülemez
   - MVP: JSON dosyası yeterli
   - Sonra: Supabase tablosu + admin panel

---

## İLK YAPILMASI GEREKEN 10 ŞEY

```
1. Supabase projesi kur, tablolar oluştur
2. Next.js projesi scaffold et (tailwind + framer + zustand)
3. Guest login + Google auth çalıştır
4. Room create/join sistemi yaz
5. Lobby real-time oyuncu listesi
6. Server-side timer logic (Edge Function)
7. Tek tur: soru → oylama → sonuç ekranı
8. Bracket generator fonksiyonu
9. Full bracket turnuvası akışı
10. Leaderboard & winner screen
```

---

## VİBE CODING İÇİN EN GÜVENLİ YAKLAŞIM

1. **Her phase'i küçük çalışan parçalara böl** — her task deploy edilebilir olmalı
2. **State'i Supabase'de tut** — client sadece görüntüler, business logic server'da
3. **Feature flag sistemi kur** — tamamlanmamış feature'ları gizle
4. **TypeScript strict mode kullan** — runtime hatalarını önler
5. **Her realtime event için console.log bırak** geliştirme sırasında
6. **Supabase Studio'dan direkt veri düzenle** — backend debug için ideal
7. **Vercel preview deployment** — her branch'i test et

---

---

# PHASE 1 — FOUNDATION

## Setup & Architecture

---

### [ ] 1.1 — Supabase Projesi Kur
**Açıklama:** Production Supabase projesi oluştur, API keys al, .env.local hazırla
**Priority:** CRITICAL
**Zorluk:** Kolay
**Bağımlı:** Yok
**MVP:** ✅ Evet

Tasks:
- [ ] supabase.com'da yeni proje oluştur
- [ ] API URL ve anon key'i .env.local'a kaydet
- [ ] Supabase CLI kur: `npm install supabase`
- [ ] `supabase init` ile local dev setup

---

### [ ] 1.2 — Next.js Projesi Scaffold
**Açıklama:** Next.js 14 App Router ile temel proje yapısı
**Priority:** CRITICAL
**Zorluk:** Kolay
**Bağımlı:** Yok
**MVP:** ✅ Evet

```bash
npx create-next-app@latest picksy --typescript --tailwind --app --src-dir
```

Kurulacak paketler:
- [ ] `@supabase/supabase-js` + `@supabase/ssr`
- [ ] `framer-motion`
- [ ] `zustand`
- [ ] `clsx` + `tailwind-merge`
- [ ] `lucide-react` (ikonlar)
- [ ] `sonner` (toast notifications)

---

### [ ] 1.3 — Klasör Mimarisi Kur
**Açıklama:** Feature-based klasör yapısı oluştur
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 1.2
**MVP:** ✅ Evet

```
src/
├── app/
│   ├── (auth)/login/
│   ├── (game)/room/[roomCode]/
│   ├── (game)/lobby/[roomCode]/
│   └── page.tsx (ana menü)
├── components/
│   ├── ui/          (Button, Card, Badge, Timer)
│   ├── game/        (VoteCard, BracketView, ResultScreen)
│   ├── lobby/       (PlayerList, ReadyButton, RoomCode)
│   └── layout/      (Header, Footer)
├── lib/
│   ├── supabase/    (client, server, middleware)
│   ├── game/        (bracket.ts, scoring.ts, timer.ts)
│   └── utils.ts
├── hooks/
│   ├── useRoom.ts
│   ├── useGame.ts
│   ├── useTimer.ts
│   └── usePresence.ts
├── store/
│   └── gameStore.ts  (zustand)
└── types/
    └── game.ts
```

---

### [ ] 1.4 — Supabase Database Şeması
**Açıklama:** Tüm tabloları oluştur, RLS politikaları ekle
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 1.1
**MVP:** ✅ Evet

**Tablolar:**

```sql
-- Kullanıcı profilleri
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  avatar_url TEXT,
  total_wins INT DEFAULT 0,
  total_games INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Oyun odaları
CREATE TABLE rooms (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  room_code TEXT UNIQUE NOT NULL,  -- 6 haneli kod: PIKSY1
  host_id UUID REFERENCES profiles(id),
  status TEXT DEFAULT 'LOBBY',     -- LOBBY | COUNTDOWN | PLAYING | FINISHED
  max_players INT DEFAULT 8,
  round_duration_seconds INT DEFAULT 10,
  category_id UUID REFERENCES categories(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  started_at TIMESTAMPTZ,
  finished_at TIMESTAMPTZ
);

-- Oda oyuncuları
CREATE TABLE room_players (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  room_id UUID REFERENCES rooms(id) ON DELETE CASCADE,
  player_id UUID REFERENCES profiles(id),
  score INT DEFAULT 0,
  is_ready BOOLEAN DEFAULT FALSE,
  is_connected BOOLEAN DEFAULT TRUE,
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(room_id, player_id)
);

-- Kategoriler
CREATE TABLE categories (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  emoji TEXT,
  is_active BOOLEAN DEFAULT TRUE
);

-- Kategori item'ları
CREATE TABLE items (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  category_id UUID REFERENCES categories(id),
  name TEXT NOT NULL,
  image_url TEXT,
  metadata JSONB
);

-- Oyun bracket'ı
CREATE TABLE brackets (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  room_id UUID REFERENCES rooms(id) ON DELETE CASCADE,
  round_number INT NOT NULL,
  item_a_id UUID REFERENCES items(id),
  item_b_id UUID REFERENCES items(id),
  winner_id UUID REFERENCES items(id),
  status TEXT DEFAULT 'PENDING',   -- PENDING | ACTIVE | FINISHED
  started_at TIMESTAMPTZ,
  finished_at TIMESTAMPTZ,
  server_deadline TIMESTAMPTZ      -- server-side timer deadline
);

-- Oyuncu oyları
CREATE TABLE votes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  bracket_id UUID REFERENCES brackets(id) ON DELETE CASCADE,
  player_id UUID REFERENCES profiles(id),
  chosen_item_id UUID REFERENCES items(id),
  voted_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(bracket_id, player_id)    -- her oyuncu bir bracket'ta bir kez oy verir
);
```

- [ ] Tüm tabloları oluştur
- [ ] RLS policies ekle (oyuncular sadece kendi odalarını görsün)
- [ ] `updated_at` trigger'larını ekle
- [ ] Test verileri ekle (seed.sql)

---

### [ ] 1.5 — TypeScript Tipleri Tanımla
**Açıklama:** Tüm game entity'leri için TypeScript interface'leri
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 1.4
**MVP:** ✅ Evet

```typescript
// types/game.ts
export type RoomStatus = 'LOBBY' | 'COUNTDOWN' | 'PLAYING' | 'FINISHED'
export type BracketStatus = 'PENDING' | 'ACTIVE' | 'FINISHED'

export interface Room { ... }
export interface RoomPlayer { ... }
export interface Bracket { ... }
export interface Vote { ... }
export interface GameState { ... }
```

---

### [ ] 1.6 — Supabase Client Helpers
**Açıklama:** Client/server için ayrı Supabase instance'ları
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 1.1, 1.2
**MVP:** ✅ Evet

- [ ] `lib/supabase/client.ts` — browser client
- [ ] `lib/supabase/server.ts` — server component client
- [ ] `lib/supabase/middleware.ts` — auth middleware
- [ ] `middleware.ts` — route protection

---

### [ ] 1.7 — Vercel Projesi Bağla
**Açıklama:** GitHub repo → Vercel deploy, environment variables ayarla
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 1.2
**MVP:** ✅ Evet

- [ ] GitHub repo oluştur
- [ ] Vercel'e import et
- [ ] NEXT_PUBLIC_SUPABASE_URL ayarla
- [ ] NEXT_PUBLIC_SUPABASE_ANON_KEY ayarla
- [ ] Preview deployment test et

---

# PHASE 2 — CORE GAMEPLAY

## Lobby & Room Sistemi

---

### [ ] 2.1 — İçerik Sistemi (Kategori + Item Havuzu)
**Açıklama:** Seed data: 5 kategori, her birinde 16+ item
**Priority:** CRITICAL
**Zorluk:** Kolay
**Bağımlı:** 1.4
**MVP:** ✅ Evet

Kategoriler (MVP için):
- [ ] 🎮 PC Oyunları (GTA V, Minecraft, CS2, Valorant, League of Legends, Fortnite, Among Us, Elden Ring...)
- [ ] ⚽ Futbolcular (Messi, Ronaldo, Mbappe, Neymar, Benzema...)
- [ ] 🎬 Filmler (Inception, Interstellar, The Dark Knight, Joker...)
- [ ] 🍕 Yiyecekler (Pizza, Burger, Sushi, Döner...)
- [ ] 🚗 Arabalar (Ferrari, Lamborghini, BMW, Mercedes...)

Her item için: name, emoji/image_url, category_id

---

### [ ] 2.2 — Bracket Generator Fonksiyonu
**Açıklama:** Item listesinden turnuva bracket'ı oluşturan pure function
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 2.1
**MVP:** ✅ Evet

```typescript
// lib/game/bracket.ts
function generateBracket(items: Item[]): BracketRound[] {
  // items.length 2'nin kuvveti olmalı (4, 8, 16, 32, 64)
  // Değilse bye rounds ile tamamla
  // Round 1: items shuffle → eşleştir
  // Sonraki round'lar: önceki winner'lar eşleşir
}
```

- [ ] `generateBracket(items)` → ilk round matchup'larını döndür
- [ ] `getNextRound(winners)` → bir sonraki round matchup'larını üret
- [ ] `isFinal(bracket)` → final mi kontrol et
- [ ] Bye round logic (tek sayı item'lar için)
- [ ] Unit testler yaz

---

### [ ] 2.3 — Oda Oluşturma
**Açıklama:** Host yeni oda oluşturur, benzersiz kod üretilir
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 1.4, 1.6
**MVP:** ✅ Evet

- [ ] `POST /api/rooms/create` — Server Action
- [ ] 6 karakterli benzersiz room_code üret (PIKSY1 formatı)
- [ ] Oda oluşturulduktan sonra `/lobby/[roomCode]` redirect
- [ ] Host otomatik olarak `room_players`'a eklenir
- [ ] Kategori seçimi (create formunda)

---

### [ ] 2.4 — Odaya Katılma
**Açıklama:** Room code ile odaya katıl
**Priority:** CRITICAL
**Zorluk:** Kolay
**Bağımlı:** 2.3
**MVP:** ✅ Evet

- [ ] Ana menüde "Odaya Katıl" formu
- [ ] Room code validation
- [ ] `room_players`'a INSERT
- [ ] Oda dolu mu / başlamış mı kontrolü
- [ ] `/lobby/[roomCode]` redirect

---

### [ ] 2.5 — Lobby Ekranı (Realtime)
**Açıklama:** Oyuncular listelensin, ready durumu görünsün
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 2.3, 2.4
**MVP:** ✅ Evet

- [ ] Supabase Realtime channel: `room:{roomCode}`
- [ ] `room_players` tablosunu realtime subscribe et
- [ ] Oyuncu listesi: avatar + username + ready durumu
- [ ] "Hazır" butonu → `is_ready = true`
- [ ] Host için "Oyunu Başlat" butonu (tüm oyuncular ready ise aktif)
- [ ] Room code büyük göster, kopyalanabilir
- [ ] Oyuncu ayrıldığında listeden çıksın

---

### [ ] 2.6 — Presence Tracking
**Açıklama:** Bağlantı durumu takibi (online/offline)
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** 2.5
**MVP:** ✅ Evet

- [ ] Supabase Presence API kullan
- [ ] `is_connected` flag'i güncelle
- [ ] Disconnect sonrası 30 saniye timeout
- [ ] Host disconnect → otomatik host transfer (en erken katılan)
- [ ] Oyun sırasında disconnect → elendi sayılır

---

### [ ] 2.7 — Voting (Oylama) Core Logic
**Açıklama:** Oyuncular iki item arasında seçim yapar
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 2.2, 3.1
**MVP:** ✅ Evet

- [ ] Aktif bracket'ı getir
- [ ] İki item'ı büyük kartlar olarak göster
- [ ] Oyuncu seçim yaptığında `votes` tablosuna UPSERT
- [ ] Seçim sonrası UI feedback (seçilen kart highlight)
- [ ] Oyuncu zaten oy verdiyse değiştiremesin (timer dolana kadar değiştirebilir? → kararlaştır)
- [ ] Tüm oyuncular oy verince timer'ı erkenden bitir (opsiyonel)

---

### [ ] 2.8 — Vote Aggregation & Result
**Açıklama:** Timer dolunca oyları say, kazananı belirle
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 2.7, 3.2
**MVP:** ✅ Evet

- [ ] Server-side (Edge Function veya API route) vote aggregation
- [ ] Çoğunluk belirleme: `votes` GROUP BY `chosen_item_id`
- [ ] Beraberlik: kimse puan alamaz
- [ ] Kazanan item: `brackets.winner_id` güncelle
- [ ] Doğru tahmin yapan oyuncular +1 puan
- [ ] `room_players.score` güncelle
- [ ] Sonuç broadcast et: kazanan item, oy dağılımı, kim ne seçti

---

### [ ] 2.9 — Bracket Progression
**Açıklama:** Kazanan item bir sonraki round'a geçer
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 2.8
**MVP:** ✅ Evet

- [ ] Mevcut round tüm matchup'ları bitti mi? kontrol
- [ ] Winner'ları toplayıp sonraki round bracket'larını oluştur
- [ ] Final mi? → `rooms.status = FINISHED`
- [ ] Değilse → sonraki bracket'ı ACTIVE yap

---

# PHASE 3 — MULTIPLAYER

## Realtime & Senkronizasyon

---

### [ ] 3.1 — Server-Side Timer (KRİTİK)
**Açıklama:** Timer server'dan yönetilmeli, client sadece countdown göstermeli
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 1.4
**MVP:** ✅ Evet

Yaklaşım:
- [ ] `brackets.server_deadline` = `started_at + round_duration_seconds`
- [ ] Bracket başladığında `server_deadline` set edilir
- [ ] Client bu timestamp'i alır, local countdown hesaplar
- [ ] `server_deadline` geçince → server vote aggregation başlatır
- [ ] Supabase Edge Function veya cron job → deadline poll

```typescript
// lib/game/timer.ts
function getTimeRemaining(serverDeadline: string): number {
  const now = Date.now()
  const deadline = new Date(serverDeadline).getTime()
  return Math.max(0, deadline - now)
}
```

- [ ] Client clock offset hesapla (server time - client time)
- [ ] `useTimer` hook: countdown, isExpired, timeRemaining

---

### [ ] 3.2 — Game State Broadcast
**Açıklama:** Tüm state değişikliklerini realtime olarak tüm oyunculara ilet
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 1.4, 3.1
**MVP:** ✅ Evet

Events:
- [ ] `room:status_changed` → LOBBY → COUNTDOWN → PLAYING
- [ ] `bracket:started` → yeni soru göster
- [ ] `vote:submitted` → kaç kişi oy verdi counter (isimsiz)
- [ ] `bracket:finished` → sonuç göster
- [ ] `round:next` → bracket ilerledi
- [ ] `game:finished` → oyun bitti

- [ ] Supabase Realtime channel yapısı: `room-{roomCode}`
- [ ] `useRoom` hook içinde tüm subscription'lar

---

### [ ] 3.3 — Oyun Başlatma Flow
**Açıklama:** Host "Başlat" dedikten sonra senkron countdown + oyun başlangıcı
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 2.5, 3.2
**MVP:** ✅ Evet

- [ ] Host "Başlat" → `rooms.status = COUNTDOWN`
- [ ] 3 saniye countdown (3...2...1...Başla!)
- [ ] Bracket ilk matchup'ı aktif et
- [ ] `rooms.status = PLAYING`
- [ ] Tüm oyunculara broadcast: oyun başladı + ilk soru

---

### [ ] 3.4 — Reconnection Handling
**Açıklama:** Oyuncu bağlantıyı kaybetse ve geri bağlansa
**Priority:** HIGH
**Zorluk:** Yüksek
**Bağımlı:** 2.6, 3.2
**MVP:** ✅ Evet

- [ ] Bağlantı kopunca 30 saniye bekle
- [ ] Reconnect olunca mevcut oyun state'ini fetch et
- [ ] Eğer oyun devam ediyorsa → mevcut ekrana yönlendir
- [ ] Eğer oyun bittiyse → leaderboard göster
- [ ] Oyun sırasında disconnect → o round'da oy veremez, elendi sayılmaz

---

### [ ] 3.5 — Anti-Cheat Basics
**Açıklama:** Temel hile önlemleri
**Priority:** MEDIUM
**Zorluk:** Orta
**Bağımlı:** 2.7, 3.1
**MVP:** Hayır (v1.1)

- [ ] `server_deadline` geçtikten sonra gelen vote'ları reddet
- [ ] Bir bracket'a birden fazla vote'u önle (DB UNIQUE constraint)
- [ ] Rate limiting: oyuncu saniyede max 3 istek
- [ ] Kendi odasına katılamaz değil başka oyuncu kimliğiyle

---

# PHASE 4 — UI/UX

## Ekranlar ve Animasyonlar

---

### [ ] 4.1 — Design System Kur
**Açıklama:** Renk paleti, tipografi, component tokens
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 1.2
**MVP:** ✅ Evet

Tasarım Yönü: **Dark Luxury + Neon Accents**
- Dark: `#0A0A0F` background, `#1A1A2E` surface
- Accent: `#7C3AED` (mor/violet) + `#06B6D4` (cyan)
- Text: `#F8FAFC` primary, `#94A3B8` secondary
- Radius: rounded-2xl (kartlar), rounded-full (butonlar)

- [ ] `tailwind.config.ts` custom colors
- [ ] CSS variables `globals.css` içinde
- [ ] `cn()` utility (clsx + tailwind-merge)
- [ ] Temel Button, Card, Badge component'leri
- [ ] Dark mode by default

---

### [ ] 4.2 — Ana Menü Ekranı
**Açıklama:** Oyunun ilk ekranı, girişe davet
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 4.1
**MVP:** ✅ Evet

- [ ] Büyük "PICKSY" logo / başlık
- [ ] "Oda Oluştur" butonu
- [ ] "Odaya Katıl" (code input)
- [ ] Kullanıcı avatar + isim (giriş yapılmışsa)
- [ ] Giriş yapılmamışsa: "Misafir olarak devam et" / "Google ile giriş yap"
- [ ] Animated background (subtle particle veya gradient)

---

### [ ] 4.3 — Login / Misafir Ekranı
**Açıklama:** Auth flow
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 4.1
**MVP:** ✅ Evet

- [ ] Supabase Google OAuth entegrasyonu
- [ ] Misafir login → random isim üret (EpicPanda47 gibi)
- [ ] Kullanıcı adı seçme ekranı (ilk girişte)
- [ ] Avatar seçimi (emoji bazlı, MVP için)

---

### [ ] 4.4 — Lobby Ekranı UI
**Açıklama:** Oyuncu listesi, ready, oda kodu
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** 2.5, 4.1
**MVP:** ✅ Evet

- [ ] Oda kodu büyük font, kopyala butonu
- [ ] Oyuncu kartları grid: avatar + isim + ready durumu
- [ ] "Hazır Değil" → "Hazır" animasyonlu geçiş (checkmark)
- [ ] Oyuncu sayısı: "3/8 Oyuncu"
- [ ] Kategori göster
- [ ] Host için "Başlat" butonu (disabled iken lock icon)
- [ ] Yeni oyuncu katılınca slide-in animasyonu

---

### [ ] 4.5 — Countdown Ekranı
**Açıklama:** 3..2..1..Başla! animasyonu
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 3.3, 4.1
**MVP:** ✅ Evet

- [ ] Büyük sayı, tam ekran overlay
- [ ] Framer Motion scale + fade animasyonu
- [ ] Kategori adı göster: "Konu: PC Oyunları"
- [ ] "BAŞLA!" text son an

---

### [ ] 4.6 — Soru/Oylama Ekranı (Ana Oyun Ekranı)
**Açıklama:** İki item, timer, vote butonu
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 2.7, 3.1, 4.1
**MVP:** ✅ Evet

Layout (dikey mobil):
```
┌─────────────────┐
│  Round 1/8  ⏱8  │
│  "EN İYİ PC OYUNU" │
│                 │
│ ┌─────────────┐ │
│ │    GTA V    │ │
│ │   🎮        │ │
│ └─────────────┘ │
│                 │
│      VS         │
│                 │
│ ┌─────────────┐ │
│ │  Minecraft  │ │
│ │   ⛏️        │ │
│ └─────────────┘ │
│                 │
│  ● ● ● ○ ○ ○   │  ← kaç kişi oy verdi
└─────────────────┘
```

- [ ] İki büyük kart (tam ekran yüksekliği bölünmüş)
- [ ] Tap/click ile seçim
- [ ] Seçim sonrası highlight + checkmark
- [ ] Timer: dairesel progress bar veya kayan sayı
- [ ] Kaç kişi oy verdi (anonim counter)
- [ ] Round göstergesi (1/8 gibi)
- [ ] Seçim yapılamaz durumda (timer doldu) blur overlay

---

### [ ] 4.7 — Sonuç Ekranı (Round Result)
**Açıklama:** Oy dağılımı, kazanan item, puan değişimi
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 2.8, 4.1
**MVP:** ✅ Evet

- [ ] Kazanan item büyük, kaybeden küçük/soluk
- [ ] Yüzde bar: %65 GTA V / %35 Minecraft
- [ ] "Çoğunluğu Tuturdun! +1 ✨" veya "Kaybettin 😅"
- [ ] Puan tablosu mini göster
- [ ] "Sonraki Tur →" 3 saniye countdown ile otomatik

---

### [ ] 4.8 — Final Ekranı / Kazanan Ekranı
**Açıklama:** Turnuva şampiyonu ilan edildi
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** 2.9, 4.1
**MVP:** ✅ Evet

- [ ] Büyük konfeti animasyonu
- [ ] "ŞAMPIYON: GTA V 🏆"
- [ ] "Oyunun Galibi: [Oyuncu İsmi]"
- [ ] Tüm oyuncuların sıralama + puan

---

### [ ] 4.9 — Leaderboard Ekranı
**Açıklama:** Oyun sonu sıralama tablosu
**Priority:** HIGH
**Zorluk:** Kolay
**Bağımlı:** 2.8, 4.1
**MVP:** ✅ Evet

- [ ] 1. 2. 3. kişi büyük vurgulu
- [ ] Toplam doğru tahmin sayısı
- [ ] Doğruluk yüzdesi: "7/8 doğru - %87"
- [ ] MVP rozeti (en yüksek doğruluk)
- [ ] "Tekrar Oyna" butonu (host için)
- [ ] "Ana Menü" butonu

---

### [ ] 4.10 — Bracket Görünümü (Opsiyonel)
**Açıklama:** Turnuva bracket'ını görsel olarak göster
**Priority:** LOW
**Zorluk:** Yüksek
**Bağımlı:** 2.2
**MVP:** Hayır (v1.1)

- [ ] Horizontal bracket tree
- [ ] Tamamlanan matchup'lar filled, bekleyenler outline
- [ ] Mobilde scroll edilebilir
- [ ] Lobby'de "Bracket'ı Gör" butonu

---

### [ ] 4.11 — Animasyonlar & Micro-interactions
**Açıklama:** Framer Motion ile oyun hissini güçlendir
**Priority:** MEDIUM
**Zorluk:** Orta
**Bağımlı:** 4.6, 4.7
**MVP:** Hayır (kısmi MVP)

- [ ] Kart seçimi: scale + border glow
- [ ] Timer: easing animation, son 3 saniyede kırmızı pulse
- [ ] Sonuç ekranı: bar slide-in animasyonu
- [ ] Puan değişimi: +1 float animation
- [ ] Oyuncu katılımı: slide-in
- [ ] `useReducedMotion` hook → accessibility

---

# PHASE 5 — BACKEND

## Auth, Database, Matchmaking

---

### [ ] 5.1 — Supabase Auth Entegrasyonu
**Açıklama:** Guest (anonymous) ve Google auth
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 1.1, 1.6
**MVP:** ✅ Evet

- [ ] Supabase Dashboard'da Google OAuth aktif et
- [ ] Anonymous auth aktif et
- [ ] `profiles` tablosuna otomatik INSERT trigger
- [ ] Auth callback route: `/auth/callback`
- [ ] Session yenileme (middleware)
- [ ] Çıkış yapma

---

### [ ] 5.2 — Room API (Server Actions)
**Açıklama:** Oda oluşturma, katılma, ayrılma server actions
**Priority:** CRITICAL
**Zorluk:** Orta
**Bağımlı:** 1.4, 5.1
**MVP:** ✅ Evet

- [ ] `createRoom(categoryId, maxPlayers, duration)` → room kodu döndür
- [ ] `joinRoom(roomCode)` → başarı/hata
- [ ] `leaveRoom(roomCode)` → cleanup
- [ ] `setReady(roomCode, isReady)`
- [ ] `startGame(roomCode)` → host only
- [ ] RLS: sadece oda üyeleri işlem yapabilir

---

### [ ] 5.3 — Game Flow API
**Açıklama:** Oyun akışını yöneten server-side logic
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 2.2, 5.2
**MVP:** ✅ Evet

- [ ] `startGame` → bracket generate et, ilk matchup aktif et, timer başlat
- [ ] `submitVote(bracketId, itemId)` → vote kaydet
- [ ] `processRound(bracketId)` → [cron/webhook triggered] oy say, sonuç üret
- [ ] `advanceBracket(roomId)` → sonraki round
- [ ] `finishGame(roomId)` → final, leaderboard kaydet

---

### [ ] 5.4 — Timer Edge Function
**Açıklama:** Server-side timer yönetimi
**Priority:** CRITICAL
**Zorluk:** Yüksek
**Bağımlı:** 3.1, 5.3
**MVP:** ✅ Evet

Seçenek A — Supabase Edge Function + pg_cron:
- [ ] `brackets.server_deadline` dolunca `processRound` trigger
- [ ] Supabase'de `pg_cron` extension aktif et
- [ ] Her 1 saniyede deadline geçmiş bracket'ları kontrol et
- [ ] Edge Function: `POST /functions/v1/process-round`

Seçenek B — Client-side trigger (daha basit MVP):
- [ ] Timer dolunca client `processRound` API'yi çağırır
- [ ] Server deadline kontrolü yapar (geç gelirse reddeder)
- [ ] İlk MVP için bu daha kolay

→ **MVP için Seçenek B önerilir, sonra Seçenek A'ya geçilir**

---

### [ ] 5.5 — Random Matchmaking
**Açıklama:** Rastgele oyuncuları aynı odada buluştur
**Priority:** MEDIUM
**Zorluk:** Yüksek
**Bağımlı:** 5.2
**MVP:** Hayır (v1.1)

- [ ] Matchmaking queue tablosu
- [ ] Kategori ve oyuncu sayısı eşleştirme
- [ ] 30 saniye timeout → bot ekle veya küçük oda başlat
- [ ] Oyuncu sayısı 2'yi geçince oda oluştur

---

### [ ] 5.6 — Profil & İstatistik Sistemi
**Açıklama:** Oyuncu geçmişi, win rate, favori kategoriler
**Priority:** LOW
**Zorluk:** Orta
**Bağımlı:** 5.1
**MVP:** Hayır (v1.1)

- [ ] Toplam oyun sayısı
- [ ] Toplam kazanma
- [ ] Doğruluk yüzdesi
- [ ] Favori kategori
- [ ] Profil sayfası

---

# PHASE 6 — POLISH

## Ses, Feedback, Performance

---

### [ ] 6.1 — Ses Efektleri
**Açıklama:** Temel oyun sesleri
**Priority:** LOW
**Zorluk:** Kolay
**Bağımlı:** 4.6, 4.7
**MVP:** Hayır

- [ ] Vote yapma: click sesi
- [ ] Doğru tahmin: başarı sesi
- [ ] Yanlış tahmin: kaybetme sesi
- [ ] Timer son 3 saniye: bip sesi
- [ ] Kazanan ekranı: fanfare
- [ ] Ses kapatma butonu

---

### [ ] 6.2 — Toast Notifications
**Açıklama:** Oyun içi bildirimler
**Priority:** MEDIUM
**Zorluk:** Kolay
**Bağımlı:** 4.1
**MVP:** ✅ Evet (kısmi)

- [ ] "Oda bulunamadı" hata toast
- [ ] "Oyuncu katıldı: [İsim]" info toast
- [ ] "Bağlantı koptu, yeniden bağlanılıyor..." warning toast
- [ ] Sonner kütüphanesi kur

---

### [ ] 6.3 — Loading States
**Açıklama:** Skeleton ve loading animasyonları
**Priority:** MEDIUM
**Zorluk:** Kolay
**Bağımlı:** 4.4, 4.6
**MVP:** ✅ Evet (kısmi)

- [ ] Lobby yüklenirken skeleton
- [ ] Sonuç hesaplanırken loading spinner
- [ ] Bracket ilerlerken transition

---

### [ ] 6.4 — Error Handling & Fallbacks
**Açıklama:** Hata durumları için kullanıcı dostu mesajlar
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** Tüm API routes
**MVP:** ✅ Evet

- [ ] Network error → retry butonu
- [ ] Room full → "Bu oda dolu" mesajı
- [ ] Game started → "Oyun başlamış, katılamazsın"
- [ ] Unexpected error → "Bir şeyler ters gitti, ana menüye dön"
- [ ] Supabase error handling middleware

---

### [ ] 6.5 — Performance Optimizasyonu
**Açıklama:** Mobilde akıcı çalışması için
**Priority:** MEDIUM
**Zorluk:** Orta
**Bağımlı:** 4.11
**MVP:** Hayır

- [ ] Framer Motion lazy load
- [ ] Image optimization (next/image)
- [ ] Bundle analyzer çalıştır
- [ ] Lighthouse mobile score > 85
- [ ] Supabase subscription cleanup (unmount)

---

### [ ] 6.6 — PWA Desteği
**Açıklama:** Telefona yüklenebilir web uygulaması
**Priority:** LOW
**Zorluk:** Kolay
**Bağımlı:** 4.1
**MVP:** Hayır (v1.1)

- [ ] `next-pwa` kur
- [ ] manifest.json (ikon, isim, renk)
- [ ] Service worker
- [ ] "Ana ekrana ekle" prompt

---

# PHASE 7 — DEPLOYMENT

## Canlı Yayın

---

### [ ] 7.1 — Production Environment
**Açıklama:** Supabase + Vercel production ayarları
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** Tüm önceki phase'ler
**MVP:** ✅ Evet

- [ ] Supabase production proje (ayrı dev/prod)
- [ ] Vercel production deploy
- [ ] Domain bağla (varsa)
- [ ] Environment variables production'a set et
- [ ] CORS ayarları

---

### [ ] 7.2 — Database Migrations
**Açıklama:** Schema migration sistemi kur
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** 1.4
**MVP:** ✅ Evet

- [ ] `supabase/migrations/` klasörü
- [ ] Tüm schema değişiklikleri migration file olarak
- [ ] `supabase db push` ile deploy
- [ ] Rollback planı

---

### [ ] 7.3 — Monitoring & Logging
**Açıklama:** Hata takibi ve performans izleme
**Priority:** MEDIUM
**Zorluk:** Kolay
**Bağımlı:** 7.1
**MVP:** Hayır (v1.1)

- [ ] Vercel Analytics aktif et
- [ ] Supabase Dashboard metrics
- [ ] Error boundary component
- [ ] Sentry entegrasyonu (opsiyonel)

---

### [ ] 7.4 — Rate Limiting & Security
**Açıklama:** API güvenliği
**Priority:** HIGH
**Zorluk:** Orta
**Bağımlı:** 5.2, 5.3
**MVP:** ✅ Evet

- [ ] Supabase RLS tüm tablolarda aktif
- [ ] API routes için rate limiting (Vercel Edge Middleware)
- [ ] Input validation (zod ile)
- [ ] SQL injection önlemi (Supabase SDK kullan, raw query yok)

---

# PHASE 8 — FUTURE FEATURES

## v2.0 ve Sonrası

---

### [ ] 8.1 — Klan / Grup Sistemi
**Açıklama:** Arkadaş grupları, grup istatistikleri
**Priority:** LOW
**Zorluk:** Yüksek
**Bağımlı:** 5.6
**MVP:** Hayır

---

### [ ] 8.2 — Ranked Mode
**Açıklama:** Puanlı turnuva, ELO sistemi
**Priority:** LOW
**Zorluk:** Yüksek
**Bağımlı:** 5.5
**MVP:** Hayır

---

### [ ] 8.3 — Custom Kategoriler
**Açıklama:** Oyuncular kendi kategori + item listelerini oluşturabilir
**Priority:** MEDIUM
**Zorluk:** Orta
**Bağımlı:** 2.1
**MVP:** Hayır

---

### [ ] 8.4 — Spectator Mode
**Açıklama:** Oyuna izleyici olarak katıl, oy ver
**Priority:** LOW
**Zorluk:** Orta
**Bağımlı:** 2.4
**MVP:** Hayır

---

### [ ] 8.5 — Streamer Mode
**Açıklama:** Twitch/YouTube entegrasyonu, chat'ten oyuncu al
**Priority:** MEDIUM
**Zorluk:** Yüksek
**Bağımlı:** 8.4
**MVP:** Hayır

---

### [ ] 8.6 — Gelir Modeli Altyapısı
**Açıklama:** Premium özellikler için altyapı
**Priority:** LOW
**Zorluk:** Yüksek
**Bağımlı:** 7.1
**MVP:** Hayır

- [ ] Premium oda (reklamsız, özel kategoriler)
- [ ] Kozmetik paketleri (avatar çerçevesi, emote)
- [ ] Seasonal content packs

---

### [ ] 8.7 — React Native / Expo Native App
**Açıklama:** Web'den native app'e geçiş
**Priority:** LOW
**Zorluk:** Çok Yüksek
**Bağımlı:** MVP tamamlandıktan sonra
**MVP:** Hayır

---

### [ ] 8.8 — Admin Panel
**Açıklama:** İçerik yönetimi, oyun istatistikleri
**Priority:** LOW
**Zorluk:** Orta
**Bağımlı:** 2.1
**MVP:** Hayır

---

---

## EKSİK GÖRDÜĞÜM NOKTALAR

### 1. Timer Race Condition Derinliği
Prompt'ta "timer dolunca" deniyor ama "tüm oyuncular oy verdiyse erkenden biter" özelliği net değil. MVP'de karar verilmeli: timer her zaman tam süre bekler mi, yoksa tüm oylar gelince erken mi biter?

**Öneri:** MVP'de tüm oylar gelince erken bitir, çünkü bu oyun hissini hızlandırır.

### 2. Beraberlik Durumu Detayları
%50-%50 oy beraberliğinde kimse puan alamaz deniyor — ama o matchup'ta hangi item ilerler? Random mı, A mı, önceki round winner mı?

**Öneri:** Beraberlikte coin flip ile random seçim → bracket ilerler.

### 3. Oyuncu Elenmesi vs Bracket İlerlemesi
Turnuva bracket'ı item'ları elerken oyuncuların puanlaması farklı bir mekanizma. Oyuncu elenmez, sadece puan kazanamaz. Bu net olmalı.

**Öneri:** Tüm oyuncular tüm turlarda oynamaya devam eder, sadece puanlar birikir.

### 4. Item Sayısı Esnekliği
64 item bracket'ı söyleniyor ama MVP'de 8 item'la başlamak daha mantıklı. 64 item'dan bracket üretmek ve yönetmek çok karmaşık.

**Öneri:** MVP: 8 item bracket (3 round = 8→4→2→Final). Sonra 16, 32, 64 ekle.

### 5. Minimum Oyuncu Sayısı
2 kişiyle oyunun "çoğunluk" mekaniği anlamsızlaşır. 2 kişi oynarsa her zaman %50-%50 veya %100-%0 olur.

**Öneri:** Minimum 3 oyuncu, lobbyda bu kontrol yapılsın.

---

## HIZLI BAŞLANGIÇ: İLK 10 TASK SIRASI

```
Hafta 1:
1. Supabase proje kur + tablolar (1.1, 1.4)
2. Next.js scaffold + paketler (1.2, 1.3)
3. Auth: guest + google login (5.1, 4.3)
4. Oda oluşturma + katılma (2.3, 2.4)
5. Lobby realtime oyuncu listesi (2.5)

Hafta 2:
6. İçerik seed: 3 kategori, 8'er item (2.1)
7. Bracket generator fonksiyonu + testler (2.2)
8. Timer sistemi (client-trigger yaklaşım) (3.1, 5.4)
9. Oylama ekranı + vote submission (2.7, 4.6)
10. Sonuç ekranı + bracket progression (2.8, 2.9, 4.7)
```

---

*MVP = tüm Phase 1–5 CRITICAL task'lar tamamlandığında.*
*Hedef süre: 2 hafta yoğun vibe coding.*
