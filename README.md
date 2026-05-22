# MarcosViniciusJava
Assuntos abordados durante as aulas de Java:
- Fundamento da linguagem Java;
- Programação Orientada a Objetos (POO);
- Estrutura de dados;
- collections freamworks;
- tratamento de excessões
- JDBC e banco de dados
- swing e javaFX
- threads e concorência;
- APIS REST com spring Boot;
- JPA/Hibernate;
- Arquitetura de software;
- Clean Code e boas práticas;
- Testes unitários com JUnit;
- padrões de projetos (Design patterns).

- O que é Java:
Java é uma linguagem de programação criada para funcionar em diferentes sistemas operacionais.
A ideia principal do Java é: "Escreva uma vez e execute em qualquer lugar".
preparando o ambiente:
Para podermos rodar códigos em java, são necessãrias algumas instalações, como: Oracle Java e Visual studio code.
com a ambiente preparado, os próximos passos são instalar as extensões necessárias e testar se o Java está funcionando.
a extensão é: Extension Pack for java. essa extensão instala junto o suporte java, o designer e o autocomplete.
para testar se o Java está funcionando precisamos: abrir o terminal do windows (tecla windows +R -> digitar CMD na caixa que abrir) com o terminal aberto digite:
Java --version. se aparecer o número da versão (20, 21, 25 etc) o java está funcionando corretamente.
criando um programa em Java: abrir o VScode, abrir uma pasta (AulaJava, por exemplo), criar um novo arquivo com extensão .java (Main.java, por exemplo).
Ao criar o arquivo, se a extensão estiver instalada corretamente, aparecerá o código: public class Main {

}
Na sequência precisamos inserir a parte do código onde o java de fato funciona:
public class main {
  public static void main (String [] args) {


  }
  Por fim, para finalizar esse programa, precisamos colocar o código que faz mostrar uma mensagem na tela: public class main {
  public static void main(String[]args) {}
  sytem.out.printin ("Olá, mundo")
  }
  }
  para executar esse programa há duas alternativas:
  1- aparecera um botão Run abaixo de public class Main, basta apertar e o resultado aparece no terminal do VScode.
  2- Abir o prompt de comando do windows (cmd) -> navegar até a pasta cmd o projeto está salvo (cd nome-da-pasta) -> digitar primeiro: JavaMain.java (se o projeto tiver outro nome e preciso
  digitar esse outro nome) -> pressione enter -> na proxima linha digite java main (ou o nome do programa se for diferente)

  variáveis 
