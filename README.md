# Windows-Full-install
Windows full Install
Installazione automatica di Windows (italiano) COMPLETA

File di risposta autounattend.xml per installare Windows in italiano quasi senza intervento. Creato con il generatore di schneegans.de e poi personalizzato.

Caution

Cancella il disco 0 senza chiedere conferma. Fai un backup, controlla quale sia il disco 0 e scollega gli altri dischi.

Warning

La configurazione crea un amministratore senza password e disattiva protezioni di Windows (UAC, SmartScreen, Smart App Control, isolamento core). Usala solo se sai cosa comporta.
Cosa fa

    Partiziona il disco in GPT (EFI, MSR, Windows, ripristino)
    Salta i controlli su TPM, Secure Boot e RAM
    Crea l’utente User con accesso automatico al primo avvio
    Rimuove diverse app preinstallate (OneDrive, Teams, Copilot, Xbox e altre)
    Imposta tema scuro, sfondo e varie preferenze
    Installa programmi con Chocolatey (Chrome, Firefox, VLC, 7-Zip e altri) e Office 2024
    Cerca e installa gli aggiornamenti di Windows

Come si usa

    Crea una chiavetta di installazione di Windows.
    Scarica autounattend.xml con Download raw file.
    Copialo nella cartella principale della chiavetta.
    Avvia il PC dalla chiavetta.

Serve una connessione a Internet per installare programmi e aggiornamenti.
Note

    Uso a proprio rischio.
