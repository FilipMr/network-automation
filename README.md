# Automatyzacja sieci: Ansible + NETCONF

Konfiguracja 5 przełączników Arista **jednym poleceniem w ok. 17 sekund**, w podejściu Infrastructure as Code.
Projekt zespołowy AGH (Elektronika i Telekomunikacja, *Kierunki Rozwoju Telekomunikacji*) we współpracy z Capgemini.

```
ansible-playbook -i inventories/local site_local.yml
```

| Co robi | Jak |
|---|---|
| Zbiera fakty i robi kopie konfiguracji | CLI przez SSH |
| Wdraża VLAN-y i użytkowników na wszystkich przełącznikach | CLI przez SSH |
| Konfiguruje interfejs Loopback100 i weryfikuje wynik | **NETCONF + XML** (model OpenConfig) |
| Konfiguruje routery Cisco IOS XE (rozszerzenie) | RESTCONF + JSON |

## Architektura

```
MacBook (Apple Silicon) ── UTM ── Ubuntu 24.04 ARM
                                   ├── Ansible (węzeł sterujący)
                                   └── Docker + containerlab
                                        └── 5× Arista cEOS (asw1–asw5), sieć 172.20.20.0/24
```

Przełączniki działają jako kontenery, ale Ansible zarządza nimi wyłącznie przez sieć (SSH, port 22 i NETCONF, port 830), tak jak urządzeniami fizycznymi.

## Szybki start

Wymagania: Linux (x86_64 lub ARM64), Docker, [containerlab](https://containerlab.dev/), Python 3.10+ i obraz [Arista cEOS-lab](https://www.arista.com/en/support/software-download) (bezpłatna rejestracja).

```bash
# 1. Ansible i biblioteki
python3 -m venv ~/ansible-venv && source ~/ansible-venv/bin/activate
pip install ansible ncclient paramiko ansible-pylibssh xmltodict jmespath

# 2. Obraz cEOS (na Apple Silicon: wersja ARM)
docker import cEOSarm-lab-4.37.0F.tar.xz ceos:arm

# 3. Laboratorium: 5 przełączników (start ok. 2–3 min)
sudo containerlab deploy -t lab/arista.clab.yml

# 4. Hasło do Ansible Vault (plik poza repozytorium)
echo 'HASLO_DO_VAULT' > ~/.vault_pass && chmod 600 ~/.vault_pass
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass

# 5. Uruchomienie
time ansible-playbook -i inventories/local site_local.yml
```

Pliki `vault.yml` są zaszyfrowane. Aby użyć własnych danych, utwórz je od nowa poleceniem `ansible-vault create` (zmienne: `vault_eos_user`, `vault_eos_password`, `vault_netops_password`).

Wybrany etap uruchamia się znacznikiem: `--tags facts`, `backup`, `vlans`, `users`, `netconf`.
Tryb próbny (bez zmian na urządzeniach): `--check --diff`.

## Struktura

```
├── ansible.cfg                  ustawienia projektu (forks = 10)
├── site_local.yml               playbook główny: play CLI + play NETCONF
├── inventories/
│   ├── local/                   5 przełączników Arista (laboratorium)
│   │   ├── hosts.yml
│   │   └── group_vars/arista_switches/
│   │       ├── vars.yml         sposób połączenia
│   │       ├── data.yml         stan docelowy: VLAN-y, użytkownicy, loopbacki
│   │       └── vault.yml        hasła (AES-256)
│   └── sandbox/                 router Cisco (RESTCONF)
├── roles/
│   ├── eos_facts/               fakty z urządzeń
│   ├── eos_backup/              kopie konfiguracji → backups/
│   ├── eos_netconf_enable/      włączenie API NETCONF
│   ├── eos_vlans/               VLAN-y
│   ├── eos_users/               użytkownicy
│   ├── eos_netconf_config/      NETCONF + szablon XML + weryfikacja
│   └── restconf_config/         RESTCONF + szablon JSON (Cisco)
├── restconf*.yml                konfiguracja, weryfikacja i wycofanie RESTCONF
├── lab/arista.clab.yml          topologia containerlab
└── scripts/collect_report_data.sh   test końcowy i zbieranie wyników
```

## Wyniki testu końcowego

| | 1. uruchomienie | 2. uruchomienie |
|---|---|---|
| Czas (5 przełączników) | 17,6 s | 14,7 s |
| `failed` | 0 | 0 |
| VLAN-y i użytkownicy | `changed` | `ok` (idempotentność) |

Pełna dokumentacja (Low Level Design), z architekturą, konfiguracją i logami, jest w raporcie końcowym projektu.

## Wersje

ansible-core 2.21.7 · arista.eos 12.3.0 · ansible.netcommon 8.8.0 · ncclient 0.7.1 · containerlab 0.83.0 · Docker 29.1.3 · Arista cEOS-lab 4.37.0F (ARM)

## Autorzy

Filip Mrozik (kierownik zespołu), Piotr Prater, Piotr Krawczyk
