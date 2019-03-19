This is an overview of legacy Myspell packages

# Debian stretch

    apt-cache search myspell|grep -i ^mynspell-|awk '{print $1}'|sort
    apt-cache search hunspell|grep -i ^hunspell-|awk '{print $1}'|sort

The links on the numbers and dagger symbols below navigate to issues regarding the specific packages.

| Language | Myspell package | Hunspell package |
|----------|---------|----------|
| ✓ Afrikaans | `myspell-af` dummy trans. | `hunspell-af` |
| ✓ Aragonese |              | `hunspell-an` [907973](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=907973) |
| ✓ Arabic |              | `hunspell-ar` |
| ✓ Belarusian |              | `hunspell-be` |
| ✓ Bulgarian | `myspell-bg` dummy trans. ~~[898709](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898709)~~ | `hunspell-bg` |
| ✓ Bengali |              | `hunspell-bn` |
| ✓ Classical Tibetan |              | `hunspell-bo` |
| ✓ Breton |              | `hunspell-br` |
| ✓ Bosnian |              | `hunspell-bs` |
| ✓ Catalan | `myspell-ca` dummy trans. | `hunspell-ca` |
| Czech | `myspell-cs` [898710](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898710) | `hunspell-cs` |
| Danish (DSDO) | `myspell-da` [898711](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898711) |  |
| Danish (Stavekontrolden) |  | `hunspell-da` [898711](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898711) |
| Austrian (German) | `myspell-de-at`† | `hunspell-de-at` |
| ✓ German (Austria) frami |               | `hunspell-de-at-frami` |
| German (Switzerland) | `myspell-de-ch`† | `hunspell-de-ch` |
| ✓ Swiss (German) frami |               | `hunspell-de-ch-frami` |
| German | `myspell-de-de`† | `hunspell-de-de` |
| Traditional German | `myspell-de-de-1901`† |               |
| _(transitional)_ | `myspell-de-de-oldspell` dummy trans. | ?             |
| ✓ German frami |  | `hunspell-de-de-frami` |
| ✓ _German (medical)_ |  | `hunspell-de-med` |
| Modern Greek | `myspell-el-gr`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898712) | `hunspell-el` |
| English (Australia) | `myspell-en-au`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898713) | `hunspell-en-au` |
| ✓ English (Canada) |               | `hunspell-en-ca` |
| ✓ English (GB) | `myspell-en-gb` dummy trans. | `hunspell-en-gb` |
| ✓ _English (medical)_ |               | `hunspell-en-med` |
| ✓ English (American) |               | `hunspell-en-us` |
| ✓ English (South Africa) | `myspell-en-za` dummy trans. | `hunspell-en-za` |
| Esperanto | `myspell-eo`‡ |               |
| Spanish | `myspell-es`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898714) | `hunspell-es` |
| Estonian | `myspell-et`‡ |               |
| ✓ Basque (Euskera) |               | `hunspell-eu` |
| _(transitional)_ |               | `hunspell-eu-es` dummy trans. |
| Persian (Farsi) | `myspell-fa`‡ |               |
| Faroese | `myspell-fo`[‡](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=897274) |               |
| ✓ _French (dependency)_ |               | `hunspell-fr` dep. package |
| ✓ French (Hydro-Quebec) | `myspell-fr` |               |
| ✓ French (classical) |               | `hunspell-fr-classical` |
| ✓ French (comprehensive) |               | `hunspell-fr-comprehensive` |
| French (GUTenberg) | `myspell-fr-gut` |  |
| ✓ French (modern) |  | `hunspell-fr-modern` |
| ✓ French (revised) |  | `hunspell-fr-revised` |
| Irish (Gaeilge) | `myspell-ga` |  |
| Scottish | `myspell-gd` [898717](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898717) | `hunspell-gd` |
| ✓ Galician |  | `hunspell-gl` |
| ✓ Galician |  | `hunspell-gl-es` |
| ✓ Gujarati |  | `hunspell-gu` |
| ✓ Guarani |  | `hunspell-gug` |
| Manx Gaelic | `myspell-gv` |  |
| Hebrew | `myspell-he`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898729) | `hunspell-he` |
| ✓ Hindi |  | `hunspell-hi` |
| Croatian | `myspell-hr` ~~[898728](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898728)~~ | `hunspell-hr` |
| Hungarian | `myspell-hu`† | `hunspell-hu` |
| Armenian | `myspell-hy`‡ (e-mail send) |  |
| ✓ Icelandic |  | `hunspell-is` |
| ✓ Italian | `myspell-it` dummy trans. | `hunspell-it` |
| ✓ Kazakh |  | `hunspell-kk` |
| ✓ Kurmanji |  | `hunspell-kmr` |
| ✓ Korean |  | `hunspell-ko` |
| Kurmanji | `myspell-ku` dummy trans. | ? |
| ✓ Laotian |  | `hunspell-lo` |
| ✓ Lithuanian | `myspell-lt` dummy trans. | `hunspell-lt` |
| Latvian | `myspell-lv` dummy trans. ~~[898731](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898731)~~ |  |
| ✓ Malayalam |  | `hunspell-ml` |
| Norwegian Bokmål | `myspell-nb`‡ |  |
| ✓ Nepalese |  | `hunspell-ne`† |
| Dutch | `myspell-nl`† | `hunspell-nl` |
| ✓ Norwegian (Bokmål & Nynorsk) |  | `hunspell-no` [119696](https://bugs.documentfoundation.org/show_bug.cgi?id=119696) |
| Norwegian Nynorsk | `myspell-nn`† |  |
| Ndebele | `myspell-nr` |  |
| Northern Sotho | `myspell-ns` |  |
| Occitan |  | `hunspell-oc` |
| Polish | `myspell-pl` dummy trans. ~~[898749](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898749)~~ | `hunspell-pl` |
| Portuguese | `myspell-pt`~~[‡](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898756)~~ |  |
| Brazilian Portuguese | `myspell-pt-br`† | `hunspell-pt-br` |
| Portuguese | `myspell-pt-pt`† | `hunspell-pt-pt` |
| ✓ Romanian |  | `hunspell-ro` |
| Russian | `myspell-ru`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898748) | `hunspell-ru` |
| ✓ North Sámi |  | `hunspell-se` |
| ✓ Sinhala |  | `hunspell-si` |
| Slovak | `myspell-sk`† | `hunspell-sk` |
| ✓ Slovene | `myspell-sl` dummy trans. | `hunspell-sl` |
| Albanian | `myspell-sq` |  |
| Serbian |  | `hunspell-sr` |
| Swazi | `myspell-ss` |  |
| Southern Sotho | `myspell-st` |  |
| Swedish |  | `hunspell-sv` |
| ✓ Swedish (SE) | `myspell-sv-se` dummy trans. | `hunspell-sv-se` pure virt. |
| ✓ Swahili | `myspell-sw` dummy trans. | `hunspell-sw` |
| ✓ Telugu |  | `hunspell-te` |
| ✓ Thai | `myspell-th` dummy trans. | `hunspell-th` |
| Tswana | `myspell-tn` |  |
| Tagalog | `myspell-tl`‡ |  |
| Tsonga | `myspell-ts` |  |
| tools | `myspell-tools`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898746) | `hunspell-tools` |
| Ukrainian | `myspell-uk`[†](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=898737) | `hunspell-uk` |
| ✓ Uzbek |  | `hunspell-uz` |
| ✓ Vietnamese |  | `hunspell-vi` |
| Xhosa | `myspell-xh` |  |
| Zulu | `myspell-zu` |  |
