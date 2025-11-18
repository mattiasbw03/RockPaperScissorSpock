Rock, Paper, Scissors, Lizard, Spock
Denne opgave går ud på at implementere et udvidet sten-saks-papir-spil i C, hvor der også indgår to ekstra figurer: Lizard og Spock. Spillet fungerer som en enkel tekstbaseret applikation, hvor spilleren spiller mod computeren (agenten).
Når programmet startes, vises en menu, hvor brugeren kan vælge mellem Single player eller Exit. Vælger man single player, starter spillet, og spilleren skal vælge en form (Rock, Lizard, Scissors, Paper eller Spock) ved at indtaste det tilsvarende tal. Computeren vælger samtidig en tilfældig form ved hjælp af funktionen rand().
Vinderen af hver runde bestemmes ud fra en vindermatrix (win_matrix), der angiver, hvilke former der slår hvilke – f.eks. slår Rock både Scissors og Lizard. Hvis begge vælger det samme, bliver runden uafgjort.
Efter hver runde vises stillingen mellem spilleren og agenten, og spillet fortsætter, indtil en af parterne når den fastsatte vindende score på 5 point (WINNING_SCORE).
Programmet håndterer også ugyldige inputs, både i menuen og under spillet, ved at vise en fejlbesked i stedet for at gå ned. Der bruges clear_input() til at tømme inputbufferen, så uønskede tegn ikke påvirker næste læsning.
Formålet med opgaven er at øve:
Brug af enum til at give meningsfulde navne til værdier (former).

Arrays til at lagre navne, emojis og vinderregler.

Kontrolstrukturer som while, if, og switch-lignende logik til spilflowet.

Funktioner til at håndtere specifikke dele af programmet (som input).

Tilfældighed via rand() og srand(time(NULL)) for at give computeren et uforudsigeligt valg.

Når spillet slutter, annonceres vinderen, og programmet afsluttes med en kort besked.
