# Hardware & runtime / Hardver és futtatási környezet

[← Home / Kezdőlap](../README.md)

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

---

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
