<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=Life%20in%20Tasca&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Beni%2C%20documenti%20e%20scadenze%20sempre%20in%20tasca&descSize=18&descAlignY=58" alt="Life in Tasca" width="100%" />
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/codice-privato-555555?style=for-the-badge&logo=github" alt="Codice privato" />
  <img src="https://img.shields.io/badge/vetrina-progetto-36BCF7?style=for-the-badge" alt="Vetrina del progetto" />
</p>

> [!NOTE]
> Questo repository è una **vetrina del progetto**: il codice sorgente è privato. Una demo è disponibile su richiesta.

## 🧭 Panoramica

Un **registro personale di tutto ciò che possiedi e di tutto ciò che scade**. Auto, casa, elettronica: ogni bene ha la sua scheda con i contratti, gli abbonamenti, le garanzie e i documenti collegati, oltre a scadenze, appuntamenti e storico completo.

Risponde a domande di tutti i giorni come "quando si rinnova l'assicurazione dell'auto?", "il portatile è ancora in garanzia?" o "dov'è l'atto di acquisto dell'appartamento?", e te lo ricorda prima che sia tardi.

Funziona sul **web** e come **app Android installabile**, lavora **prima di tutto in locale** e può sincronizzarsi tra dispositivi con un account personale.

## ✨ Funzionalità principali

- 🗂️ **Registro dei beni** diviso per area (auto, casa, elettronica, gruppi personalizzati), con contratti, abbonamenti, garanzie e documenti collegati a ogni bene
- ⏰ **Scadenze e appuntamenti** con data, ora, luogo e bene collegato; gli appuntamenti si possono spostare, segnare come svolti o annullare
- 🔔 **Promemoria nativi Android** 30 minuti prima di ogni appuntamento, con allarmi esatti e un canale di notifica dedicato
- 📎 **Allegati** (PDF, JPG, PNG) su ogni scheda; i contratti e le garanzie precedenti restano consultabili nello storico del bene
- 📴 **Modalità locale**: dati e file restano nel browser, con backup JSON in un clic che include gli allegati
- ☁️ **Sincronizzazione cloud facoltativa**: account email con conferma tramite codice, dati protetti da Row Level Security, archivio file privato
- 🔄 **Rilevamento dei conflitti**: se due dispositivi modificano la stessa versione, il secondo riceve un avviso e può aggiornare prima di riprovare

## 🏗️ Come funziona

```mermaid
flowchart LR
    UI[Web app / app Android] --> S{Archivio}
    S -->|modalità locale| L[(Browser<br/>+ backup JSON)]
    S -->|modalità cloud| C[(Supabase<br/>RLS + bucket privato)]
    C -.->|controllo ogni 30 s| UI
    UI --> N[Promemoria Android<br/>30 min prima]
```

## 🧰 Tecnologie

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?style=flat&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

## 📬 Contatti

Realizzato da **Salvatore Cutaia**, ingegnere informatico specializzato in agenti AI e automazioni.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
