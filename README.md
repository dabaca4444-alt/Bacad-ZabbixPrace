# OSY: Automatická registrace Debianu 13 do Zabbixu

![Virtuální server s Debianem 13 propojený se Zabbix monitoringem]

Řešení úlohy z předmětu OSY ([osy.sposdk.cz](https://osy.sposdk.cz/)) zaměřené na automatizované nasazení virtuálního stroje s **Debianem 13** pomocí Vagrantu a automatickou registraci **Zabbix Agent 2 (8.0 LTS)** na server `enceladus.pfsense.cz`.

## Struktura repozitáře

- `Vagrantfile` – definice virtuálního stroje (`bento/debian-13`, 2 CPU, 2 GB RAM, port forwarding `2206 -> 22`, `8080 -> 80`), nahrání veřejného SSH klíče a spuštění provisioning skriptů.
- `install-zabbix-agent2.sh` – stažení a přidání oficiálního repozitáře Zabbix 8.0 pro Debian 13, neinteraktivní instalace balíčku `zabbix-agent2` (včetně databázových pluginů) a povolení služby po startu systému.
- `configure-zabbix-agent2.sh` – záloha výchozí konfigurace `/etc/zabbix/zabbix_agent2.conf`, nastavení jedinečného názvu hostitele (`BacadVM-<uuid>`), směrování na server `enceladus.pfsense.cz`, nastavení `Timeout=30` a `HostMetadata=SPOS` pro automatickou registraci a restart služby.
- `Images/` – snímky obrazovky potvrzující registraci hosta a příjem dat v rozhraní Zabbixu.

## Postup práce a konfigurace

1. **Příprava SSH klíče a Vagrantfile:**
   - Na hostitelském počítači byl vygenerován SSH klíč (`~/.ssh/id_rsa.pub`), který Vagrant při spuštění nahraje do virtuálního stroje a přidá do `/.ssh/authorized_keys`.
   - Jako základní obraz byl použit box `bento/debian-13` s nastaveným systémovým hostname `debian13`.
2. **Instalace Zabbix Agent 2 (8.0 LTS):**
   - Skript `install-zabbix-agent2.sh` stáhne balíček `zabbix-release_latest_8.0+debian13_all.deb` z oficiálního repozitáře Zabbixu, aktualizuje seznam balíčků (`apt-get update`) a nainstaluje `zabbix-agent2`.
3. **Konfigurace a auto-registrace:**
   - Skript `configure-zabbix-agent2.sh` upraví `/etc/zabbix/zabbix_agent2.conf`:
     - `Hostname=BacadVM-<část-UUID>` (unikátní identifikátor hosta)
     - `Server=enceladus.pfsense.cz`
     - `ServerActive=enceladus.pfsense.cz`
     - `Timeout=30`
     - `HostMetadata=SPOS`
   - Po úpravě konfigurace se služba `zabbix-agent2` restartuje a naváže aktivní spojení se serverem, čímž dojde k automatické registraci a přiřazení šablony pro monitoring Linuxu.

## Spuštění

1. Ujistěte se, že máte na počítači vygenerovaný veřejný SSH klíč `~/.ssh/id_rsa.pub` (případně jej vytvořte příkazem `ssh-keygen -t rsa -b 4096`).
2. V kořenovém adresáři repozitáře spusťte virtuální stroj a provisioning:
   ```bash
   vagrant up

## Problémy

Při dělání projektu jsem narazil na chybu 403, problém s propojením účtu a pushování repozitáře na moje repozitory, vytvořený odkazem.
Problém mi v poslední práci už nenastal.

Na stránku enceladus.pfsense.cz jsem se nedokázal přihlásit abych zkontroloval monitoring, ale při vyučovácí hodině to fungovalo. Fotky jsou starý, vyfocený z hodiny, je tam zobrazený starý název VM, bez unikátního UID, potom problém byl opravený.



## Screenshoty (Staré)
![Host BacadVM-c630b1d7 na WEBU](Images/EnceladusFoto.png)
![Aktuální data v Zabbixu](Images/EnceladusFoto2.png)