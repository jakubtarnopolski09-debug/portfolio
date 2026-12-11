# Portfolio: strony dla lokalnych firm

Trzy projekty stron internetowych dla lokalnych biznesów oraz strona główna, która je prezentuje.

| Projekt | Branża | Folder |
|---|---|---|
| **Spiżarnia Lipowa** | sklep sąsiedzki | [`sklep/`](sklep/) |
| **Bistro Zenit** | restauracja | [`restauracja/`](restauracja/) |
| **Kinetyka klub treningowy** | siłownia | [`silownia/`](silownia/) |

## Co mają wspólnego

- Pełna responsywność, projektowane najpierw pod telefon
- Tryb jasny i ciemny (zgodny z ustawieniami systemu, z przełącznikiem)
- Czysty HTML, CSS i JavaScript, bez frameworków i bez procesu budowania
- Animacje z poszanowaniem ustawienia „ogranicz ruch”

## Uruchomienie lokalnie

Wystarczy otworzyć `index.html` w przeglądarce albo uruchomić prosty serwer:

```bash
python3 -m http.server 8000
```

i wejść na http://localhost:8000.

## Publikacja

Strona jest gotowa pod GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
