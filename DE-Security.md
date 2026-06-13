# Sicherheit — Authentifizierung, MFA & Best Practices

🌐 **Sprache / Language:** [EN](Security) · [FR](FR-Security) · [ES](ES-Security) · [TR](TR-Security) · [EL](EL-Home) · **DE**

---

Tesla Carview verarbeitet sensible Daten: Fahrzeugstandort, Ladehistorie und Steuerbefehle an dein Auto. Diese Seite erklärt, wie die App abgesichert ist und was **du** tun solltest, um deine Installation sicher zu halten.

---

## Login-Optionen

### 1. Benutzername + Passwort (Standard)
- Passwörter werden mit bcrypt gehasht (Kostenfaktor 12)
- Fehlgeschlagene Logins sind rate-limitiert: nach 5 Fehlversuchen wird das Konto für 15 Minuten gesperrt
- Alle Login-Ereignisse werden im Audit-Log festgehalten

**Gute Passwort-Praktiken:**
- Verwende eine Passphrase: `Sonne-Berg-Auto-Kaffee` (4+ Wörter, leicht zu merken, schwer zu knacken)
- Mindestens 12 Zeichen — länger ist besser
- Keine Passwörter von anderen Diensten wiederverwenden
- Passwort-Manager nutzen (Bitwarden, 1Password, KeePass)

### 2. Passkeys (passwortlos, empfohlen)
Passkeys verwenden die Biometrie deines Geräts (Fingerabdruck, Face ID) anstelle eines Passworts. Sie sind Phishing-resistent und deutlich sicherer.

Einrichten:
1. **Einstellungen → Sicherheit → Passkey hinzufügen**
2. Der Browser öffnet eine biometrische Aufforderung — bestätige mit Finger oder Gesicht
3. Fertig — du kannst dich jetzt nur mit deiner Biometrie anmelden

Passkeys funktionieren auf:
- Mac (Touch ID)
- iPhone/iPad (Face ID / Touch ID)
- Android (Fingerabdruck)
- Windows (Windows Hello)
- Hardware-Keys (YubiKey)

> Der Tesla-Auto-Browser unterstützt keine Passkeys. Im Auto Benutzername + Passwort mit „Angemeldet bleiben" verwenden.

### 3. MFA / Zwei-Faktor-Authentifizierung (TOTP)
Füge eine zusätzliche Sicherheitsschicht mit einer Authenticator-App hinzu:
1. **Einstellungen → Sicherheit → MFA aktivieren**
2. QR-Code mit Google Authenticator, Authy, Bitwarden oder ähnlichem scannen
3. Den 6-stelligen Code zur Bestätigung eingeben

Nach dem Einrichten: Jeder Login erfordert dein Passwort + den 6-stelligen Code.

**Backup-Codes nicht vergessen:** Die 10 Backup-Codes werden nur einmal angezeigt — in einem Passwort-Manager speichern oder ausdrucken.

**Admins können MFA für alle Benutzer erzwingen:**
```env
# .env — MFA-Pflicht für alle neuen Benutzer:
MFA_REQUIRED_FOR_NEW_USERS=true
```

---

## Session-Sicherheit

| Einstellung | Wert |
|---|---|
| Access-Token-Laufzeit | 15 Minuten (kurzlebig) |
| Refresh-Token — Standard | 7 Tage |
| Refresh-Token — „Angemeldet bleiben" | 90 Tage |
| Refresh-Token Speicherort | `httpOnly`, `Secure`, `SameSite=Lax` Cookie |
| Token-Rotation | Neuer Refresh-Token bei jeder Nutzung |

Tokens werden als SHA-256-Hashes gespeichert — der Klartext berührt nie die Datenbank.

**Warum kein localStorage?** localStorage ist per JavaScript lesbar und damit XSS-anfällig. Der Access-Token im Arbeitsspeicher verschwindet bei Tab-Schließung, der httpOnly-Cookie nicht und kann von JavaScript nicht gelesen werden.

---

## Verschlüsselung gespeicherter Daten

Sensible Datenbankfelder werden mit AES-256-GCM verschlüsselt:

| Daten | Verschlüsselt |
|---|---|
| Tesla OAuth Access-Token | Ja (`v1:iv:tag:ciphertext`) |
| Tesla OAuth Refresh-Token | Ja |
| TOTP MFA-Secret | Ja |
| Tesla Virtual-Key Private-Key | Ja |

Der Verschlüsselungskey liegt unter `data/.encryption-key` und wird beim ersten Start automatisch erzeugt. **Dieser Key gehört ins Backup** — ohne ihn sind Tesla-Verbindungen, MFA-Setups und Virtual-Keys verloren.

