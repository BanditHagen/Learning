# Mac-Linux Konvertering
*Ett projekt om att ge nytt liv åt äldre hårdvara*

## Översikt:

Ett mindre sidoprojekt där jag ägnade en dag åt att lära mig konvertera en 10 år gammal MacBook Pro till en bättre fungerande maskin som kör Kali Linux. Efter tid spenderat med att lista ut hur VirtualBox fungerar och hur jag som bäst konfigurerar virtuella maskiner tog jag mig an detta projekt. Tanken var att skapa nytta från avlagd elektronik.

Detta blev en tålamodsprövande övning som lärt mig mycket samt resulterat i tankar om återbruk och hållbarhet i en tid då mycket fokus ligger på nytt och produkter ofta har kort levnadstid.

## Mål:

- **Hållbarhet**: Nytt liv åt äldre hårdvara i stället för att kasta
- **Lärande**: Hands-on erfarenhet av Linux-installation och kompatibilitet
- **Nytta**: Kostnadseffektivt för studentbudget och resulterar i en separat maskin att lära mig på som eliminerar risk
- **Bonus**: Ett roligt och lärorikt projekt!

## Kräver:

- USB-drive på minimum 8GB
- [Kali Linux ISO-fil](https://www.kali.org/get-kali/)
- MacBook Pro (detta projekt använder modell från 2015)
- [balenaEtcher](https://etcher.balena.io/)

## Tillvägagångssätt:

### 1. Skapa bootable USB
Använd balenaEtcher för att flasha Kali Linux ISO på USB-minnet.

### 2. Boota från USB:
1. Starta om MacBook med USB-minne anslutet
2. Håll **Option**-tangenten nedtryckt under uppstart
3. Välj USB-drive från startmenyn
4. Kör Kali Linux installer

### 3. Installera Kali Linux:
1. Välj **full disk installation** (detta kommer att skriva över macOS)
2. Genomför nödvändiga steg och konfigurationer
3. Slutför installationen

## ⚠️ Viktiga lärdomar:

### Problemet jag stötte på
Processen i sig är relativt enkel och rak. Men jag var ivrig att komma igång och funderade inte på vilken information jag skulle behöva från maskinen **innan** jag började.

Installationen gick smärtfritt fram till första inloggningen på den "nya" Linux-maskinen. Då insåg jag att jag precis hade wipat ett begränsat fungerande macOS med tillhörande drivrutiner, och att Kali Linux ISO inte inkluderar dessa.

**Huvudproblemet**: Inga nätverksdrivrutiner = ingen wifi-anslutning.

### Lösningen:
1. Letade upp specifikationer via serienumret (finns oftast på undersidan av datorn)
2. Laddade ner potentiella drivrutiner på en annan dator
3. Överförde via USB-minne
4. Testade metodiskt tills rätt drivrutiner hittades

### Viktigaste lärdomen:
**Ta reda på all information på förhand och lägg upp en ordentlig strategi** - så sparas både tid och energi!

## Checklista innan du börjar:

- [ ] Dokumentera MacBook-modell och årsmodell
- [ ] Notera serienummer
- [ ] Lista hårdvaruspecifikationer (especially wifi/network chip)
- [ ] Ladda ner nödvändiga drivrutiner i förväg
- [ ] Säkerhetskopiera viktig data (om något finns kvar att spara)
- [ ] Ha en backup USB med drivrutiner redo

## Tips för att hitta rätt drivrutiner:

1. Använd `System Information` på macOS innan du wipar (om möjligt)
2. Sök efter din specifika MacBook-modell + "Linux drivers"
3. Kolla [Kali Linux hardware compatibility](https://www.kali.org/docs/) dokumentation
4. Forum som [Kali Linux Forums](https://forums.kali.org/) kan ha specifika guider

## Hållbarhetsperspektiv:

Detta projekt belyser vikten av:
- Återbruk av elektronik
- Att ge hårdvara längre livslängd
- Att ifrågasätta "köp nytt"-kulturen
- Kostnadseffektiva lösningar för studenter och entusiaster

## Resurser:

- [Kali Linux Official Documentation](https://www.kali.org/docs/)
- [balenaEtcher Download](https://etcher.balena.io/)
- [MacBook Pro Linux Compatibility Guide](https://github.com/Dunedan/mbp-2016-linux)

## Bidra?

Har du gjort liknande projekt eller har tips? Dela gärna!

## Licens

Detta projekt är öppen källkod under MIT License.

---

**Varning**: Att installera Linux kommer att radera all data på din Mac. Se till att ha backup av allt viktigt innan du börjar!

