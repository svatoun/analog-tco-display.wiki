**TCO je ovladač ANALOGOVÉHO kolejiště do ovládacího pultu**, pracuje s tlačítky (spínači) nebo přepínači. Čte stav tlačítek, sleduje změny a pomocí sběrnice RS485 odesílá jednotlivým výkonným zařízením pod kolejištěm. Sběrnice nahrazuje samostatné spínací / povelové vodiče vedoucí z pultu k jednotlivým servům, přestavníkům apod. TCO si vystačí se 3 vodiči (U+, U- a GND) a dokáže po nich přenést velké libovolné množství povelů.

Bežné "analogově řízené" kolejiště využívá jednoduchého spínání, tedy na každé zařízení (přestavník, lampa, světlo návěstidla atd) padne jeden vodič. Jejich množství může lehce vyčerpat vodiče v kabelu propojující ovládací panel s kolejištěm.

**POZOR** jedná se o ovládání ANALOGOVÉHO kolejiště, u digitálního kolejiště pomocí _XPressNet_ je pro komunikaci s centrálou použitá sicestejná kabeláž ale **jiný, standardizovaný, protokol** ! Komunikace a možnosti tohoto "analogového TCO" v žádném případě nedosahuje robustnosti a šíře protokolu XpressNet nebo LocoNet.

## Kdy je užitečné TCO ?
- když je vodičů příliš mnoho. Každá výhybka znamená jeden vodič. Každá lampa, přejezd a světlo semaforu vyžaduje vodič
- matic (ovládaných zařízení) je příliš mnoho a spojovací kabel nevystačí
- vzniká rušení, které zasahuje do řídících signálů

## Co TCO provádí
- snímá až 16 x 8 = 128 tlačítek nebo přepínačů
- pracuje až s 31 (omezení RS-485) podřízenými zařízeními (výkonné prvky pod kolejištěm)
- "podřízenému" předává až 255 příkazů a stav zapnuto/vypnuto podle snímaného tlačítka
- čeká na potvrzení příjmu a případně povel opakuje

## Jak TCO funguje ?
TCO pracuje se spínači či přepínači zapojenými opět do matice. Postupně zkoumá stav spínačů v jednotlivých řádkách matice. Nastane-li změna (tlačítko stisknuto, uvolněno, nebo přepínač změnil polohu), převede polohu přepínače na povel výkonnému zařízení.

Každý výkonný prvek má své číslo - adresu. Pro jednotlivé spínače v matici, nebo skupiny spínačů jde nastavit, kterému výkonnému prvku se pošle příkaz.

Výkonné prvky pod kolejštěm jsou připojené ke společné sběrnici RS-485. Sledují posílané pokyny a zachytí-li příkaz adresovaný sobě (svému číslu), přečtou jej a potvrdí příjem. Pak se příkaz může vykonat. Každý zasílaný příkaz je tak obdobou přímého drátu od spínače k výkonnému prvku.

## Maticové zapojení
Množství vodičů v běžném analogovém zapojení se dá snížit použitím maticového připojení tlačítek. Takového zůsobu využívá např. ServoPoint: Používá 8 vodičů pro sledování matice 4x4 tlačítek nebo spínačů. Ale stále to znamená, že na 1 ServoPoint je zapotřebí nejméně 4-6 vodičů (4-9 tlačítek); jednu matici nejde napojit na 2 ServoPointy, cyklus "probíhání řádků" by si nějak musely "sjednotit". I při použití maticového snímání mohou dojít vodiče spojovacího kabelu. Při vedení množství vodičů pracujících na TTL mohou také indukcí vzniknout falešné signály - rušení.
I zde může pomoci komunikace pomocí standardu RS485.
