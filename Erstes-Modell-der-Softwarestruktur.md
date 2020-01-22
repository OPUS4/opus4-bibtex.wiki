Der Ausgang ist ein Bibtex-File. Dieses File wird über den Parser eingelesen und in einem Array abgespeichert. Dabei enthält jedes Array-Element ein Bibtex-Block. Dieser Bibtex-Block ist in einem Assoziativen Array gespeichert. 

Im Parser wird jeder Block an einen Processor weitergeleitet. Dieser reichert ein Array im Stile des OPUS-Documents an. Dazu wird der Block anhand von Rules analysiert und das Array mit den Ergebnissen sowie definierten Default-Werten gefüllt.
