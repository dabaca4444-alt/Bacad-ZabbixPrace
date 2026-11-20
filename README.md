# OSY: Automatická registrace Debianu 13 do Zabbixu

![Virtuální server s Debianem 13 propojený se Zabbix monitoringem](Images/debian13-zabbix-agent2-hero.webp)

Řešení úlohy z předmětu OSY ([osy.sposdk.cz](https://osy.sposdk.cz/)) zaměřené na automatizované nasazení virtuálního stroje s **Debianem 13** pomocí Vagrantu a automatickou registraci **Zabbix Agent 2 (verze 8.0 LTS)** na server `enceladus.pfsense.cz`.

## Struktura repozitáře

- `Vagrantfile` – konfigurace virtuálního stroje (`bento/debian-13`, 2 CPU, 2048 MB RAM, přesměrování portů `2206 -> 22` a `8080 -> 80`), nahrání veřejného SSH klíče a spuštění instalačního a konfiguračního provisioningu.
- `install-zabbix-agent2.sh` – přidání oficiálního repozitáře Zabbix 8.0 pro Debian 13, instalace balíčku `zabbix-agent2` včetně databázových pluginů (MongoDB, MSSQL, PostgreSQL) a povolení služby po startu systému.
- `configure-zabbix-agent2.sh` – vytvoření zálohy výchozí konfigurace, vygenerování jedinečného názvu hosta (`BacadVM-<část-UUID>`), nastavení serveru `enceladus.pfsense.cz`, `Timeout=30` a `HostMetadata=SPOS` pro automatickou registraci a restart služby.
- `Images/` – snímky obrazovky prokazující registraci hosta a příjem dat v Zabbixu.

## Postup práce

1. **Příprava SSH klíče a konfigurace `Vagrantfile`:**
   - Na hostitelském systému byl vytvořen pár SSH klíčů (`~/.ssh/id_rsa` a `~/.ssh/id_rsa.pub`).
   - Ve `Vagrantfile` je definován stroj `debian` založený na boxu `bento/debian-13` s nastaveným systémovým hostname `debian13`.
   - Pomocí `file` a `shell` provisioneru se veřejný klíč nahraje do virtuálního stroje a přidá do `/home/vagrant/.ssh/authorized_keys`.

2. **Instalace Zabbix Agent 2 (`install-zabbix-agent2.sh`):**
   - Skript stáhne balíček oficiálního repozitáře `zabbix-release_latest_8.0+debian13_all.deb` z `repo.zabbix.com`, nainstaluje jej přes `dpkg -i` a aktualizuje seznam balíčků (`apt update`).
   - Následně nainstaluje balíček `zabbix-agent2` a doplňkové pluginy (`zabbix-agent2-plugin-mongodb`, `zabbix-agent2-plugin-mssql`, `zabbix-agent2-plugin-postgresql`).
   - Službu `zabbix-agent2` povolí po startu systému (`systemctl enable`) a spustí (`systemctl restart`).

3. **Konfigurace a automatická registrace (`configure-zabbix-agent2.sh`):**
   - Protože na minimální instalaci Debianu 13 není předinstalovaný příkaz `uuidgen`, jedinečný identifikátor se generuje přímo z jádra Linuxu pomocí `/proc/sys/kernel/random/uuid` ve tvaru `BacadVM-<první-blok-UUID>`.
   - Původní soubor `/etc/zabbix/zabbix_agent2.conf` se zazálohuje do `/etc/zabbix/zabbix_agent2.conf-orig`.
   - Pomocí nástroje `sed` se v konfiguraci upraví následující parametry:
     - `Hostname=BacadVM-<UUID>`
     - `Server=enceladus.pfsense.cz`
     - `ServerActive=enceladus.pfsense.cz`
     - `Timeout=30`
     - `HostMetadata=SPOS`
   - Pro kontrolu změn se vypíše rozdíl oproti záloze (`diff -u`) a služba `zabbix-agent2` se restartuje, čímž dojde k navázání spojení se serverem a automatické registraci hosta.

## Spuštění

1. Ujistěte se, že máte na počítači vygenerovaný veřejný klíč `~/.ssh/id_rsa.pub` (případně jej vytvořte příkazem `ssh-keygen -t rsa -b 4096`).
2. V kořenovém adresáři projektu spusťte virtuální stroj včetně provisioningu:
   ```bash
   vagrant up
   ```
3. Pro opětovné spuštění pouze provisioning skriptů lze použít:
   ```bash
   vagrant provision
   ```

## Ověření výsledku

Po dokončení `vagrant up` lze funkčnost ověřit uvnitř virtuálního stroje (`vagrant ssh`):

1. **Kontrola verze agenta a stavu služby:**
   ```bash
   zabbix_agent2 -V
   systemctl status zabbix-agent2 --no-pager
   ```
2. **Kontrola upravené konfigurace:**
   ```bash
   grep -E "^(Hostname|Server|ServerActive|Timeout|HostMetadata)=" /etc/zabbix/zabbix_agent2.conf
   ```
3. **Kontrola logu služby:**
   ```bash
   journalctl -u zabbix-agent2 -n 30 --no-pager
   ```
4. **Kontrola v webovém rozhraní Zabbixu (`enceladus.pfsense.cz`):**
   - Host s názvem `BacadVM-...` je automaticky zaregistrován, má přiřazenou skupinu, štítek i šablonu pro Linux (Zabbix agent 2) a v sekci *Latest data* jsou dostupná aktuální naměřená data.

### Snímky obrazovky

- Registrace hosta v Zabbixu:
  ![Registrace hosta](Images/zabbix-host-registration.png)
- Aktuálně přijímaná data (Latest data):
  ![Aktuální data v Zabbixu](Images/zabbix-latest-data.png)

## Dokumentace

- [Zabbix 8.0: instalace z oficiálních balíčků](https://www.zabbix.com/documentation/8.0/en/manual/installation/install/packages)
- [Zabbix 8.0: automatická registrace aktivního agenta](https://www.zabbix.com/documentation/8.0/en/manual/discovery/auto_registration)
- [Zabbix 8.0: parametry konfigurace agenta 2](https://www.zabbix.com/documentation/8.0/en/manual/concepts/agent2/agent2_params)