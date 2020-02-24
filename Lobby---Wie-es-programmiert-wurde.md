Der Hauptprogrammierteil der Lobby ist die Spielerbewegung. Die Spieler können sich treffen und die Module besuchen, an denen sie teilnehmen möchten.

Um die Spielerbewegung und die Kollusionen mit 'Magic-Circle' zu ermöglichen, haben wir die Klasse 'PlayerMovement' erstellt.

Die Spielerkoordinationen werden regelmäßig in der `void Update()` Methode gelesen und dann auf einen 3-dimensionaler Vektor `Vector3 direction = new Vector3(horizontal, jumpSpeed, vertical);` übertragen und an den Server durch `characterController.SimpleMove(direction);` gesendet.
Der Server sendet die Koordination an alle Spieler, wodurch die Spieler synchronisiert werden können.

Die Erkennung, ob der Spieler auf einen 'Magic-Circle' steht, ist durch die Methode `private void OnTriggerEnter(Collider other)` geschafft. Dadurch wird die entsprechende Module Interface zum Spieler gezeigt.

Die Methode `private void OnTriggerExit(Collider other)` wird aufgerufen, wenn der Spieler den 'Magic-Circle' verlassen hat. Hierdurch wird die Module Interface versteckt.

Der Collider Object ist eigentlich der 'Magic-Circle', davon brauchen wir das 'Tag' `other.gameObject.tag`, damit der entsprechende Modulname gezeigt werden kann. (Das 'Tag' ist der Module Name)