
## Je potřeba:

NSIS: je potřeba verze 3.0 nebo novější. Verze 2.5 nepodporuje české znaky... 
[http://nsis.sourceforge.net/Download](http://nsis.sourceforge.net/Download)

Pro editování custom dialogů pak CoolSoft NSISDialogDesigner (extra-drsňáci si vystačí s notepadem):
[http://coolsoft.altervista.org/en/nsisdialogdesigner](http://coolsoft.altervista.org/en/nsisdialogdesigner)

Software ale neumí (nebo nevím jak) definovat vlastní funkci, která je zřejmě potřeba pro klikatelný odkaz. Takže stjeně je potřeba vygenerovaný dialog "ručně" doplnit o funkci pro otevření linku. Viz soubor kinect.nsdinc.

##Čeština
Trochu boj je nastavit správně češtinu. Dialog "kinect.nsdinc" je potřeba uložit v UTF-8 kódování, zatímco Licence.rtf musí být v ANSI.

## Postup:

1. nachystat data: zkopírovat akutální build (`newron.exe`,  složku `Newron_Data`) a `SDK\KinectSDK-v1.8-Setup.exe` (http://www.microsoft.com/en-us/download/details.aspx?id=40278) do složky `PostBuild`.
1.  upravit textové soubory: hlavně `version.txt`
1.  Spustit NSIS
1.  načíst skript `Newron_installer.nsi`
1.  kliknout na "recompile", čekat...
1.  hotovo, lze testovat.
