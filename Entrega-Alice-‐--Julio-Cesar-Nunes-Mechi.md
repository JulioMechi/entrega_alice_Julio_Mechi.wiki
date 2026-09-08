Welcome to the entrega_alice_Julio_Mechi wiki!

<img width="1200" height="1600" alt="WhatsApp Image 2026-09-07 at 22 41 35" src="https://github.com/user-attachments/assets/97cd89e7-274a-4ea3-90fe-d55e1bec4617" />

# Planejamento da Implementação

1. Introdução

O primeiro passo foi tentar entender quem são os agentes da história e como eles se relacionam com o contexto. Para assim, entender as classes, objetos e relações entre elees.

2. Classes e Método

Passageiros — classe TeenPerson

redPerson, bluePerson e blackPerson são três instâncias da classe TeenPerson.

- embarcar(trem_alvo) — recebe o trem como parâmetro, move o passageiro até ele e o remove de cena, simulando o embarque.
- sentar() / levantar() — usados pelo passageiro preto durante a espera na plataforma.

Encapsulamento: a posição e a opacidade do personagem só são alteradas de dentro desses métodos — nenhum outro objeto mexe diretamente nesses valores, eles ficam protegidos atrás do comportamento do próprio passageiro.

Trens — classe TrainEngine

redTrain, blueTrain, yellowTrain e blackTrain são quatro instâncias da classe TrainEngine.

- chegarNaPlataforma(distancia) — movimento comum de entrada na estação.
- saiDaPlataforma(distancia) — movimento comum de saída.

Polimorfismo: o método sinalizarChegada() é o que vai caracterizar o polimorfismo do projeto — mesmo nome de método, mas alguns trens tem um comportamento específico, falando outra frase quando chega.

Dados — classe Box

dado1 e dado2 são duas instâncias da classe Box.

- rolar() — anima o giro do dado; usa um bloco doTogether para girar em mais de um eixo ao mesmo tempo, demonstrando concorrência.
- sortear_numero() — função que devolve o valor sorteado. O valor em si fica encapsulado dentro do dado: só é acessível através desse método, nenhum outro objeto lê ou altera esse valor diretamente.

3. Como as classes se conversam (conforme o storyboard)

Nas Cenas 2, 4 e 8, a Estação recebe o trem correspondente (chegarNaPlataforma → sinalizarChegada) e, em seguida, chama o método embarcar() do passageiro passando esse mesmo trem como parâmetro — é essa troca de mensagem entre Passageiro e Trem, um objeto se referenciando ao outro, que caracteriza a associação entre as duas classes.

Na Cena 3, o yellowTrain chega e sai da plataforma sozinho, sem que o método embarcar() seja chamado por ninguém — nenhum passageiro tem uma referência a esse trem, o que reforça visualmente que a associação passageiro–trem só existe quando faz sentido na história.

Nas Cenas 6 e 7, é a Estação quem aciona diretamente dado1.rolar() e dado2.rolar() dentro de um doTogether — os dados não dependem de nenhum passageiro para existir ou agir, eles só recebem o comando de rolar simultaneamente quando o blackPerson decide jogar.

Link alice github: aliceparaentregajuliomechi.a3p

Vídeo: https://youtube.com/shorts/Yz9XQL41pH4?feature=share
