# Agent-Tabanlı Dünya Simülasyonu — Tasarım ve Mimari

> İlk insandan başlayıp adım adım çoğalan, LLM/heuristic agent'larla işleyen bir dünya
> simülasyonu. Bu doküman modeli, mimariyi ve Kubernetes ile dağıtık ölçekleme yol haritasını
> tanımlar. Çalışan referans uygulama: [`mmerts/Simulation`](https://github.com/mmerts/Simulation).

## 1. Amaç ve Kapsam

Küçük bir **kurucu insan kohortundan** ("ilk insanlar") başlayıp, her bireyin **algı → karar →
eylem** döngüsüyle hayatta kaldığı ve üreyerek çoğaldığı bir agent-tabanlı model (ABM).
Hedefler:

1. Popülasyonun zaman içinde **kendiliğinden** (senaryosuz, agent davranışından) büyümesi.
2. Kararların **takılıp çıkarılabilir** olması: kural-tabanlı (hızlı) **veya** LLM (zengin).
3. Canlı izlenip **müdahale edilebilen** bir "god mode" arayüzü.
4. İleride **Kubernetes** ile yatay ölçekleme (tezin asıl katkısı).

Kapsam dışı (şimdilik): coğrafya/iklim, ekonomi, dil/kültür evrimi — gelecek çalışma.

## 2. Sistem Genel Bakışı

```
            ┌─────────────────────────── Simülasyon Motoru (Python / Mesa 3.x) ──┐
            │  World(Model): grid + yenilenen yiyecek + zamanlama                 │
            │     └─ HumanAgent*: perceive() → Brain.decide() → act()             │
            │            Brain ── HeuristicBrain (hızlı, offline)                 │
            │                  └─ LLMBrain (Claude: tool-use + prompt caching)    │
            └──────────────┬───────────────────────────────────┬─────────────────┘
                           │ state_dict() / god_*()             │ DataCollector
              ┌────────────▼────────────┐            ┌──────────▼───────────┐
              │ FastAPI + WebSocket      │            │ viz.py → population.png
              │ (gerçek-zaman + tanrı)   │            │         world.gif / csv
              └────────────┬────────────┘            └──────────────────────┘
                           │ ws JSON
              ┌────────────▼────────────┐
              │ Tarayıcı (HTML5 Canvas)  │  ← izle + god mode (yiyecek/kıtlık/spawn/smite/incele)
              └──────────────────────────┘
```

## 3. Dünya Modeli

| Bileşen | Tanım |
|---------|-------|
| **Uzay** | `MultiGrid` (W×H), opsiyonel torus (kenarlar sarmal). Hücre başına çok agent. |
| **Kaynak** | Hücre başına `food ∈ [0, food_max]`, her adım lojistik yeniden büyür: `food += r·food_max·(1 − food/food_max)`. Bu, **taşıma kapasitesi** (K) yaratır → S-eğrisi büyüme. |
| **Zaman** | Ayrık adımlar. `model.agents.shuffle_do("step")` (sıra etkisini azaltmak için karıştırılır). |

## 4. Agent

**Durum:** `age, sex ∈ {M,F}, energy, pos, genome, memory(kısa), parents, children, partners`.

**Genom:** `vitality` (ömrü ±%20 etkiler), `wanderlust`. Üremede ebeveyn ortalaması + Gauss
mutasyonu → basit **kalıtım/evrim** sinyali.

**Algı (`Perception`):** görüş menzilindeki yiyecek hücreleri, komşu agent'lar (ve her biriyle
`can_mate`), boş hareket seçenekleri, kendi durumu, son anılar. Brain'e verilen **tek** girdi
budur; karar mantığı dünyadan ayrışır.

**Eylemler:** `MOVE`, `GATHER` (topla+ye), `SEEK_MATE`, `REPRODUCE(target_id)`, `REST`.

**Yaşam döngüsü (bir adım):** yaşlan → metabolizma (enerji düş) → ölüm kontrolü → karar → eylem.

