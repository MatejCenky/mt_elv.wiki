kedže moja ( JOzef ) skusenosti pri vytvaranie neobsahovali a zanedbali poznatka Static, private a podobne metod došlo ku problemu s duplikovanim
riešenie:

AD1) musi sa vytvorit plne funkčna verzia Main frame !!! konečna verzia

AD2) potom sa stanovy konečny počet možných otvorení okna

AD3) základná prvá verzia ma názov  package : mainframe_1
     základná class sa vola mainframe_1  a je potrebná pre dve class v mt_main class ( a to MT_main.java a     conductor_main_jDialog.java ) 

AD4 ) vytvorím N kopii ( refractor samozrejme , warningi su v pohode )  package mainframe_1 a názvem ich mainframe_2, mainframe_3, mainframe_4 .... mainframe_5

AD5 ) premenujem mainframe class v každom package na názov package

AD6 ) pridám podmniko do MT_main že pri druhom kluiknuti na novy projekt načita druhy package pri tretom treti atd....

AD7 ) conductor_main_jDialog.java pridám potrebný počet 
mainframe_1.lanochangeinDatabaze();mainframe_2.lanochangeinDatabaze(); ... mainframe_n.lanochangeinDatabaze(); na riadok 544 

AD8 ) do class urobim samozrejme importy package
