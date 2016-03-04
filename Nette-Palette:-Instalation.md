# Vítejte v Nette Palette wiki!
Nette palette je rozšíření pro Nette Framework které umožňuje jednoduchuché i pokročilé úpravy obrazových souborů včetně inteligentního generování miniatur a náhledů.

Palette u obrázků například umožňuje: změny rozměrů, vkládání vodoznaků, pokročilé transformace, nastavení průhlednosti a množství dalších efektních filtrů a funkcí.

## Instalace a integrace do Nette
1) Palette naistalujeme do projektu nejlépe pomocí [composeru](https://getcomposer.org/).

    php composer.phar require pavlista/nette-palette

2) V Nette do **config.neon** zaregistrujeme rozšíření.

    extensions:
        palette: NettePalette\PaletteExtension

    