---

## IT-Sicherheits-Best-Practices für deinen Server

Neben der integrierten Sicherheit von Tesla Carview braucht auch dein Server Schutz.

### SSH absichern

**Passwort-Authentifizierung deaktivieren — nur SSH-Keys nutzen:**

```bash
# Schlüsselpaar auf deinem LOKALEN Computer generieren:
ssh-keygen -t ed25519 -C "tesla-server"

# Public Key auf den Server kopieren:
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@DEINE-SERVER-IP

# Auf dem Server Passwort-Auth deaktivieren:
nano /etc/ssh/sshd_config
```
Diese Zeilen ändern:
```
PasswordAuthentication no
PermitRootLogin prohibit-password
PubkeyAuthentication yes
```
```bash
systemctl restart sshd
```

> Teste den Key-basierten Login **bevor** du die aktuelle SSH-Session schließt.

**Standard-SSH-Port ändern (optional, reduziert Log-Rauschen):**
```bash
# In /etc/ssh/sshd_config:
Port 2222    # Beliebiger nicht-standardmäßiger Port

# Firewall aktualisieren:
ufw allow 2222/tcp
ufw delete allow 22/tcp
systemctl restart sshd
```

### Firewall (UFW)

Das Setup-Skript konfiguriert UFW automatisch. Überprüfen:

```bash
ufw status verbose
```

Sollte zeigen:
```
Status: active
To                         Action      From
--                         ------      ----
22/tcp (oder dein Port)    ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
```

Alle anderen Ports sollten nicht öffentlich erreichbar sein.

### Fail2ban (Brute-Force-Schutz)

Fail2ban sperrt automatisch IPs, die wiederholt SSH- oder Web-Logins fehlschlagen. Das Setup-Skript installiert und konfiguriert es.

Status prüfen:
```bash
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-tesla-login
```

IP entsperren (falls du dich ausgesperrt hast):
```bash
fail2ban-client set sshd unbanip DEINE-IP
```

**Sperrzeiten:**

| Szenario | Fehlversuche | Zeitraum | Sperrzeit |
|---|---|---|---|
| Login 401 (Brute-Force) | 3 | 60 s | 10 min |
| Rate-Limit überschritten | 3 | 60 s | 3 min |
| SSH-Brute-Force | 5 | 600 s | 1 h |

Das App-seitige Account-Lockout (5 Fehlversuche → 15 min) und fail2ban ergänzen sich: fail2ban schützt auf Netzwerkebene, bevor Anfragen Node.js erreichen.

### Alles aktuell halten

**Automatische OS-Updates:**
```bash
apt install unattended-upgrades -y
dpkg-reconfigure unattended-upgrades  # Ja auswählen
```

**Automatische Tesla Carview Updates:**
```env
# In /opt/tesla-carview/backend/.env:
AUTO_UPDATE_ENABLED=true
```

Updates laufen nächtlich um ~03:30 (Europe/Berlin).

**Docker-Image Updates:**
```bash
docker compose -f /opt/tesla-carview/docker-compose.prod.yml pull
docker compose -f /opt/tesla-carview/docker-compose.prod.yml up -d
```

### HTTPS & Zertifikatserneuerung

Let's Encrypt Zertifikate laufen alle 90 Tage ab und erneuern sich automatisch per Cron-Job (vom Install-Skript eingerichtet).

Zertifikatsstatus prüfen:
```bash
certbot certificates
```

Erneuerung testen (Probelauf, keine Änderungen):
```bash
certbot renew --dry-run
```

Erneuerung erzwingen:
```bash
certbot renew --force-renewal
systemctl restart nginx
```

### `.env`-Datei schützen

Deine `.env`-Datei enthält Tesla Client-ID, Client-Secret und JWT-Secret. Sie darf niemals:
- In git commitet werden (steht in `.gitignore` — nicht überschreiben)
- Öffentlich zugänglich sein
- In Screenshots oder Support-Anfragen geteilt werden

```bash
# Berechtigungen prüfen — sollte 600 sein (nur Eigentümer lesen/schreiben):
ls -la /opt/tesla-carview/backend/.env

# Korrigieren falls falsch:
chmod 600 /opt/tesla-carview/backend/.env
```

### Audit-Log

Tesla Carview protokolliert alle sicherheitsrelevanten Aktionen:
- Login-Versuche (Erfolg und Fehlschlag)
- Konto-Sperrungen
- Passwort-Änderungen
- Fahrzeugbefehl-Ausführungen
- Datenlöschungen
- Admin-Aktionen

