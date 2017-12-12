
# Details: linuxmuster-client-truecrypt


*  Es wird die Datei /etc/sudoers.d/linuxmuster-client-truecrypt angelegt.

*  bitte auch [linuxmuster-client-auth](https://github.com/linuxmuster/linuxmuster-client-auth/wiki) beachten


## Wozu das Paket?

Truecrypt muss auf ubuntu immer händisch installiert werden. 
Nach Aktualisierungen muss man immer selber suchen.

Dieses Paket lädt mit wget das Truecrypt-Binary für Linux (mit GUI) herunter und installiert es mit dem von TrueCrypt mitgelieferten Installer script.

Bei einer neuen Version von TrueCrypt wird es ein neues Paket geben, das die alte TrueCrypt-Version deinstalliert und die aktuellere installiert. 


2012-10-02: Im Paket ist TrueCrypt 7.1a


## Auf welcher Distribution kann man installieren?

Das Paket enthält keine Abhängigkeiten zu anderen Paketen.
Deshalb kann es auf jedem Ubuntu 12.04 precise pangolin sowie 14.04 trusty tahr verwendet werden.
Wahrscheinlich auch auf allen Debian-basierten Distributionen.