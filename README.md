# MDP Karlikowo – poprawka wdrożenia na Vercelu

## Jak podmienić projekt

1. Zrób kopię obecnego projektu (np. utwórz nową gałąź Git).
2. Rozpakuj ZIP. W lokalnym katalogu repozytorium **usuń stary folder `src` i skopiuj cały folder `src` z ZIP-a**. Nie łącz starego i nowego `src`: część plików została przeniesiona.
3. Skopiuj także pozostałe pliki i katalogi z ZIP-a, w tym `public`, `legacy`, `.gitignore`, `package.json`, `package-lock.json`, `index.html`, `tsconfig*.json`, `vite.config.ts` oraz `vercel.json`. Zachowaj swój istniejący `.git` i lokalne pliki `.env`, jeżeli je masz. Nie kopiuj ZIP-a do repozytorium.
4. Opcjonalnie sprawdź lokalnie:

   ```sh
   npm ci
   npm run build
   ```

5. W GitHub Desktop lub w terminalu zapisz zmiany (commit) i wyślij je na GitHub. Upewnij się, że Git wykrywa również usunięcia/przeniesienia starych plików. Vercel może wtedy zbudować nowy commit; opcjonalnie uruchom Redeploy.

## Ustawienia projektu w Vercel

- Framework Preset: Vite
- Root Directory: katalog główny repozytorium (puste lub `.`)
- Install Command: `npm ci` (albo domyślny mechanizm instalacji Vercel)
- Build Command: `npm run build`
- Output Directory: `dist`

`vercel.json` zachowuje przekierowanie do `index.html` dla tras React Router. Nie zmieniaj komendy `build` na samo `vite build` – kontrola TypeScript pozostaje włączona.

Zachowaj dotychczasową konfigurację Firebase i ewentualne zmienne `VITE_FIREBASE_*` z Vercela. Do ZIP-a nie dodano żadnych plików `.env` ani nowych kluczy. Kod konfiguracji Firebase z repozytorium pozostaje bez zmian.

## Co zostało poprawione

- `Home.tsx`, `Home.css`, `Login.tsx`, `AccessDenied.tsx` oraz foldery `Events`, `Files`, `Members`, `Youth` przeniesiono z `src/` do `src/pages/`, zgodnie z importami w aplikacji.
- `src/index.ts`: usunięto przypadkowy wpis `abc` (punkt wejścia aplikacji to `src/main.tsx`).
- `src/components/ForumAvatar.tsx`: atrybut `popover` jest ustawiany przez DOM, ponieważ typy React 18 nie zawierają tego atrybutu.
- `src/services/surveyExportService.ts`: poprawiono deklarację reguły ExcelJS `dataBar`, zachowując kolor eksportu.
- Cztery niepodłączone do aplikacji komponenty wyposażenia z niezgodnym interfejsem (`EquipmentAssigned`, `EquipmentCategories`, `EquipmentHistory`, `EquipmentReturn`) wraz z CSS przeniesiono do `legacy/equipment/`. Nie zostały usunięte z paczki. Aktywny ekran `Equipment.tsx`, logika magazynu, formularze i uprawnienia pozostają bez zmian. Archiwalne komponenty nie są gotowe do ponownego podłączenia bez ujednolicenia modeli i hooka.
- Dodano `.gitignore`, by przypadkowo nie wysłać zależności, wyników builda i lokalnych plików środowiskowych.

## Wynik sprawdzenia

- Instalacja `npm ci`: OK.
- `npm run build` (TypeScript + Vite): OK, kod wyjścia 0.
- ExcelJS: zapis i ponowne odczytanie pliku z kolorowym paskiem danych: OK.
- Vite informuje o dużych paczkach JS i mieszanych importach dynamicznych/statycznych; są to ostrzeżenia, nie błędy wdrożenia.

Nie przeprowadzono logowania ani operacji na produkcyjnej bazie Firebase, ani rzeczywistego wdrożenia w Twoim projekcie Vercel. Po publikacji sprawdź logowanie i używane funkcje w swojej aplikacji.
