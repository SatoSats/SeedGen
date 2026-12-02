# Porting Raspberry Pi Zero — SEEDGEN Pi V9

Proposta di integrazione a SeedGen di SatoSats, a cura di Andrea (@ilbitcoiner) / Bitvero. Il core originale v1.0.2 rimane invariato; il frontend LCD è separato dal programma CLI alla radice.

## Profilo hardware

Raspberry Pi Zero originale v1.3 ARMv6, Waveshare 1,3" ST7789 240×240 con joystick e KEY1/2/3. Questo profilo non riguarda Pi Zero 2 W, Luckfox o SeedSigner Plus 320×240.

Pin fisici BOARD: Su 31, Giù 35, Sinistra 29, Destra 37, Centro 33, KEY1 40, KEY2 38, KEY3 36. Il display usa il driver ST7789 di SeedSigner 0.8.7. Alimentazione dalla porta PWR IN.

## Funzioni e comandi

Home: Seed BIP39, Passphrase, Verifica, Strumenti. Seed BIP39 supporta 12/15/18/21/24 parole. Passphrase apre direttamente la scelta di 6–9 parole Diceware, con dadi fisici D6.

Frecce per scegliere, centro/KEY2 per confermare. Nei menu Su dalla prima voce o Sinistra seleziona Indietro; centro lo attiva. Nelle pagine informative e dei risultati Su seleziona Indietro. KEY3 resta una scorciatoia. Nella griglia dadi centro registra il risultato fisico, KEY1 cancella l’ultimo; il cursore rimane sull’ultima faccia selezionata; Su dalla riga superiore seleziona Indietro. Uscire annulla l’operazione.

Su dai riquadri superiori della home seleziona Power. Il menu Power mostra due riquadri, Restart e Power off. Entrambe le azioni richiedono conferma esplicita, con Annulla preselezionato. Dopo la conferma di Power off, il display mostra il logo Bitvero mentre il sistema si spegne.

Lingue UI: italiano, inglese, francese, spagnolo. La scelta è in RAM e torna italiano al riavvio. Dizionari e segreti non vengono tradotti. Dopo lo splash SEEDGEN/by Bitvero e i controlli di avvio, il display apre la home. Il marchio Bitvero compare all’avvio e allo spegnimento. Per digitare le parole, usa la tastiera a schermo: centro o KEY2 seleziona, DEL o KEY1 cancella l’ultima lettera e OK accetta la parola. Le corrispondenze del dizionario appaiono sopra la tastiera appena inizi a digitare. KEY2 accetta il suggerimento unico oppure apre l’elenco completo. Le lettere incompatibili con il prefisso sono attenuate. Centro continua a digitare sulla tastiera.

La Home mostra quattro riquadri su tutta l’altezza utile, con il titolo centrato e il tasto Power in alto a destra. Menu, messaggi e griglia dei dadi usano lo stesso margine inferiore.

## Test del dado

In **Strumenti → Test del dado**, scegliere D6, D8 o D16 e fissare il campione a 32, 50 o 100 lanci prima di iniziare. Usare un solo dado. I risultati si inseriscono su una griglia numerata da 3×2 (D6), 4×2 (D8) o 4×4 (D16). Il cursore resta sull’ultima faccia inserita. **KEY1** annulla l’ultimo inserimento.

Il test offline confronta le frequenze osservate con quelle uniformi usando la statistica di Pearson e 9.999 simulazioni Monte Carlo. Con un p-value stimato al massimo pari a 0,05 segnala **Possibile squilibrio**. Con pochi lanci, soprattutto per D16, può sfuggire anche uno squilibrio reale. Il test valuta le frequenze delle facce. Per generare una seed si usa una nuova serie di lanci.

## Test host

