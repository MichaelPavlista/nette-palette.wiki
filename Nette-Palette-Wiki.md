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
        url: 'http://website.com/files/thumbs/'
        basepath: '/var/www/website.com/www/files/'

- **path:** Je relativní nebo absolutní cesta ke složce do které se mají vygenerované miniatury a obrázky ukládat. Tato složka musí existovat a musí být do ní možné zapisovat!
- **url:** Absolutní url adresa s lomítkem na konci na které je složka s miniatury veřejně dostupná.
- **basepath:** Absolutní cesta k document rootu webu. Tento parametr je nepovinný.

## Použití v nette
V Nette je služba palette dostupná pod názvem **@palette.service**.

V Latte lze generovat miniatury a různé verze obrázků pomocí filtru palette na jehož vstupu musí být vždy cestak k souboru obrázku (ne url adresa). Např.:

    <img src="{$image|palette:'200&Enhance&Border;6;6;green&Rotate;100'}" />

    