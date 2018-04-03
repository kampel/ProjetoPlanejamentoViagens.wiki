# Descrição básica do produto
Sugestão de roteiros de viagem.

Mistura de tripadvisor com airbnb

Usuário informa pra onde deseja ir e de coisas que gosta e o período e o sistema retorna sugestão de roteiro otimizando os locais de interesse dia a dia, de forma a perder menos tempo em deslocamento. Sugestão de meio de transporte, já informando rota se possível. 

Guardar todas as informações necessárias para a viagem (número de vôo, reservas, tickets, ingressos, etc.) no site para referência durante a viagem.

# Cenários
Vou ficar em SP no final de semana (período). Com X pessoas (n crianças, m adultos). Quero visitar shopping, parque, etc.. O sistema devolve uma sugestão de roteiro.

# Aplicação É
* site web
* no futuro pode se tornar um aplicativo móvel

# Aplicação NÃO É
* site de reserva
* não vai realizar pagamento
* não é um aplicativo desktop

# Aplicação FAZ
* facilita o planejamento de viagens
* sugestão de roteiros

# Aplicação NÃO FAZ
* Reserva de hospedagem
 
# Personas
* Viajante

** Conhecer locais para viajar
** Obter sugestões de locais de interesse (atrações), onde ficar, alimentação, diversão, meio de transporte
** Obter informações sobre preços dos locais
** Decidir para onde ir a partir de determinados critérios oferecidos pelo produto (preço, avaliação de outros usuários, etc.)
** Avaliar determinado local para auxiliar futuros viajantes
** Ver histórico de viagens sugeridas pelo site
** Planejar sua viagem cadastrando seu roteiro
** Enviar por email ou imprimir seu plano de viagem
** Ter uma referência única para todas as informações daquela viagem (número de vôo, reservas, tickets, ingressos, etc.)

* Dono de hotel (hospedagem) e locais de viagem

** Cadastrar sua propriedade para que ela seja encontrada pelos viajantes
** Responder as avaliações dos seus clientes
** Ser notificado quando alguma avaliação for feita para alguma de suas propriedades

* Administrador
** Cadastrar locais de interesse para serem encontrados pelo viajante (a partir de possível integração com outros sites via API Rest, etc.)
** Moderar os comentários realizados pelo viajante e proprietário

* Agente de Turismo
** Fazer a jornada do viajante para seu cliente

# Jornada do Viajante
Entra no site pela primeira vez, informa destino desejado e período e recebe sugestões de locais de interesse. A partir daí ele pode querer salvar alguns locais de interesse em seu roteiro. Depois irá recuperar seu roteiro salvo para continuar o planejamento. 

# Funcionalidades
* Viajante recebe sugestão de local de interesse a partir de termo digitado por ele
* Viajante recebe sugestão de local de interesse a partir de outros critérios (qtde e idade dos viajantes, preço, avaliações)
* Viajante visualiza detalhes do local de interesse (descrição, comentários, fotos, etc.)
* Viajante salva seus locais de interesse em um roteiro de viagem
* Viajante cria login para obter histórico de planejamentos
* Viajante recebe email com plano de viagem fechado/pronto
* Viajante cadastra seus documentos de viagem no plano
* Viajante avalia os locais
* Proprietário responde avaliação dos viajantes
* Proprietário cadastra seu local de hospedagem
* Proprietário é notificado quando uma nova avaliação é feita
* Administrador cadastra local de interesse (possivelmente a partir de integração com outros sites)
* Administrador modera comentários


