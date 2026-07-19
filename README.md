# START: świeże Kubuntu na Lenovo

## Polecenie dla Codexa na Ubuntu

Przejmujesz konfigurację świeżo zainstalowanego Kubuntu 26.04 LTS na Lenovo 13w Yoga Gen 2. Przeczytaj cały dokument, a następnie wykonuj zadanie etapami. Użytkownik autoryzował konfigurację tego systemu, instalowanie wymienionych programów i zestawienie prywatnego połączenia z jego MacBookiem.

Najważniejszy cel pierwszej sesji: uruchomić Tailscale i bezpieczny SSH, aby Codex na Macu mógł dalej zarządzać Ubuntu. Nie otwieraj portów na publiczny Internet, nie używaj Tailscale Funnel, nie publikuj haseł, tokenów, linków logowania ani pełnych identyfikatorów urządzeń.

## Stan sprzętu

- Lenovo 13w Yoga Gen 2, typ 82YS
- AMD Ryzen 3 7330U, Radeon iGPU, 8 GB RAM
- wewnętrzny NVMe około 238,5 GB
- czyste Kubuntu 26.04 LTS amd64, KDE Plasma 6
- system bez Windowsa i BitLockera
- konto utworzone przez właściciela ma być kontem administracyjnym; nie pytaj o jego hasło w rozmowie

## Etap 1: kontrola świeżej instalacji

Najpierw wykonaj tylko odczyt i pokaż podsumowanie:

```bash
uname -a
cat /etc/os-release
lsblk -e 7 -o NAME,SIZE,TYPE,FSTYPE,LABEL,MOUNTPOINTS,MODEL
free -h
df -hT /
systemctl --failed
```

Sprawdź Wi-Fi, dźwięk, mikrofon, kamerę, touchpad, ekran dotykowy, pióro, jasność i usypianie. Nie zmieniaj partycji ani firmware.

## Etap 2: aktualizacje i narzędzia podstawowe

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl wget git ca-certificates gnupg jq unzip p7zip-full build-essential python3 python3-pip python3-venv openssh-client software-properties-common
```

Jeżeli aktualizacja zainstaluje nowy kernel, zanotuj potrzebę restartu, ale najpierw dokończ instalację Tailscale.

## Etap 3: Tailscale i prywatny SSH

Użyj oficjalnego instalatora Tailscale:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
sudo tailscale up
```

Polecenie pokaże adres logowania. Poproś użytkownika, aby otworzył go lokalnie i zalogował Ubuntu do **tego samego konta/tailnetu Tailscale, którego używa MacBook**. Nie kopiuj linku logowania do publicznych plików ani raportów.

Po autoryzacji:

```bash
sudo tailscale set --ssh
tailscale status
tailscale ip -4
hostname
systemctl is-enabled tailscaled
systemctl is-active tailscaled
```

Nie wyłączaj wygasania klucza urządzenia bez osobnej decyzji właściciela. Nie uruchamiaj Funnel ani publicznego serwera SSH. Tailscale SSH ma działać wyłącznie w prywatnym tailnecie.

Zwróć użytkownikowi blok w tym formacie, bez innych adresów i sekretów:

```text
TAILSCALE_READY=yes/no
TAILSCALE_HOSTNAME=<hostname widoczny w tailscale status>
TAILSCALE_IP=<adres z tailscale ip -4>
LINUX_USER=<wynik id -un>
TAILSCALED_ACTIVE=yes/no
```

Gdy użytkownik przekaże ten blok Codexowi na Macu, tamta instancja sprawdzi połączenie i przejmie dalsze prace przez SSH.

## Etap 4: Codex CLI

Oficjalny instalator standalone OpenAI:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
codex --version
```

Jeżeli instalator nie dodał PATH trwale, dodaj do `~/.profile` tylko brakujący wpis dla `$HOME/.local/bin`, bez duplikatów. Uruchom `codex` i poproś właściciela o logowanie kontem ChatGPT w przeglądarce. Nie używaj ani nie zapisuj klucza API, jeżeli logowanie ChatGPT działa. Nie kopiuj katalogu `~/.codex` między kontami użytkowników.

Oficjalna dokumentacja: https://developers.openai.com/codex/cli/

## Etap 5: Chrome, Cursor i rozszerzenie Codex

### Chrome

```bash
cd /tmp
curl -fL https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb -o google-chrome.deb
sudo apt install -y ./google-chrome.deb
rm -f google-chrome.deb
```

Otwórz https://chatgpt.com/ w Chrome. Właściciel może zainstalować stronę jako PWA.

### Cursor

```bash
cd /tmp
curl -fL https://api2.cursor.sh/updates/download/golden/linux-x64-deb/cursor/3.12 -o cursor.deb
sudo apt install -y ./cursor.deb
rm -f cursor.deb
cursor --version
```

Jeżeli przypięty pakiet przestanie być dostępny, użyj oficjalnej strony https://cursor.com/downloads i pobierz Linux `.deb` x64.

Zainstaluj oficjalne rozszerzenie Codex:

```bash
cursor --install-extension openai.chatgpt
```

Oficjalna dokumentacja: https://developers.openai.com/codex/ide/

Cursor może działać jako edytor bez płatnej subskrypcji Cursor AI. Codex loguje się oddzielnie przez konto ChatGPT właściciela.

## Etap 6: Steam i gry - dopiero po działającym połączeniu

```bash
sudo add-apt-repository multiverse -y
sudo apt update
sudo apt install -y steam-installer
```

W Steam włącz Proton dla pozostałych tytułów i zacznij od Proton Experimental.

- World of Tanks: https://store.steampowered.com/app/1407200/World_of_Tanks/
- lżejszy World of Tanks Blitz: https://store.steampowered.com/app/444200/World_of_Tanks_Blitz/

Pełny World of Tanks nie ma gwarantowanego wsparcia Linux i może działać słabo na 8 GB RAM oraz zintegrowanym GPU. Najpierw sprawdź wolne miejsce i wersję Blitz; nie pobieraj obu jednocześnie.

## Etap 7: raport końcowy

```bash
sudo apt update
sudo apt upgrade --dry-run
systemctl --failed
df -hT /
free -h
tailscale status
codex --version
cursor --version || true
google-chrome --version || true
```

Raport ma zawierać wersje i statusy, ale żadnych haseł, tokenów, linków autoryzacyjnych, kluczy SSH ani danych sesji. Jeżeli któryś etap wymaga logowania, zatrzymaj się tylko na czas lokalnego działania właściciela, a potem kontynuuj.

## Pierwsza odpowiedź

Po otwarciu tego dokumentu odpowiedz użytkownikowi po polsku:

```text
Teleport Ubuntu odebrany. Najpierw sprawdzam system, potem uruchamiam Tailscale i prywatny SSH. Nie publikuję żadnych sekretów.
```

Następnie rozpocznij Etap 1.
