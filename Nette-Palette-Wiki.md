# Vítejte v Nette Palette wiki!
Nette palette je rozšíření pro Nette Framework které umožňuje jednoduchuché i pokročilé úpravy obrazových souborů včetně inteligentního generování miniatur a náhledů.

Palette u obrázků například umožňuje: změny rozměrů, vkládání vodoznaků, pokročilé transformace, nastavení průhlednosti a množství dalších efektních filtrů a funkcí.

## Instalace a integrace do Nette
Nejdříve Palette naistalujeme do projektu nejlépe pomocí [composeru](https://getcomposer.org/).

    php composer.phar require pavlista/nette-palette

Po té v Nette do **config.neon** zaregistrujeme rozšíření.

    extensions:
        palette: NettePalette\PaletteExtension

Do **config.neon** také přidáme sekci s nastavením rozšíření a správně ji vyplníme.

    palette:
        path: 'files/thumbs/'
        url: 'http://palette.pavlista.cz/files/thumbs/'
        basepath: '/var/www/palette.pavlista.cz/www/files/'

    