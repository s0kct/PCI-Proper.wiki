# Daftar token SPPCI macOS Tahoe

Sumber label adalah PCI-Localizable(2).json. Pemetaan class code berasal dari rekonstruksi SPPCIReporter x86_64 pada macOS Tahoe 26.7.3 (25G342).

Format class code adalah kelas:subkelas:programming interface dalam heksadesimal. `xx` berarti tabel tidak memeriksa programming interface pada entri itu. Pemetaan tipe tidak menjamin perangkat lolos filter visibilitas laporan PCI.

## Tipe hasil klasifikasi otomatis

| Token | Indonesia | English | Deutsch | Keterangan |
|---|---|---|---|---|
| `sppci_3dcontroller` | Pengontrol 3D | 3D Controller | 3D-Controller | `03:02:xx` |
| `sppci_8514controller` | Pengontrol Kompatibel 8514 | 8514-Compatible Controller | 8514-kompatibler Controller | `03:00:01` |
| `sppci_accessbus` | Access.bus | Access.bus | Access.bus | `0C:01:xx` |
| `sppci_ahci` | Pengontrol AHCI | AHCI Controller | AHCI-Controller | `01:06:01` |
| `sppci_ata` | Pengontrol ATA | ATA Controller | ATA-Controller | `01:05:xx` |
| `sppci_atm` | Pengontrol ATM | ATM Controller | ATM-Controller | `02:03:xx` |
| `sppci_audio` | Audio | Audio | Audio | `04:01:xx` |
| `sppci_audiodevice` | Perangkat Audio | Audio Device | Audiogerät | `04:03:xx` |
| `sppci_canbus` | CANbus | CANbus | CANbus | `0C:09:xx` |
| `sppci_cardbusbridge` | Jembatan CardBus | CardBus Bridge | CardBus-Bridge | `06:07:xx` |
| `sppci_computertelephony` | Telefoni Komputer | Computer Telephony | Computertelefonie | `04:02:xx` |
| `sppci_consumerir` | Konsumen IR | Consumer IR | Consumer-IR | `0D:01:xx` |
| `sppci_digitizer` | Perangkat Pendigit (Pena) | Digitizer (Pen) | Digitalisierer (Pen) | `09:01:xx` |
| `sppci_eisabridge` | Jembatan EISA | EISA Bridge | EISA-Bridge | `06:02:xx` |
| `sppci_ethernet` | Pengontrol Ethernet | Ethernet Controller | Ethernet-Controller | `02:00:xx` |
| `sppci_fddi` | Pengontrol FDDI | FDDI Controller | FDDI-Controller | `02:02:xx` |
| `sppci_fibrechannel` | Saluran Fiber | Fibre Channel | Glasfaser | `0C:04:xx` |
| `sppci_floppy_disk` | Pengontrol Disk Floppy | Floppy Disk Controller | Disketten-Controller | `01:02:xx` |
| `sppci_genericgameport` | Pengontrol Port Game Generik | Generic Gameport Controller | Allgemeiner Gameport-Controller | `09:04:00` |
| `sppci_hostbridge` | Jembatan Host | Host Bridge | Host-Bridge | `06:00:xx` |
| `sppci_ide` | Pengontrol IDE | IDE Controller | IDE-Controller | `01:01:xx` |
| `sppci_ieee1394fw` | FireWire IEEE 1394 | IEEE 1394 FireWire | IEEE 1394 FireWire | `0C:00:00` |
| `sppci_ieee1394openhci` | HCI Terbuka IEEE 1394 | IEEE 1394 Open HCI | IEEE 1394 Open HCI | `0C:00:10` |
| `sppci_infiniband` | InfiniBand | InfiniBand | InfiniBand | `0C:06:xx` |
| `sppci_infiniband2pcibridge` | Jembatan Host InfiniBand-ke-PCI | InfiniBand-to-PCI Host Bridge | InfiniBand-to-PCI Host-Bridge | `06:0A:xx` |
| `sppci_ipi_bus` | Pengontrol Bus IPI | IPI Bus Controller | IPI-Bus-Controller | `01:03:xx` |
| `sppci_ipmiblocktransfer` | Transfer Blok IPMI | IPMI Block Transfer | IPMI-Block-Transfer | `0C:07:02` |
| `sppci_ipmikeyboard` | Pengontrol Papan Ketik IPMI | IPMI Keyboard Controller | IPMI-Tastatur-Controller | `0C:07:01` |
| `sppci_ipmismic` | IPMI SMIC | IPMI SMIC | IPMI SMIC | `0C:07:00` |
| `sppci_irda` | IrDA | IrDA | IrDA | `0D:00:xx` |
| `sppci_isabridge` | Jembatan ISA | ISA Bridge | ISA-Bridge | `06:01:xx` |
| `sppci_isdn` | Pengontrol ISDN | ISDN Controller | ISDN-Controller | `02:04:xx` |
| `sppci_keyboard` | Pengontrol Papan Ketik | Keyboard Controller | Tastatur-Controller | `09:00:xx` |
| `sppci_mcabridge` | Jembatan MCA  | MCA Bridge | MCA-Bridge | `06:03:xx` |
| `sppci_modem` | Modem | Modem | Modem | `07:03:xx` |
| `sppci_mouse` | Pengontrol Tetikus | Mouse Controller | Maus-Controller | `09:02:xx` |
| `sppci_multiportserialcontroller` | Pengontrol Seri Multiport | Multiport Serial Controller | Serieller Multiport-Controller | `07:02:xx` |
| `sppci_nubusbridge` | Jembatan NuBus | NuBus Bridge | NuBus-Bridge | `06:06:xx` |
| `sppci_nvme` | Pengontrol NVM Express | NVM Express Controller | NVM Express Controller | `01:08:xx` |
| `sppci_otherbridge` | Perangkat Jembatan Lainnya | Other Bridge Device | Anderes Bridge-Gerät | `06:80:xx` |
| `sppci_othercommunications` | Perangkat Komunikasi Lainnya | Other Communications Device | Anderes Kommunikationsgerät | `07:80:xx` |
| `sppci_otherdisplaycontroller` | Pengontrol Tampilan Lainnya | Other Display Controller | Anderer Monitor-Controller | `03:80:xx` |
| `sppci_othergameport` | Pengontrol Port Game Lainnya | Other Gameport Controller | Anderer Gameport-Controller | `09:04:10` |
| `sppci_otherinput` | Pengontrol Input Lainnya | Other Input Controller | Anderer Eingabe-Controller | `09:80:xx` |
| `sppci_othermassstorage` | Pengontrol Penyimpanan Massa Lainnya | Other Mass Storage Controller | Anderer Massenspeicher-Controller | `01:80:xx` |
| `sppci_othermultimedia` | Multimedia Lainnya | Other Multimedia | Anderes Multimedia | `04:80:xx` |
| `sppci_othernetwork` | Pengontrol Jaringan Lainnya | Other Network Controller | Anderer Netzwerk-Controller | `02:80:xx` |
| `sppci_otherwireless` | Nirkabel Lainnya | Other Wireless | Anderes drahtloses Medium | `0D:80:xx` |
| `sppci_parallelcontroller` | Port Paralel | Parallel Port | Parallelanschluss | `07:01:xx` |
| `sppci_pci2pcibridge` | Jembatan PCI-ke-PCI | PCI-to-PCI Bridge | PCI-zu-PCI-Bridge | `06:04:xx` |
| `sppci_pcmciabridge` | Jembatan PCMCIA | PCMCIA Bridge | PCMCIA-Bridge | `06:05:xx` |
| `sppci_picmg` | PICMG 2.14 Multi Computing | PICMG 2.14 Multi Computing | PICMG 2.14 Multi-Computing | `02:06:xx` |
| `sppci_racewaybridge` | Jembatan RACEway | RACEway Bridge | RACEway-Bridge | `06:08:xx` |
| `sppci_raid` | Pengontrol RAID | RAID Controller | RAID-Controller | `01:04:xx` |
| `sppci_rf` | RF | RF | RF | `0D:10:xx` |
| `sppci_sas` | Pengontrol SAS | SAS Controller | SAS-Controller | `01:07:xx` |
| `sppci_sata` | Pengontrol SATA | SATA Controller | SATA-Controller | `01:06:00` |
| `sppci_scanner` | Pengontrol Pemindai | Scanner Controller | Scanner-Controller | `09:03:xx` |
| `sppci_scsi_bus` | Pengontrol Bus SCSI | SCSI Bus Controller | SCSI-Bus-Controller | `01:00:xx` |
| `sppci_sercos` | Antarmuka SERCOS | SERCOS Interface | SERCOS-Schnittstelle | `0C:08:xx` |
| `sppci_serialcontroller` | Pengontrol Seri | Serial Controller | Serieller Controller | `07:00:xx` |
| `sppci_ssa` | SSA | SSA | SSA | `0C:02:xx` |
| `sppci_stpci2pcibridge` | Jembatan PCI-ke-PCI Semitransparan | Semi-Transparent PCI-to-PCI Bridge | Semi-transparente PCI-zu-PCI-Bridge | `06:09:xx` |
| `sppci_systemmanagementbus` | Bus Manajemen Sistem | System Management Bus | System-Management-Bus | `0C:05:xx` |
| `sppci_tokenring` | Pengendali Cincin Token | Token Ring Controller | TokenRing-Controller | `02:01:xx` |
| `sppci_usb` | Pengontrol USB | USB Controller | USB-Controller | `0C:03:80` |
| `sppci_usbdevice` | Perangkat USB | USB Device | USB-Gerät | `0C:03:FE` |
| `sppci_usbehci` | Pengontrol Host USB yang Ditingkatkan | USB Enhanced Host Controller | USB Enhanced-Host-Controller | `0C:03:20` |
| `sppci_usbopenhost` | Pengontrol Host Terbuka USB | USB Open Host Controller | USB-Open-Host-Controller | `0C:03:10` |
| `sppci_usbuniversal` | Pengontrol Host Universal USB | USB Universal Host Controller | USB-Universal-Host-Controller | `0C:03:00` |
| `sppci_usbxhci` | Pengontrol Host USB yang Dapat Diperpanjang | USB eXtensible Host Controller | USB eXtensible-Host-Controller | `0C:03:30` |
| `sppci_vgacontroller` | Pengontrol Kompatibel VGA | VGA-Compatible Controller | VGA-kompatibler Controller | `03:00:00` |
| `sppci_video` | Video | Video | Video | `04:00:xx` |
| `sppci_worldfip` | Pengontrol WorldFip | WorldFip Controller | WorldFip-Controller | `02:05:xx` |
| `sppci_xgacontroller` | Pengontrol XGA | XGA Controller | XGA-Controller | `03:01:xx` |

