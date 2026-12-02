# Cinematica del punto materiale nel piano

Applicazione web (HTML + JavaScript, file unico `index.html`) per lo studio della cinematica del punto materiale nel piano.

## Funzionalità

- Piano cartesiano con griglia, zoom (rotella), spostamento (trascinamento) e adattamento automatico della vista.
- Traiettoria completa, tratto percorso e posizioni a intervalli di tempo uguali.
- Vettori **posizione**, **velocità** e **accelerazione** con le componenti:
  - cartesiane (x, y, vₓ, v_y, aₓ, a_y);
  - intrinseche (aₜ, aₙ, versori ûₜ, ûₙ, cerchio osculatore e raggio di curvatura ρ);
  - polari (v_r, v_θ, a_r, a_θ).
- Animazione con play/pausa, passo, velocità e cursore del tempo.
- Grafici orari delle grandezze cinematiche.
- Tabella dei valori istantanei e formule matematiche (KaTeX) del moto scelto e relazioni generali.

## Moti disponibili

- Rettilineo uniforme e uniformemente accelerato
- Moto parabolico (proiettile) e proiettile con resistenza viscosa
- Circolare uniforme e uniformemente accelerato
- Armonico semplice, ellittico (armonico 2D), figure di Lissajous
- Cicloide (ruota che rotola), spirale di Archimede
- Moto generale con leggi orarie x(t), y(t) definite dall'utente (con esempi)

## Uso

Aprire `index.html` in un browser moderno. Le formule sono impaginate con KaTeX caricato da CDN: senza connessione internet vengono mostrate in LaTeX grezzo.
