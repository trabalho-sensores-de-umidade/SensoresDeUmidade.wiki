# Definição do escopo do projeto

- Definido que projeto simulará um sensor, neste existirá os pinos que representam o sensor, incluindo o pino de leitura, os dados lido serão dados em binário com o intervalo de 0 a 1023 (12 bits).
- A partir disto existirá uma plant, na qual poderá conter um dos tipos: flower(cactos, lavanda e violetas), fungus(cogumelos) e fruit(morangos).
- Serão armazenadas no banco as leituras (table: reading) que o sensor realizará para cada plant.
- Cada leitura será realizada a cada 5 minutos, armazenando na tabela reading a data da leitura, a hora, e a umidade atual.