Einsehen unter: **Admin → Audit-Log**

Exportieren: **Admin → Audit-Log → CSV exportieren**

---

## Sicherheits-Header

Die nginx-Konfiguration von Tesla Carview enthält moderne Sicherheits-Header:
- `Content-Security-Policy` (CSP) — verhindert XSS
- `Strict-Transport-Security` (HSTS) — erzwingt HTTPS
- `X-Frame-Options: DENY` — verhindert Clickjacking
- `X-Content-Type-Options: nosniff`
- `Permissions-Policy` — schränkt Browser-Features ein

Header prüfen: [securityheaders.com](https://securityheaders.com)

---

## Sicherheitslücke melden

Sicherheitsproblem gefunden? Bitte verantwortungsvoll melden:
- **Kein** öffentliches GitHub-Issue öffnen
- E-Mail: siehe [SECURITY.md](https://github.com/KnevS/Tesla-Carview/blob/main/SECURITY.md) im Repository
- Antwort wird innerhalb von 48 Stunden angestrebt

---

## Sicherheits-Checkliste für neue Installationen

- [ ] SSH Key-basierte Auth aktiviert, Passwort-Auth deaktiviert
- [ ] Firewall aktiv (UFW), nur Ports 22/80/443 offen
- [ ] Fail2ban läuft
- [ ] Starkes Admin-Passwort (16+ Zeichen oder Passphrase)
- [ ] MFA für Admin-Konto aktiviert
- [ ] `.env`-Datei-Berechtigungen auf 600 gesetzt
- [ ] Auto-Updates aktiviert (OS + Tesla Carview)
- [ ] Regelmäßige Backups konfiguriert (siehe [Backup & Wiederherstellung](DE-Backup-and-Restore))
- [ ] Audit-Log regelmäßig geprüft

---

## Erweiterte IT-Sicherheit für selbst gehostete Systeme

Dieser Abschnitt richtet sich an alle, die eine eigene Server-Infrastruktur betreiben. Die Empfehlungen gelten unabhängig von Tesla Carview für jedes selbst gehostete System.

### Container-Sicherheit (Docker)

Docker-Container sind keine vollständige Sicherheitsgrenze. Folgende Maßnahmen reduzieren das Risiko:

**Keine unnötigen Capabilities:**
```yaml
# docker-compose.yml
services:
  app:
    security_opt:
      - no-new-privileges:true  # verhindert Privilege Escalation
    cap_drop:
      - ALL                     # alle Linux Capabilities entfernen
    cap_add:
      - NET_BIND_SERVICE        # nur was wirklich gebraucht wird
```

**Docker-Socket nicht exponieren:**  
Das Docker-Socket (`/var/run/docker.sock`) erlaubt Root-Zugriff auf den Host. Niemals in Containern einbinden die aus dem Internet erreichbar sind.

**Images aktuell halten:**  
Veraltete Base-Images (nginx, node, postgres) enthalten oft bekannte Schwachstellen (CVEs). Tools wie [Watchtower](https://containrrr.dev/watchtower/) oder [Renovate](https://docs.renovatebot.com/) automatisieren Updates.

**Image-Scan in CI:**
```yaml
# GitHub Actions — Trivy Scan
- uses: aquasecurity/trivy-action@master
  with:
    image-ref: ghcr.io/user/image:latest
    severity: HIGH,CRITICAL
    exit-code: '1'
    ignore-unfixed: true
```

---

### Supply-Chain-Sicherheit (npm / Dependencies)

Jede externe Dependency ist ein potenzieller Angriffspunkt. Sogenannte Supply-Chain-Angriffe — bei denen ein populäres Paket kompromittiert wird — nehmen zu.

**Automatische Schwachstellen-Prüfung:**
```bash
npm audit --audit-level=high   # lokal
npm audit fix                  # automatisch beheben
```

**Dependabot aktivieren** (kostenlos für GitHub-Repos):
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
```

Dependabot öffnet automatisch Pull Requests wenn Dependencies veraltete oder unsichere Versionen haben.

**Typosquatting vermeiden:**  
Vor dem `npm install` unbekannter Pakete immer den exakten Paket-Namen prüfen. Häufige Angriffe: `coiors` statt `colors`, `nodemon2` statt `nodemon`.

**`package-lock.json` committen:**  
Die Lock-Datei fixiert genaue Versionsnummern und verhindert, dass `npm install` unbemerkt neuere (ggf. kompromittierte) Versionen installiert.

---

### Geheimnisverwaltung (Secrets)

Secrets (API-Keys, Passwörter, Tokens) in falschen Händen sind das häufigste Einfallstor.

**Was niemals in git kommt:**
- `.env`-Dateien mit echten Credentials
- Private SSH-Keys
- Zertifikats-Keys
- Datenbank-Passwörter

**`.gitignore` konfigurieren:**
```gitignore
.env
.env.local
.env.*.local
*.key
*.pem
secrets/
```

**Bereits commitet? Sofort handeln:**
```bash
# 1. Secret sofort rotieren (neuen Key generieren)
# 2. Aus Git-History entfernen:
git filter-repo --path .env --invert-paths
# 3. Force Push — Warnung: ändert History!
git push --force-with-lease
```

**Secret-Scanning aktivieren:**  
GitHub scannt Repositories automatisch auf bekannte Secret-Muster und warnt. Für zusätzliche Sicherheit [Gitleaks](https://github.com/gitleaks/gitleaks) als Pre-Commit-Hook oder CI-Schritt einsetzen:
```yaml
- uses: gitleaks/gitleaks-action@v2
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

### DSGVO-konforme Datenhaltung

Wer personenbezogene Daten verarbeitet (auch für eigene Fahrzeuge), sollte diese Grundsätze beachten:

| Grundsatz | Umsetzung |
|---|---|
| Datensparsamkeit | Nur das speichern was wirklich gebraucht wird |
| Speicherbegrenzung | Automatische Löschung alter Daten (z.B. Logs nach 30 Tagen) |
| Integrität & Vertraulichkeit | Verschlüsselung at-rest und in-transit |
| Löschkonzept | Klare Prozesse für Datenlöschung auf Anfrage |

**Log-Rotation einrichten:**
```bash
# /etc/logrotate.d/app
/var/log/app/*.log {
    daily
    rotate 30          # 30 Tage aufbewahren
    compress
    missingok
    notifempty
}
```

**Backup-Verschlüsselung:**
```bash
# Backup mit AES-256 verschlüsseln
openssl enc -aes-256-cbc -pbkdf2 \
    -k "$BACKUP_KEY" \
    -in backup.json \
    -out backup.json.enc

# Entschlüsseln
openssl enc -d -aes-256-cbc -pbkdf2 \
    -k "$BACKUP_KEY" \
    -in backup.json.enc \
    -out backup.json
```

Den Schlüssel getrennt vom Backup aufbewahren (z.B. Passwort-Manager).

---

### Monitoring & Incident Response

**Was überwacht werden sollte:**
- Fehlgeschlagene Login-Versuche (Spike = Brute-Force-Angriff)
- Ungewöhnliche Zugriffszeiten (3 Uhr nachts?)
- Disk-Auslastung (> 80% = Problem kommt)
- Container-Crashes / Restarts
- TLS-Zertifikat-Ablauf (> 14 Tage Puffer halten)

**Einfaches HTTP-Monitoring:**
```bash
# Health-Endpunkt alle 5 Minuten prüfen
*/5 * * * * curl -sf https://deine-app.de/api/health || \
  curl -X POST "$WEBHOOK_URL" -d '{"text":"App down!"}'
```

**Im Ernstfall (Breach-Verdacht):**
1. Sofort: Alle Sessions invalidieren (alle Refresh-Tokens löschen)
2. Sofort: Passwörter aller Nutzer zurücksetzen
3. Sofort: Tesla OAuth-Token widerrufen (in Tesla-App: Drittanbieter-Zugriff entziehen)
4. Analyse: Audit-Log der letzten 24h prüfen
5. Danach: Ursache finden und schließen

---

### Härtungs-Checkliste für selbst gehostete Apps

- [ ] HTTPS mit gültigem Zertifikat, HSTS aktiviert
- [ ] SSH nur per Key, kein Passwort-Login
- [ ] Firewall: nur notwendige Ports offen
- [ ] Fail2ban oder ähnlicher Brute-Force-Schutz
- [ ] OS und Container-Images automatisch aktuell halten
- [ ] Secrets nicht in git, `.gitignore` vollständig
- [ ] Secret-Scanning in CI (Gitleaks o.ä.)
- [ ] Dependency-Scanning (npm audit / Dependabot)
- [ ] Log-Rotation konfiguriert (max. 30–90 Tage)
- [ ] Backups existieren, verschlüsselt, regelmäßig getestet
- [ ] Monitoring mit Alert bei Ausfall
- [ ] Incident-Response-Plan existiert (auch wenn es nur eine Notiz ist)

---

*Dieses Wiki wird automatisch aus dem Repository generiert. Zuletzt aktualisiert: siehe [Commits](https://github.com/KnevS/Tesla-Carview/commits/main).*
