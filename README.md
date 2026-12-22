# iDea.Kode.Soft | Ada Hybrid Lab

**Independent AI Research & Experimental Software Engineering**



*Powered by curiosity. Driven by evidence.*



`Local AI` · `Cloud AI` · `Multi-Agent Systems` · `Context Engineering` · `Reproducible Research`

---

## 🇬🇧 About us

Ada Hybrid Lab is an independent research initiative exploring the practical capabilities of local and cloud-based artificial intelligence, intelligent agent collaboration, and reproducible evaluation methodologies.



The initiative grew out of the collaboration between a technology enthusiast without formal AI research training and AI assistants. What began as curiosity about artificial intelligence gradually evolved into an experimental research environment.



Our motivation is not to reinvent existing research, but to understand technology through direct experimentation, independent verification, and practical application.

### Aurora – Our experimental architecture

Aurora explores how language models can become reliable, context-aware, and collaborative agents through a structured working environment.



Our architecture investigates eight complementary layers:

| Layer     | Purpose                               |
| --------- | ------------------------------------- |
| SOUL      | Identity and behavioural principles   |
| ROLE      | Responsibilities and authority        |
| SKILLS    | Professional methodologies            |
| KNOWLEDGE | Domain-specific information           |
| MEMORY    | Persistence and continuity            |
| TOOLS     | Controlled execution capabilities     |
| GUARD     | Deterministic security and governance |
| REVIEW    | Independent quality assurance         |

### Research areas

- Local and cloud-based language models.
- Hybrid and multi-agent architectures.
- Context engineering and professional agent onboarding.
- Persistent memory and model-independent agent identities.
- Controlled code execution and autonomous error correction.
- Reasoning efficiency and computational resource optimisation.
- Reproducible benchmarks and independent verification.

### Our research hypothesis

**The capabilities of a language model and the practical competence of an intelligent agent are not the same.**



We investigate whether smaller language models, supported by structured knowledge, professional skills, controlled tools and independent verification, can perform selected professional tasks as reliably as larger models.



We distinguish between three levels of evaluation:

1. **Model performance:** speed, stability, compatibility and resource consumption.
2. **Agent competence:** understanding, reasoning, knowledge application and professional task execution.
3. **System reliability:** collaboration, verification, security, error detection and recovery.

### Research principles

- Hypotheses are not results.
- Model-generated claims are not execution evidence.
- Successful tests do not automatically prove correctness.
- Negative results are valuable research data.
- Reproducibility matters more than impressive demonstrations.
- Human oversight and deterministic security remain essential.

### Current status

Aurora is an experimental research environment under active development. Preliminary investigations include model benchmarking, professional agent onboarding, persistent memory, isolated code execution and automated self-correction.



Our findings, methodologies and reproducible experimental materials are intended for public release as the research progresses.



We welcome constructive criticism, independent replication and knowledge sharing.


### Published exploratory studies

- [**AURORA — The Genesis Test / Pilot 001**](research/aurora/genesis-test/pilot-001/) — a Hungarian-language philosophical evaluation of five online AI services, with original prompt, available response texts, scoring and limitations. English summary; no English-language rerun.

### Aurora Benchmark

