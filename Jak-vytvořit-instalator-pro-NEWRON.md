
## Je potřeba:

NSIS: 
[http://sourceforge.net/projects/nsis/](http://sourceforge.net/projects/nsis/)

Pro editování custom dialogů pak CoolSoft NSISDialogDesigner (extra-drsňáci si vystačí s notepadem):
[http://coolsoft.altervista.org/en/nsisdialogdesigner](http://coolsoft.altervista.org/en/nsisdialogdesigner)

## Postup:

1. nachystat data: zkopírovat akutální build (`newron.exe`,  složku `Newron_Data`) a `SDK\KinectSDK-v1.8-Setup.exe` (http://www.microsoft.com/en-us/download/details.aspx?id=40278) do složky `PostBuild`.
1.  upravit textové soubory: hlavně `version.txt`
1.  Spustit NSIS
1.  načíst skript `Newron_installer.nsi`
1.  kliknout na "recompile", čekat...
1.  hotovo, lze testovat.