**Üreme:** iki uygun yetişkin (yaş ≥ olgunluk, ≤ doğurganlık üst sınırı, enerji ≥ eşik,
cooldown tamam) komşu olduğunda → çocuk **doğum kuyruğuna** eklenir (iterasyon sırasında
koleksiyon bozulmasın diye), adım sonunda yaratılır. `asexual` modda tek birey tomurcuklanır —
"tek ilk insandan" başlangıcı destekler.

**Ölüm:** enerji ≤ 0 (açlık) veya yaş > ömür olasılıksal (yaşlılık). Ölümler de kuyruğa
alınıp adım sonunda işlenir.

## 5. Karar Motoru (Brain)

Tek sözleşme: `Brain.decide(Perception) -> Action`.

- **HeuristicBrain:** ihtiyaç hiyerarşisi (açlık → yiyecek → üreme → keşif). Deterministik,
  saniyede binlerce karar; **gerçek-zaman oyunun** motoru.
- **LLMBrain (Claude):** algı + anılar → kısa mesaj; Claude **tool-use** ile yapılandırılmış
  `Action` döndürür. Sabit dünya kuralları sistem promptunda **`cache_control` (prompt caching)**
  ile önbelleğe alınır; yalnızca değişen algı gönderilir. Hata/limit → güvenli `REST`.
  Model: `claude-haiku-4-5` (agent başına ucuz/hızlı). Zenginlik ↔ maliyet/gecikme ödünleşimi.

## 6. Görselleştirme ve God Mode

- **Batch (`viz.py`):** `DataCollector` → `population.png` (nüfus + doğum/ölüm), `world.gif`
  (grid + agent animasyonu), `metrics.csv`. Tez/rapor kanıtı.
- **İnteraktif (`serve.py` + `web/`):** FastAPI sim'i asyncio döngüsünde koşturur, her tick
  `state_dict()` JSON'unu WebSocket ile yayınlar; tarayıcı canvas'a çizer. **Tanrı komutları**
  (`god_drop_food`, `god_famine`, `god_spawn`, `god_smite`, `inspect`) adımlar arasında
  uygulanır. İnceleme paneli seçili agent'ın durumu, anıları ve **son karar gerekçesini** gösterir.

## 7. Doğrulama

- **Birim testleri** (`tests/test_model.py`): kuruculardan büyüme, üreme→çocuk(+kalıtım),
  açlık→ölüm, sabit-seed determinizmi, aseksüel tek-kurucu büyüme, tanrı komutları,
  `state_dict`/`inspect` şekli.
- **E2E:** WebSocket istemcisiyle tick akışı + tüm tanrı komutları.
- **Gözlem:** 6 kurucu → ~200 adımda lojistik S-eğrisiyle ~140 nüfusa büyüme.

## 8. Gelecek Çalışma — Kubernetes ile Dağıtık Ölçekleme

LLM-tabanlı agent'lar pahalı/yavaştır; çok-agent'lı dünyalar dağıtık koşum gerektirir. Önerilen
mimari:

1. **Uzamsal bölümleme (sharding):** dünyayı bölgelere böl, her bölge bir **pod**; sınır
   hücrelerinde agent göçü için pod'lar arası mesaj/komşuluk senkronizasyonu.
2. **Karar servisi:** `LLMBrain` kararlarını ayrı bir **Deployment** (HPA ile yatay ölçeklenen)
   olarak ayır; **Anthropic Message Batches API** ile tur başına kararları toplulaştır →
   maliyet ve gecikme düşür.
3. **Durum & dayanıklılık:** dünya durumu için anlık görüntüler (snapshot) → `PersistentVolume`
   / nesne deposu; pod yeniden başlatmada kurtarma.
4. **Gözlemlenebilirlik:** Prometheus metrikleri (nüfus, doğum/ölüm, karar gecikmesi, token
   maliyeti) + Grafana panosu.
5. **Orkestrasyon:** adımları ilerletmek için bir **kontrolcü** (operatör deseni); deney
   parametre süpürmeleri için `Job`/`Argo Workflows`.

Bu, tezin merkezi sorusuna bağlanır: *LLM-agent tabanlı bir dünya simülasyonu Kubernetes
üzerinde nasıl verimli, dayanıklı ve maliyet-bilinçli biçimde ölçeklenir?*
