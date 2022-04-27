## Zaduženja
- Domagoj
1. Skripta za pracenje koristenja aplikacije
2. Sačuvati stare vrijednosti u JSON-u
3. Spajanje main funckije i GUI-a
4. Rad na kružnom dijagramu
- Josip
1. Implementacija dizajna u GUI
2. Ubacivanje dijagrama u GUI
- Luka
1. Pokretanje app_tracker.py kao pozadinskog procesa
2. Ispravljanje greške pri spremanju podataka u bazu
- Antonio
1. Sačuvati stare vrijednosti u JSON-u
2. Izrađivanje baze i metode za spremanje i prikaz podataka
3. Prikaz vremena koristenja aplikacije na grafu
## Procesi i operativne procedure
Prije commitanja koda, izdati issue (zadatak) u kojemu se određuje: tko će raditi na zadatku, vrsta zadatka te projekt i miljokaz u koje je zadatak svrstan. Veće promjene zahtjevaju rad na svojoj grani, a pri spajanju grana obavezno je raditi pull request kako bi suradnici odobrili promjenu.
## Zahtjevi projekta
- vremensko praćenje aktivne aplikacije pozadinskim procesom
- grafički prikaz statističkih podataka
- povijest korištenja po danima, tjednima
- implementiranje vremenskog limita određene aplikacije
- implementacija postavki
- upozorenja isteka limita (push notifikacije)
- izrada verzije za Linux
## Kompleksni dijelovi koda
``` python
# dohvaćanje naziva trenutno aktivne aplikacije i micanje nastavka .exe
currentApp = psutil.Process(win32process.GetWindowThreadProcessId(GetForegroundWindow())[1]).name().replace(".exe", "")

self.timeStamp[currentApp] = int(time.time())
time.sleep(1)
            
# gledamo ako je trenutna apk prvi put otvorena stavi vrijeme koristenja na 0
if currentApp not in self.processTime.keys():
    self.processTime[currentApp] = 0
                
# odnosno ako nije povecaj vrijeme kao:
# ukupnoVr + trenutnoVr - vrijeme kada je otvorena apk zapisno u timestampu    
self.processTime[currentApp] = self.processTime[currentApp]+int(time.time())-self.timeStamp[currentApp]
```
## Razriješeni problemi
- spremanje podataka u .json file (nemogućnost realizacije povijesti korištenja i promijene podataka) -> riješen upotrebom baze podataka
- istovremeno izvođenje dvije python skripte -> početno rješenje sa multithreadingom, kasnije jedna skripta pokretana kao pozadinski proces (pythonw)
- refreshanje podataka u grafu -> ažuriranje podataka umjesto kreiranja novog charta
## WBS i PERT
![](https://github.com/Domy7/TimeUsageMonitor/blob/main/_documentation/wbs.jpg)
![](https://github.com/Domy7/TimeUsageMonitor/blob/main/_documentation/PERT.png)

## Prototip sučelja
![image](https://github.com/Domy7/TimeUsageMonitor/blob/main/_documentation/timeusageGUI.png)