# BASELINE GAME DESIGN DOCUMENT (GDD) — VOID WALKER

> **Status Dokumen:** Terkunci (Baseline v1.0)  
> **Tanggal Penguncian:** 7 Desember 2026  

---

## 1. Executive Summary
* **Judul Proyek:** Void Walker
* **Genre:** Souls-like Action RPG (2.5D Open-World)
* **Target Audiens:** Pemain yang menyukai pertarungan *real-time* yang menantang, eksplorasi dunia terbuka, progresi karakter, serta dunia bergaya JRPG klasik (seperti penggemar *Dark Souls*, *Elden Ring*, dan eksplorasi JRPG tradisional).
* **High Concept:** *Void Walker* adalah game *action RPG* dunia terbuka 2.5D di mana seorang pengembara tanpa nama menjelajahi dunia yang sekarat akibat kutukan yang menyebar dan mencari pecahan relik surgawi (*celestial relic*) yang jatuh sembari bertarung melawan musuh yang terkontaminasi secara langsung di dalam dunia.
* **Unique Selling Point (USP):** Menggabungkan pertarungan *real-time* ala *Souls-like* dengan eksplorasi dunia terbuka bergaya JRPG klasik dalam dunia 2.5D persisten, yang berpusat pada kemampuan pamungkas **Void Dimension** yang mengubah dinamika pertarungan sementara dengan memperkuat pemain secara drastis dan melemahkan musuh.

---

## 2. Gameplay & Mechanics

### 2.1 Core Gameplay Loop
`Explore the open world` $\rightarrow$ `Discover landmarks, NPCs, enemies, and hidden paths` $\rightarrow$ `Fight enemies in real time` $\rightarrow$ `Gain EXP and fill the Dark Bar` $\rightarrow$ `Recover resources and upgrade the character` $\rightarrow$ `Confront stronger enemies and bosses` $\rightarrow$ `Obtain relic fragments` $\rightarrow$ `Unlock new areas and continue exploration`

### 2.2 Primary Player Verbs
*Explore, move, attack, dodge, investigate, interact, collect, equip, level up, recover, activate abilities.*

### 2.3 Daftar Fitur Target (MVP) & Aturan Sistem

| ID Fitur | Nama Fitur | Aturan Sistem & Spesifikasi Mekanik |
| :--- | :--- | :--- |
| **F1** | **Eliminating All Enemies & Void Dimension** | • Pemain menggunakan serangan jarak dekat (*light* & *heavy melee*) serta serangan jarak jauh (*ranged*) dan *dodge*.<br>• Mengalahkan musuh memberikan EXP dan mengisi **Dark Bar**.<br>• Saat Dark Bar penuh, pemain dapat mengaktifkan ultimate **Void Dimension** (durasi $\pm 10$ detik) yang menjebak musuh dalam radius tertentu.<br>• Di dalam Void Dimension: *Movement Speed* pemain $\times 2$, *Light Melee Damage* $\times 5$, *Heavy Melee Damage* $\times 4$, *Ranged Damage* $\times 2$, *Melee Attack Speed* $\times 2$, *Ranged Attack Speed* $\times 3$, dan *Movement Speed* musuh berkurang drastis. |
| **F2** | **World Exploration & Relic Fragment Recovery** | • Dunia terbagi atas wilayah saling terhubung (kota, reruntuhan, hutan, *dungeon*, jalur tersembunyi, zona terkontaminasi).<br>• Pertarungan terjadi langsung di area eksplorasi (*seamless*, tanpa transisi arena terpisah).<br>• Pecahan relik (*relic fragments*) dan *key items* menjadi syarat progresi untuk membuka jalur atau wilayah baru. |
| **F3** | **Death, Void Echo & Character Progression** | • EXP digunakan untuk *level up* atribut (*Health*, *Stamina*, *Attack*, *Void Power*).<br>• Saat pemain mati, EXP yang belum terpakai tertinggal di lokasi kematian sebagai **Void Echo**.<br>• Jika pemain mati lagi sebelum mengambil Void Echo, EXP tersebut hilang permanen.<br>• Musuh kembali hidup (*respawn*) saat pemain mati atau beristirahat di *checkpoint*.<br>• Senjata, armor, dan relik memodifikasi atribut serta gaya bertarung (*build*). |
| **F4** | **Entity & Combat AI** | • Implementasi perilaku AI musuh biasa (*Rotborn Reaver*, *Hollow Shepherd*), musuh berat (*Thornhide Brute*), rekan pendamping (*Elara*), serta Boss Area 1 (*Morrana, the Blighted Mother*) lengkap dengan transisi fase dan kemampuan khusus. |

### 2.4 Kondisi Menang & Kalah
* **Win Condition:** Mengumpulkan pecahan relik surgawi yang dibutuhkan, mengalahkan entitas utama yang terkontaminasi, dan mencapai akhir cerita utama.
* **Lose Condition:** Health karakter mencapai `0` (EXP yang belum digunakan tertinggal di titik kematian dan berisiko hilang permanen apabila gagal diambil kembali).

---

## 3. World & Entities

### 3.1 Latar Cerita
Dunia *Void Walker* adalah tanah yang sekarat akibat kutukan misterius setelah sebuah relik surgawi penjaga keseimbangan jatuh dan pecah berkeping-keping. Sang pengembara tanpa nama (*Unknown Dark Knight*) menelusuri reruntuhan kerajaan kuno untuk menyatukan kembali pecahan relik tersebut dan menghadapi makhluk serta dewi kesuburan (*Morrana*) yang telah tercemar kutukan.

### 3.2 Profil Karakter & Entitas
* **Main Character — Unknown Dark Knight (Player):**
  * *Base Stats:* HP `100` | Light Melee `60` (Speed `20`) | Heavy Melee `150` (Speed `8`) | Ranged `40` (Speed `30`) | Move Speed `10`.
  * *Special Ability:* **Void Dimension** (menjebak musuh sekitar selama 10 detik dengan penggandaan *damage* dan kecepatan pemain).
* **Companion NPC — Elara, the Last Acolyte:**
  * *Peran:* Pemandu prolog, penyembuhan dasar, dan pendeteksi jalur tersembunyi.
  * *Special Ability:* **Purification Chant** (melemahkan dan memperlambat musuh terkontaminasi di sekitar).
* **Area 1 Boss — Morrana, the Blighted Mother:**
  * *Peran:* Dewi kesuburan terkontaminasi; HP sangat tinggi, serangan AoE kuat, memanggil akar dan makhluk terkontaminasi.
  * *Special Abilities:* **Mother's Bloom** (masuk Fase 2 saat HP 50%, berubah menjadi wujud pohon raksasa dengan jangkauan dan kecepatan serangan meningkat) & **Withered Blessing** (memunculkan bunga peledak tertunda).
* **Common Enemy — Rotborn Reaver:** Musuh jarak dekat agresif; **Blood Frenzy** (di bawah 30% HP, kecepatan serang meningkat namun pertahanan turun).
* **Common Enemy — Hollow Shepherd:** Musuh proyektil jarak menengah; **Call of the Hollow** (memanggil 2 makhluk kecil saat HP rendah).
* **Heavy Enemy — Thornhide Brute:** Musuh berat dengan HP & pertahanan fisik tinggi; **Thorn Armor** (memantulkan *damage* saat diserang jarak dekat dan masuk mode *enraged*).

---

## 4. Technical Scope & Engine
* **Target Platform:** PC — Steam
* **Engine Pilihan:** Unity *(disesuaikan dengan implementasi proyek)*
```[cite: 11]