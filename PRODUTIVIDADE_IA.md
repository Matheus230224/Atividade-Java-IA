# Atividade: Produtividade com IA e Modernização de Código

## 1. Código Modernizado (Java 21)
Abaixo está o trecho de código refatorado, substituindo a abordagem imperativa do Java 7 por uma abordagem declarativa utilizando a Stream API e Method References:

```java
List<Motorista> motoristas = getMotoristasDaEmpresa();

List<Motorista> habilitados = motoristas.stream()
    .filter(Motorista::isCnhAtiva)
    .sorted(Comparator.comparingInt(Motorista::getAnosEmpresa))
    .toList();