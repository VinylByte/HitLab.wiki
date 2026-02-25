Willkommen auf unserem custom Deck-Builder für das Spiel HitSter!

## Anforderungen
* Der User gibt eine URL zu einer Spotify Playlist/Song ein oder sucht nach einem Lied von Spotify
* Diese/s Lied/er wird/werden dann zu dem neuen Deck hinzugefügt. 
* Aus einem Deck kann ein PDF erstellt werden, welches Karten enthält, mit denen das Spiel gespielt werden kann.

### Das Deck
* Das Deck wird gespeichert und kann im Nachhinein bearbeitet werden.
* Zu jedem Zeitpunkt kann aus dem Deck ein PDF erstellt werden.
* Visibility kann von dem Ersteller auf visible oder private eingestellt werden.
(optional)
* Das Deck kann von mehreren Usern bearbeitet werden.

### Die Karten
* Doppelseitig -> Die Karten sind so angeordnet, dass eine Seite von "Vorderseiten" mit einer Seite von "Rückseiten" zusammenpasst
* Einseitig -> Die Karten sind so angeordnet, dass die " Vorder- und Rückseite" einer Karte nebeneinander gedruckt wird und man die Karte durch z.B. Umfalten richtig erstellt.
* Das PDF wird im Browser erstellt (also keine Server Funktionen)
#### Vorderseite
Auf der Vorderseite einer Karte ist ein QR-Code, welcher auf unsere Website verlinkt und die Song ID des Liedes hat.
#### Rückseite
Auf der Rückseite sind die Interpreten, das Erscheinungsjahr und der Songtitel abgedruckt.

### Das Abspielen
* Der QR-Code auf der Karte führt auf unsere Website und beinhaltet die Spotify-Song-Id. Der User muss sich dann anmelden, damit wir ein Spotify Konto haben, um den Song darüber abzuspielen.
* Es gibt einen eigenen QR-Code Scanner auf unserer Website, wodurch sichergestellt ist, dass sich der User nicht immer neu anmelden muss.