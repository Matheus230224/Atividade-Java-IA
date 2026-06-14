# Atividade: Produtividade com IA e Modernização de Código

## 1. Código Modernizado (Java 21)
Abaixo está o trecho de código refatorado, substituindo a abordagem imperativa do Java 7 por uma abordagem declarativa utilizando a Stream API e Method References:

```java
List<Motorista> motoristas = getMotoristasDaEmpresa();

List<Motorista> habilitados = motoristas.stream()
    .filter(Motorista::isCnhAtiva)
    .sorted(Comparator.comparingInt(Motorista::getAnosEmpresa))
    .toList();


    Relato do Aprendizado
    O insight mais importante proporcionado pela IA foi compreender o real poder da abstração na transição do modelo imperativo para o declarativo. Entendi que a Stream API abstrai o controle mecânico do loop, permitindo focar puramente na regra de negócio. Além disso, aprendi que lógicas complexas (como extrair valores de um Optional) devem ser encapsuladas dentro da própria classe da entidade.

    Prompt de Desafio
    Agora, explique-me: se eu quisesse que esse filtro também removesse motoristas que não possuem um Optional de seguro ativo, como eu alteraria essa Stream? Não me dê o código, explique-me a lógica.