[**Aurora Benchmark — source, methodology and experimental results**](https://github.com/ideakodesoft-ai-lab/aurora-benchmark)

Our dedicated benchmark repository is currently private while we prepare and review the v1.0-rc2 experimental release. Public access is planned after verification.

### Current hardware and execution environment

Configuration recorded on 21 December 2026.

| Component | Specification |
| --- | --- |
| CPU | Intel Core i5-14600K — 14 physical cores, 20 logical processors |
| Motherboard | ASUS ROG STRIX B760-F GAMING WIFI |
| Host RAM | 32 GiB DDR5-5200 — 2 × 16 GiB Kingston KF552C40-16 |
| GPU 1 | NVIDIA GeForce RTX 4070 SUPER — 12 GB nominal VRAM, 12,282 MiB reported; 245 W power limit |
| GPU 2 | NVIDIA GeForce RTX 3070 — 8 GB nominal VRAM, 8,192 MiB reported; 220 W power limit |
| GPU memory | 20 GB nominal combined capacity across two discrete GPUs; not unified memory |
| NVMe SSD 1 | ADATA LEGEND 840 — 476.9 GiB reported capacity |
| NVMe SSD 2 | Corsair MP600 CORE XT — 931.5 GiB reported capacity |
| SATA SSD | Kingston SA400S37480G — 447.1 GiB reported capacity |
| Host OS | Microsoft Windows 11 Pro — build 26300 |
| Linux environment | Ubuntu 24.04.5 LTS on WSL2, x86_64 |
| Linux kernel | 6.18.58.1-microsoft-standard-WSL2 |
| WSL resources | 20 logical CPUs, 15 GiB RAM visible to Linux, 4 GiB swap |
| NVIDIA driver | 621.47 |
| Inference runtime | llama.cpp 1.2.0-dev, build 13465, commit `42d85ab2d`; GNU 13.3.0 |
| Engineering test runtime | Python 3.12.3, SQLite 3.45.1 |

The storage capacities are the values reported by the host, converted to GiB using the Windows PowerShell binary gigabyte unit. GPU power limits are configured limits reported by NVIDIA-SMI, not measured power consumption. Models may be split across GPUs; exact placement, quantisation, context length, runtime options and measurement conditions belong to each individual experiment. GPU energy measurements do not represent total system energy.

### Support the lab / Hardware goal

Ada Hybrid Lab is an independent research initiative. We work with the hardware we have: a dual-GPU test machine with an RTX 4070 SUPER (12 GB) and an RTX 3070 FE (8 GB). We aim to publish the hardware configuration, model versions, inference settings, methodology and measurement limitations alongside every research result.

Our current hardware goal is a **Mac mini with at least 32 GB of unified memory**, or an equivalent Apple Silicon system. It would enable us to investigate reproducibility across Linux/NVIDIA and macOS/Apple Silicon, compare GGUF and MLX inference, and extend our Hungarian dialogue, reasoning, software engineering and agent collaboration benchmarks. Actual model fit depends on quantisation, context length and runtime overhead; no specific model configuration is guaranteed.

Contributions towards that goal, used Apple Silicon hardware or external NVMe storage would be gratefully received. Supporters may be acknowledged with their consent, and experiments using donated equipment will be identified as such.

**Research independence is non-negotiable:** support does not grant influence over the methodology, model rankings or published findings. Negative results are data, not a disappointment.

A funding or contact link will be added once the appropriate channel is configured. No payment channel has been configured in this repository yet.

---

## 🇭🇺 Rólunk

Az Ada Hybrid Lab egy független kutatási kezdeményezés, amely a lokális és felhőalapú mesterséges intelligencia gyakorlati képességeit, az intelligens ágensek együttműködését és a reprodukálható értékelési módszertanokat vizsgálja.



A kezdeményezés egy formális MI-kutatói előképzettséggel nem rendelkező technológiai érdeklődő és mesterséges intelligencián alapuló asszisztensek együttműködéséből született. Ami kezdetben egyszerű kíváncsiság volt, fokozatosan kísérleti kutatási környezetté fejlődött.



Célunk nem a már létező kutatások újrafeltalálása, hanem a technológia megértése saját kísérleteken, független ellenőrzésen és gyakorlati alkalmazáson keresztül.

### Aurora – Kísérleti architektúránk

Az Aurora azt vizsgálja, hogyan válhatnak a nyelvi modellek strukturált munkakörnyezetben megbízható, kontextusérzékeny és együttműködésre képes intelligens ágensekké.



Architektúránk nyolc egymást kiegészítő réteget vizsgál:

| Réteg     | Feladat                                |
| --------- | -------------------------------------- |
| SOUL      | Identitás és viselkedési alapelvek     |
| ROLE      | Felelősség és hatáskör                 |
| SKILLS    | Szakmai módszertan                     |
| KNOWLEDGE | Szakterületi tudás                     |
| MEMORY    | Perzisztencia és folytonosság          |
| TOOLS     | Ellenőrzött végrehajtási képességek    |
| GUARD     | Determinisztikus biztonság és kontroll |
| REVIEW    | Független minőségbiztosítás            |

### Kutatási területeink

- Lokális és felhőalapú nyelvi modellek.
- Hibrid és többágenses architektúrák.
- Kontextustervezés és az ágensek szakmai felkészítése.
- Perzisztens memória és modellfüggetlen ágensidentitás.
- Ellenőrzött kódvégrehajtás és autonóm hibajavítás.
- Következtetési hatékonyság és erőforrás-optimalizálás.
- Reprodukálható benchmarkok és független ellenőrzés.

### Kutatási hipotézisünk

**A nyelvi modell képességei és az intelligens ágens gyakorlati kompetenciája nem azonosak.**



Azt vizsgáljuk, hogy a kisebb nyelvi modellek strukturált tudással, szakmai készségekkel, ellenőrzött eszközhasználattal és független minőségbiztosítással támogatva képesek-e bizonyos szakmai feladatokat a nagyobb modellekhez hasonló megbízhatósággal ellátni.



Három különálló értékelési szintet alkalmazunk:

1. **Modellteljesítmény:** sebesség, stabilitás, kompatibilitás és erőforrásigény.
2. **Ágenskompetencia:** megértés, következtetés, tudásalkalmazás és szakmai feladatvégzés.
3. **Rendszermegbízhatóság:** együttműködés, ellenőrzés, biztonság, hibafelismerés és helyreállítás.

### Kutatási alapelveink

- A hipotézis nem eredmény.
- A modell állítása nem végrehajtási bizonyíték.
- A sikeres teszt nem feltétlenül bizonyítja a helyes működést.
- A negatív eredmény ugyanolyan értékes kutatási adat, mint a pozitív.
- A reprodukálhatóság fontosabb a látványos demonstrációnál.
- Az emberi felügyelet és a determinisztikus biztonsági kontroll nélkülözhetetlen.

### Aktuális állapot

Az Aurora aktív fejlesztés alatt álló kísérleti kutatási környezet. Előzetes vizsgálataink kiterjednek a modellek összehasonlítására, az ágensek szakmai felkészítésére, a perzisztens memóriára, az izolált kódvégrehajtásra és az automatizált önkorrekcióra.



Kutatási eredményeinket, módszertanunkat és reprodukálható kísérleti anyagainkat a kutatás előrehaladtával nyilvánosan tervezzük közzétenni.



Szívesen fogadjuk a konstruktív kritikát, a független reprodukciót és a szakmai tudásmegosztást.


### Publikált feltáró vizsgálatok

- [**AURORA — The Genesis Test / Pilot 001**](research/aurora/genesis-test/pilot-001/) — öt online AI-szolgáltatás magyar nyelvű filozófiai pilotja, az eredeti prompttal, a rendelkezésre álló válaszszövegekkel, értékeléssel és korlátokkal. Angol összefoglaló; angol újrafuttatás nem történt.

### Aurora Benchmark

[**Aurora Benchmark — forráskód, módszertan és kísérleti eredmények**](https://github.com/ideakodesoft-ai-lab/aurora-benchmark)

A benchmark külön repositoryja jelenleg privát, amíg a v1.0-rc2 kísérleti kiadást előkészítjük és ellenőrizzük. A nyilvános hozzáférést az ellenőrzés után tervezzük.

### Jelenlegi hardver- és futtatási környezet

A 2026. december 21-én lekérdezett konfiguráció.

| Komponens | Specifikáció |
| --- | --- |
| Processzor | Intel Core i5-14600K — 14 fizikai mag, 20 logikai processzor |
| Alaplap | ASUS ROG STRIX B760-F GAMING WIFI |
| Gazdagép memóriája | 32 GiB DDR5-5200 — 2 × 16 GiB Kingston KF552C40-16 |
| GPU 1 | NVIDIA GeForce RTX 4070 SUPER — névlegesen 12 GB VRAM, lekérdezve 12 282 MiB; 245 W teljesítménylimit |
| GPU 2 | NVIDIA GeForce RTX 3070 — névlegesen 8 GB VRAM, lekérdezve 8192 MiB; 220 W teljesítménylimit |
| GPU-memória | Összesen névlegesen 20 GB két különálló videókártyán; nem egyesített memória |
| NVMe SSD 1 | ADATA LEGEND 840 — lekérdezett kapacitás: 476,9 GiB |
| NVMe SSD 2 | Corsair MP600 CORE XT — lekérdezett kapacitás: 931,5 GiB |
| SATA SSD | Kingston SA400S37480G — lekérdezett kapacitás: 447,1 GiB |
| Gazdagép operációs rendszere | Microsoft Windows 11 Pro — build 26300 |
| Linux-környezet | Ubuntu 24.04.5 LTS WSL2 alatt, x86_64 |
| Linux-kernel | 6.18.58.1-microsoft-standard-WSL2 |
| WSL erőforrásai | 20 logikai CPU, Linux számára látható 15 GiB RAM, 4 GiB swap |
| NVIDIA-driver | 621.47 |
| Modellfuttató motor | llama.cpp 1.2.0-dev, build 13465, commit `42d85ab2d`; GNU 13.3.0 |
| Mérnöki tesztkörnyezet | Python 3.12.3, SQLite 3.45.1 |

A háttértárak kapacitása a gazdagép lekérdezéséből származik; a Windows PowerShell bináris gigabájt egységének megfelelően GiB-ban szerepel. A GPU-k teljesítménylimitje az NVIDIA-SMI által jelentett beállított korlát, nem mért fogyasztás. A modellek eloszthatók a két GPU között; a pontos elosztás, kvantálás, kontextusméret, futtatási beállítások és mérési feltételek az egyedi kísérletek dokumentációjához tartoznak. A GPU-k energiaigénye nem azonos a számítógép teljes fogyasztásával.

### Támogasd a labort / Hardvercél

Az Ada Hybrid Lab független kutatási kezdeményezés. A rendelkezésünkre álló hardveren dolgozunk: jelenleg egy RTX 4070 SUPER (12 GB) és egy RTX 3070 FE (8 GB) kártyával szerelt tesztgépen. Célunk, hogy minden publikált eredményhez mellékeljük a hardverkonfigurációt, a modellverziókat, a futtatási beállításokat, a módszertant és a mérés korlátait.

Aktuális hardvercélunk egy **legalább 32 GB egyesített memóriájú Mac mini**, vagy egy ezzel egyenértékű Apple Silicon rendszer. Ez lehetővé tenné a Linux/NVIDIA és a macOS/Apple Silicon platformok közötti reprodukálhatóság vizsgálatát, a GGUF és MLX futtatás összehasonlítását, valamint magyar nyelvű párbeszéd-, következtetési, szoftvermérnöki és ágens-együttműködési tesztjeink bővítését. A modellek tényleges memóriaigénye a kvantálástól, a kontextusmérettől és a futtatókörnyezet többletigényétől függ; konkrét modellkonfiguráció futtathatóságát előre nem garantáljuk.

Hálásan fogadunk a célhoz nyújtott anyagi hozzájárulást, használt Apple Silicon hardvert vagy külső NVMe tárolót. Támogatóinkat hozzájárulásukkal tüntetjük fel, a felajánlott hardveren végzett méréseket külön jelöljük.

**Kutatói függetlenségünk nem képezi alku tárgyát:** a támogatás nem biztosít befolyást a módszertanra, a modellek értékelésére vagy a publikált eredményekre. A negatív eredmény adat — nem csalódás.

A támogatási vagy kapcsolattartási linket a megfelelő csatorna beállítása után helyezzük el. Ebben a repositoryban még nincs konfigurált fizetési csatorna.

---

### Human curiosity. Artificial intelligence. Shared progress.

**iDea.Kode.Soft — Ada Hybrid Lab**



*Est. 2026 · Hungary 🇭🇺*



🖤 🤍 ♥️ 👨‍🌾 💜 🟦 🤖 🩶 🛡️
