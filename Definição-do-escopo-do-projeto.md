# Definição do escopo do projeto

- Definido que projeto simulará um sensor, que passará os dados da leitura para aplicação em Json, com os valores de id do Sensor e umidade_atual da leitura. 
- A partir disto existirá uma plant, na qual poderá conter um dos tipos necessários: cactos, lavanda, violetas, cogumelos e morangos.
- Serão armazenadas no banco as leituras (table: reading) que o sensor realizar.
- Armazenando na tabela reading a data da leitura, a hora, e a umidade atual.
- Caso a umidade atual esteja fora do intervalo da planta a qual o sensor esta vinculado, será exibido na página inicial uma notificação informando que a umidade da planta esta fora do ideal.

