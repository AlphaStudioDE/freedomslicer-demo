<p align="center">
  <img src="media/desktop-0.0.35/freedomslicer.png" alt="FreedomSlicer — niebieski ptak origami" width="720">
</p>

# FreedomSlicer — Jeden, by wszystkimi rządzić

**Jedno miejsce do pracy. Silnik i narzędzia wybierasz Ty.**

Zrobiłem FreedomSlicera, bo chciałem korzystać z różnych drukarek i silników cięcia bez ciągłego przesiadania się między programami. W FreedomSlicerze najpierw wybierasz **silnik**, potem **drukarkę** i **profil druku**. Resztę robisz w jednym miejscu, od ułożenia modelu po podgląd ścieżek i eksport G-code.

Tu właśnie przydaje się modułowość. Każdy silnik może dostarczyć własne profile, ustawienia i narzędzia. Kiedy jakiegoś silnika albo urządzenia brakuje, autor może dopisać adapter, korzystając z SDK i tego samego mechanizmu, którego używają obecne integracje. Dzięki temu kolejna drukarka czy nowy sposób pracy mogą pojawić się w programie jako osobny moduł.

**[Pobierz FreedomSlicer 0.0.35 dla Windows x64](https://github.com/AlphaStudioDE/freedomslicer-demo/releases/download/v0.0.35/FreedomSlicer-Windows-x64-0.0.35-Setup.exe)** · [Informacje o wydaniu](https://github.com/AlphaStudioDE/freedomslicer-demo/releases/tag/v0.0.35) · [FreedomSlicer Lite w przeglądarce](https://alphastudiode.github.io/freedomslicer-demo/)

![FreedomSlicer 0.0.35 z modelem ptaka origami i pionowym paskiem narzędzi](media/desktop-0.0.35/workspace.png)

## Snapmaker Orca w praktyce

**Snapmaker Orca to dziś nasza najbardziej rozbudowana integracja.** Możesz wybrać drukarkę i dołączone profile, ustawić parametry dla całej płyty albo konkretnego obiektu, przypisać filamenty, pociąć model i przejrzeć ścieżki warstwa po warstwie. Na **Snapmaker U1** sprawdziliśmy też drogę od modelu do rzeczywistego wydruku przez LAN.

Konto Snapmaker otworzysz w osobnym oknie FreedomSlicera, korzystając z działającego w tle **Snapmaker Control**. Na liście połączeń widać, która drukarka jest dostępna przez **LAN**, a która przez **Snapmaker Cloud**. **Centrum dowodzenia U1** jest osobnym modułem z podglądem kamery i sterowaniem drukarką. W Sklepie jest też **PrusaSlicer 2** z dołączonymi profilami. [Wydanie modułu Snapmaker Orca](https://github.com/AlphaStudioDE/freedomslicer-demo/releases/tag/snapmaker-orca-0.2.30-rc.16)

![Podgląd warstw i ścieżek dla kostki pociętej silnikiem Snapmaker Orca](media/desktop-0.0.35/snapmaker-orca-preview.png)

## Wbudowany Sklep i miejsce dla niezależnych twórców

Otwórz **Store** i pobierz za darmo moduły, których potrzebujesz. W jednym miejscu są dodatki przygotowane przeze mnie i miejsce na wydania niezależnych autorów. Jeśli chcesz dodać własny moduł, pobierz **Developer Kit** w Sklepie, opublikuj paczkę w **GitHub Releases** i zgłoś wersję do zatwierdzenia. Po zatwierdzeniu użytkownicy znajdą ją i zainstalują bezpośrednio w aplikacji.

![Oficjalny katalog modułów FreedomSlicera w aplikacji](media/desktop-0.0.35/store-catalog.png)

## Laser Studio i grawerowanie

**Laser Studio** pokazuje, jak daleko można pójść z modułami. To osobna przestrzeń do grawerowania laserowego z edycją grafiki i tekstu, układaniem elementów w seriach oraz podglądem i symulacją ścieżek. Wersja modułowa **0.103.1** ma własne wydanie na GitHubie. Jej dostępność w aplikacji zależy od publikacji w Sklepie. [Wydanie Laser Studio dla FreedomSlicera](https://github.com/AlphaStudioDE/LaserStudio/releases/tag/laser-module-v0.103.1)

![Laser Studio z podglądem ścieżek grawerowania sześciu elementów](media/desktop-0.0.35/laser-studio.png)

Jeśli masz pomysł, którego brakuje w dzisiejszych slicerach, tu możesz zamienić go w moduł. **To, czym FreedomSlicer może się stać, ogranicza tylko wyobraźnia twórców modułów.**

## Jak zacząć

1. Zainstaluj FreedomSlicera na **Windows x64** i otwórz **Store**.
2. Pobierz **Snapmaker Orca** albo **PrusaSlicer 2** i uruchom aplikację ponownie.
3. Wybierz silnik, drukarkę i profil, zaimportuj model i kliknij **Slice**. Gotowe ścieżki zobaczysz w **Preview**.

## English summary

FreedomSlicer is a modular desktop slicer. Choose a slicing engine, printer and print profile in one workspace. Install free modules through the built-in Store or build your own with the Developer Kit. Snapmaker Orca and PrusaSlicer 2 are available through the Store. Laser Studio demonstrates how a module can add a dedicated engraving workspace.

FreedomSlicer and its original assets are proprietary. The public installer contains the desktop runtime. This repository hosts releases, the browser demo and the public author kit. Third-party components retain their own licenses. [FreedomSlicer license](LICENSE.txt)