Da questa cartella, creare un ambiente Python e installare Pillow (versione host verificata: 13.0.0):

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install Pillow==13.0.0
cd 240x240
python3 -m unittest -v test_ui test_passwords test_navigation
shasum -a 256 -c SOURCE-SHA256SUMS
```

58 test host coprono UI/core, passphrase, navigazione e lingue, incluso il controllo BIP39 finale sulle parole reinserite. I 14 self-test originali sono eseguiti dentro la suite. I test host non richiedono GPIO o display. [Comandi, output ed esiti hardware](240x240/REPORT_TEST.txt).

[Rapporto del Test del dado e prova hardware](REPORT_TEST_DADO.md).

## Compilazione

Git, Docker/Compose avviato e shasum richiesti. Eseguire dalla directory `raspberry/240x240`:

```bash
bash build-v9.sh
```

Su Mac si può usare `caffeinate -i bash build-v9.sh`. Lo script usa la directory corrente: partire dalla cartella indicata. Scarica SeedGen v1.0.2, SeedSigner OS 0.8.7 e SeedSigner 0.8.7 in work/, verifica i file vendor, installa il frontend nell’overlay e costruisce il profilo pi0. Su Apple silicon usa emulazione linux/amd64 e può richiedere diverse ore.

Attendere uscita Docker 0 e [8/8] DONE. Risultato: `images/seedgen_os.v1.0.2.pi0.v9.img`, 128 MiB, con checksum locale `images/SHA256SUMS-v9`. Una build fallita può lasciare un’immagine precedente: non usarla come risultato del tentativo corrente. Non compilare in parallelo nella stessa cartella. Docker viene ricreato; upstream può pulire /output, quindi la cache non garantisce una ripresa rapida. Non è dichiarata riproducibilità bit-per-bit.

Scrivere l’immagine personalizzata su microSD dedicata con Raspberry Pi Imager, senza personalizzazioni, attendendo la verifica. La scrittura cancella la SD scelta.

## Ambito, limiti e licenze

Il core congelato in `240x240/vendor/` ha SHA-256 a347d11ec5d23dac0799c5d19ef5495d74b744e479eb67e706c0a7ad62c2564b. Core e dizionari originali invariati, licenza MIT di SatoSats conservata. Le aggiunte usano la licenza MIT in LICENSE; font DejaVu e dizionario EFF corto hanno attribuzioni incluse. Il dizionario corto resta incluso per self-test ma non compare nel menu V9. SeedSigner OS e driver mantengono le rispettive licenze nei repository scaricati.

Il frontend richiede PASS per tutti i self-test e blocca generazione/verifica in presenza di swap o interfacce non-loopback amministrativamente UP, con controlli passivi. Non certifica l’isolamento o l’affidabilità dell’OS. Nessun segreto è intenzionalmente salvato/stampato; CPython non garantisce cancellazione sicura della RAM.

La forza nominale presume dadi equi e indipendenti. Il filtro diagnostico non certifica l’entropia e condiziona i blocchi accettati: non si dichiara uniformità esatta dell’intero processo filtrato. SEEDGEN non deriva indirizzi, non conserva fondi e non firma transazioni.

Il porting include branding Bitvero e integra driver/build SeedSigner; la sua proposta non implica approvazione ufficiale da parte di quei progetti.

Questa integrazione aggiunge solo la cartella raspberry/. I launcher e i documenti della distribuzione originale restano quelli upstream. Le [release binarie di questo repository](https://github.com/SatoSats/SeedGen/releases) riportano il commit sorgente e gli asset di verifica associati a ciascuna immagine.

### Modello operativo del Pi

Il [modello di minaccia Linux](../THREAT_MODEL.md) descrive i rischi comuni. Sul Pi la rete viene controllata passivamente leggendo lo stato delle interfacce, e lo swap tramite `/proc/swaps`. Il profilo presume un avvio da microSD con immagine verificata e controllo fisico di scheda, display e dispositivo. La verifica della firma va eseguita prima di scrivere la microSD. Password e seed passano per la memoria di CPython, che non garantisce l’azzeramento sicuro.

Le nuove build registrano in `/opt/SEEDGEN_PI_BUILD_INFO.txt` l’hash del core incluso e i commit effettivi di SeedSigner OS, dell’app e dei relativi submodule. Il core viene sempre da `vendor/`.

## Sostieni SeedGen

Il codice e l’immagine Raspberry restano gratuiti. Se il porting ti è stato utile, puoi offrire un contributo volontario di qualsiasi importo.

**Lightning:** `bitvero@cake.cash`

![QR per un contributo Lightning a SeedGen](../assets/donations/seedgen-lightning.svg)

**Bitcoin on-chain:** `bc1qttxjdmn89z2yky5rz2wjk33xy9r9403nc5zjk4`

![QR per un contributo Bitcoin on-chain a SeedGen](../assets/donations/seedgen-bitcoin-onchain.svg)

Prima di inviare, controlla nel wallet che il pagamento usi la rete corretta. SeedGen non riceve né gestisce questi pagamenti.
