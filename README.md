# Ondřej Micka – osobní stránka

Responzivní osobní prezentace v HTML5 a CSS3 zaměřená na sémantiku, přístupnost a uživatelské preference.

## Struktura projektu

```text
osobni-stranka/
├── index.html
├── css/
│   └── style.css    # Styly, CSS proměnné, responzivita a @media pravidla
├── img/             # Fotografie a náhledy projektů
└── README.md        # Dokumentace projektu
```

## Media rules

| Pravidlo (`@media`)                                         | Co se mění a proč                                                                                                                                                                            |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `min-width: 40em`, `60em`, `80em`                           | Navigace se rozloží do řádku, karty s obrázkem přejdou do dvousloupcového gridu a zvětší se odsazení i písmo, aby se obsah přehledně přizpůsobil šířce mobilu, tabletu i monitoru.           |
| `prefers-color-scheme: dark`                                | Barevné proměnné se přepnou do tmavých odstínů pozadí se světlým textem, aby stránka v šeru neoslňovala a šetřila oči.                                                                       |
| `prefers-contrast: more`                                    | Paleta se změní na čistě černou a bílou, zmizí kruhy na pozadí, zesílí se rámečky na a podtrhnou se všechny odkazy, aby byly prvky pro slabozraké uživatele maximálně čitelné.               |
| `prefers-reduced-motion: reduce`                            | Plynulé posouvání stránky (`scroll-behavior: smooth`) se přepne na okamžité (`auto`).                                                                                                        |
| `prefers-reduced-transparency: reduce`                      | Poloprůhledné pozadí karet a řádků tabulky se nahradí plnou neprůhlednou barvou, aby přes text neprosvítaly kruhy z pozadí a nezhoršovaly čitelnost.                                         |
| `forced-colors: active`                                     | Přidají se viditelné okraje karet, tlačítek a fokusu.                                                                                                                                        |
| `(prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinace nastaví čistě černé pozadí s bílými okraji a světle modrými odkazy místo bílého vysokého kontrastu, aby uživatelé v tmavém režimu nepřišli o tmavý vzhled ani o nejvyšší kontrast. |
