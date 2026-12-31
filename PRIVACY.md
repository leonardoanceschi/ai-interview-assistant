# AI Interview Assistant – Privacy policy / Informativa sulla privacy

Version 1.0 – 31 December 2026 · [Italiano più sotto](#italiano)

## English

**In short:** the app runs on your PC. The author of the app receives no data. Audio and text go only to the
services you configure, with your own keys.

### Who is responsible
AI Interview Assistant is free software by Leonardo Anceschi ("the author"). The author does not operate any
server for the app and does not collect, receive or store data about you or your interviews. The author is
therefore neither the controller nor the processor of the data the app handles. For the data you send to
third-party services (below), each service is responsible under its own privacy policy. You are responsible for
how you use the app towards the other participants. If you contact the author (for example by opening an issue
or by email), the data in your message is used only to reply to you.

### What the app processes and where it goes
| Data | Where it goes | When |
|---|---|---|
| Audio played by your PC (the interviewer's voice) | **Deepgram** (speech-to-text), streamed and never saved by the app | Only while the app shows LISTENING |
| Your microphone | **Deepgram** | Only if you turn on *My voice* |
| Your documents (CV, job ad, notes…), the transcript, the questions | **Anthropic** (Claude) or **OpenAI**, whichever you chose | To write answers, the document check and the summary |
| API keys | Stay in the `.env` file on your PC; sent only to their own service to authenticate | – |
| Update check (on by default, can be turned off) | **GitHub** (anonymous request for the latest version; GitHub sees your IP address) | Once at start |

Third-party policies: [Deepgram](https://deepgram.com/privacy) ·
[Anthropic](https://www.anthropic.com/legal/privacy) · [OpenAI](https://openai.com/policies/privacy-policy) ·
[GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
The app asks Deepgram to opt out of its model-improvement programme.

### What is stored on your PC
In `%APPDATA%\AI Interview Assistant` (or in the app's package folder for the Microsoft Store version): your
keys, documents and settings; transcripts and summaries **only when you save them**; a diagnostic log
(`logs\app.log`) with app events and errors, **without** what is said, documents, answers or keys. Uninstalling
keeps this folder; delete it to remove everything.

### Other participants
The app processes the voices of the people you talk to. Use it only where the interview's rules allow it and
where you are permitted to do so; inform the participants or obtain their consent where the law requires it.

### Children
The app is not intended for people under 16.

### Changes and contact
Changes to this policy are published with new versions of the app. Questions:
[open an issue](https://github.com/leonardoanceschi/ai-interview-assistant/issues) (do not include personal data).

## Italiano

**In breve:** l'app funziona sul tuo PC. L'autore dell'app non riceve alcun dato. Audio e testo vanno solo ai
servizi che configuri tu, con le tue chiavi.

### Chi è responsabile
AI Interview Assistant è un software gratuito di Leonardo Anceschi ("l'autore"). L'autore non gestisce server
per l'app e non raccoglie, riceve o conserva dati su di te o sui tuoi colloqui. L'autore non è quindi né
titolare né responsabile del trattamento dei dati elaborati dall'app. Per i dati che invii ai servizi di terzi
(sotto), ogni servizio ne risponde secondo la propria informativa. Sei tu a rispondere dell'uso dell'app verso
gli altri partecipanti. Se contatti l'autore (per esempio aprendo una segnalazione o via email), i dati del tuo
messaggio servono solo a risponderti.

### Quali dati tratta l'app e dove vanno
| Dati | Dove vanno | Quando |
|---|---|---|
| Audio riprodotto dal PC (la voce dell'intervistatore) | **Deepgram** (trascrizione), in streaming, mai salvato dall'app | Solo mentre l'app mostra IN ASCOLTO |
| Il tuo microfono | **Deepgram** | Solo se attivi *La mia voce* |
| I tuoi documenti (CV, annuncio, note…), la trascrizione, le domande | **Anthropic** (Claude) o **OpenAI**, quello che hai scelto | Per scrivere le risposte, il controllo dei documenti e il riepilogo |
| Chiavi API | Restano nel file `.env` sul tuo PC; inviate solo al rispettivo servizio per l'autenticazione | – |
| Controllo aggiornamenti (attivo di default, disattivabile) | **GitHub** (richiesta anonima dell'ultima versione; GitHub vede il tuo indirizzo IP) | Una volta all'avvio |

Informative dei servizi: [Deepgram](https://deepgram.com/privacy) ·
[Anthropic](https://www.anthropic.com/legal/privacy) · [OpenAI](https://openai.com/policies/privacy-policy) ·
[GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
L'app chiede a Deepgram di escludere l'audio dal programma di miglioramento dei modelli.

### Cosa resta sul tuo PC
In `%APPDATA%\AI Interview Assistant` (o nella cartella del pacchetto per la versione Microsoft Store): chiavi,
documenti e impostazioni; trascrizioni e riepiloghi **solo se li salvi**; un log diagnostico (`logs\app.log`)
con eventi ed errori dell'app, **senza** quello che viene detto, i documenti, le risposte o le chiavi. La
disinstallazione mantiene questa cartella; eliminala per cancellare tutto.

### Gli altri partecipanti
L'app tratta la voce delle persone con cui parli. Usala solo dove le regole del colloquio lo consentono e dove
ti è permesso; informa i partecipanti o chiedi il loro consenso dove la legge lo richiede.

### Minori
L'app non è destinata a persone con meno di 16 anni.

### Modifiche e contatti
Le modifiche a questa informativa vengono pubblicate con le nuove versioni dell'app. Domande:
[apri una segnalazione](https://github.com/leonardoanceschi/ai-interview-assistant/issues) (senza dati personali).