## Kasus khusus dan label bus

| Token | Indonesia | English | Deutsch | Keterangan |
|---|---|---|---|---|
| `sppci_displaycontroller` | Pengontrol Tampilan | Display Controller | Monitor-Controller | Kasus khusus saat nilai `device_type` adalah `display`. |
| `sppci_expresscard_name` | ExpressCard | ExpressCard | ExpressCard | Nama tampilan ExpressCard dalam penanganan perangkat ejectable. |
| `sppci_pci_agp` | PCI | PCI | PCI | Label bus yang diterjemahkan sebagai PCI. Tidak ada di tabel klasifikasi class-code build ini. |
| `sppci_pci_device` | PCI | PCI | PCI | Label bus PCI. Bisa dipilih sebagai teks generik untuk tipe, tanpa mengubah class code. |
| `sppci_thunderbolt` | Pengontrol Thunderbolt | Thunderbolt Controller | Thunderbolt-Controller | Kasus khusus Thunderbolt pada fallback perangkat Intel Titan Ridge. |
| `sppci_unknown` | Tidak Diketahui | Unknown | Unbekannt | Fallback klasifikasi ketika kelas atau subkelas tidak dikenali. |

## Label kolom dan properti laporan

| Token | Indonesia | English | Deutsch | Keterangan |
|---|---|---|---|---|
| `sppci_bus` | Bus | Bus | Bus | Label kolom/properti laporan. |
| `sppci_device-id` | ID Perangkat | Device ID | Geräte-ID | Label kolom/properti laporan. |
| `sppci_device_type` | Jenis | Type | Typ | Label kolom/properti laporan. |
| `sppci_driver_installed` | Driver Diinstal | Driver Installed | Treiber installiert | Label kolom/properti laporan. |
| `sppci_link-speed` | Kecepatan Koneksi | Link Speed | Link-Geschwindigkeit | Label kolom/properti laporan. |
| `sppci_link-status` | Status Tautan | Link Status | Verbindungsstatus | Label kolom/properti laporan. |
| `sppci_link-width` | Lebar Tautan | Link Width | Link-Breite | Label kolom/properti laporan. |
| `sppci_model` | Model | Model | Modell | Label kolom/properti laporan. |
| `sppci_msi` | MSI | MSI | MSI | Label kolom/properti laporan. |
| `sppci_name` | Nama | Name | Name | Label kolom/properti laporan. |
| `sppci_pause-compatible` | Dapat Dijeda | Pause Compatible | Kompatibles Gerät anhalten | Label kolom/properti laporan. |
| `sppci_revision-id` | ID Revisi | Revision ID | Versions-ID | Label kolom/properti laporan. |
| `sppci_rom-revision` | Revisi ROM | ROM Revision | ROM-Version | Label kolom/properti laporan. |
| `sppci_serialnumber` | Nomor Seri | Serial Number | Seriennummer | Label kolom/properti laporan. |
| `sppci_slot_name` | Slot | Slot | Steckplatz | Label kolom/properti laporan. |
| `sppci_subsystem-id` | ID Subsistem | Subsystem ID | Subsystem-ID | Label kolom/properti laporan. |
| `sppci_subsystem-vendor-id` | ID Penjual Subsistem | Subsystem Vendor ID | Subsystem-Hersteller-ID | Label kolom/properti laporan. |
| `sppci_tunnel-compatible` | Terusan Kompatibel | Tunnel Compatible | Tunnel-kompatibel | Label kolom/properti laporan. |
| `sppci_vendor-id` | ID Penjual | Vendor ID | Hersteller-ID | Label kolom/properti laporan. |

## Pemakaian di OpenCore

Untuk override label **Typ**, isi properti `device_type` bertipe String dengan token yang sesuai. Contoh teruji pada GL65 adalah `sppci_nvme` dan `sppci_serialcontroller`. `sppci_name`, `sppci_model`, dan `sppci_device_type` sendiri adalah label kolom. Judul perangkat berasal dari `model`, dan nilai kolom Name berasal dari `name`.
