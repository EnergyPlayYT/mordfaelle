# Mordfälle zum Selberlösen

Ein Krimispiel im Browser mit vier Fällen in vier Leveln: Theater, Berghotel, Nachtzug und Museum. Die ganze Seite steckt in einer einzigen Datei, `index.html`. Sie braucht keinen Server, keinen Build und keinen API-Schlüssel.

## Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues, öffentliches Repository anlegen, zum Beispiel `mordfaelle`.
2. In diesem Ordner:

   ```powershell
   git init
   git add .
   git commit -m "Mordfälle zum Selberlösen"
   git branch -M main
   git remote add origin https://github.com/EnergyPlayYT/mordfaelle.git
   git push -u origin main
   ```

3. Auf GitHub im Repository unter **Settings → Pages** als Quelle **Deploy from a branch** wählen, dann **main** und **/ (root)**.
4. Nach etwa einer Minute ist die Seite hier erreichbar: `https://energyplayyt.github.io/mordfaelle/`

## Links zu einzelnen Fällen

- `#faelle`: die Startseite mit der Fallauswahl
- `#theater`, `#grauberg`, `#nachtzug`, `#museum`: öffnet direkt den jeweiligen Fall, sobald er freigeschaltet ist

Der Spielstand wird nur im Browser der Spieler gespeichert (localStorage).
