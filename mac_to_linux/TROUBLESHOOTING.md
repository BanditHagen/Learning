# Felsökningsguide

Denna guide dokumenterar vanliga problem och lösningar vid konvertering av MacBook Pro till Kali Linux.

## Wifi/Nätverksproblem

### Problem
Efter installation saknas nätverksdrivrutiner och wifi fungerar inte.

### Orsak
Kali Linux ISO inkluderar inte proprietära drivrutiner för Apples wifi-hårdvara.

### Lösning:

#### Steg 1: Identifiera hårdvara
Innan du installerar Kali Linux (om möjligt):
```bash
# På macOS - öppna Terminal
system_profiler SPNetworkDataType
system_profiler SPHardwareDataType
```

#### Steg 2: Hitta serienummer
- Apple-menyn > Om den här datorn
- Notera serienummer för att identifiera exakt modell och årsmodell
- Finns oftast printa på undersidan av datorn
#### Steg 3: Ladda ner drivrutiner
På en fungerande dator, sök efter:
- `[Din MacBook modell] linux wifi driver`
- Broadcom-drivrutiner (vanligt i äldre MacBooks)
- Kolla [Linux Wireless Wiki](https://wireless.wiki.kernel.org/)

#### Steg 4: Överför och installera
```bash
# Kopiera .deb filer till USB
# På Kali Linux, installera med:
sudo dpkg -i [drivrutin].deb
sudo apt-get install -f  # Fixa eventuella beroenden
```

## Skärmproblem:

### Problem
Fel upplösning eller grafik fungerar dåligt.

### Lösning:
```bash
# Uppdatera grafikkort-drivrutiner
sudo apt update
sudo apt install firmware-linux-nonfree
```

## Tangentbord/Touchpad:

### Problem
Vissa tangenter fungerar inte eller touchpad är okänslig.

### Lösning
```bash
# Installera MacBook-specifika verktyg
sudo apt install macfanctld
sudo apt install pommed

# För bättre touchpad-stöd
sudo apt install xserver-xorg-input-synaptics
```

## Ljudproblem:

### Problem
Inget ljud efter installation.

### Lösning
```bash
# Kontrollera ljudenheter
aplay -l

# Installera firmware
sudo apt install firmware-sof-signed

# Starta om ALSA
sudo alsa force-reload
```

## Disk-partitionering:

### Tips
- Använd hela disken för enkelhetens skull (om du inte behöver dual-boot)
- Skapa separat `/home` partition om du vill kunna återinstallera utan att förlora data
- Lämna minst 20GB för systempartitionen

## Batteriproblem

### Problem
Dålig batteritid eller värmehantering.

### Lösning
```bash
# Installera TLP för batterioptimering
sudo apt install tlp tlp-rdw
sudo tlp start

# Övervaka temperatur
sudo apt install lm-sensors
sensors
```

## Allmänna tips

1. **Håll systemet uppdaterat**:
   ```bash
   sudo apt update && sudo apt upgrade
   ```

2. **Installera build-essentials** (ofta behövs för drivrutiner):
   ```bash
   sudo apt install build-essential dkms
   ```

3. **Använd Timeshift för backup**:
   ```bash
   sudo apt install timeshift
   ```

## Få hjälp

Om du stöter på problem:
- [Kali Linux Forums](https://forums.kali.org/)
- [r/Kalilinux på Reddit](https://www.reddit.com/r/Kalilinux/)
- [Stack Exchange - Unix & Linux](https://unix.stackexchange.com/)

## Användbara kommandon

```bash
# Kontrollera systeminfo
uname -a
lsb_release -a

# Lista hårdvara
lspci
lsusb

# Kontrollera nätverksenheter
ip link show
iwconfig

# Loggar för felsökning
dmesg | grep -i error
journalctl -xe
```
