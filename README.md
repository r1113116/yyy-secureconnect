# 🌐 YYY SecureConnect

**Een netwerk tussen Brussel en New York, in 3D in je browser.**
Schoolproject netwerken · Thomas More · Groep 7

## ▶️ [Open de 3D-versie](https://r1113116.github.io/yyy-secureconnect/) &nbsp;·&nbsp; 🎬 [Bekijk de film (7 min)](https://r1113116.github.io/yyy-secureconnect/film.mp4)

Werkt het best op een computer, in Chrome of Edge. Er is niets te installeren.

![Het serverlokaal in 3D](beeld-lokaal.jpg)

---

## Wat zit erin?

| Onderdeel | Wat je ziet |
|---|---|
| 🏢 Serverlokaal | D111 en D112 nagebouwd in 3D, met racks en bekabeling |
| 📦 Pakketje volgen | Een ping van pc tot pc, toestel per toestel |
| 🔒 VPN-tunnel | Versleuteld verkeer tussen FW_BRU en FW_NY |
| 🧱 Firewall | Een regel maken die ping blokkeert |
| 🛠️ Storing | Een poort uitzetten en het probleem oplossen |
| 💻 Laptop | Opdrachtprompt, PuTTY, Wireshark, Zabbix en Syslog |
| ✅ Oefenen | Quiz en oefeningen |

> Dit is een **simulatie** om het netwerk te tonen, geen echt netwerk.

## Het pakketje door de VPN-tunnel

![Pakketje in de VPN-tunnel](beeld-vpn.jpg)

## De firewall blokkeert

![De firewall weigert het pakketje](beeld-firewall.jpg)

---

## Zelf uitproberen

Klik in de website op **Lokaal** en daarna op **Aan de pc: Brussel**.

| Waar | Gebruiker | Wachtwoord |
|---|---|---|
| Windows | `student` | `Cisco12345!` |
| PuTTY (routers, switches, firewalls) | `admin` | `cisco` |

Deze logins bestaan alleen in de simulatie.

### 1. Ping naar New York

Open de **Opdrachtprompt**:

```
ping 10.1.0.10
```

De eerste ping kan mislukken, omdat de VPN-tunnel dan nog wordt opgebouwd. Ping gewoon opnieuw.

### 2. Blokkeer de ping op de firewall

Open **PuTTY**, kies **FW_BRU** en typ:

```
configure
set rulebase security rules blokkeer-ping source 10.4.0.0/22 destination 10.1.0.0/22 application icmp action deny
commit
```

Ping opnieuw: je krijgt geen antwoord meer.

### 3. Haal de regel weer weg

```
delete rulebase security rules blokkeer-ping
commit
```

---

**Groep 7:** Yusuf Akdogan · Yurday Akça · Yunus Arikan
