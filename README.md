# Proxmox NIC Automatic Recovery Watchdog

Watchdog berbasis Bash dan systemd untuk membantu memulihkan
konektivitas jaringan Proxmox VE ketika kernel mendeteksi error:

``` text
e1000e: Detected Hardware Unit Hang
```

Script memantau log kernel, menunggu pemulihan otomatis, mencoba restart
interface jaringan, lalu melakukan reboot **hanya dalam kondisi
tertentu** jika koneksi masih gagal.

> **Peringatan:** Script ini mengubah status interface jaringan dan
> dapat memutus koneksi SSH. Pastikan Anda memiliki akses console fisik,
> IPMI/iKVM, atau akses out-of-band sebelum memasangnya. Uji terlebih
> dahulu pada host non-produksi jika memungkinkan.

## Fitur

-   Memantau pesan `Detected Hardware Unit Hang` dari kernel.
-   Menunggu 30 detik agar driver/NIC pulih secara otomatis.
-   Memeriksa physical carrier dan konektivitas ke IP target.
-   Jika jaringan belum pulih, menjalankan `ip link set <NIC> down` lalu
    `up`.
-   Menerapkan cooldown agar pesan hang berulang tidak memicu recovery
    berkali-kali.
-   Melakukan reboot hanya jika restart interface gagal, physical
    carrier masih tersedia, dan cooldown mengizinkan recovery.
-   Menulis log ke system journal dengan tag `eno1-watchdog`.

## Cara kerja

Urutan recovery:

1.  Watchdog membaca log kernel secara terus-menerus.
2.  Ketika menemukan `Detected Hardware Unit Hang` pada interface yang
    dikonfigurasi, watchdog memeriksa cooldown.
3.  Watchdog menunggu 30 detik.
4.  Watchdog memeriksa:
    -   `/sys/class/net/<NIC>/carrier` bernilai `1`.
    -   Ping ke `TARGET_IP` melalui bridge berhasil.
5.  Jika koneksi belum pulih, watchdog menurunkan dan menaikkan kembali
    interface fisik.
6.  Jika ping berhasil, recovery dianggap berhasil dan host tidak
    direboot.
7.  Jika recovery gagal:
    -   Jika carrier `0`, reboot dibatalkan karena kemungkinan kabel,
        port switch, atau physical link terputus.
    -   Jika carrier `1` tetapi management network tetap gagal, watchdog
        menunggu 10 detik lalu menjalankan `systemctl reboot`.

**Catatan:** Keberhasilan recovery hanya berarti pemeriksaan carrier dan
ping berhasil. Hal ini tidak membuktikan akar penyebab hardware/driver
hang telah diperbaiki.

## Persyaratan

-   Proxmox VE berbasis Debian.
-   Hak akses `root`.
-   `bash`, `systemd`, `journalctl`, `ip`, dan `ping`.
-   Interface fisik yang terdeteksi oleh Linux.
-   Bridge Proxmox yang dapat digunakan untuk menguji konektivitas.
-   IP target yang selalu aktif dan mengizinkan ICMP.

## 1. Identifikasi interface dan bridge

Periksa interface:

``` bash
ip -br link
ip -br addr
```

Periksa bridge dan routing:

``` bash
ip route
```

Contoh konfigurasi pada host yang menjadi dasar tutorial ini:

  Parameter         Nilai contoh
  ----------------- -------------------------
  Interface fisik   `nic0`
  Bridge            `vmbr0`
  IP target         `10.1.10.1`
  Cooldown          `1800` detik (30 menit)

**Jangan menyalin nilai contoh tanpa memeriksa konfigurasi host Anda.**
`NIC` harus menunjuk ke interface fisik, sedangkan `BRIDGE` harus
menunjuk ke bridge yang digunakan untuk management network.

Pastikan IP target dapat dijangkau melalui bridge:

``` bash
ping -I vmbr0 -c 3 10.1.10.1
```

## 2. Buat script watchdog

Buat file:

``` bash
nano /usr/local/sbin/eno1-watchdog.sh
```

Isi dengan script berikut:

``` bash
#!/bin/bash

# ==========================================
# Proxmox NIC Automatic Recovery Watchdog
# ==========================================

NIC="nic0"
BRIDGE="vmbr0"

# IP tujuan yang harus bisa merespons ping.
# Gunakan gateway atau perangkat monitoring
# yang selalu aktif dan mengizinkan ICMP.
TARGET_IP="10.1.10.1"

# Batas waktu antar-recovery (detik)
COOLDOWN=1800

STATE_DIR="/var/lib/eno1-watchdog"
STATE_FILE="$STATE_DIR/last-recovery"

mkdir -p "$STATE_DIR"

log() {
    logger -t eno1-watchdog "$1"
    echo "$1"
}

check_network() {
    local i

    for i in $(seq 1 15); do
        if [ "$(cat /sys/class/net/$NIC/carrier 2>/dev/null)" = "1" ] &&
           ping -I "$BRIDGE" -c 1 -W 2 "$TARGET_IP" >/dev/null 2>&1; then
            return 0
        fi

        sleep 2
    done

    return 1
}

recover_nic() {
    local now last

    now=$(date +%s)
    last=0

    if [ -f "$STATE_FILE" ]; then
        last=$(cat "$STATE_FILE")
    fi

    if (( now - last < COOLDOWN )); then
        log "Recovery dilewati: masih dalam cooldown."
        return
    fi

    # Timestamp ditulis saat proses recovery dimulai.
    echo "$now" > "$STATE_FILE"

    log "Hardware Unit Hang terdeteksi pada $NIC."
    log "Menunggu 30 detik untuk recovery otomatis driver."

    sleep 30

    if check_network; then
        log "Network pulih secara otomatis. Tidak perlu recovery."
        return
    fi

    log "Network belum pulih. Mencoba restart interface $NIC."

    ip link set "$NIC" down
    sleep 5
    ip link set "$NIC" up

    if check_network; then
        log "Recovery berhasil. Network $NIC sudah pulih."
        return
    fi

    log "Recovery NIC gagal."

    # Jangan reboot jika physical link benar-benar putus.
    if [ "$(cat /sys/class/net/$NIC/carrier 2>/dev/null)" != "1" ]; then
        log "Tidak ada physical carrier. Reboot dibatalkan."
        log "Periksa kabel, port switch, dan NIC."
        return
    fi

    log "Carrier tersedia tetapi management network gagal."
    log "Melakukan reboot Proxmox dalam 10 detik."

    sleep 10
    systemctl reboot
}

log "NIC watchdog monitoring started."

journalctl -k -f -n 0 -o cat |
while IFS= read -r line; do
    case "$line" in
        *"$NIC: Detected Hardware Unit Hang"*)
            recover_nic
            ;;
    esac
done
```

Sesuaikan nilai berikut sebelum menyimpan:

``` bash
NIC="nic0"
BRIDGE="vmbr0"
TARGET_IP="10.1.10.1"
COOLDOWN=1800
```

Jika nama interface Anda `eno1`, misalnya, ubah `NIC="nic0"` menjadi
`NIC="eno1"`.

Buat script executable dan validasi sintaks:

``` bash
chmod 750 /usr/local/sbin/eno1-watchdog.sh
bash -n /usr/local/sbin/eno1-watchdog.sh
```

Jika `bash -n` tidak menampilkan output dan exit code bernilai `0`,
sintaks Bash lolos pemeriksaan.

## 3. Buat systemd service

Buat unit file:

``` bash
nano /etc/systemd/system/eno1-watch.service
```

Isi:

``` ini
[Unit]
Description=Proxmox NIC Automatic Recovery Watchdog
After=network.target
Wants=network.target

[Service]
Type=simple
ExecStart=/usr/local/sbin/eno1-watchdog.sh
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Muat ulang systemd, aktifkan service, dan jalankan:

``` bash
systemctl daemon-reload
systemctl enable --now eno1-watch.service
```

## 4. Verifikasi service

Periksa status:

``` bash
systemctl status eno1-watch.service
```

Pastikan status menunjukkan:

``` text
Active: active (running)
```

Lihat log watchdog:

``` bash
journalctl -t eno1-watchdog -f
```

Lihat log kernel terkait NIC:

``` bash
journalctl -k -f | grep -iE 'Hardware Unit Hang|NIC Link is Down|NIC Link is Up'
```

Watchdog menggunakan:

``` bash
journalctl -k -f -n 0 -o cat
```

Artinya, proses memantau pesan kernel baru setelah watchdog berjalan.
Pesan lama tidak diproses ulang.

## 5. Memahami log recovery

Contoh ketika watchdog berhasil memulihkan interface:

``` text
Hardware Unit Hang terdeteksi pada nic0.
Menunggu 30 detik untuk recovery otomatis driver.
Network belum pulih. Mencoba restart interface nic0.
Recovery berhasil. Network nic0 sudah pulih.
```

Artinya: - Kernel mengeluarkan pesan Hardware Unit Hang. - Watchdog
menunggu 30 detik. - Pemeriksaan koneksi belum berhasil. - Watchdog
menjalankan restart interface. - Pemeriksaan carrier dan ping berhasil.

Contoh ketika recovery dilewati:

``` text
Recovery dilewati: masih dalam cooldown.
```

Artinya ada pesan hang lain ketika periode cooldown belum selesai.

Contoh ketika reboot dibatalkan:

``` text
Recovery NIC gagal.
Tidak ada physical carrier. Reboot dibatalkan.
Periksa kabel, port switch, dan NIC.
```

Artinya interface tidak mendeteksi physical link. Script tidak melakukan
reboot pada kondisi ini.

## 6. Mengelola service

Melihat status:

``` bash
systemctl status eno1-watch.service
```

Melihat log:

``` bash
journalctl -u eno1-watch.service -f
journalctl -t eno1-watchdog -f
```

Restart setelah mengubah script:

``` bash
systemctl restart eno1-watch.service
```

Menghentikan sementara:

``` bash
systemctl stop eno1-watch.service
```

Menonaktifkan saat boot:

``` bash
systemctl disable eno1-watch.service
```

Mengaktifkan kembali:

``` bash
systemctl enable --now eno1-watch.service
```

## 7. Catatan penting dan batasan

-   Script ini ditujukan sebagai mekanisme mitigasi/recovery, bukan
    perbaikan akar masalah NIC.
-   Restart interface dapat memutus SSH dan koneksi VM/LXC yang melewati
    bridge tersebut.
-   Reboot otomatis dapat mengganggu seluruh VM dan container pada host.
-   Reboot hanya dijalankan jika restart interface gagal, carrier masih
    `1`, dan pemeriksaan jaringan tetap gagal.
-   Jika carrier `0`, script membatalkan reboot. Periksa kabel, port
    switch, transceiver, dan NIC.
-   Cooldown dihitung sejak recovery dimulai, bukan sejak recovery
    berhasil.
-   Karena timestamp cooldown ditulis sebelum proses recovery, kegagalan
    recovery juga akan terkena cooldown.
-   Target ping harus stabil dan mengizinkan ICMP. Jika target tidak
    merespons ICMP, watchdog dapat menganggap jaringan gagal.
-   Script ini memeriksa satu target IP dan satu bridge. Sesuaikan untuk
    desain jaringan masing-masing.
-   Nama file dan service masih menggunakan `eno1` sebagai nama
    historis; nama interface aktual ditentukan oleh variabel `NIC`.
-   Script ini tidak mematikan atau mengubah fitur NIC offloading.
    Pengaturan offloading merupakan konfigurasi terpisah.
-   Uji dan tinjau script sebelum digunakan di lingkungan produksi.

## Troubleshooting

### Service tidak berjalan

``` bash
systemctl status eno1-watch.service
journalctl -u eno1-watch.service -n 100 --no-pager
bash -n /usr/local/sbin/eno1-watchdog.sh
```

### Pesan hang tidak terdeteksi

Pastikan kernel benar-benar mencatat pesan tersebut:

``` bash
journalctl -k -b --no-pager | grep -F 'Detected Hardware Unit Hang'
```

Pastikan nilai `NIC` sama dengan nama interface yang muncul pada pesan
kernel.

### Ping target gagal

Uji secara manual:

``` bash
ping -I vmbr0 -c 5 10.1.10.1
cat /sys/class/net/nic0/carrier
```

Sesuaikan nama bridge, IP target, dan interface dengan konfigurasi Anda.

### Ingin melihat waktu recovery terakhir

``` bash
cat /var/lib/eno1-watchdog/last-recovery
```

Nilai file tersebut adalah Unix timestamp dalam detik.

## Lisensi

Tambahkan file `LICENSE` dan sesuaikan lisensi repository Anda sebelum
mendistribusikan script ini. Jangan mengasumsikan lisensi tertentu tanpa
menetapkannya secara eksplisit.
