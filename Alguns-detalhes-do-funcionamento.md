Welcome to the Projeto-ED wiki!
Inserir:
A primeira coisa a fazer antes de inserir, é verificar se o primeiro pacote está vazio, se ele estiver as primeiras inserções serão feitas nele.
As inserções devem ser feitas em memória, o primeiro passo caso o primeiro pacote não esteja vazio, é achar o pacote em que a inserção vai ser feita, percorrendo o arquivo comparando a chave do ultimo elemento de cada pacote com a chave do elemento a ser inserido(isso também pode ser usado na função de busca).
Após o pacote em que o elemento deve ser inserido for localizado, todos os registros desse pacote devem ser carregados para a memória no formato de vetor de structs. Inserimos o elemento no vetor e chamamos uma função para ordenar, com o elemento inserido e o vetor ordenado, recolocamos o vetor de volta no arquivo.

Alguns detalhes:
Os apontadores para o próximo pacote, não são ponteiros, serão inteiros que guardarão a posição de inicio do proximo pacote. O tamanho de cada pacote é fixo, e acho que pra calcular tem que fazer o tamanho de cada struct( q tbm é fixo) *80(pq é o maximo de structs que pode ter no pacote)+tamanho do cabeçalho.
Acho que as funções mais importantes seriam a de ler do arquivo para a memória, a de escrever da memória pro arquivo, a de achar o pacote que vai ser utilizado, e a de dividir um pacote em dois.
Sempre que um pacote chegar a sua capacidade máxima, ele deve ser dividido em dois.

Se conseguirmos fazer a inserção acho que a busca não vai ser problema, pq o arquivo vai ta ordenado.