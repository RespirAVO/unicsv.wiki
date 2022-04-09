## Premessa
`unicsv` Fornisce un ambiente di compilazione standard utilizzabile su qualsiasi piattaforma. 
Microsoft Windows presenta, tuttavia, delle particolarità: è consigliato usare [MinGW](https://sourceforge.net/projects/mingw/) ed i vari strumenti della GNU Toolchain per buildare.


## Installazione requisiti
* Scaricare l'installer di MinGW da una fonte ufficiale (SourceForge/Sito)
* Eseguire l'installazione del Basic Setup, assicurandosi di ottenere GCC e Make
* Applicare cambiamenti
* Installare GIT

## Inizializzazione
* Eseguire il comando `git clone https://github.com/RespirAVO/unicsv`
* Entrare nella directory clonata con il comando `cd unicsv`
* Eseguire il comando `mingw32-make setup` per creare le cartelle necessarie

## Compilazione ed esecuzione
* Eseguire il comando `mingw32-make PLATFORM=windows` per compilare
* Eseguire il comando `mingw32-make run fp=posizioni.csv fm=misure.csv fo=out.csv` per eseguire il programma

![[Immagine Prompt dei Comandi]](https://github.com/RespirAVO/unicsv/blob/main/.github/unicsv-build-windows.PNG)