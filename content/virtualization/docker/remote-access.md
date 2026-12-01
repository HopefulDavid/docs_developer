---
description: "Bezpečná správa Dockeru na serveru nebo NAS z jiného počítače přes filtrační proxy s mTLS, bez SSH a bez možnosti mazat data."
---

# Docker – vzdálená správa přes filtrační proxy

Návod nastaví správu Dockeru na serveru nebo NAS z jiného počítače tak, aby klient mohl nasazovat a spravovat kontejnery, ale nemohl mazat data ani získat přístup k celému serveru.

Hodí se také pro AI agenty a skripty, které mají Docker ovládat jen v daných mezích.

## Proč nestačí SSH ani přímý přístup k Dockeru

Kdo může volat Docker API, může spustit privilegovaný kontejner s připojeným kořenem disku hostitele.

Přímý přístup k Dockeru, ať přes SSH (`ssh://`), nebo přes nechráněný TCP port, je proto stejně silný jako účet root na serveru.

Řešením je filtrační proxy, která stojí mezi klientem a Dockerem a každý požadavek posoudí podle pravidel.

| Součást | Úloha |
|---|---|
| Docker kontext na klientovi | Posílá příkazy `docker` na proxy místo místního enginu |
| Klientský certifikát | Prokazuje proxy, který počítač se připojuje |
| Proxy [sockguard](https://github.com/CodesWhat/sockguard) | Ověřuje certifikát, kontroluje metodu, cestu i obsah požadavku a nepovolené požadavky odmítne |
| Pravidla `sockguard.yaml` | Seznam povolených operací a povolených bind mountů |
| Docker na serveru | Provádí jen požadavky, které proxy propustila |
| Neměnné snapshoty dat | Obnovují data, která by poškodil povolený kontejner |

Sockguard kontroluje i obsah požadavku na vytvoření kontejneru, proto zachytí privilegovaný režim, přidaná oprávnění, sdílení jmenných prostorů hostitele a nepovolené bind mounty.

Proxy filtrující jen metodu a cestu, například Tecnativa docker-socket-proxy, tuto ochranu nedává, protože povolené vytvoření kontejneru umožní i privilegovaný kontejner.

## Co klient smí a nesmí

| Povoleno | Zakázáno |
|---|---|
| Výpis kontejnerů, logy, statistiky | `exec` do kontejneru a `attach` |
| Vytvoření, spuštění, zastavení a odstranění kontejneru | Odstranění kontejneru i s jeho svazky (`docker rm -v`) |
| `docker compose up` a `down` | Mazání a `prune` svazků |
| Sestavení image klasickým builderem | Kopírování souborů do kontejneru (`docker cp`) |
| Stažení, označení a smazání image | Privilegované kontejnery, `--cap-add`, síť a jmenné prostory hostitele |
| Vytvoření sítí a pojmenovaných svazků | Bind mounty mimo seznam povolených cest |

Povolený kontejner s připojenými daty aplikace může tato data změnit, protože je k práci potřebuje.

Proti chybě nebo zneužití v tomto případě chrání neměnné snapshoty popsané v části [Ochrana dat snapshoty](#ochrana-dat-snapshoty).

## Před použitím

| Požadavek | Poznámka |
|---|---|
| Docker Engine na serveru | Na Synology balíček Container Manager |
| Docker CLI na klientovi | Například Docker Desktop |
| OpenSSL na klientovi | Součást Git for Windows (Git Bash) |
| Jednorázový přístup správce na server | SSH, konzole nebo na Synology Plánovač úloh s uživatelem root |
| Sockguard | Návod je ověřený s verzí 2.4.10 |

Hodnoty v ukázkách jsou zástupné a před použitím se nahradí skutečnými:

| Zástupná hodnota | Význam |
|---|---|
| `192.0.2.10` | IP adresa serveru |
| `pracovni-pc` | Jméno klientského počítače v certifikátu |
| `/srv/docker-guard` | Složka s pravidly a certifikáty proxy, na Synology například sdílená složka `/volume1/docker-guard` |
| `/srv/apps/...` | Složky s daty aplikací, které smí kontejnery připojit |
| `nas` | Název Docker kontextu na klientovi |

Složka proxy nesmí patřit mezi povolené bind mounty, jinak by klient mohl změnit pravidla nebo získat serverový klíč.

Na Synology se vyplatí založit pro proxy samostatnou sdílenou složku, protože pravidla pak lze upravit ve File Station bez SSH.

## 1. Vytvoření certifikátů

Certifikáty se vytvářejí v Git Bash na klientovi v nové prázdné složce.

`MSYS_NO_PATHCONV=1` brání Git Bash přepsat `/CN=...` na cestu ve Windows.

```bash
export MSYS_NO_PATHCONV=1

# Certifikační autorita (CA), která podepisuje serverový i klientské certifikáty.
openssl req -x509 -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout ca-key.pem -out ca.pem -days 3650 -subj "/CN=Docker Guard CA" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign"

# Serverový certifikát pro IP adresu serveru.
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout server-key.pem -out server.csr -subj "/CN=docker-guard"
printf 'subjectAltName=IP:192.0.2.10\nextendedKeyUsage=serverAuth\nkeyUsage=critical,digitalSignature\nbasicConstraints=critical,CA:FALSE\n' > server.ext
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out server-cert.pem -days 1825 -extfile server.ext

# Klientský certifikát, jméno v CN se později uvede v pravidlech proxy.
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout key.pem -out client.csr -subj "/CN=pracovni-pc"
printf 'extendedKeyUsage=clientAuth\nkeyUsage=critical,digitalSignature\nbasicConstraints=critical,CA:FALSE\n' > client.ext
openssl x509 -req -in client.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out cert.pem -days 1825 -extfile client.ext

openssl verify -CAfile ca.pem server-cert.pem cert.pem
rm -f ca.srl ./*.csr ./*.ext
```

Výsledkem je `server-cert.pem: OK` a `cert.pem: OK`.

| Soubor | Kam patří |
|---|---|
| `ca.pem` | Server i klient |
| `server-cert.pem`, `server-key.pem` | Jen server |
| `cert.pem`, `key.pem` | Jen klient |
| `ca-key.pem` | Nikam na server ani klienta, viz níže |

Klíč CA rozhoduje o tom, kdo může vydat další certifikát.

| Volba | Důsledek |
|---|---|
| Uložit `ca-key.pem` offline, například do šifrovaného archivu nebo správce hesel | Další počítač lze přidat vydáním nového klientského certifikátu |
| Smazat `ca-key.pem` | Nikdo nevydá další certifikát, nový počítač ale vyžaduje celou novou sadu certifikátů |

Certifikáty platí pět let, CA deset let.

## 2. Pravidla proxy

Do složky proxy na serveru patří podsložka `tls` se soubory `ca.pem`, `server-cert.pem` a `server-key.pem` a soubor `sockguard.yaml`:

```yaml
# Filtrovaný přístup k Docker API pro vzdálené klienty s certifikátem.
insecure_allow_read_exfiltration: true # povolí čtení logů kontejnerů

listen:
  address: 0.0.0.0:2376
  tls:
    cert_file: /etc/sockguard/tls/server-cert.pem
    key_file: /etc/sockguard/tls/server-key.pem
    client_ca_file: /etc/sockguard/tls/ca.pem
    # Povolené počítače podle CN klientského certifikátu.
    common_names: ["pracovni-pc"]

upstream:
  socket: /var/run/docker.sock

log:
  level: info
  format: json
  access_log: true

health:
  enabled: true
  path: /health

response:
  redact_mount_paths: false
  redact_container_env: false
  redact_network_topology: false
  deny_verbosity: verbose

request_body:
  container_remove:
    allow_force: true
    allow_remove_volumes: false # zakáže docker rm -v
  container_create:
    allow_host_cgroupns: true # potřebné na hostitelích s cgroup v1, například Synology
    # Jen přesné zdrojové cesty, podadresáře se musí uvést samostatně.
    allowed_bind_mounts:
      - /srv/apps/gitea/data
      - /srv/apps/gitea/config
    allowed_runtimes:
      - runc
  image_pull:
    allow_all_registries: true
  build:
    allow_remote_context: false
    allow_host_network: false
    allow_run_instructions: true

rules:
  - match: { method: GET, path: "/_ping" }
    action: allow
  - match: { method: HEAD, path: "/_ping" }
    action: allow
  - match: { method: GET, path: "/version" }
    action: allow
  - match: { method: GET, path: "/info" }
    action: allow
  - match: { method: GET, path: "/events" }
    action: allow
  - match: { method: GET, path: "/system/df" }
    action: allow
  # Kontejnery bez exec, attach, archive a export.
  - match: { method: GET, path: "/containers/json" }
    action: allow
  - match: { method: GET, path: "/containers/*/json" }
    action: allow
  - match: { method: GET, path: "/containers/*/logs" }
    action: allow
  - match: { method: GET, path: "/containers/*/stats" }
    action: allow
  - match: { method: GET, path: "/containers/*/top" }
    action: allow
  - match: { method: GET, path: "/containers/*/changes" }
    action: allow
  - match: { method: POST, path: "/containers/create" }
    action: allow
  - match: { method: POST, path: "/containers/*/start" }
    action: allow
  - match: { method: POST, path: "/containers/*/stop" }
    action: allow
  - match: { method: POST, path: "/containers/*/restart" }
    action: allow
  - match: { method: POST, path: "/containers/*/kill" }
    action: allow
  - match: { method: POST, path: "/containers/*/rename" }
    action: allow
  - match: { method: POST, path: "/containers/*/update" }
    action: allow
  - match: { method: POST, path: "/containers/*/wait" }
    action: allow
  - match: { method: DELETE, path: "/containers/*" }
    action: allow
  # Image a klasický builder.
  - match: { method: GET, path: "/images/json" }
    action: allow
  - match: { method: GET, path: "/images/**/json" }
    action: allow
  - match: { method: GET, path: "/images/**/history" }
    action: allow
  - match: { method: POST, path: "/images/create" }
    action: allow
  - match: { method: POST, path: "/images/**/tag" }
    action: allow
  - match: { method: DELETE, path: "/images/**" }
    action: allow
  - match: { method: POST, path: "/images/prune" }
    action: allow
  - match: { method: POST, path: "/build" }
    action: allow
  - match: { method: POST, path: "/build/prune" }
    action: allow
  - match: { method: GET, path: "/distribution/**/json" }
    action: allow
  # Sítě.
  - match: { method: GET, path: "/networks" }
    action: allow
  - match: { method: GET, path: "/networks/*" }
    action: allow
  - match: { method: POST, path: "/networks/create" }
    action: allow
  - match: { method: POST, path: "/networks/*/connect" }
    action: allow
  - match: { method: POST, path: "/networks/*/disconnect" }
    action: allow
  - match: { method: DELETE, path: "/networks/*" }
    action: allow
  # Svazky jen pro čtení a vytvoření, mazání zůstává zakázané.
  - match: { method: GET, path: "/volumes" }
    action: allow
  - match: { method: GET, path: "/volumes/*" }
    action: allow
  - match: { method: POST, path: "/volumes/create" }
    action: allow
  # Vše ostatní zakázat.
  - match: { method: "*", path: "/**" }
    action: deny
    reason: "zakázáno politikou serveru"
```

Mazání svazků, `exec` a další zakázané operace nemají pravidlo `allow`, proto je odmítne poslední pravidlo.

Pravidla `rules` ověřují metodu a cestu, `request_body` ověřuje obsah povolených požadavků.

## 3. Spuštění proxy

Skupina, která vlastní Docker socket, se zjistí na serveru:

```bash
stat -c '%g' /var/run/docker.sock
```

Na Synology se příkazy z tohoto kroku spustí jednorázovou úlohou v **Ovládací panel → Plánovač úloh → Vytvořit → Naplánovaná úloha → Skript definovaný uživatelem** s uživatelem root.

Výstup úlohy se přesměruje do souboru ve sdílené složce, například `> /volume1/docker-guard/vystup.txt 2>&1`, a přečte se ve File Station.

Docker se v úloze volá plnou cestou `/var/packages/ContainerManager/target/usr/bin/docker`, protože prostředí úlohy ho nemusí najít.

Soubor `compose.yaml` ve složce proxy, s číslem skupiny místo `990`:

```yaml
name: docker-guard

services:
  sockguard:
    image: docker.io/codeswhat/sockguard:2.4.10
    container_name: docker-guard
    restart: unless-stopped
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    group_add:
      - "990" # skupina vlastníka /var/run/docker.sock
    ports:
      - "2376:2376/tcp"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /srv/docker-guard/sockguard.yaml:/etc/sockguard/sockguard.yaml:ro
      - /srv/docker-guard/tls:/etc/sockguard/tls:ro
    mem_limit: 128m
```

Proxy běží jako uživatel s UID 65532, proto musí soubory ve složce proxy umět číst:

```bash
chown -R root:65532 /srv/docker-guard
chmod 750 /srv/docker-guard /srv/docker-guard/tls
chmod 640 /srv/docker-guard/sockguard.yaml /srv/docker-guard/tls/*.pem
```

Spuštění na serveru:

```bash
docker compose -f /srv/docker-guard/compose.yaml up -d
docker logs docker-guard
```

V logu se objeví `sockguard started` a `"healthy":true`.

Chybná pravidla proxy nespustí a důvod vypíše do logu.

Kontrolu pravidel bez spuštění proxy provede `sockguard validate`:

```bash
docker run --rm --network none \
  -v /srv/docker-guard/sockguard.yaml:/etc/sockguard/sockguard.yaml:ro \
  -v /srv/docker-guard/tls:/etc/sockguard/tls:ro \
  codeswhat/sockguard:2.4.10 validate -c /etc/sockguard/sockguard.yaml
```

Port 2376 je vhodné ve firewallu serveru povolit jen z adres klientů.

## 4. Připojení klienta

Na klientovi v PowerShellu ve složce s `ca.pem`, `cert.pem` a `key.pem`:

```powershell
docker context create nas --description "Server přes filtrační proxy" --docker "host=tcp://192.0.2.10:2376,ca=$PWD\ca.pem,cert=$PWD\cert.pem,key=$PWD\key.pem"
docker --context nas version
```

Docker při vytvoření kontextu zkopíruje certifikáty do vlastního úložiště v `%USERPROFILE%\.docker\contexts\tls`, proto lze pracovní kopie `key.pem` a `cert.pem` potom smazat.

Výstup `version` obsahuje i část `Server`.

Kontext lze používat parametrem `--context nas` nebo ho nastavit jako výchozí:

```powershell
docker context use nas
```

Kdokoli získá soubory kontextu, získá stejný přístup jako tento počítač, proto se složka `.docker\contexts\tls` nekopíruje ani nesdílí.

## 5. Ověření pravidel

Povolené operace:

```powershell
docker --context nas ps
docker --context nas run -d --name zkouska-proxy hello-world
docker --context nas logs zkouska-proxy
docker --context nas rm zkouska-proxy
```

`docker run` bez `-d` se ke kontejneru připojuje přes `attach`, který proxy nepropustí, proto se kontejnery spouštějí na pozadí a výstup se čte z logu.

Zakázané operace musí skončit chybou `request denied by sockguard policy`:

```powershell
docker --context nas volume rm neexistujici-svazek
docker --context nas run --rm --privileged hello-world
docker --context nas run --rm -v /:/host hello-world
docker --context nas exec docker-guard true
```

Zkouška mazání používá neexistující svazek, aby chyba v pravidlech nesmazala skutečná data.

Riziková volání lze ověřit i bez odeslání na Docker příkazem `sockguard match` na serveru:

```bash
docker run --rm --network none \
  -v /srv/docker-guard/sockguard.yaml:/etc/sockguard/sockguard.yaml:ro \
  -v /srv/docker-guard/tls:/etc/sockguard/tls:ro \
  codeswhat/sockguard:2.4.10 match -c /etc/sockguard/sockguard.yaml -X POST --path /v1.43/volumes/prune
```

Výsledek musí obsahovat `deny`.

## 6. Nasazování kontejnerů z klienta

Compose soubory a konfigurace aplikací se uchovávají na klientovi, ideálně v Git repozitáři a s tajemstvími mimo verzování, protože soubory na serveru klient přes proxy nečte.

```powershell
docker --context nas compose -f compose.yaml up -d
docker --context nas compose -f compose.yaml logs --tail 50
```

Sestavení image funguje jen s klasickým builderem, protože BuildKit používá tunelová spojení, která proxy nepropustí:

```powershell
$env:DOCKER_BUILDKIT = "0"; docker --context nas build -t moje-aplikace:1.0 .
```

| Potřeba | Postup |
|---|---|
| Nový pojmenovaný svazek | Funguje bez úprav pravidel |
| Nový bind mount | Přesná cesta se doplní do `allowed_bind_mounts` a proxy se restartuje |
| Privilegovaný kontejner, například runner CI s Dockerem uvnitř | Vytváří ho jen správce přímo na serveru |
| Smazání svazku nebo dat | Provádí jen správce přímo na serveru |

Restart proxy po změně pravidel:

```bash
docker restart docker-guard
```

## 7. Přidání dalšího počítače

S uloženým klíčem CA se pro nový počítač vydá jen nový klientský certifikát s vlastním CN:

```bash
export MSYS_NO_PATHCONV=1
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout key.pem -out client.csr -subj "/CN=druhy-pc"
printf 'extendedKeyUsage=clientAuth\nkeyUsage=critical,digitalSignature\nbasicConstraints=critical,CA:FALSE\n' > client.ext
openssl x509 -req -in client.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out cert.pem -days 1825 -extfile client.ext
rm -f ca.srl client.csr client.ext
```

Jméno se doplní do pravidel a proxy se restartuje:

```yaml
    common_names: ["pracovni-pc", "druhy-pc"]
```

Na novém počítači se kontext vytvoří stejně jako v kroku 4.

Bez klíče CA se vytvoří celá nová sada certifikátů podle kroku 1, na serveru se nahradí soubory v `tls` a všem klientům se kontext vytvoří znovu.

## 8. Odebrání počítače

Na odebíraném počítači se smaže kontext včetně jeho certifikátů:

```powershell
docker context use default
docker context rm nas
```

Na serveru se CN počítače odebere z `common_names` a proxy se restartuje.

Certifikát odebraného počítače zůstává podepsaný platnou CA, proxy ho ale podle CN odmítne.

Trvalé zrušení všech certifikátů zajistí nová CA podle kroku 1.

Úplné ukončení vzdálené správy zajistí zastavení a odstranění kontejneru `docker-guard`.

## 9. Zrušení dřívějšího přístupu přes SSH

Dřívější kontext přes SSH se na klientovi smaže:

```powershell
docker context ls
docker context rm nazev-ssh-kontextu
```

Na serveru se odebere řádek s veřejným klíčem klienta ze souboru `~/.ssh/authorized_keys` uživatele, ke kterému se klient přihlašoval.

Na Synology je soubor v domovské složce uživatele, například `/volume1/homes/uzivatel/.ssh/authorized_keys`.

Pokud SSH nikdo jiný nepotřebuje, vypne se na Synology v **Ovládací panel → Terminál a SNMP**.

Výsledek ověří pokus o přihlášení, který musí skončit `Permission denied`:

```powershell
ssh -o BatchMode=yes uzivatel@192.0.2.10 true
```

## Ochrana dat snapshoty

Data aplikací patří do bind mountů ve složce, kterou systém umí snapshotovat.

Pojmenované svazky na Synology leží v interní složce `@docker`, kterou Snapshot Replication nezachytí.

Na Synology se neměnné snapshoty nastaví v **Snapshot Replication → Snímky**, kde se vybere sdílená složka a otevře **Nastavení**:

| Volba na kartě Plán | Hodnota |
|---|---|
| Interval pro snímky | Například každou hodinu |
| Čas prvního a posledního snímku | Celý den, například 00:20 až 23:20 |
| Povolit neměnné snímky | Zapnuto |
| Doba ochrany | Například 14 dní |

Neměnný snapshot nesmaže do konce doby ochrany ani správce, proto obnoví data i po zneužití povoleného kontejneru.

Ruční snapshot se ochrání stejně v seznamu snímků přes **Upravit → Povolit neměnné snímky**.

Snapshot leží na stejném disku jako data, proto proti selhání disku nebo ztrátě zařízení chrání jen záloha mimo server, například Hyper Backup.

## Řešení problémů

| Projev | Příčina a řešení |
|---|---|
| `request denied by sockguard policy` | Operace nemá povolení. Důvod uvádí log proxy: `docker logs docker-guard`, pole `reason` |
| `bind mount source "..." is not allowlisted` | Cesta chybí v `allowed_bind_mounts`. Sockguard 2.4.10 povoluje jen přesné cesty, ne podadresáře |
| `No connection could be made` nebo `connection refused` | Proxy neběží, port 2376 není publikovaný nebo ho blokuje firewall |
| Chyba certifikátu při připojení | IP adresa v `subjectAltName` serverového certifikátu neodpovídá adrese v kontextu, nebo CN klienta chybí v `common_names` |
| Build končí odmítnutím `/session` nebo `/grpc` | Chybí `DOCKER_BUILDKIT=0` |
| `Bind mount failed: '...' does not exist` | Docker na Synology chybějící zdrojovou složku sám nevytvoří, složka se založí předem |
| Cesta v příkazu z Git Bash se změní na cestu ve Windows | Před příkaz patří `MSYS_NO_PATHCONV=1` |
| Proxy se po startu ukončí | Chybná pravidla nebo nečitelné certifikáty. Důvod je v `docker logs docker-guard` |
