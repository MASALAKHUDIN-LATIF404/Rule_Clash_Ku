# Rule_Clash_Ku

Kumpulan file `rule-providers` berformat YAML untuk **Clash / Mihomo / OpenClash**. Semua file dapat langsung dipakai menggunakan URL raw GitHub dari branch `main`.

## Daftar Rule Set

| File | Behavior | Entri | Keterangan |
| --- | --- | ---: | --- |
| [anti-ad-clash-ku.yaml](anti-ad-clash-ku.yaml) | `domain` | 94.849 | Pemblokiran iklan & pelacak (sumber: [anti-AD](https://github.com/privacy-protection-tools/anti-AD), ver. `20250811024702`) |
| [rule_bank-id.yaml](rule_bank-id.yaml) | `domain` | 109 | Domain perbankan Indonesia (nasional, syariah, digital, BPD, & bank asing di Indonesia) |
| [rule_direct.yaml](rule_direct.yaml) | `classical` | 27 | Aturan direct untuk WhatsApp & sejumlah `DST-PORT` |
| [rule_falsepositive.yaml](rule_falsepositive.yaml) | `classical` | 4 | Pengecualian false positive (`ipv4.google.com`, `ipv6.google.com`, `ds.metric.gstatic.com`, `v4.metric.gstatic.com`) |
| [rule_games.yaml](rule_games.yaml) | `domain` | 653 | Daftar domain game dari [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data/category-games) |
| [rule_gaming.yaml](rule_gaming.yaml) | `classical` | 400 | Domain & IP game populer (MLBB, Free Fire, PUBG, Roblox, CoD, CoC, Steam, Riot Games, Epic Games, PlayStation, Xbox, Genshin Impact, dll.) |
| [rule_indo.yaml](rule_indo.yaml) | `classical` | 200 | Layanan streaming Indonesia (Mola TV, Netflix, Disney+, Spotify, Vidio, Viu, beIN Sports, UseeTV, DensTV, MNC Now, Vision+, WeTV, LiveTVGO, Bilibili), marketplace, e-wallet, & TLD `.id` |
| [rule_lancidr.yaml](rule_lancidr.yaml) | `ipcidr` | 18 | Blok IP LAN, lokal, & reserved (IPv4 & IPv6) |
| [rule_metaverse.yaml](rule_metaverse.yaml) | `domain` | 395 | Domain ekosistem Facebook/Meta dari [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data/facebook) |
| [rule_nsfw.yaml](rule_nsfw.yaml) | `domain` | 369.125 | Daftar domain konten NSFW/dewasa (~9,3 MB) |
| [rule_playstore.yaml](rule_playstore.yaml) | `domain` | 5 | Domain trafik Google Play Store |
| [rule_porn.yaml](rule_porn.yaml) | `domain` | 6.263 | Daftar domain konten dewasa dari [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data/category-porn) |
| [rule_portgames.yaml](rule_portgames.yaml) | `classical` | 23.366 | Daftar `DST-PORT` game & Discord UDP (MLBB, Free Fire, PUBGM, Genshin Impact, CODM, AOV, CoC, Wild Rift, Dota 2, FIFA, Steam, Xbox, Blizzard, EA Games, dll.) |
| [rule_sosmed.yaml](rule_sosmed.yaml) | `classical` | 232 | Media sosial & IP terkait (Facebook, Instagram, WhatsApp, Twitter, TikTok, Reddit, Pinterest, LinkedIn, Douyin, Weibo, VK, dll.) |
| [rule_streaming.yaml](rule_streaming.yaml) | `classical` | 474 | Layanan streaming internasional (YouTube, Twitch, HBO, Hulu, Amazon Video, Apple TV, Dailymotion, Deezer, SoundCloud, AbemaTV, iQIYI, Nimo TV, Bigo TV, dll.) |
| [rule_tiktok.yaml](rule_tiktok.yaml) | `domain` | 22 | Domain TikTok dari [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data/tiktok) |
| [rule_umum.yaml](rule_umum.yaml) | `classical` | 34 | Daftar `DST-PORT` umum (FTP, SSH, Telnet, DNS, HTTP/HTTPS, email, DoT, dll.) |
| [rule_youtube.yaml](rule_youtube.yaml) | `domain` | 176 | Domain YouTube dari [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data/youtube) |

## Contoh Penggunaan

Tambahkan konfigurasi berikut pada file config Clash / Mihomo Anda, lalu sesuaikan nama grup proxy (`DIRECT`, `REJECT`, `PROXY`, `GAMING`, dll.) dengan konfigurasi masing-masing:

```yaml
rule-providers:
  lancidr:
    type: http
    behavior: ipcidr
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_lancidr.yaml"
    path: ./rule_provider/rule_lancidr.yaml
    interval: 86400

  falsepositive:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_falsepositive.yaml"
    path: ./rule_provider/rule_falsepositive.yaml
    interval: 86400

  anti-ad:
    type: http
    behavior: domain
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/anti-ad-clash-ku.yaml"
    path: ./rule_provider/anti-ad-clash-ku.yaml
    interval: 86400

  bank-id:
    type: http
    behavior: domain
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_bank-id.yaml"
    path: ./rule_provider/rule_bank-id.yaml
    interval: 86400

  direct:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_direct.yaml"
    path: ./rule_provider/rule_direct.yaml
    interval: 86400

  indo:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_indo.yaml"
    path: ./rule_provider/rule_indo.yaml
    interval: 86400

  gaming:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_gaming.yaml"
    path: ./rule_provider/rule_gaming.yaml
    interval: 86400

  portgames:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_portgames.yaml"
    path: ./rule_provider/rule_portgames.yaml
    interval: 86400

  streaming:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_streaming.yaml"
    path: ./rule_provider/rule_streaming.yaml
    interval: 86400

  sosmed:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/eksa-arifa/Rule_Clash_Ku/main/rule_sosmed.yaml"
    path: ./rule_provider/rule_sosmed.yaml
    interval: 86400

rules:
  - RULE-SET,lancidr,DIRECT,no-resolve
  - RULE-SET,falsepositive,DIRECT
  - RULE-SET,anti-ad,REJECT
  - RULE-SET,bank-id,DIRECT
  - RULE-SET,direct,DIRECT
  - RULE-SET,indo,DIRECT
  - RULE-SET,gaming,GAMING
  - RULE-SET,portgames,GAMING
  - RULE-SET,streaming,STREAMING
  - RULE-SET,sosmed,SOSMED
  - MATCH,PROXY
```

## Catatan

- Pastikan nilai `behavior` (`domain`, `ipcidr`, atau `classical`) sesuai dengan tabel di atas agar rule dapat dimuat dengan benar oleh Clash / Mihomo.
- Tempatkan `rule_falsepositive.yaml` **sebelum** rule pemblokiran iklan (`anti-ad-clash-ku.yaml`).
- `rule_nsfw.yaml` berukuran sekitar **9,3 MB** (369.125 entri); gunakan dengan mempertimbangkan kapasitas memori perangkat. Jika membutuhkan daftar yang lebih ringan, gunakan `rule_porn.yaml` (6.263 entri).
- Untuk file bertanda `# Mulai baris ini kebawah bisa di edit/hapus`, isi di bawah komentar tersebut dapat disesuaikan sendiri bila di-fork.

## Sumber Referensi

- [privacy-protection-tools/anti-AD](https://github.com/privacy-protection-tools/anti-AD)
- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)
