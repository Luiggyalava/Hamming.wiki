La práctica se compone de 4 partes.

	1. Genero aleatoriamente un mensaje de 0’s y 1’s, el tamaño indicado esta dado por un input del usuario

	2. “Sender” es quien envia el mensaje, está compuesto por:

		a. Calcula la cantidad mínima de bits de redundancia necesarios para crear el código de Hamming.
                b. Identificar las posiciones del bit de pariedad (múltiplo de 2)
		c. Rellenamos un nuevo array con el mensaje original y los nuevos bits de redundancia calculados.
                d. Calculamos el Bit Global.

	3. “Noise” simula que el mensaje sufre modificaciones durante la transmisión. Para ello, el Noise recibe el código de 
           Hamming que envía el Sender, y, de manera aleatoria, puede hacer 0, 1 o 2 modificaciones en el mensaje y se envía el 
           mensaje al Reciever

	4. “Reciever” recibe el mensaje de Noise, y decide si ese mensaje:

		a. Es igual al original (sin modificaciones)
		b. Ha sufrido 1 modificación (y dice dónde [en qué posición] es la modificación)
		c. Ha sufrido 2 modificaciones (aquí no pude decir dónde son)

           Para ello debemos volver a hacer los pasos del sender.
                a. Identificar las posiciones del bit de pariedad (múltiplo de 2)
		b. Calcular nuevamente los bits de redundancia calculados.
                c. Calculamos el Bit Global.

