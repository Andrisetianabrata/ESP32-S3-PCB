# ESP32-S3 PCB

Board audio I/O berbasis **ESP32-S3-WROOM-1U** dengan display TFT + encoder,
dirancang di **KiCad 10** untuk fabrikasi **JLCPCB**.

## Galeri

### Schematic

![Schematic root](docs/images/schematic-root.png)

![Schematic audio](docs/images/schematic-audio.png)

### PCB Layout (top view)

![PCB top view](docs/images/pcb-top.svg)

F.Cu. Zone: GND 1 zone (F.Cu+B.Cu), +3V3 10 zone, +5V 4 zone, Net-(D1-A1) 1 zone (semua di F.Cu kecuali GND). Clearance zone 0,1 mm, min thickness 0,25 mm.

![PCB copper F.Cu](docs/images/pcb-copper-top.svg)

Belakang: B.Cu, B.Mask, B.SilkS. Tidak ada komponen di sisi belakang.

![PCB bottom view](docs/images/pcb-bottom.svg)

### 3D View

![Board 3D view](docs/images/board-3d.png)

![Board 3D back view](docs/images/board-3d-back.png)

Render depan dan belakang dari mesh STL board, termasuk zone, track, pad, dan silkscreen kedua sisi. Model 3D J1, J6, J8 belum ada di library 3D KiCad.

## Ringkasan

- MCU/module: ESP32-S3-WROOM-1U (U1)
- Audio ADC: PCM1808 ×2 (U3, U4)
- Audio DAC: PCM5102A ×2 (U6, U7)
- Regulator 3V3: AP2112K-3.3 (U2), proteksi USB: USBLC6-2SC6 (U5)
- USB-C: HRO TYPE-C-31-M-12 (J1)
- Audio in/out: JST GH BM03B-GHS-TBT 1×03 (J2–J5: CH1, CH2, IN1, IN2)
- Power input & LED: terminal block Xinya XY308-2.54-2P (J6, J8)
- Display header: pin header 1×12 (J7, "TFT+ENC 12PIN")
- Lainnya: UART header 1×04 (J9), tombol B3U-1000P (SW1, SW2), LED 0603 (D2)

## Spesifikasi Board

| Parameter | Nilai |
|---|---|
| Dimensi | 90,8 × 43,5 mm |
| Corner radius | 3 mm |
| Layer | 2 (F.Cu / B.Cu) |
| Ketebalan | 1,0 mm (core FR4 0,91 mm, copper 0,035 mm per sisi) |
| Zone | 16 zone: GND 1 zone (F.Cu+B.Cu), +3V3 10 zone, +5V 4 zone, Net-(D1-A1) 1 zone (F.Cu); clearance 0,1 mm, min thickness 0,25 mm |
| Fabrikasi | JLCPCB |
| Mounting hole | H1–H4, drill 2,2 mm (M2), inset 3,5 mm dari tepi |
| Jarak antar mounting hole | 83,8 × 36,5 mm |

## Design Rules (minimum JLCPCB)

| Constraint | Nilai |
|---|---|
| Min clearance | 0,127 mm |
| Min trace width | 0,127 mm |
| Min via size (pad) | 0,5 mm |
| Min drill (semua lubang) | 0,3 mm |
| Min hole-to-hole | 0,2 mm |

## Pin Header Display (J7)

Urutan pin pada header 12 pin menurut schematic saat ini:

| Pin | Net |
|---|---|
| 1 | +3V3 (VCC) |
| 2 | GND |
| 3 | SCL (DISP_SCL) |
| 4 | SDA (DISP_SDA) |
| 5 | RES (DISP_RES) |
| 6 | DC (DISP_DC) |
| 7 | CS (DISP_CS) |
| 8 | BLK (DISP_BLK) |
| 9 | A (ENC_A) |
| 10 | B (ENC_B) |
| 11 | PUSH (ENC_PUSH) |
| 12 | K0 (KEY0) |

> **Catatan:** dokumentasi modul EasyWare menunjukkan pin pertama (paling kiri)
> adalah GND dan pin kedua VCC, kebalikannya dengan pin 1/pin 2 di atas.
> Verifikasi dan tukar pin 1–2 bila perlu sebelum fabrikasi.

## Struktur Project

```
esp32.kicad_pro      Project KiCad (design rules & setup)
esp32.kicad_sch      Root schematic (ESP32-S3, power, USB)
audio.kicad_sch      Sub-schematic audio (PCM1808 & PCM5102A)
esp32.kicad_pcb      PCB layout
BOM-LCSC.csv         BOM dengan part LCSC terpilih
production/
  BOM-fabrikasi.csv  BOM format portal JLCPCB (kolom LCSC terisi)
docs/images/         Gambar schematic, PCB, dan 3D untuk README ini
libs/
  pcm1808.kicad_sym  Symbol library PCM1808 (perlu didaftarkan di sym-lib-table)
```

## Software

- **KiCad 10.0** (`kicad-cli` untuk ERC/DRC/export)
- **Konnect-EDA** (plugin KiCad + MCP server) untuk edit schematic/PCB
  secara terprogram dengan IPC API aktif

## Catatan Pengerjaan

- Placement dan routing selesai; DRC terakhir: 0 error, 0 unconnected.
  Reference dan Value hanya tampil untuk IC/MCU (U1–U8) di silkscreen.
- BOM sudah dilengkapi part LCSC yang ready stok (lihat `BOM-LCSC.csv`,
  bukti sourcing di `.konnect/part_evidence.json`).
- Board tersimpan saat ini 2 layer, 1,0 mm. Layer dalam In1/In2 yang sempat
  ditambahkan hilang saat board disimpan ulang di KiCad karena physical
  stackup masih 2 layer. Atur ulang di Board Setup bila targetnya 4 layer.
- Model 3D untuk J1 (USB-C HRO) dan J6/J8 (terminal block Xinya) belum
  tersedia di library 3D resmi KiCad; path referensinya sudah standar
  (`${KICAD10_3DMODEL_DIR}/...`) dan akan tampil otomatis bila file
  STEP-nya ditambahkan.
- Library symbol `pcm1808` ada di `libs/` tetapi belum terdaftar
  (warning `lib_symbol_issues` pada U3/U4): daftarkan dengan nickname
  `pcm1808` ke `libs/pcm1808.kicad_sym`.
