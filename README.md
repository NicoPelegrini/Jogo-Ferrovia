# Ferrovia de Carga
Jogo de estratégia por turnos para terminal, desenvolvido em C++ como **trabalho acadêmico de Estrutura de Dados**.

# Sobre o jogo
De 2 a 4 maquinistas disputam entregas ferroviárias. Cada jogador administra um trem, compra cargas de um depósito comum e escolhe como organizar e entregar os vagões. O objetivo é alcançar 20 pontos e concluir a rota antes dos demais.

Uma partida começa com três cargas no trem de cada maquinista. A cada turno, o jogador compra uma carga. Se o trem já tiver cinco vagões, a carga vai para o pátio; caso contrário, o jogador pode engatá-la ou descartá-la. Depois, pode entregar o vagão da frente ou manobrar o trem, movendo esse vagão para o fim.

**Tipos de carga:**
- CARGA: concede de 1 a 6 pontos. O valor dobra quando o destino coincide com o destino da carga no topo do pátio.
- DESVIO: inverte a ordem dos próximos maquinistas.
- DESCARRILAMENTO: move para o pátio o vagão da frente do próximo maquinista.
- GUINDASTE: resgata a carga do topo do pátio e a coloca no fim do trem atual.
Quando um maquinista alcança 20 pontos, conclui a rota e recebe sua colocação. A partida termina quando resta apenas um maquinista na fila de turnos; o programa mostra a classificação e permite iniciar outra partida.

# Estruturas de dados
- Pilha estática: usada para o depósito e o pátio de manobras.
- Fila circular estática: usada para os trens dos maquinistas e para a ordem dos turnos.
- Catálogo: vetor de 40 registros. As estruturas armazenam os IDs das cargas, e o catálogo guarda nome, destino, valor e tipo.
O arquivo cargas.csv deve ter 40 cargas: 28 do tipo CARGA e 4 de cada tipo especial. O programa valida os campos e essa composição ao iniciar.

# Compilar e executar
É necessário um compilador C++ com suporte a C++11 ou superior. No terminal, dentro da pasta do projeto:
g++ -std=c++11 driver.cpp fila.cpp pilha.cpp -o ferrovia
./ferrovia

No Windows, o executável pode ser gerado e iniciado assim:
g++ -std=c++11 driver.cpp fila.cpp pilha.cpp -o ferrovia.exe
.\ferrovia.exe
Execute o programa a partir da pasta que contém cargas.csv, pois o jogo procura esse arquivo pelo nome relativo.

# Arquivos
- driver.cpp: regras do jogo, leitura do catálogo, menus, turnos e exibição.
- fila.h e fila.cpp: interface e implementação da fila circular.
- pilha.h e pilha.cpp: interface e implementação da pilha.
- cargas.csv: catálogo inicial de cargas.
As interfaces fila.h e pilha.h foram fornecidas no enunciado do trabalho; suas implementações estão em fila.cpp e pilha.cpp.

# Créditos
Trabalho acadêmico de Estrutura de Dados, Grupo 08, 2026. Desenvolvido em grupo por Nicolly Pelegrini e Júlia Merschbacher.
