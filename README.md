# Osobní stránka

Statická osobní stránka autora Trong Hieu Tran vytvořená pomocí HTML a CSS.
Obsahuje informace o autorovi, ukázky projektů, tabulku dovedností a kontaktní
údaje (Použil jsem AI, bez toho bych to nedal).

**Nasazená verze:** https://pistonyx.github.io/osobni-stranka/

## Spuštění

Stránka nevyžaduje sestavení ani instalaci závislostí. Otevřete `index.html`
v prohlížeči nebo použijte lokální HTTP server. GitHub Pages publikuje soubory
z kořene repozitáře pomocí GitHub Actions.

## Media rules

| Media rule | Chování |
| --- | --- |
| `(min-width: 40em)` | Zvětší odsazení a písmo; projekty se zobrazí ve dvou sloupcích. |
| `(min-width: 60em)` | Zvětší odsazení a písmo; projekty se zobrazí ve třech sloupcích. |
| `(min-width: 80em)` | Omezí maximální šířku stránky. |
| `prefers-color-scheme: dark` | Použije tmavé pozadí a světlý text, odkazy i okraje. |
| `prefers-contrast: more` | Zesílí obrys fokusu a okraje tabulky. |
| `prefers-reduced-motion: reduce` | Téměř odstraní animace a přechody; plynulé posouvání vypne. |
| `prefers-reduced-transparency: reduce` | Nastaví průhlednost na plnou a vypne efekty rozostření. |
| `prefers-reduced-data: reduce` | Vypne CSS obrázky na pozadí; stránka žádné nepoužívá, takže obsah zůstane beze změny. |
| `forced-colors: active` | Použije systémové barvy pro fokus a okraje tabulky. |

## Přístupnost

Výsledky testů a vyhodnocení kritérií WCAG 2.2 úrovně A a AA jsou v
[`ACCESSIBILITY.md`](ACCESSIBILITY.md).
