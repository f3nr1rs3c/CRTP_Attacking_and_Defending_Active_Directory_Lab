<img width="1672" height="941" alt="CRTP BANNER" src="https://github.com/user-attachments/assets/19f69e98-4cbd-4321-a319-bb1c3d637e48" />


# CRTP — Attacking & Defending Active Directory Lab Raporu


> Çok ormanlı / çok domainli bir Active Directory ortamının uçtan uca penetration test'i. Tek bir düşük yetkili kullanıcıdan (`dcorp\student89`) başlayıp **üç ayrı AD forest'ın** tamamen ele geçirilmesiyle sonuçlanıyor.

![Platform](https://img.shields.io/badge/Platform-Active%20Directory-blue)
![Certification](https://img.shields.io/badge/Cert-CRTP-red)
![Findings](https://img.shields.io/badge/Bulgular-20-orange)
![Critical](https://img.shields.io/badge/Critical-11-critical)
![Framework](https://img.shields.io/badge/Mapped%20to-MITRE%20ATT%26CK-green)

---

## ⚠️ Uyarı (Disclaimer)

Bu repo, yalnızca **izole ve eğitim amaçlı bir lab ortamında** — **Altered Security CRTP ("Certified Red Team Professional")** ortamında — yürütülen bir engagement'ı belgeler. Hiçbir production sistemine, gerçek bir kuruma veya üçüncü taraf varlığa dokunulmamıştır.

Repo **eğitim ve savunma (defensive)** amacıyla hazırlanmıştır: tek tek "önemsiz" görünen misconfiguration'ların nasıl zincirlenerek tam forest compromise'a dönüştüğünü — ve en az bunun kadar önemlisi, **her birinin nasıl tespit edilip düzeltileceğini** — göstermek için. Gösterilen tüm hash, SID, key ve IP adresleri tek kullanımlık bir laba aittir ve dışarıda hiçbir değeri yoktur.

> Sahibi olmadığınız veya test etmek için **açık yazılı izniniz** bulunmayan sistemlerde bu teknikleri kullanmayın.

---

## 📑 İçindekiler

- [CRTP Hakkında](#-crtp-hakkında)
- [Lab Ortamı](#-lab-ortamı)
- [Saldırı Zincirine Genel Bakış](#-saldırı-zincirine-genel-bakış)
- [Bulgu Özeti](#-bulgu-özeti)
- [Bulgular (Detaylı)](#-bulgular-detaylı)
- [Kullanılan Araçlar (Tooling)](#-kullanılan-araçlar-tooling)
- [Savunma Çıkarımları (Defensive Takeaways)](#-savunma-çıkarımları-defensive-takeaways)
- [Önceliklendirilmiş Düzeltme Planı](#-önceliklendirilmiş-düzeltme-planı)
- [Tam Rapor](#-tam-rapor)
- [Kaynaklar](#-kaynaklar)

---

## 🎯 CRTP Hakkında

**Certified Red Team Professional (CRTP)**, **Altered Security** tarafından sunulan, Active Directory saldırı ve savunmasına odaklanan uygulamalı bir sertifikasyondur. Memory-corruption türü zafiyetleri exploit etmek yerine, **AD'nin nasıl yapılandırıldığını ve işletildiğini** istismar etmeye odaklanır: delegation, trust'lar, ACL'ler, Kerberos, certificate services ve service account'lar.

Bu çözüm, engagement'ı risk seviyesine göre değil, **mantıksal/kronolojik saldırı zinciri sırasına** göre takip eder; böylece her adımın bir sonrakini nasıl mümkün kıldığı net görülür.

---

## 🏗 Lab Ortamı

Lab, üç forest üzerinde üç katmanlı bir trust mimarisi modeller:

| Forest / Domain | Rol | Domain Controller | Not |
|---|---|---|---|
| `dollarcorp.moneycorp.local` (dcorp) | Child domain — **başlangıç noktası** | `dcorp-dc` | `student89` ile initial foothold |
| `moneycorp.local` | **Forest root** | `mcorp-dc` | Enterprise CA barındırır (`moneycorp-MCORP-DC-CA`) |
| `eurocorp.local` (+ `eu.eurocorp.local`) | **Trusted external forest** | `eurocorp-dc` | Bidirectional forest trust üzerinden erişilir |

**Scope'taki kritik sistemler:** `dcorp-adminsrv`, `dcorp-appsrv`, `dcorp-mgmt`, `dcorp-ci` (Jenkins), `dcorp-mssql`, `dcorp-sql1` ve `eu-sql7.eu.eurocorp.local`.

**Giriş noktası:** VPN → RDP (`xfreerdp`) ile student workstation `dcorp-std89`'a düşük yetkili kullanıcı `dcorp\student89` olarak bağlanma.

```
Internet / VPN
      │
      ▼
 dcorp-std89  ── student89 (low-priv)
      │
      ▼
 dollarcorp.moneycorp.local  (child)
      │  SID History / krbtgt
      ▼
 moneycorp.local  (forest root)  ──►  Enterprise Admins
      │  forest trust / AD CS / SQL links
      ▼
 eurocorp.local  (trusted forest)  ──►  NT AUTHORITY\SYSTEM
```

---

## 🔗 Saldırı Zincirine Genel Bakış

1. **Local privilege escalation** — workstation üzerindeki zayıf service permission'ları (`student89` → local admin).
2. **Credential access** — açık SMB share üzerinde ifşa olmuş LSASS dump dosyaları + AMSI/ETW evasion + AES key ile Over-Pass-the-Hash → `dcorp-dc`'ye `svcadmin` olarak erişim.
3. **Domain dominance** — Kerberoasting, **DCSync**, Golden/Silver/Diamond ticket'lar, DSRM persistence ve unconstrained / constrained / resource-based **delegation abuse**.
4. **Forest-root escalation** — **SID History injection**, child domain compromise'ını `moneycorp.local` içinde **Enterprise Admins** seviyesine taşır.
5. **Cross-forest propagation** — forest-trust ticket forgery, **AD CS** misconfiguration (ESC1/ESC6) ve **SQL Server linked-server chain**, `eurocorp.local` içinde **NT AUTHORITY\SYSTEM**'e ulaşır.

> **Raporun ana tezi:** hiçbir bulgu tek başına felaket değildir — risk *kümülatif ve zincirlenebilir* olmasındadır. Flat admin model, overprivileged service account'lar, geniş delegation ve gevşek trust'lar; izole bug'lar değil, **mimari (architectural)** zayıflıklardır.

---

## 📊 Bulgu Özeti

| Risk | Adet |
|---|---|
| 🔴 Critical | 11 |
| 🟠 High | 6 |
| 🟡 Medium | 2 |
| 🟢 Low | 1 |
| **Toplam** | **20** |

| # | Bulgu | Risk | MITRE ATT&CK |
|---|---|:---:|---|
| 4.1 | Weak Local Service Permissions ile Privilege Escalation | 🟠 High | T1574.011 / T1068 |
| 4.2 | LSASS Memory Dump ile Credential Theft | 🔴 Critical | T1003.001 |
| 4.3 | AMSI/ETW Evasion (Endpoint Security Bypass) | 🟡 Medium | T1562.001 |
| 4.4 | AES Key ile Over-Pass-the-Hash | 🔴 Critical | T1550.003 / T1558.001 |
| 4.5 | Service Account SPN'leri üzerinden Kerberoasting | 🟠 High | T1558.003 |
| 4.6 | Excessive Replication Rights — **DCSync** | 🔴 Critical | T1003.006 |
| 4.7 | Golden / Diamond Ticket Persistence (krbtgt) | 🔴 Critical | T1558.001 |
| 4.8 | Silver Ticket (Machine/Service Account Hash) | 🟠 High | T1558.002 |
| 4.9 | DSRM Administrator Account ile Persistence | 🟠 High | T1098 / T1556 |
| 4.10 | Unconstrained Delegation — **Printer Bug** | 🔴 Critical | T1187 / T1558 |
| 4.11 | Constrained Delegation Abuse (S4U2Proxy alt-service) | 🔴 Critical | T1558 |
| 4.12 | Resource-Based Constrained Delegation (RBCD) | 🟠 High | T1558 |
| 4.13 | **SID History Injection** ile Cross-Forest Escalation | 🔴 Critical | T1134.005 |
| 4.14 | Cross-Forest Trust Abuse (inter-realm TGT forgery) | 🔴 Critical | T1482 / T1558 |
| 4.15 | Yetkisiz **GPO** Modification → code execution | 🔴 Critical | T1484.001 |
| 4.16 | **AD CS** Template / CA Misconfig (ESC1 / ESC6) | 🔴 Critical | T1649 |
| 4.17 | **SQL Linked Server Chain** ile Cross-Forest Compromise | 🔴 Critical | T1210 |
| 4.18 | **CI/CD (Jenkins)** üzerinden Service Account Creds | 🟠 High | T1552 / T1072 |
| 4.19 | Overprivileged Group / ACL / WMI Misconfig | 🟡 Medium | T1222.001 / T1078 |
| 4.20 | Weak / Shared Credential Management | 🟢 Low | T1552 |

---

## 🔍 Bulgular (Detaylı)

<details>
<summary><b>4.1 — Weak Local Service Permissions ile Privilege Escalation</b> 🟠</summary>

`BUILTIN\Users`, `SNMPTRAP` ve `AbyssWebServer` service'lerini yeniden yapılandırıp restart edebiliyordu (modifiable `ImagePath`). `PowerUp.ps1`'in `Invoke-ServiceAbuse` fonksiyonu binary path'i `net localgroup Administrators dcorp\student89 /add` olarak değiştirdi, service'i restart etti ve ardından eski haline döndürdü — VPN ile bağlı herhangi bir standart kullanıcıyı **local administrator**'a çevirerek. Tüm zincirin kök adımı budur.

**Düzeltme:** service-reconfigure/write haklarını `Users`/`Authenticated Users`'tan kaldır; kullanılmayan service'leri disable et; CIS endpoint baseline uygula; periyodik PowerUp/Seatbelt taramaları.
</details>

<details>
<summary><b>4.2 — LSASS Memory Dump ile Credential Theft</b> 🔴</summary>

İki LSASS minidump (`reverse.dmp`, `reversex.dmp`) **authentication gerektirmeyen bir SMB share**'de (`studentshare93`) duruyordu. `mimikatz sekurlsa::minidump` → `logonpasswords`, `EU\dbadmin` ve `EU-SQL7$` machine account için NTLM hash'leri ve Kerberos key'lerini ifşa etti. İkinci bir share'deki aynı SHA256, dump'ların sıfır izlenebilirlikle kopyalandığını gösterdi.

**Düzeltme:** açık share'leri kaldır; LSASS dump'larına DLP; **Credential Guard** + **LSA Protection (RunAsPPL)**; ifşa olan account key'lerini resetle (krbtgt için double reset dahil).
</details>

<details>
<summary><b>4.3 — AMSI / ETW Evasion</b> 🟡</summary>

Klasik PowerShell AMSI bypass'ları Defender tarafından yakalandı; bu yüzden in-memory bir .NET loader (`Loader.exe`) runtime'da **ETW'yi unhook** edip **AMSI'yi patch** etti ve Rubeus/SafetyKatz'in diskte iz veya telemetry bırakmadan çalışmasını sağladı. `dcorp-dc`'de Defender'ın GUI'den kapatılması gerekti (Tamper Protection açık) — policy'nin merkezi olarak enforce edilmediğinin işareti.

**Düzeltme:** ETW/AMSI-tamper tespiti olan behavioral EDR/XDR; HVCI + Credential Guard + LSA Protection; Tamper Protection/Defender'ı GPO/Intune ile merkezi enforce et; Script Block/Module log'larını SIEM'e gönder.
</details>

<details>
<summary><b>4.4 — AES Key ile Over-Pass-the-Hash</b> 🔴</summary>

Local admin ile Rubeus `asktgt /aes256 /createnetonly`, yalnızca AES256 key kullanarak **`svcadmin`** (Domain Admin-eşdeğeri bir service account) için network-only bir TGT üretti — parola gerekmeden. `winrs -r:dcorp-dc whoami` → `dcorp\svcadmin`. Klasik double-hop kısıtı, araçların `\\dcorp-dc\C$\Users\Public`'e `xcopy`'lenmesiyle aşıldı.

**Düzeltme:** privileged service account'ları **Protected Users** + "sensitive, cannot be delegated" yap; **gMSA**'ya geç; Authentication Policies/Silos ile logon'u kısıtla; anormal AS-REQ pattern'lerine alert.
</details>

<details>
<summary><b>4.5 — Service Account SPN'leri üzerinden Kerberoasting</b> 🟠</summary>

Herhangi bir authenticated user, `MSSQLSvc/dcorp-mgmt...:1433` gibi SPN'ler için TGS isteyebiliyordu. `$krb5tgs$23$` ticket'ı **offline** (hashcat `-m 13100`) crack edilir; lockout veya audit trail olmadan — tek savunma service account'ın parola gücüdür.

**Düzeltme:** SPN account'larını **gMSA**'ya taşı (120+ karakter, otomatik rotate); mümkün değilse 25+ karakter random parola; AES256 enforce, RC4 disable.
</details>

<details>
<summary><b>4.6 — Excessive Replication Rights (DCSync)</b> 🔴</summary>

`svcadmin`, domain root üzerinde **DS-Replication-Get-Changes / -All** haklarına sahipti — Domain Admin olmadan. `lsadump::evasive-dcsync`, **krbtgt** ve **Administrator** hash/AES key'lerini doğrudan DC'den çekti. Bu, 4.7 ve 4.13'ün doğrudan ön koşuludur.

**Düzeltme:** replication haklarını audit et (BloodHound); yalnızca DC/DA/EA bu haklara sahip olmalı; yanlış delegate edilmiş ACE'yi kaldır; Event ID 4662'ye (DRSGetNCChanges) alert; Defender for Identity deploy et.
</details>

<details>
<summary><b>4.7 — Golden / Diamond Ticket Persistence</b> 🔴</summary>

krbtgt key ile Rubeus `evasive-golden`, herhangi bir principal (Administrator dahil) için self-signed ve yıllarca geçerli TGT'ler forge etti. **Diamond** varyantı, *meşru* bir TGT'yi PAC'ini düzenledikten sonra re-sign eder ve klasik lifetime tabanlı tespitten kaçar. Persistence, krbtgt **iki kez** rotate edilene kadar parola reset'lerinden sağ çıkar.

**Düzeltme:** herhangi bir DA-seviyesi compromise sonrası double krbtgt reset; anormal ticket lifetime / PAC tutarsızlıklarını tespit et; önce 4.6'yı düzelt; Tiered Administration benimse.
</details>

<details>
<summary><b>4.8 — Silver Ticket</b> 🟠</summary>

Ele geçirilen bir machine/service account hash'i, tek bir service için geçerli TGS forge eder (ör. WinRM için `HTTP/`). KDC round-trip yok → DC'de görünmez; `winrs`/`Enter-PSSession` ile admin session.

**Düzeltme:** machine-account auto-rotation'ı (30 gün) açık tut; PAC validation enforce et; WinRM'i kısıtla (JEA + IP allowlist); Logon Type 3 için yeni source IP'lere alert.
</details>

<details>
<summary><b>4.9 — DSRM Administrator Persistence</b> 🟠</summary>

`DsrmAdminLogonBehavior = 2` ayarı, DC'nin local **DSRM** admin'inin normal operasyon sırasında network üzerinden (Pass-the-Hash) logon olmasına izin verir — domain account'larından bağımsız, krbtgt reset'inin bile kapatamadığı bir arka kapı.

**Düzeltme:** key'i default `0`'da tut ve DC bazında audit et; DSRM parolalarını rotate et (DC başına unique); LSA key'ine Sysmon/registry alerting; DC admin'i yalnızca PAW'lardan.
</details>

<details>
<summary><b>4.10 — Unconstrained Delegation (Printer Bug)</b> 🔴</summary>

`dcorp-adminsrv`, `TRUSTED_FOR_DELEGATION`'dı. **MS-RPRN** "Printer Bug" ile `dcorp-dc` coerce edilerek **DCORP-DC$** TGT'si Rubeus `monitor` ile LSASS'tan yakalandı → tam DC identity (DCSync, S4U2Self vb.).

**Düzeltme:** unconstrained delegation yalnızca DC'lerde olmalı — app server'lardan kaldır; gereksiz yerlerde Print Spooler'ı disable et; DC account'ları için Protected Users / "cannot be delegated"; BloodHound ile envanterle.
</details>

<details>
<summary><b>4.11 — Constrained Delegation Abuse (alternate service)</b> 🔴</summary>

`dcorp-adminsrv`'nin `msDS-AllowedToDelegateTo`'su `TIME/dcorp-dc`'ye izin veriyordu. **S4U2Proxy, SPN service-class'ını validate etmediği** için ticket'ın service'i `TIME` → **`LDAP`** olarak değiştirildi ve DC üzerinde directory op'ları (DCSync dahil) açıldı.

**Düzeltme:** `msDS-AllowedToDelegateTo`'yu audit et; hiçbir app server Tier 0'a delegate etmemeli; sname validation olan sürümlere patch'le; 4769 SPN mismatch'lerine alert.
</details>

<details>
<summary><b>4.12 — Resource-Based Constrained Delegation (RBCD)</b> 🟠</summary>

`dcorp\ciadmin`, `DCORP-MGMT` üzerinde **GenericWrite**'a sahipti; kontrol ettiği bir account için `msDS-AllowedToActOnBehalfOfOtherIdentity`'yi yazdı, ardından S4U2Self + S4U2Proxy ile `DCORP-MGMT` üzerinde Administrator'ı impersonate etti — DC'ye dokunmadan tam compromise.

**Düzeltme:** service account'lara computer object üzerinde GenericWrite/GenericAll verme; `MachineAccountQuota = 0`; RBCD attribute'u için Event ID 5136'ya alert; düzenli BloodHound ACL taraması.
</details>

<details>
<summary><b>4.13 — SID History Injection ile Cross-Forest Escalation</b> 🔴</summary>

Parent/child arasında SID Filtering default olarak uygulanmaz. Child krbtgt ile Rubeus `evasive-golden /sids:`, **forest-root Enterprise Admins SID'ini (…-519)** ExtraSIDs'e enjekte etti — ticket `moneycorp.local`'de EA olarak kabul edildi, ardından DCSync forest-root krbtgt'yi de ele geçirdi.

**Düzeltme:** EA/DA membership + SID History'yi yabancı SID'lere karşı audit et; Tier 0 segmentation + Defender for Identity; mümkünse single-domain forest tercih et; her iki forest'ın krbtgt'sini iki kez resetle.
</details>

<details>
<summary><b>4.14 — Cross-Forest Trust Abuse</b> 🔴</summary>

`Get-ADTrust`, `eurocorp.local`'e **bidirectional Uplevel forest trust** olduğunu doğruladı. Trust key ile bir inter-realm TGT forge edildi ve `asktgs /service:cifs/eurocorp-dc`, `\\eurocorp-dc\C$` erişimi verdi — yeni bir initial access olmadan trusted forest'a pivot.

**Düzeltme:** gereksiz trust'ları kaldır; **SID Filtering** + **Selective Authentication** aç; her iki tarafta Tier 0'ı bağımsız harden et; cross-realm 4768/4769'u izle; krbtgt + trust key'lerini rotate et.
</details>

<details>
<summary><b>4.15 — Yetkisiz GPO Modification</b> 🔴</summary>

`StudentMachines` OU'ya bağlı `DevOps Policy` GPO'sunun `gPCFileSysPath`/SYSVOL içeriği yazılabilirdi. Kötü amaçlı bir logon script veya scheduled task, **OU'daki her makinede SYSTEM olarak** (ve oturum açan her kullanıcıda) çalışır.

**Düzeltme:** GPO/SYSVOL write ACL'lerini DA/GPCO ile sınırla; "Write to GPO"yu audit et (BloodHound); Event ID 5136/4739 auditing + SIEM; kritik OU'lardaki GPO'lara change-approval.
</details>

<details>
<summary><b>4.16 — AD CS Misconfiguration (ESC1 / ESC6)</b> 🔴</summary>

`Certify find /vulnerable`, `ESC1-User` template'ini (`ENROLLEE_SUPPLIES_SUBJECT` + Client Auth EKU + `dcorp\RDPUsers`, `mcorp\Domain Users` için enroll hakkı) **ve** CA seviyesindeki `EDITF_ATTRIBUTESUBJECTALTNAME2` flag'ini (ESC6) işaretledi. Düşük yetkili bir kullanıcı SAN'a `Administrator` yazarak sertifika isteyip PKINIT ile TGT alabilir. `SmartCardEnrollment-Agent`, ESC3 tarzı enrollment-agent riski ekler.

**Düzeltme:** `certutil -setreg policy\EditFlags -EDITF_ATTRIBUTESUBJECTALTNAME2` + CA restart; `ENROLLEE_SUPPLIES_SUBJECT`'i kaldır / enroll haklarını daralt; enrollment-agent restrictions; ESC1–ESC8 checklist'ine karşı audit (Certipy/Certify).
</details>

<details>
<summary><b>4.17 — SQL Linked Server Chain ile Cross-Forest Compromise</b> 🔴</summary>

`Get-SQLServerLinkCrawl`, **DCORP-MSSQL → DCORP-SQL1 → DCORP-MGMT → EU-SQL7.EU.EUROCORP.LOCAL** zincirini takip etti; son hop **`sa` (sysadmin=1)** olarak authenticate oldu. `xp_cmdshell` ardından **NT AUTHORITY\SYSTEM** olarak OS komut çalıştırma verir — AD trust'larından tamamen bağımsız bir cross-forest path.

**Düzeltme:** gereksiz linked server'ları kaldır / least-priv link login'leri; `sa`'yı disable et + unique parola; `xp_cmdshell`'i disable et; cross-forest DB bağlantılarına ek onay + izleme.
</details>

<details>
<summary><b>4.18 — Jenkins CI/CD üzerinden Service Account Creds</b> 🟠</summary>

`dcorp-ci` üzerindeki Jenkins console'u (login `builduser`) service account **`dcorp\ciadmin`** olarak çalışıyordu. Groovy Script Console, `ciadmin` olarak keyfi komut çalıştırır — ki bu account DCORP-MGMT üzerinde GenericWrite'a da sahiptir (4.12). CI/CD, bir Tier-boundary ihlaline dönüştü.

**Düzeltme:** CI/CD'yi asla privileged domain account altında çalıştırma; Jenkins'te MFA + güçlü auth; Script Console'u kilitle; CI/CD'yi kendi tier'ı olarak ele al; patch + segment.
</details>

<details>
<summary><b>4.19 — Overprivileged Group / ACL / WMI Misconfig</b> 🟡</summary>

`dcorp\RDPUsers`, `ControlxUser` kullanıcısı üzerinde `ReadProperty/WriteProperty` haklarına sahipti; ve bir standart kullanıcının `root\cimv2` WMI ACE'si (`0x6003F` → `CCDCLCSWRPWPRCWD`) **BUILTIN\Administrators ile eşdeğerdi** — WMI üzerinden remote process creation'a (lateral movement) olanak tanıyor, salt okuma değil.

**Düzeltme:** geniş gruplara verilen object ACL'lerini gözden geçir; BA-eşdeğeri WMI ACE'leri kaldır; aylık BloodHound "shortest path to DA"; membership için JIT/PAM'e geç.
</details>

<details>
<summary><b>4.20 — Weak / Shared Credential Management</b> 🟢</summary>

Onboarding dokümanları VPN/lab credential'larını plaintext paylaşıyor ve privilege ipuçları sızdırıyordu (`svcadmin` → "highly privileged", `testad` → "misleading name"). Fonksiyonu ele veren isimlendirme saldırgana hedef yol haritası verir; obscurity ("testad") LDAP enumeration triviale olduğunda bir control değildir.

**Düzeltme:** plaintext credential yok — vault / time-limited link kullan; nötr isimlendirme standartları; security-through-obscurity'den kaçın; test ortamında bile production-grade parola politikası.
</details>

---

## 🧰 Kullanılan Araçlar (Tooling)

| Kategori | Araçlar |
|---|---|
| Enumeration | PowerView, AD PowerShell module, BloodHound, `Get-ADTrust`, `Get-DomainGPO` |
| Local PrivEsc | `PowerUp.ps1`, `sc.exe`, `reg.exe` |
| Credential Access | Mimikatz / SafetyKatz, `Loader.exe` (in-memory, AMSI/ETW bypass) |
| Kerberos | **Rubeus** (asktgt, kerberoast, s4u, monitor, golden/diamond), Hashcat |
| AD CS | **Certify.exe** |
| SQL | **PowerUpSQL** (`Get-SQLServerLinkCrawl`) |
| Coercion | SpoolSample / MS-RPRN (Printer Bug) |
| Native | `winrs`, `xcopy`, `w32tm` |

---

## 🛡 Savunma Çıkarımları (Defensive Takeaways)

Bu lab, özünde **kılık değiştirmiş bir blue-team müfredatıdır**. Tekrar eden kök nedenler:

- **Flat admin model** — Domain Admin-eşdeğeri haklara ve DCSync iznine sahip service account'lar.
- **Overprivileged service account'lar** — gMSA yerine manuel parolalar; Kerberoastable; key'ler OPtH ile yeniden kullanılabilir.
- **Excessive delegation** — app server'larda unconstrained, istismar edilebilir constrained/RBCD.
- **Gevşek trust'lar** — parent/child arası SID filtering yok; cross-forest trust, aslında olmadığı halde güvenlik sınırı sanılıyor.
- **Zayıf Tier 0 hijyeni** — ifşa LSASS dump'lar, yazılabilir GPO'lar, AD CS misconfig, privileged identity ile çalışan CI/CD.

**En yüksek kaldıraçlı control'ler:** Tiered Administration (Tier 0/1/2), gMSA + Protected Users, LSA Protection / Credential Guard, SID Filtering + Selective Authentication, AD CS hardening ve Defender for Identity detection'ları ile sürekli BloodHound tabanlı ACL review.

---

## 🗂 Önceliklendirilmiş Düzeltme Planı

**Öncelik 1 — Acil (0–7 gün)**
- Hem `dcorp` hem `mcorp`'ta **krbtgt'yi iki kez** resetle (4.6, 4.7, 4.13)
- `svcadmin` ve DC olmayan tüm principal'lardan DCSync haklarını kaldır (4.6)
- `EDITF_ATTRIBUTESUBJECTALTNAME2`'yi kaldır + ESC1 template'i düzelt (4.16)
- `dcorp-adminsrv`'deki unconstrained delegation'ı kaldır (4.10)
- `DsrmAdminLogonBehavior = 0`'a geri al (4.9)

**Öncelik 2 — Yüksek (7–30 gün)**
- Zayıf service permission'ları düzelt + endpoint baseline (4.1)
- SPN account'larını gMSA'ya taşı (4.4, 4.5)
- `ciadmin`'in DCORP-MGMT üzerindeki GenericWrite'ını kaldır (4.12, 4.18)
- `msDS-AllowedToDelegateTo`'yu gözden geçir (4.11)
- SQL linked server'ları + `xp_cmdshell`'i kısıtla (4.17)
- `DevOps Policy` GPO ACL'lerini düzelt (4.15)

**Öncelik 3 — Orta vade (30–90 gün)**
- Tüm forest'larda Tier 0/1/2 modelini uygula
- Trust'larda SID Filtering / Selective Authentication (4.13, 4.14)
- Aylık BloodHound ACL analizini izlenen bir KPI yap (4.19)
- Defender for Identity deploy et
- Credential management'ı olgunlaştır (vault, isimlendirme) (4.20)

---

## 📄 Tam Rapor

Tam 44 sayfalık profesyonel rapor (executive summary, metodoloji, komut/çıktı içeren bulgu bazlı teknik detay ve remediation) bu repoda yer alır:

- `Active_Directory_Penetration_Testing_Raporu.pdf`

**Hazırlayan:** Doğukan Talha İspirli — Offensive Security Engineer

**Sınıflandırma:** Confidential (lab engagement) · **Sürüm:** v1.0

---

## 📚 Kaynaklar

- MITRE ATT&CK — https://attack.mitre.org/
- SpecterOps, *Certified Pre-Owned* (AD CS ESC1–ESC8)
- Microsoft — *Securing Privileged Access / Tiered Administration*
- Altered Security — CRTP kurs materyalleri
- BloodHound — https://github.com/SpecterOps/BloodHound

---

> ⭐ Bu çözüm AD saldırı zincirlerini anlamana veya kendi ortamını harden etmene yardımcı olduysa, repo'yu yıldızlamayı düşün.
