# Code Book - UCI HAR Dataset (Tidy Version)

Questo documento descrive le variabili, i dati e le trasformazioni applicate per ottenere il dataset finale `tidy_data.txt`.

## Informazioni sul Dataset Originale
I dati provengono dall'esperimento "Human Activity Recognition Using Smartphones". L'esperimento ha coinvolto 30 soggetti che hanno svolto 6 attività indossando uno smartphone Samsung Galaxy S.

## Trasformazioni effettuate dallo script `run_analysis.R`
1. **Unione dei dati:** I file di training e di test (`X_train.txt`, `X_test.txt`, `y_train.txt`, `y_test.txt`, `subject_train.txt`, `subject_test.txt`) sono stati uniti per formare un unico set di dati.
2. **Estrazione di medie e deviazioni standard:** Sono state estratte solo le colonne relative alle misurazioni di media (`mean()`) e deviazione standard (`std()`).
3. **Etichette descrittive delle attività:** I codici numerici delle attività (da 1 a 6) sono stati sostituiti con descrizioni testuali (es. `WALKING`, `LAYING`).
4. **Pulizia dei nomi delle variabili:** Le intestazioni delle colonne sono state rese più leggibili (sostituendo abbreviazioni come `Acc` con `Accelerometer`, `Gyro` con `Gyroscope`, ecc.).
5. **Creazione del dataset riassuntivo:** È stato creato un secondo dataset indipendente calcolando la **media** di ogni variabile per ciascuna combinazione di `subject` (soggetto) e `activity` (attività).

## Variabili nel file `tidy_data.txt`
- `subject`: L'identificativo del soggetto che ha eseguito l'esperimento (valori da 1 a 30).
- `activity`: L'attività svolta dal soggetto (`WALKING`, `WALKING_UPSTAIRS`, `WALKING_DOWNSTAIRS`, `SITTING`, `STANDING`, `LAYING`).
- Le restanti colonne rappresentano le medie delle misurazioni dei sensori normalizzate e ripulite (es. `TimeBodyAccelerometerMean()-X`, `FrequencyBodyGyroscopeSTD()-Y`, ecc.).
